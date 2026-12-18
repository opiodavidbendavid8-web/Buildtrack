# Engineer Role — Phase 1 Spec

_Status: design agreed, not yet built. Guiding principle below governs every decision._

## Guiding principle

**Nothing the Engineer does can block the foreman or stall work.** Progress figures are
live the instant the foreman sets them. The Engineer is an **all-sites assurance and
oversight layer** — they verify after the fact, share the instruction log, and review —
but they are never a gate anyone waits on.

## Role summary (how the four roles relate)

| Role | Job in one line |
|---|---|
| Foreman | Records reality on their **assigned site** — progress, daily logs, expenses, materials, and any instructions received. |
| **Engineer** | **All-sites** assurance — verifies progress claims (non-blocking), shares the instruction log, reviews an attention list. Keeps today's expense approve/reject and reports. |
| Superior | Full access + user management + reports. |
| Client | View-only. |

## Phase 1 scope

**In:** (1) shared Site Instructions log, (2) non-blocking progress sign-off, (3) Engineer
attention list, (4) report line for verification.
**Out (Phase 2):** quality inspections / snagging, BoQ measurement & interim valuation,
material-request approvals, assignable-site engineers, new blocking approvals of any kind.

---

## 1. Instructions → shared "Site Instructions" log

Today the Instructions tab is already reachable by every non-client role, and the data model
is already good (`{id, date, from, type, desc, action, status}`, status `open|progress|done`).
The only changes are **framing** + a provenance stamp.

- **Rename** the page heading "Engineer Instructions" → **"Site Instructions"**, and the
  button/modal "Log Engineer Instruction" → **"Log Instruction"**. (It's a register anyone on
  site can feed, not the engineer's private page.)
- **Add one field** `recordedBy` — who entered it — so the issuer (`from`) and the recorder are
  distinct (e.g. _from: Consultant K.; recorded by: Foreman A._).
- **Status stays informational.** `open → progress → done` is a record of what happened; it
  **never gates** activities, logs or anything else.
- **Access unchanged:** foreman + engineer + superior can add/edit; client view-only.

### Data delta — instruction item
```
{ id, date, from, type, desc, action, status,
  recordedBy }        // NEW: currentUser.name at save time
```

---

## 2. Activity verification → non-blocking sign-off stamp

The foreman's `pct` remains the single working figure and counts immediately. The Engineer
adds an **assurance overlay** on top.

### Behaviour
- Foreman (or anyone who canEdit) sets `pct` → it's live at once; progress, stats, schedule
  forecast all use it. **No wait.**
- Engineer presses **Verify** on an activity → stamps `verifiedBy`, `verifiedAt`, and
  `verifiedPct` (the % at the moment of verifying), sets `verified = true`.
- A green **✓ Verified by ___ · date** badge shows on the activity.
- If the activity's `pct` later changes away from `verifiedPct` (any edit), `verified` is
  cleared automatically → badge reverts to **Unverified**. The number still counts in the
  meantime.
- Verifying is a distinct action (a button on the activity card / edit modal), **not** part of
  the foreman's normal save — so a foreman editing never trips a permission wall.

### Data delta — activity (works) item
```
{ ...existing (id, name, cat, status, pct, startdate, enddate, notes, ...),
  verified: false,       // NEW
  verifiedBy: '',        // NEW  currentUser.name
  verifiedAt: '',        // NEW  ISO date
  verifiedPct: null }    // NEW  pct captured at verify time (drift detection)
```

### Permission
- **Verify / un-verify:** engineer + superior only (`canVerify()`), across all sites.
- Foreman & client: see the badge, cannot set it.
- `saveActivity()` gains: _if the saved `pct` !== `verifiedPct`, clear verified fields._

---

## 3. Engineer attention list (a checklist, not a queue that holds things up)

A simple all-sites view the Engineer opens to see what's worth their eyes:
- **Activities awaiting verification** — `pct > 0 && !verified`, grouped by site.
- **Open instructions** — `status !== 'done'`, grouped by site.
- (Expenses pending approval already have their own view; link to it, don't duplicate.)

Framed as "things to review," everything keeps moving whether or not the engineer acts.
Lightest form: a small banner/section on the dashboard visible only when
`role ∈ {engineer, superior}`.

---

## 4. Approvals → unchanged

Existing **expense approve/reject** (`canApprove` = engineer + superior) stays exactly as it
is: it's after-the-fact and blocks nothing. **No new approval steps** are added anywhere.

---

## Permission matrix (Phase 1)

| Capability | Foreman | Engineer | Superior | Client |
|---|---|---|---|---|
| Edit activity progress (`pct`) | ✓ (own site) | ✓ (all) | ✓ | — |
| **Verify / un-verify activity** | — | **✓ (all)** | **✓** | — |
| Add/edit Site Instructions | ✓ | ✓ | ✓ | — |
| Approve/reject expenses | — | ✓ (today) | ✓ | — |
| Manage users | — | — | ✓ | — |
| View everything incl. badges | ✓ (own site) | ✓ (all) | ✓ | ✓ |

New helper: `canVerify()` → `role === 'engineer' || role === 'superior'`.

## Report changes

- Add a headline line to the site report: **"Activities verified: X of Y"** (counts
  `verified === true`).
- Optionally mark each row in the ACTIVITIES STATUS table with a ✓ when verified.
- Instruction section already flows from `state.instructions`; `recordedBy` can appear beside
  `from`.

## UI touchpoints (where the code changes land)

- `#page-instructions` heading + `openAddInstruction` button label → "Site Instructions".
- `#modal-instr` title "Log Engineer Instruction" → "Log Instruction"; add a read-only
  "Recorded by" note; `saveInstruction()` sets `recordedBy`.
- Activity card / `#modal-act`: add a **Verify** control (engineer/superior) + a Verified badge.
- `saveActivity()`: clear verification on `pct` drift.
- Dashboard: engineer/superior-only attention section.
- `modelSitePeriodic()` / report model: "verified X of Y" line.
- `canVerify()` helper alongside `canEdit()` / `canApprove()`.

## Out of scope for Phase 1 (candidate Phase 2)

- Inspections & snag/defect lists with handover gating.
- BoQ measurement & interim valuation / payment certificates.
- Material-request approvals.
- Assignable-site engineers (reuses foreman site machinery).
- Two-number claimed-vs-verified model (the stamp migrates into this cleanly if ever needed).
