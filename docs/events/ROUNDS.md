# Claim rounds — schedule & briefs

> **Publication policy (revised 2026-07-31):** **no round's answer is pre-published, including
> genesis.** Questions publish when their round opens; answers never publish here at all.
>
> This reverses the earlier rule that the genesis answer was "public by design as the launch
> warm-up". That made sense when the answer was a generic fact anyone in the ecosystem already
> knew. The genesis quest now asks the reader to go and look at something we built — so printing
> the answer in the same repository the question sends them to would defeat the round entirely.
>
> Answers stop being secret anyway the moment the first claim lands: the quest code rides in
> cleartext inside the claim transaction, which is permanent public chain data. That is fine and
> intended — codes are engagement devices, not secrets, and budgets plus one-claim-per-account are
> what keep a round fair. The point of not pre-publishing is simply that the first person through
> should have looked.
>
> This is the public-safe version; operators keep the fully-answered version in the private ops repo.

Operational briefs for the first claim rounds. Each round exists on-chain as a row in PCO's
claim contract: round id, code hash, per-claim amount, budget, [opens, closes)
window. The **question** publishes on the PCO channels with the round id when the round opens;
the **code** is the normalized answer — lowercase, trimmed, exactly as written in the source
material. Only the BLAKE2b hash of the code goes on-chain (computed off-chain:
`(hash "the-code")` in a Pact REPL).

Codes are engagement devices, not secrets: after the first claim lands, the code is public
chain data. Budgets and one-claim-per-account-per-round keep rounds fair.

## Round 1 — `genesis` (launch)

| Field | Value |
|---|---|
| Round id | `genesis` |
| Question | *PCO is three separate contracts, not one: the token, the gas station, and the one that runs these quests. What is that third module called?* **(module name only — lowercase, no namespace prefix, no file extension)** |
| Answer / code | *not published — the round is answerable from what we built* |
| Amount / budget | 100 PCO / 30,000 PCO |
| Window | opens at launch, closes +30 days (exact UTC times fixed at launch) |
| Announce | site + X + Telegram + GitHub org README, all carrying the round id |

The answer is findable in three independent places, and finding it is the round: the contracts in
the token repository, that repository's README, and the deployed modules on chain. Any one of them
is enough.

## Round 2 — `quest-2`

| Field | Value |
|---|---|
| Round id | `quest-2` |
| Question | *published when the round opens* |
| Answer / code | *not published* |
| Amount / budget | 100 PCO / 2,500 PCO |
| Window | 14 days |

Answerable two independent ways — from this repository's contracts, and from the deployed modules
on chain. Either one is enough, and looking is the round.

## Round 3 — `quest-3`

| Field | Value |
|---|---|
| Round id | `quest-3` |
| Theme | Pact defpacts — multi-step transactions |
| Question | *Every running defpact — a multi-step Pact transaction, the kind that moves tokens between Kadena chains — has a unique identifier that any of its steps can read by calling one builtin function. What is that builtin called? (lowercase, hyphenated, exactly as you would write it in Pact — the name only, no parentheses)* |
| Where to learn | https://kda-chain.org/docs/pact-5/general — the Pact 5 builtin reference |
| Amount / budget | 100 PCO per claim, one claim per account, budget 2,500 PCO |
| Window | opens 2026-08-28 20:00 UTC · closes 2026-09-11 12:00 UTC |

Claim at https://pact-community.org/token — select **quest-3** in the round dropdown (the genesis
round is still open until 31 August and appears alongside it).

## Round 4 — `quest-4`

| Field | Value |
|---|---|
| Round id | `quest-4` |
| Theme | Pact capabilities — who may do what |
| Question | *Capabilities are how Pact decides who may do what. Which builtin grants a capability for the duration of one block of code — and only that block? (lowercase, hyphenated, exactly as you would write it in Pact — the name only, no parentheses)* |
| Where to learn | https://kda-chain.org/docs/smart-contracts/capabilities — the concept · https://kda-chain.org/docs/pact-5/capabilities — the builtin reference |
| Amount / budget | 100 PCO per claim, one claim per account, budget 2,500 PCO |
| Window | opens 2026-09-11 20:00 UTC · closes 2026-09-25 12:00 UTC |

Claim at https://pact-community.org/token — select **quest-4** in the round dropdown.

## Round 5 — `quest-5`

| Field | Value |
|---|---|
| Round id | `quest-5` |
| Theme | Accounts, guards and principals |
| Question | *A Kadena account name can be a "principal": the name itself encodes the guard that controls it, and it begins with a short prefix such as `k:` or `r:`. One Pact builtin takes such an account name and returns which kind of guard that prefix stands for. What is that builtin called? (lowercase, hyphenated, exactly as you would write it in Pact — the name only, no parentheses)* |
| Where to learn | https://kda-chain.org/docs/smart-contracts/accounts — accounts, keys and principals · https://kda-chain.org/docs/pact-5/guards — the guard builtins |
| Amount / budget | 100 PCO per claim, one claim per account, budget 2,500 PCO |
| Window | opens 2026-09-26 14:00 UTC · closes 2026-10-09 12:00 UTC |

