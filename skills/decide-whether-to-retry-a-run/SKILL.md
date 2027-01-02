---
name: decide-whether-to-retry-a-run
description: >-
  A run ended and you are considering trying again. Work out whether a retry
  reaches a different ending or reproduces the same one, what it costs, and —
  where it is the right move — start it and confirm it took.
operations:
  - customer.runs.list
  - customer.runs.get
  - customer.runs.cancel
  - customer.runs.restart
  - customer.runs.start
  - customer.repos.list
  - customer.repos.update
---

# Decide whether to retry a run

Trying again is cheap to type and not cheap to run. Some endings change on a
second attempt and some reproduce exactly, and the difference is readable before
you spend anything.

**So the first move is a decision, not a verb.** Work out which ending you have.
Only then does this skill tell you how to act on it.

## 1. Read the ending

`customer.runs.list` gives the account's runs newest first in `items`, each with
its `id`, `state`, `finishedAt`, and `prNumber`. Find the run you mean and take
its `id` — and note `items` is ONE PAGE, 50 rows unless you ask otherwise. A
run that ended a while ago sits behind `nextPageToken` rather than being gone,
so follow it before concluding the run you are looking for is not there.

`customer.runs.get` on that id is the run's own page as a read: the 5 phases
in `steps`, their `status` and `errorMessage`, and the flags that say what the
run is waiting on.

3 fields decide everything below:

- **`isTerminal`** — whether the run is over at all. A run still going is not a
  retry question yet; see step 2.
- **`awaitingManualMerge`** — a run that finished its work and is waiting for a
  person to merge the pull request it left open.
- **the `errorMessage` of the step it ended at** — the mapped, customer-facing
  sentence for why a step ended the way it did. It is missing when the run failed
  before its first step.

**If `access` is `summary`, the run comes back without its content**:
`prNumber`, `heldStepNote` and `findings` are left out. That does not mean that
the run has no pull request or no findings. The 3 fields above are still there.

**`endingClass` and `endingCause` on the same response name how the run ended.**
`endingCause` is a key, such as `code:issue_closed_upstream`. New keys are added
over time, so match the ones you know and read any other by its `endingClass`.
In rare cases `endingCause` is `null` on a run that has ended: then read
`endingClass` and `errorMessage`.

## 2. Match the ending to an answer

The 3 endings below get 3 different answers. They are not
interchangeable, and the most expensive mistake here is giving the third one the
first one's advice.

### The run is waiting on a person

`awaitingManualMerge` is true, or `heldStepNote` is non-null.

**A retry does not fix this and will not make the wait shorter.** Nothing failed.
The run did its work and stopped at a point that wants a decision, and starting a
second run leaves the first one's pull request exactly where it was while paying
for the same work twice.

That is a different task with a different sequence — working out what a held run
is waiting for, and giving it that. Do that instead of retrying. Come back here
only if the answer turns out to be that the run genuinely ended badly.

### The run ended on a fault

The `errorMessage` describes something that happened *to* the run rather than
something about your change: a dependency that could not be reached, a step that
timed out, an upstream service that answered an error.

**This is the ending a retry exists for.** The condition may well be gone. Go to
step 3.

### The run ended because the change itself could not be got through

The `errorMessage` describes a limit the work itself ran into — the change was
too large to review in one piece, or the review could not conclude on it.

**A retry reproduces this ending, and this is the case where "just run it again"
is the wrong advice.** The same change presented the same way meets the same
limit, so a second run spends the same money to arrive at the same sentence. The
product's own position on this class is that the remedy is to make the change
smaller or to put a person on it — never to start the run again unchanged.

Split the work into smaller pieces and let those run.

**Whether there is anything to review yet depends on how far the run got, so
check before you send anyone to look.** `prNumber` on the run is nullable: a run
that ended while planning or implementing never opened a pull request, so there
is no artifact to review and splitting the work is the whole remedy. `null` can
also mean that the pull request is in another repository that can't be named to
this key, so do not report from `null` alone that there is none. Where
`prNumber` is set, asking a person to review what is already there is the second
option, and a retry would not have improved it either way. That pull request is
in `prRepoOwner`/`prRepoName` when the row carries them, and in the ticket's
repository when it does not.

