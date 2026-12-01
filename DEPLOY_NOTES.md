# Deploy notes — EscrowDisputeMediation

## Contract

- File: `contracts/EscrowDisputeMediation.py`
- Class: `EscrowDisputeMediation`
- Runner (line 1, pinned): `py-genlayer:1jb45aa8ynh2a9c9xn3b7qqh8sm5q93hwfp7jqmwsfhh8jpz09h6`
  — the hash the official project boilerplate pins
  (`genlayer-project-boilerplate`, `contracts/football_bets.py`), verified
  against the boilerplate on 2026-11-13. Keep the blank line after it.
- `genvm-lint check` passes (3 checks) and validation passes: 11 methods
  (4 view, 7 write). Note: the linter reports a newer runner is available
  (`1zr6nqk...`); the contract targets the boilerplate's runner, and
  moving to a newer runner requires the renamed APIs, not just the hash —
  do not change the hash alone.
- Direct tests: 26 passed
  (`./.venv/bin/python -m pytest tests/direct -q`).

## Constructor

**No constructor arguments.** `__init__` takes none and only zeroes the
counter. Deploy from Studio (https://studio.genlayer.com/contracts,
StudioNet network) or the CLI:

```bash
genlayer deploy --contract contracts/EscrowDisputeMediation.py
```

## Before the checklist: fund the accounts and publish the evidence

**Faucet.** Studio's built-in test accounts fund the deploy. Before
starting, claim test GEN from the Studio faucet so the payer account
holds at least 7 GEN: the checklist locks 1 GEN per escrow and runs
seven escrows (steps 1–8). Confirm the payer's balance on the StudioNet
explorer before creating the first escrow.

**Accounts.** The payer is the account Studio deploys from. The worker
is a second Studio built-in test account — pick any test account other
than the payer's, and note its address. The checklist below calls it
`<WORKER>`.

**Evidence pages.** The dispute steps need three public pages the
validators can fetch. Create three public GitHub gists with exactly
these contents, and fill in the URLs below before running step 4:

1. `delivery-evidence.md` — the fully delivered job (updated 2026-11-16: the
   validators twice ruled the old text-only version insufficient, so the
   evidence now cites a real live page and a screenshot):

```text
# Delivery: landing page

The landing page is live at https://chenyejun.github.io/landing-page-demo/.

It has a signup form (email field + "Join the waitlist" button). Submitting the form sends a confirmation email: the page shows "Thanks! Please check your inbox — a confirmation email is on its way." and a confirmation email is sent to the submitted address with the subject "Please confirm your email".

Screenshot of the live page:
https://raw.githubusercontent.com/chenyejun/landing-page-demo/main/screenshot.png
```

   The page itself lives in https://github.com/chenyejun/landing-page-demo
   (GitHub Pages, `index.html` + `screenshot.png` at the repo root).

2. `partial-delivery.md` — the page is up, email confirmation is missing:

```text
# Delivery: landing page

The landing page is live at the agreed URL with a working signup form.
Email confirmation was not implemented: submitting the form stores the
address but sends no confirmation email.
```

3. `no-delivery.md` — nothing was delivered:

```text
# Project status

No code was delivered. The repository is empty, there are no commits,
and no page was deployed.
```

Use the gist's **raw** URL for each (the URL that returns the plain
text, e.g. `https://gist.githubusercontent.com/<user>/<id>/raw/<file>`).
Fill them in here:

- `<GIST_DELIVERED>`: (raw URL of delivery-evidence.md)
- `<GIST_PARTIAL>`: (raw URL of partial-delivery.md)
- `<GIST_NOTHING>`: (raw URL of no-delivery.md)

Open each raw URL in a browser first and confirm it returns the text
above. A gist URL that 404s no longer blocks a dispute — it is
recorded as failed evidence for the side that linked it (see step 7)
— but the dispute steps 4–6 need working evidence for the verdict to
be meaningful, so use the real URLs there.