Claim at https://pact-community.org/token — select **quest-5** in the round dropdown.

## Round 6 — `quest-6`

| Field | Value |
|---|---|
| Round id | `quest-6` |
| Theme | Pact tables — reading a row that might not be there |
| Question | *Reading a row that does not exist makes a Pact transaction fail. One builtin reads a row but falls back to values you supply when the key is missing — the usual way a contract treats "no row yet" as a zero balance. What is that builtin called? (lowercase, hyphenated, exactly as you would write it in Pact — the name only, no parentheses)* |
| Where to learn | https://kda-chain.org/docs/smart-contracts/databases — how Pact stores data · https://kda-chain.org/docs/pact-5/database — the database builtins |
| Amount / budget | 100 PCO per claim, one claim per account, budget 2,500 PCO |
| Window | opens 2026-10-11 14:00 UTC · closes 2026-10-23 12:00 UTC |

Claim at https://pact-community.org/token — select **quest-6** in the round dropdown.

## Round 7 — `quest-7`

| Field | Value |
|---|---|
| Round id | `quest-7` |
| Theme | Pact keysets — how many keys must sign |
| Question | *A Pact keyset lists public keys and a predicate that says how many of them must sign. Which built-in predicate is satisfied as soon as at least two of the keyset's keys have signed, however many keys the keyset holds? (lowercase, hyphenated, exactly as you would write it in Pact — the name only, no parentheses)* |
| Where to learn | https://kda-chain.org/docs/smart-contracts/guards — guards and keysets · https://kda-chain.org/docs/pact-5/keysets — the keyset builtins |
| Amount / budget | 100 PCO per claim, one claim per account, budget 2,500 PCO |
| Window | opens 2026-10-25 14:00 UTC · closes 2026-11-06 12:00 UTC |

Claim at https://pact-community.org/token — select **quest-7** in the round dropdown.

## Round 8 — `quest-8`

| Field | Value |
|---|---|
| Round id | `quest-8` |
| Theme | Pact and time — how far apart are two moments? |
| Question | *Pact has a `time` type, and contracts constantly need to know how far apart two moments are — has a deadline passed, has a window lasted long enough. Which builtin takes two `time` values and returns the number of seconds between them? (lowercase, hyphenated, exactly as you would write it in Pact — the name only, no parentheses)* |
| Where to learn | https://kda-chain.org/docs/pact-5/time — the time builtins · https://kda-chain.org/docs/smart-contracts/lang-features — Pact's language features |
| Amount / budget | 100 PCO per claim, one claim per account, budget 2,500 PCO |
| Window | opens 2026-11-09 02:00 UTC · closes 2026-11-20 12:00 UTC |

Claim at https://pact-community.org/token — select **quest-8** in the round dropdown.

## Governance reading-quests — `gov-YYYY-MM` (monthly)

One per Governance Round. The code is a short phrase **embedded inside the proposal body
on-chain** — reading the proposal IS the quest. Never pre-published anywhere else.

| Field | Value |
|---|---|
| Round id | `gov-2026-MM` (month of the proposal) |
| Amount / budget | 100 PCO / 2,500 PCO |
| Window | matches the proposal's voting window |

**Governance Round #1 proposal draft** (opened by the disclosed bootstrap account, which never
votes):

> **Title:** What should the community prioritize first?
> **Body:** An advisory signal to order the first quarter of community work. Options discussed
> on the channels; vote yes to endorse the posted priority list, no to ask for a rework,
> abstain to be counted as present. This proposal executes nothing — it is a signal.
> Reading code for round `gov-2026-MM`: `<embedded-here-at-creation>`.
> Results are published as distinct-account turnout alongside weight.

## Community calls — `call-YYYY-MM-DD`

Code spoken live during the call, never posted in text. Amount 50 PCO, budget 1,000, window
48 hours from the call's start.

## Round checklist (operator)

Every round goes through a scripted preflight before anything is built or signed. It checks, among
other things, that the ceremony tooling matches its reviewed pin, that the round id is still free,
that the answer matches its published hash, that the window's time literals parse against the
deployed engine, that the award fits the contract's bounds and the pool, and — because a
pre-published answer would hand the round's whole budget to whoever read it — **that the answer is
not already public**. Any failing check stops the round.

1. Pick id + question + answer; normalize the answer (lowercase, trim). The claim page lowercases
   and trims what the claimant types, so an answer carrying capitals would be unclaimable — the
   hash is always computed over the normalized form.
2. Run the preflight. It is a gate, not a report: a red check means the round is not opened.
3. Compute the hash off-chain; never put the plaintext code in tx code.
4. `build-tx.ts create-round` (ops key signs alone). The transaction hash is compared on a second
   machine against the device screen before it is approved.
5. Submit, then verify `get-round` on-chain **before** announcing.
6. Announce on all four channels **with the round id**.
7. At close (+ a day), post honest participation numbers (distinct accounts).