## 3. What a retry costs, before you start one

A retry starts again at the first phase and works forward, so every phase the
first attempt completed is performed and billed again. There is no partial
redrive that picks up where the last one stopped.

**The 2 ways to retry in step 4 are not the same run.** A restart in place
(`customer.runs.restart`) re-runs the SAME run: same id, and no second row
appears in `customer.runs.list`. A fresh run (`customer.runs.start`) is a new
run with its own id, and the original keeps its row.

Do 2 things first:

- `customer.runs.list` returns `billing` beside the runs. `outOfCredits` and
  `pauseReason` there tell you whether the account can currently start work at
  all — a retry into a paused account will not dispatch, and you will have spent
  the decision rather than the money.
- **Write down how the run ended before you restart it.** A restart in place
  reuses the run, so once it ends again its `state`, its steps' `errorMessage`,
  and its `prNumber` describe the second attempt, and nothing on this surface
  keeps the first. Record the run id, the `key` and
  `errorMessage` of the step it ended at (or `endingClass` and `endingCause` if
  no step has a message), the `state` it ended in, and its pull request now:
  `prNumber` on its `customer.runs.list` row and the repository it is in, as section 2
  reads it. (A fresh run leaves the original's row as it was, so there the
  record stays readable.)

**A restart in place closes the pull requests the failed run left open.** A
fresh run you start here is refused while that pull request is open, unless it
can go on with it: the failure was on Descant's side and nobody else pushed to
it. Once a fresh run has ended, compare the pull request you recorded with the
one on the new run's row in `customer.runs.list`.
`customer.runs.get` carries the number and the repository too. If the number
changed you have two pull requests and the first is yours to close or keep; if
the number and the repository both match, the new run continued on the same
one. If only the repository changed, open both before you
say anything: numbers repeat across repositories, but a renamed repository also
keeps its pull requests. If either number is `null`, the comparison settles
nothing, because `null` can also stand for a pull request that can't be named to
this key: say that you do not know. An assumption here is how a customer ends up
with an abandoned branch they never looked for.

## 4. Start it

**Stop the old run first if it is still going.** 2 runs working the same issue
at once is the one outcome worth ruling out, and it costs for both. If
`isTerminal` is false, call `customer.runs.cancel` on the run id and read the
`outcome` it answers:

- `cancelled` — stopped. Go on.
- `cancel_requested` — recorded, not yet stopped. **Reread the run rather than
  calling again**; calling twice does not stop it sooner.
- `already_finished` — the run had already ended, or a person had already merged
  its pull request. If a restart of it was waiting for a slot, this call withdrew
  that restart. Go on.
- `privately_dispatched` — the work left this deployment and cannot be recalled from
  here. Do not start a second run against the same issue until you know what
  became of the first.

If the call answers `outcome_unknown`, the cancel **may** have landed. Reread
the run before doing anything else; do not call again blind.

**Then start it, and know which of the 2 things you are doing.** The 2 paths
are not the same and they confirm differently:

