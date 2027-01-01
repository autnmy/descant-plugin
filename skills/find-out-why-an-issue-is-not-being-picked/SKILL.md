---
name: find-out-why-an-issue-is-not-being-picked
description: >-
  Work out why a repository is quiet — an issue you expected to be worked on has
  not been started — and either fix the cause or state which one it is.
operations:
  - customer.repos.list
  - customer.repos.poller-status
  - customer.repos.ticket-source
  - customer.repos.config
  - customer.repos.poller-diagnostics
  - customer.runs.list
  - customer.repos.update
---

# Find out why an issue is not being picked

You expected work to start on an issue and nothing happened. Several separate
causes look identical from the outside, and they are answered by different
reads. Work down the list; stop at the first one that answers.

Every step below except the fix in step 1 is a read you can make with your own key. Read only what the
step's own result says — where a fact is not in the response, this skill says
so rather than inviting you to infer one.

## 1. Find the repository, and check it is being polled

`customer.repos.list` gives every repository this key's account holds, except one
the key's creator can't see on GitHub, with its id. You need the id for every later step.

`customer.repos.poller-status` on that id answers "why is nothing happening".
**Read `readiness` first.** It lists every blocker that holds at once.
`readiness.state` is one of 3:

- `ready`: nothing stops pickup.
- `blocked`: report every blocker in `blockers`, each with its `kind`,
  `cause`, `reason`, `recovery` and `actor` (`workspace-owner`,
  `repository-writer` or `github-admin`). Tell the `actor` the `recovery`;
  where both are `null`, there is nothing for the customer to do.
- `unknown`: no blocker found, but an input could not be read.

Report each `readiness.unknown` entry by its `why`, and read again after the
next poll. `eligibilityAsOf` dates the answer.

Branch on `status.kind` — it is a union over 19 causes, because "not
polling" has several different remedies and a single flag loses the difference.
`repo.paused` and `billing.paused` are the raw flags beneath that reading, and
`lastPoll` is the stored tick beneath both.

A repository the account paused is the most common answer and the cheapest to
fix: `customer.repos.update` unpauses it.

A `status.kind` of `pickup-off` is a switch, not a pause. Automatic pickup is
off for the repository, so Descant starts nothing there on its own, while a run
you start by hand still goes ahead. Unpausing does not change it: the fix is
`automaticPickup: true` on `customer.repos.update`. `customer.repos.config`
reports the switch as `automaticPickup`.

A `status.kind` of `ticket-source-filling` needs no action. The repository's
tickets came back to GitHub from another source, and Descant is still reading
them in full for the first time. It starts nothing there on its own until that
read is complete, while a run you start by hand still goes ahead. The status
then changes by itself.

A `status.kind` of `page-self-filed-paced` or `page-self-filed-only` is not a
fault either, and needs no action. Both are historical: an older scheduler
recorded them when every issue the repository would pick up next was filed by
earlier runs here. The next poll replaces them and works those issues like any
others, each run billed like any other run. `nextSlotAt` on the first is
always `null`.

A billing pause is NOT the same thing and `customer.repos.update` will not lift
it — read `billing.reason`, and note that `billing.degraded` means the billing
read itself was degraded, so `paused` and `reason` may be stale rather than
wrong.

**This response carries no polling interval.** Its fields are `status`,
`lastPoll`, `repo`, `billing`, and `readiness`. After unpausing, judge progress from
`lastPoll` moving, not from a wait you worked out here.

## 2. Check what the repository is configured to pick

First read `customer.repos.ticket-source`. When `provider` is `jira`, the query
in `jira.jql` decides which tickets are picked up and in what order. The
eligibility label, the label map and the ordering queries are not used, and
step 3 has no counts to give. A ticket the query does not select is the
configuration working. So is a ticket with the label `blocked` or `waiting`,
which is held even when the query selects it. State that, and leave the query to
the account.

A repository that is polling normally still picks only the issues its
configuration selects. `customer.repos.config` reports that selection: the
label or mode that makes an issue eligible, and the order the eligible ones are
taken in.

An issue missing the eligibility label is not a fault. It is the configuration
working, and the fix is on the issue, not here.

The saved ordering queries, `orderQueries` in the same response, decide what is
picked up, not only the order. Once ordering queries are saved, an issue that
matches none of them is not picked up, even when it is otherwise eligible.
`orderQueries: null` is the default walk, which picks up every eligible issue,
P0 to P3 first, then issues with no priority label. A saved list is usually a
choice: to keep Descant to only P0 and P1 issues, an account saves `label:P0`
and `label:P1`, and P2 and lower are then left alone on purpose. Queries match
labels as the repository spells them, so a repository with a label map uses its
own P0 and P1 labels. An issue that matches no saved query is the configuration
working too. State that cause rather than change the queries: whether the issue
should be picked up is the account's choice.

## 3. Ask what the picker would do right now

`customer.repos.poller-diagnostics` is a live read across the whole repository:
how many issues carry the eligibility label, how many pass the label and
assignment filters, and which buckets hold the rest.

**It is a repository-wide read and takes no issue.** It cannot tell you where
one particular issue sits, or whether that issue is eligible. What it is good
for is the shape of the answer: a repository with eligible issues and none
picked is a different problem from one with nothing eligible at all.

4 things will mislead you if the response is read as a repository total:

- Branch on `configured` first, then on `mode`. 2 of the 3 success shapes
  report **no counts at all** — `configured: false`, and `mode: "all-issues"` —
  because neither can be measured in label buckets. Every shape also carries
  `readiness`, the same list step 1 reads.
- Check `truncated` before reading any count as a total. The counts are bounded
  by one page.
- When `customOrdering` is true, the buckets describe the default walk rather
  than what this repository would actually pick.
- The buckets come before the poll checks each issue on its own terms, so
  `wouldQualify` is not work about to start. When `lastPollRefusals` is not
  null, the last poll refused every issue it examined: the repository is held,
  and step 1's `status.kind` says what each refusal waits on.

## 4. Check whether it already ran

`customer.runs.list` lists the account's runs, newest first. An issue that
looks untouched may have been picked and finished, or picked and stopped. A run
already exists for it in either case, and the question is then what that run
did rather than why nothing started.

This is also the only step here that can speak about ONE issue: match on the
run's issue rather than trying to make step 3 answer it.

## What this skill will not tell you

Why a run that DID start behaved the way it did. That is a different task and a
different sequence of reads, and answering it by rereading the poller is the
most common wrong turn here: the poller's job ended when the run began.

## Credential

Every operation above is authenticated by your workspace key — the one
`descant login` stores on this machine, or `$DESCANT_API_KEY`. No other
credential is involved, and none of these reads changes anything. The one
write is `customer.repos.update` in step 1: it unpauses the repository, or
turns automatic pickup back on. Either is a change you asked for.