**Deadlines.** The checklist uses two deadline shapes: a one-week
deadline for the dispute escrows, and a 10-minute deadline for the
cancel test. Compute the unix timestamps at deploy time, e.g.
`date -d "+7 days" +%s` and `date -d "+10 minutes" +%s`. The agreement
text used throughout is:

```text
Build a one-page landing page with a signup form and email confirmation.
```

## Post-deploy checklist

Run these on Studio against the deployed address, in order. After
every step that moves money, check the two balances on the StudioNet
explorer (payer and worker) and confirm they match the expected split
— the contract's state alone does not prove the transfer landed.

### 1. `create_escrow` — happy path

Args (value: **1 GEN** attached):

- `worker`: `<WORKER>`
- `agreement`: `Build a one-page landing page with a signup form and email confirmation.`
- `deadline`: `<now + 7 days, unix seconds>`

Expected: returns `1`. Then call `get_escrow(1)` and confirm `payer`
is your address, `worker` is `<WORKER>`, `amount: 1000000000000000000`
(1 GEN = 10^18 atto GEN), `status: "FUNDED"`, and `agreement` is the
text above.

### 2. `release_escrow` — happy path (worker paid in full)

Args: `escrow_id: 1`. Call from the **payer** account.

Expected: succeeds. `get_escrow(1)` → `status: "RELEASED"`. On the
explorer, the worker's balance grew by 1 GEN and the payer's fell by
1 GEN (plus gas).

Then, from the payer account, call `release_escrow(1)` again —
expected: reverts with `[EXPECTED]` (`escrow is not funded`).

### 3. `cancel_escrow` — refund after the deadline

1. `create_escrow(<WORKER>, <same agreement>, <now + 10 minutes>)`
   with **1 GEN** → returns `2`.
2. Immediately call `cancel_escrow(2)` from the payer — expected:
   reverts with `[EXPECTED]` (`escrow cannot be cancelled before its
   deadline`).
3. Wait 10 minutes, then call `cancel_escrow(2)` from the payer —
   expected: succeeds. `get_escrow(2)` → `status: "CANCELLED"`. On
   the explorer, the payer's balance grew back by 1 GEN.

### 4. Dispute — delivered but not meeting the agreement (50/50)

1. `create_escrow(<WORKER>, <same agreement>, <now + 7 days>)` with
   **1 GEN** → returns `3`.
2. From the **payer** account, `open_dispute(3, "The page is up but
   email confirmation is missing.", <GIST_PARTIAL>)` — expected:
   succeeds. `get_dispute(3)` → `payer_statement` is the text above,
   `worker_statement` is `""`, `awaiting` is `<WORKER>`,
   `resolved: false`. `get_escrow(3)` → `status: "DISPUTED"`.
3. From the **worker** account, `submit_response(3, "The form works;
   email was out of scope.", "")` — expected: succeeds.
   `get_dispute(3)` → `worker_statement` is the text above,
   `awaiting` is the zero address.
4. From any account, `resolve_dispute(3)` — expected: succeeds.
   `get_dispute(3)` → `delivered: true`, `met_agreement: false`,
   `worker_share: 50`, `resolved: true`. `get_escrow(3)` → `status:
   "RESOLVED"`. On the explorer, the worker gained 0.5 GEN and the
   payer regained 0.5 GEN.

If step 4 reverts with `[TRANSIENT]`, an evidence host was briefly
unreachable — wait and retry. If it reverts with `[LLM_ERROR]`, retry once.

### 5. Dispute — fully delivered (100% to the worker)

1. `create_escrow(<WORKER>, <same agreement>, <now + 7 days>)` with
   **1 GEN** → returns `4`.
2. From the **worker** account, `open_dispute(4, "I delivered the
   page; the payer refuses to release.", <GIST_DELIVERED>)` —
   expected: succeeds. `get_dispute(4)` → `worker_statement` is the
   text above, `awaiting` is the payer.