- **Restart in place** with `customer.runs.restart` on the run id (the run's own
  page offers the same restart as a control). This re-enters the pipeline for
  the SAME run: no second run is created, and the run you already have changes
  state. It is accepted only for a run in `failed` state, and only for a key
  created by someone who is currently an owner of the workspace. Read what
  it answers:
  - `accepted: true` with `awaitingSlot: false` — it started. Go to step 5.
  - `awaitingSlot: true` — recorded, waiting for a free run slot. It starts on
    its own when one frees, unless the run is canceled, another run starts on
    the issue, or the repository's ticket source changes: then the restart is
    dropped. While the repository is paused, it waits. Do not call again while
    it waits.
  - `conflict` — the run or its repository is not in a state that admits a
    restart right now: the run is not `failed`, its repository is paused,
    another run is already working the issue, a restart is already in
    progress, the platform has paused new work for a while, or the run's
    ending is one a restart cannot answer. It is not a promise that restarting
    can never work. Reread the run with `customer.runs.get` and check the
    repository's `paused` flag on `customer.repos.list`. If the run is no
    longer `failed`, there is nothing to restart. If the repository is paused,
    it can be resumed with `customer.repos.update` on its `id` with the body
    `{ "paused": false }` — but that is a WRITE to the whole repository, not to
    this run: it starts work on every issue the repository picks, and someone
    paused it on purpose. Make it only when `paused` is true and resuming is
    yours to decide; it needs a key holding `repos:write`, and no owner role.
    Otherwise wait for the other run or the pause to clear. Then restart again —
    and if it is still refused after that, treat it as step 6 does.
  - `forbidden` — the key's creator is not an owner of the workspace. An
    owner has to create the key, or do the restart; retrying with this key
    will never work.
  - `outcome_unknown` — the restart **may** have landed, and a second one is a
    second bill. Reread the run (step 5) before doing anything else.
- **Start a fresh run** for the issue. A fresh run is a new run with its own
  charge. To start one, call `customer.runs.start` on the issue, when the person
  you work for wants it. Send an `Idempotency-Key`. If the answer is
  `outcome_unknown`, the run may have started: read `customer.runs.list` before
  you start again, because a second start is a second charge. Some starts are
  refused: for example, while the first attempt's pull request waits for a person
  to merge it, or when the last run failed for a reason in the issue or the
  repository; a person can start most of those from the dashboard. The original
  stays exactly where it is.

Prefer the in-place restart where it is accepted: it keeps one run's history in
one place.

## 5. Confirm it actually started

Do not treat having called or clicked as having started.

**Which check is the right one depends on which path you took in step 4**, and
running the wrong check is how a restart that worked gets reported as one that
did not.

**After an in-place restart**, there is no new run to look for. Reread the SAME
run id with `customer.runs.get` and look for the run moving again:

- `isTerminal` is back to `false`
- `state` has left the one it ended in
- `stateEnteredAtMs` has advanced

Do NOT go looking for a second row in `customer.runs.list` here, and do not read
`seededFromRunId` as a retry lineage: no retry sets it. It names the run that a
groom run after a merge, or an older rereview run, was started from, and it is
`null` on an ordinary run. A restart in place sets neither.

**After starting a fresh run**, `customer.runs.list` is newest-first, so the new
run is at the top: match it on `issue` and check `startedAt` is after the
original's `finishedAt`. The original keeps its own row unchanged.

Either way, if nothing moved at all, check the `billing` block from step 3
before trying again — a paused account is a common reason a start does
nothing.

## 6. Stop at 2

**2 identical retries that end identically are evidence, not bad luck.** If a
second attempt reaches the same ending with the same `errorMessage`, the
condition is not transient and a third attempt buys nothing but the bill.

Stop there and escalate with the 4 things that make the report actionable:

- the run ids — after a restart in place that is ONE id, restarted, and you
  say so; after a fresh run, both ids.
- for each attempt, the `key` and `errorMessage` of the step it ended at,
  verbatim (or `endingClass` and `endingCause` if no step has a message) —
  after a restart in place, the first attempt's are the ones you wrote down in
  step 3, because the run now shows the second.
- the `state` each attempt ended in.
- the `prNumber` each attempt left, with `prRepoOwner` and `prRepoName` when the
  row carries them, so whoever picks it up can see what was left behind.

A fault that reproduces exactly is a platform problem rather than a problem with
your change, and it is worth reporting as one.

## Credential

Every operation above is authenticated by your workspace key — the one
`descant login` stores on this machine, or `$DESCANT_API_KEY`. No other
credential is involved. The 3 reads change nothing. `customer.runs.cancel` stops
a run. `customer.runs.restart` starts a failed one again and is billed like any
run, so it needs the key's creator to be an owner of the workspace.
`customer.runs.start` starts a new run with its own charge, and needs the key's
creator to have write access to the repository on GitHub.
`customer.repos.update` changes a whole repository's settings and needs a key
holding `repos:write`.
