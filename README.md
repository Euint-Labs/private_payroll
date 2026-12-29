# Private payroll on Octra

An early test sample of private payroll on Octra: a team pays people without anyone outside the team seeing who was paid or how much, and still keeps books it can prove. It uses three things Octra already has: encrypted balances, stealth transfers and circles.

Status: early test. Tested only by us on mainnet, with small amounts between two test wallets. Incomplete, and the design may change. There is no app to install, see "What a wallet needs" at the end.

## The parts

Money never sits in a circle. Circles can only move public OCT, so the payroll money stays in the team wallet's encrypted balance and leaves it as stealth transfers.

- The team encrypts OCT into its own encrypted balance. This one deposit is visible on chain as an amount going in.
- Each payment is a stealth transfer from that balance. The amount is hidden behind a Pedersen commitment and the receiver is a one-time output that can't be linked to the worker's address.
- The worker registers their encryption key once, scans stealth outputs, and claims them into their own encrypted balance.
- One books circle holds every team's books: team accounts, payroll lines, pay runs and per-period sums.

## The books circle

A team opens an account with `open_team(team)`. The circle gives it the next public number (team No. 1, No. 2 ...) and records the caller as the owner. Only the owner can write to that team's books.

A payroll line is added with `add_line(team, line, period, commitment, sealed)`:
- `line` is the team's own id for it, unique per team
- `period` is a label like `2026-12`
- `commitment` is the Pedersen commitment to the amount
- `sealed` is the worker, amount and note, encrypted with AES-GCM under a key only the team holds

On every `add_line` the circle adds the commitment into the period's running sum with `pedersen_add`. After paying, the team calls `record_run(team, entries)` with the line ids and stealth outputs it just sent, so the books show which lines were paid and where.

Views: `team(team)`, `team_no(n)`, `line_at(team, n)`, `period_total(team, period)`, `run_at(team, n)`.

The source is [Books.aml](Books.aml), a test version. It is the books part of the circle we ran, without the test functions it also carried, and has not been deployed in this form. It compiles on mainnet as an AML 2.0 program (750 instructions) with the formal verification report safe, 0 errors and 0 warnings.

What anyone can read: the team number and owner address, how many lines and runs a team has, each line's id, period and commitment, and each period's commitment sum. What only the team can read: the worker, amount and note on every line.

## Linking a payment to its line

A stealth send makes its own amount commitment from the amount and a blinding factor. If the team chooses that blinding instead of letting the wallet pick a random one, the commitment on the stealth output is byte for byte the commitment stored in the line.

The team derives everything from one book key:
- Book key = HMAC-SHA256(wallet secret, `octra-payroll-book-v1|<circle>`). A public version should derive it from a signature over a fixed message instead. Ed25519 signatures are deterministic, so the same wallet always gets the same key.
- Line blinding = HMAC-SHA256(book key, `octra-payroll-line-v1|<line id>`)
- Seal key = HMAC-SHA256(book key, `octra-payroll-seal-v1|<team>`), used as the AES-GCM key, with a 12 byte IV in front of the ciphertext

To check a line was paid, find the stealth output from the run and compare its `amount_commitment` to the line's commitment. To open a period total without opening any line, add up the period's amounts and its line blindings (mod the group order), commit to the pair, and compare with `period_total`. An auditor can be given one period's total and blinding sum and check it against the chain without learning a single salary.

## What we ran on mainnet

All on 2026-12-28 and 29, between two of our own test wallets, with a patched webcli 0.07 that accepts a blinding on stealth send:
- Encrypt 997ee0ab…, compact refresh c93d68d8…, stealth send 2aec8c8c…, worker key registration 529316b7…, claim 0ec32762…
- First linked payment: line commitment equal to the output commitment, tx 4bb32b3e…
- Books circle version 6: one team opened, three lines added and paid, all three output commitments matched their lines, runs recorded, the worker claimed every output, and the 2026-12 period total opened to 0.02 OCT and matched the on-chain sum

Costs we saw: encrypt 0.003, compact refresh 0.003, stealth send 0.005, key registration 0.003, claim 0.003, decrypt 0.005, circle call about 0.001 OCT.

## Things we hit

- Every private spend needs the encrypted balance under 4 base layers, so a compact refresh goes before each stealth send. Each claim adds 2 layers to the receiver.
- `upgrade_status` can report a cached "upgrade_confirmed" right after a refresh. Send anyway, and refresh again on 409 "compact refresh required".
- One stealth output per tx, so a pay run is a queue: refresh, send, next line, then one `record_run` for the batch.
- Circle range_v1 proofs (`zkzp_v2|`) can't be checked from AML, because `fhe_verify_range` only parses `rp_v1|`. A range proof only says the value fits in 64 bits, and stealth sends already carry node-checked range proofs, so a pay cap would need its own design.
- Circle code upgrades must pay ou of at least 16 x package base64 length + 4 x parse(source bytes), where parse(n) = c + c² and c = ceil(n/32). A lower ou is refused without a charge, but leaves the nonce one ahead and the next tx waits about 20 minutes.
- AML string maps return "0" for an unset key, not "". Use u64 flags to test existence.
- On the public RPC `octra_stealthOutputs` is refused. Page with `octra_stealthOutputsPage [from_epoch, before_id, limit]` and look up with `octra_stealthOutputsById`.
- Decrypt needs ou of at least 5000.

## What a wallet needs

The books side is a plain page and a circle, and it can live anywhere. The money side needs the user's wallet to do the private ops for the page:
- Encrypt, compact refresh, claim and decrypt
- A stealth send that takes a blinding, or returns the one it used, so a payment can be tied to its line
- Signing a fixed message, to derive the book key

Until a wallet exposes these to pages, this only runs on a patched local wallet. The crypto here (blinding and seal derivation, AES-GCM cells) has not had an outside review, and the books program has no audit. Please don't put real payroll through it.