3. From the **payer** account, `submit_response(4, "The page is not
   what was agreed.", "")` — expected: succeeds.
4. `resolve_dispute(4)` — expected: succeeds. `get_dispute(4)` →
   `delivered: true`, `met_agreement: true`, `worker_share: 100`.
   On the explorer, the worker gained the full 1 GEN.

### 6. Dispute — nothing delivered, response gate (0%)

1. `create_escrow(<WORKER>, <same agreement>, <now + 7 days>)` with
   **1 GEN** → returns `5`.
2. From the **payer** account, `open_dispute(5, "Nothing was
   delivered.", <GIST_NOTHING>)` — expected: succeeds.
   `get_dispute(5)` → `awaiting` is `<WORKER>`,
   `response_deadline` is `disputed_at + 86400` (24 hours).
3. Immediately call `resolve_dispute(5)` — expected: reverts with
   `[EXPECTED]` (`dispute cannot be resolved before the counterparty
   responds or the response deadline passes`). This is the response
   gate: the opener's case alone never settles the payout while the
   counterparty is still awaited inside its window.
4. From the **worker** account, `submit_response(5, "No work was
   done.", "")` — expected: succeeds. `get_dispute(5)` → `awaiting`
   is the zero address. (The never-responds path — resolving after
   the 24-hour deadline with no response — is covered by the direct
   tests via time warp; on chain it resolves the same way once the
   deadline passes.)
5. Call `resolve_dispute(5)` — expected: succeeds.
   `get_dispute(5)` → `delivered: false`,
   `met_agreement: false`, `worker_share: 0`, `resolved: true`. On
   the explorer, the payer regained the full 1 GEN and the worker
   gained nothing.

### 7. Dispute — opener's evidence URL is a permanent 404

This is the recovery case: a dead evidence link must not stall the
dispute. The payer opens with a URL that 404s; the worker answers
with the good delivery page. Resolution still succeeds, and the dead
link is recorded on the dispute instead of blocking the round.

1. `create_escrow(<WORKER>, <same agreement>, <now + 7 days>)` with
   **1 GEN** → returns `6`.
2. From the **payer** account, `open_dispute(6, "Nothing was
   delivered.", <GIST_DELIVERED with the filename changed to
   no-such-file.md>)` — the same gist URL as step 5, but with a
   filename that does not exist, so it 404s. Expected: succeeds.
   `get_dispute(6)` → `payer_evidence` is the dead URL,
   `awaiting` is `<WORKER>`.
3. From the **worker** account, `submit_response(6, "The page is
   live; the payer's link is dead, mine is not.",
   <GIST_DELIVERED>)` — expected: succeeds. `get_dispute(6)` →
   `awaiting` is the zero address.
4. `resolve_dispute(6)` — expected: succeeds. The round does not
   revert on the 404: the payer's evidence is recorded as failed and
   the worker's good page is judged on its own. `get_dispute(6)` →
   `payer_evidence_failed: true`, `worker_evidence_failed: false`,
   `delivered: true`, `met_agreement: true`, `worker_share: 100`,
   `resolved: true`. `get_escrow(6)` → `status: "RESOLVED"`. On the
   explorer, the worker gained the full 1 GEN — the side that
   supplied the dead link bears the consequence instead of keeping
   the funds locked.

Variant (empty evidence page): create a gist with an empty file and
use its raw URL as one side's evidence. Resolving records that side's
evidence as failed the same way (`*_evidence_failed: true`) and the
round judges on the rest of the record. The reverse direction works
the same: a worker whose evidence 404s while the payer's
no-delivery page loads settles `worker_share: 0` with the payer
refunded in full.

### 8. Timeout settlement — a dispute nobody resolves

A dispute left unresolved 48 hours after it opened (24-hour
response window + 24-hour grace) can be settled by timeout, and the
payer is refunded in full. This step needs a real 48-hour wait, so
run parts 1–2 now and come back for part 3; the timing itself is
also covered by the direct tests via time warp.

1. `create_escrow(<WORKER>, <same agreement>, <now + 7 days>)` with
   **1 GEN** → returns `7`.
2. From the **payer** account, `open_dispute(7, "Nothing was
   delivered.", <GIST_NOTHING>)` — expected: succeeds. Note
   `disputed_at` and `response_deadline` from `get_dispute(7)`.
   Immediately call `settle_expired_dispute(7)` from any account —
   expected: reverts with `[EXPECTED]` (`dispute cannot be settled
   by timeout before the response deadline plus the settlement grace
   period passes`). The worker's chance to call `resolve_dispute`
   is protected until the grace runs out.
3. 48 hours after the dispute opened (that is, 24 hours after
   `response_deadline`), call `settle_expired_dispute(7)` from any
   account — expected: succeeds. `get_dispute(7)` →
   `worker_share: 0`, `resolved: true`, `rationale` starts with
   "Dispute settled by timeout". `get_escrow(7)` → `status:
   "RESOLVED"`. On the explorer, the payer regained the full 1 GEN.
   Calling `settle_expired_dispute(7)` again reverts with
   `[EXPECTED]` (`escrow has no open dispute`).

### 9. Negative checks

- From a **third** account (neither payer nor worker),
  `open_dispute` on a fresh escrow — expected: reverts with
  `[EXPECTED]` (`only the payer or the worker can open a dispute`).
  (Create escrow 8 for this, then leave it funded — or cancel it
  after its deadline.)
- `settle_expired_dispute` on a funded escrow with no dispute —
  expected: reverts with `[EXPECTED]` (`escrow has no open
  dispute`).
- `resolve_dispute(3)` again — expected: reverts with `[EXPECTED]`
  (`escrow has no open dispute`).
- `get_dispute(1)` — expected: reverts with `[EXPECTED]` (escrow 1
  never had a dispute).

### 10. Views (read-only, no fee)

- `list_escrows()` → all escrows created (7 after step 8, 8 if you
  created one for the negative checks).
- `stats()` → `{escrows: 7, open_escrows: 0, resolved_disputes: 5}`
  (after step 8; `open_escrows` counts `FUNDED` and `DISPUTED`, and
  is 1 if you left the negative-check escrow funded).

## If something looks wrong

- Deploy rejected with `invalid_contract`: the Depends line is the
  usual suspect — confirm line 1 is exactly the pinned hash and line 2
  is blank.
- `create_escrow` reverts `[EXPECTED]` on the worker: the address came
  through the Studio form as an int or a string, and the contract
  normalizes it — but a mistyped address (wrong length, or a decimal
  number that is not the address's integer value) still fails the
  check. Paste the worker's checksummed hex address (`0x...`) from the
  Studio account list.
- `resolve_dispute` reverts `[LLM_ERROR]`: the model returned
  something outside the expected shape. Retry once; if it persists,
  the evidence pages may be too long or too ambiguous — shorten them.
- `resolve_dispute` reverts `[TRANSIENT]`: an evidence host was
  briefly unreachable (5xx or 429). Wait and retry; nothing was
  written. A dead evidence URL (404, empty page) does NOT revert:
  it is recorded as failed evidence for that side and the round
  judges on the rest of the record — if the round reverts, the cause
  is something else.
- `settle_expired_dispute` reverts `[EXPECTED]`: the response
  deadline plus the 24-hour grace has not passed yet. Read the
  dispute's `response_deadline` and come back after it plus 24
  hours.
- `resolve_dispute` hangs or times out on Studio: the consensus round
  is waiting on validators. Wait for the Studio timeout message;
  nothing was written. Retry.
- A verdict you disagree with: do not edit state — there is no edit
  path by design, and a resolved dispute cannot be reopened. The
  verdict, the rationale, and both sides' evidence are stored on the
  dispute record (`get_dispute`) for audit.
