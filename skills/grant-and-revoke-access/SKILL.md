---
name: grant-and-revoke-access
description: >-
  Give something or someone access, take it away again, and replace a
  credential without an interval in which nothing valid is presented. Decide
  what the key is FOR before creating it, rotate rather than revoke-and-create,
  and finish on the trail that says the change happened.
operations:
  - customer.keys.list
  - customer.keys.create
  - customer.keys.rotate
  - customer.keys.revoke
  - customer.invites.list
  - customer.invites.create
  - customer.invites.revoke
  - customer.invites.send
  - customer.team.members-list
  - customer.team.invitations-list
  - customer.team.invitations-create
  - customer.team.invitations-revoke
  - customer.team.members-remove
  - customer.audit.list
---

# Grant and revoke access

3 different things get called "access" here and they have 3 different
answers. Decide which one you are doing before you touch anything:

- **A program needs to reach the API** — that is a **key**, and steps 1 to 5
  are the whole lifecycle: decide, create, rotate, revoke, account for it.
- **Someone who is not on the product yet should be** — that is an **invite**,
  step 6. It hands a new person their own account; it does not put them in
  yours.
- **Someone already on the product should see YOUR runs and repositories** —
  that is **workspace membership**, step 7: a team invitation, and a member
  you can remove again.

2 words matter here, because they are not the same thing and the difference
decides step 6. A **workspace** is what a key authenticates: its
repositories, its runs, its keys, its audit trail. (Its id arrives from the API
as `tenantId`: your workspace's ID.) An **account** is the person who signed in
and created that key. Everything in steps 1 to 5 and 7 to 9 is the
workspace's. Step 6 is the account's.

## 1. Decide what the key is FOR, before you create it

A key carries **scopes**, and a scope is not something anyone types: it is
derived from the operation — the family from the operation's id, read or write
from its method — so a write cannot be filed under `read` by a typo. A scope
reads:

> `<family>:<read|write>`, from the closed set the contract publishes.

2 consequences, and the second is the one people get wrong.

**The set is closed.** You cannot invent a scope, and a grant spelled in a way
this build does not recognize admits nothing rather than something — an unknown
grant is not a grant. So a key is scoped by picking from what exists, and the
operations you intend to call are what tell you which ones.

**A key can never widen itself.** This is the entire security model of the key
surface, and the contract states it at the point of creation:

> The scopes the new key holds. Must be a subset of those of the key
> you call with — a key cannot widen itself.

`keys:write` is itself a scope, so a key that cannot create keys cannot create one that
can. Work out the narrowest set that covers what this key will actually do, and
create that — not "the same as mine", which is how a read-only job ends up holding
a credential that can rewrite repository settings.

### Where the chain starts is a person, and that is not a gap

No workspace key can create a key wider than itself, and a key created before
scopes existed was backfilled without `keys:write` — so it can neither list nor
create keys. The first key that can create keys is therefore created by an owner: in
the dashboard, on the settings page, ticking its scopes there, or through their
account key. If `customer.keys.create` refuses everything you ask for, this is
usually why: ask an owner to create you a key from the dashboard with the scopes
you need, and create narrower keys from it after that. If you hold that owner's
account key, you can create it yourself: `descant account key create`, with the
scopes you need.

## 2. Create the narrowest key that does the job

`customer.keys.create` takes a `label` (trimmed, 1 to 64 characters), the
`scopes` from step 1, and an optional `expiresAt` — omit it for a key that does
not expire, and a value must be in the future. It answers with the key's summary
and one field that appears nowhere else:

> The secret, shown exactly once. It is stored hashed and cannot be recovered; a
> caller that loses it creates a new key.

Read that as an instruction about the **next 30 seconds**, not a warning
about the future. Before you do anything else with the response:

- **A person's own machine** — `descant login` stores it in the machine's
  credential store, which is the documented place for it.
- **A service** — your own secret store, whatever that is. Not a repository,
  not a log line, not the transcript of whatever you are doing right now.
- **A one-off command** — `$DESCANT_API_KEY` is the only way to hand a key to a
  plain HTTP client, and it is a variable in a shell, not a home for a secret.

Afterwards a key is named by its `keyPrefix`, which is what shows up in a list
and what you quote when you talk about it:

> `dsc_` plus the first eight characters of the secret: how a key is named after
> it is created.

**A lost secret is rotated, not recovered.** Nothing on this surface can hand it
back — not the list, not the audit trail. Step 3 is the recovery, because a
rotation replaces the secret without changing what the credential is called or
what it may do.

**2 refusals worth recognizing here.** `conflict` means you asked for a scope
the key you call with does not hold, and it names which one — that is step 1's rule
firing, not a fault. And **pass an `idempotencyKey` on every create call**, and keep
it: a retry within 24 hours with the SAME key and arguments answers the FIRST
response, secret included, instead of creating a second key. Without a key, a
retry after a lost response creates a *second* key. If the retry answers
`outcome_unknown`, the first attempt may have created one: run `customer.keys.list`,
look at the newest rows, and create again with a NEW key only if it did not.

## 3. Rotate — the order that leaves no gap

This is the step people get wrong under pressure, and the wrong order causes an
outage exactly as long as your deployment takes.

`customer.keys.rotate` is a **creation with a retirement**: it creates a successor
carrying the target's label and scopes and a fresh secret, and sets the target
to stop authenticating at the end of a grace window. Both keys are valid at the
same time, and that overlap is the whole point.

**Do it in this order.**

1. **Rotate.** Call `customer.keys.rotate` on the key you are replacing. Choose
   `graceSeconds` deliberately:

   > How long the retired key keeps authenticating once the successor exists, in
   > seconds. `0` retires it at once; the default is one hour; at most one day.

   Pick a window longer than your slowest deployment, and remember the ceiling
   is 1 day — a rotation you cannot finish inside a day is not one call.
   `0` is for a key you believe is compromised, where a gap is better than an
   extra minute of exposure; it is not the default for tidiness.

2. **Now do the thing between the 2 steps, and it is yours to do: put the new
   secret everywhere the old one is presented, and restart or redeploy whatever
   holds it.** The successor's secret is in the rotate response and nowhere
   else, under the same reveal-once rule as step 2. Nothing happens
   automatically here.

   **A rotation you do not finish is not a spare key — it is a scheduled
   outage.** The retirement is set by the call in step 1, not by anything you do
   afterwards, so abandoning the rotation leaves the old secret deployed and
   dying on a timer: everything presenting it starts failing when the window
   closes, with nobody having touched anything that day. A rotation you start,
   you finish. If you cannot, you have not undone it — the way back is to deploy
   the successor anyway.

   You are working against a deadline the response hands you. `retired.expiresAt`
   is:

   > When the retired key stops authenticating: the earlier of its own expiry and
   > the end of the grace window.

   **Read it rather than doing the arithmetic yourself.** If the key you rotated
   already had an expiry sooner than the window you asked for, your real window
   is shorter than the number you passed — an expiry is never extended by a
   rotation.

3. **Confirm nothing is still presenting the old key** (step 4), and only then
   revoke it if you want it gone before the window closes. Letting the window
   close on its own is equally correct and needs no call.

### If you lose the rotate response, retry only with the same `idempotencyKey`

A rotation honors `Idempotency-Key`, as a creation does. If you sent the rotate
with an `idempotencyKey`, call it again WITHIN 24 HOURS with the SAME key and the
same arguments: the answer is the first rotation's response, the successor's
secret included, and nothing new is created.

If you lose the rotate response and sent no key, do NOT call it again. A replay
without a key creates a **second** successor — a live, fully scoped credential
whose secret was revealed once, to nobody — and it shortens nothing further, so
the retirement deadline you never read is still the one that counts. You would
then be holding 2 rotations, one orphan you cannot enumerate by any other
means, and a clock you cannot see.

Recover by reading instead of writing. `customer.keys.list` is newest first, so
the successors are at the top, carrying the target's label: anything created at
the time of your call that you do not hold the secret for is the orphan, and
`customer.keys.revoke` on its `id` ends it. Then rotate once more, deliberately,
and keep that response this time.

### What breaks if you revoke first and deploy second

A revoke takes effect **at once**. From the moment it lands until your
deployment finishes, everything still presenting the old key is refused, and the
refusal is a `401` in which unknown, revoked and expired are one indistinguishable
answer — so it reads to whoever is paged as "the key is wrong", not "the key was
just revoked on purpose".

It is worse than an outage, because it is also an outage you cannot see. A call
refused before a credential is accepted has no workspace to attribute, so **it
leaves no audit row at all**. Revoke-then-deploy therefore destroys the very
evidence step 4 uses to tell you who was still calling. Rotate first; the
overlap is what keeps both the service and the trail alive.

## 4. Find out what is still presenting the old key

2 reads, coarse and precise, and you want the precise one.

**Coarse — `customer.keys.list`.** Every key the workspace has created, newest
first, active and revoked alike: a revoke is a soft one, so a revoked key stays
in the list with `revokedAt` set. Each row carries `id`, `label`, `keyPrefix`,
`scopes`, `expiresAt`, `createdAt`, `lastUsedAt`, and `revokedAt`. `lastUsedAt`
is the quick answer: if it has not moved since you deployed, nothing has
presented that key since.

2 things about this list to know before you conclude anything from it:

- **It is paged, and nothing filters it.** There is no `revoked` filter and no
  `scope` filter — you read `revokedAt` on the rows you already have. `items`
  is one page; follow `nextPageToken` until it is `null`, which it is on the
  last page rather than being absent.
- **`lastUsedAt` is a timestamp, not a caller.** It tells you *that* something
  presented the key, never *what*.

**Precise — `customer.audit.list` filtered to the key.** The `principal` filter
takes:

> A principal exactly as a row stores it — `<kind>:<id>`. Malformed input is
> refused rather than answered with an empty page, because on an audit read an
> empty page reads as `this credential did nothing`.

For a key that is `api-key:<id>`, using the same `id` the key list returns and
`customer.keys.revoke` takes in its path. Each row carries the `method`, the
`path`, the `scope` the operation required, the `status`, an `outcome` of `ok`,
`refused`, or `failed`, the `requestId`, and `createdAt` — so you learn not just
that the retired key is still in use but exactly what it is being used to do.
It does not say which machine presented it: the row names the credential and
the capability, never the caller's address.

**When the rows stop after your deployment, the rotation is finished.** That is
the signal to act on, and it is the reason step 3 puts this before the revoke
rather than after.

## 5. Revoke what is finished with

`customer.keys.revoke` takes the key's id and stops it authenticating at once.
It is a **soft** revoke: the row stays in the list so you can still see it, with
`revokedAt` set. The answer carries an `outcome`:

> `already-revoked` on a repeat: the key was not active, so nothing changed.

So repeating a revoke is safe in the way that matters — it tells you it changed
nothing rather than doing something new.

Know 2 edges before you call it:

- **A key id that belongs to another workspace and one that belongs to nothing are
  one indistinguishable `not_found`.** You cannot use this to learn whether
  somebody else's key exists, and a `not_found` on your own id means you have
  the wrong id, not that the key is gone.
- **A key may revoke itself, and that call is its last.** If the credential you
  are authenticating with is the one you are revoking, everything after it
  fails — including the audit read in step 9. Do that one last, deliberately,
  or from a different key.

## 6. Invites bring a NEW person onto the product

`customer.invites.*` is the product invite: a link that lets someone who does
not have an account sign up. It is not how you add a colleague to your
workspace — that is step 7 — and the 2 are easy to confuse because both are
called an invite.

**Which key you use decides whose budget you spend.** Invites belong to the
**account that created the key**, never to the workspace's current owner. 2 keys
on 1 workspace are therefore not interchangeable here: each spends its own
creator's budget and lists its own creator's invites.

- **`customer.invites.list`** — the invites, each with an `id`, a `status`, a
  `createdAt` and a `redeemedAt` that is `null` while unredeemed; the `budget`;
  and `referralStatus`. The budget is one of 2 shapes, and you branch on
  `unlimited`: `true` with `remaining: null`, or `false` with a `remaining`
  count. There is no third state to handle. **It is metadata only** — the code
  is never here.
- **`customer.invites.create`** — mints one and reveals its code, with no
  fields to send. The response's `code` is:

  > THE CODE, and this is the ONLY response that carries it. Surface it, hand it
  > over, and do not persist it — nothing can return it again.

  With no slot left the answer is `invite_limit_reached` — a well-formed request
  a rule refused, which is why it is not the malformed-body code. Pass an
  `idempotencyKey` and keep it: a retry within 24 hours with the SAME key
  answers the first response, code included, instead of minting a second
  invite and spending a second slot. Without a key, a replay mints another.
- **`customer.invites.revoke`** — disables the link and returns the slot to the
  budget. A missing invite, an already-terminal one and another account's are
  one indistinguishable `not_found`.
- **`customer.invites.send`** — mails one invite's link to an address. Send
  the `code` and the `email`: it takes the code, not the id, because the link
  cannot be rebuilt from an id. `status: "sent"` means accepted for sending,
  never delivered, and it is the same answer for any well-formed address. An
  address it will not mail to is `invalid_body`; an unknown code, another
  account's, and one already redeemed or revoked are one `not_found`. Sends
  share a small per-account budget with the dashboard's send, and a refused
  send spends it too, so check the address before calling; over it answers
  `rate_limited`. A retry with the same `idempotencyKey` answers the first send
  instead of mailing the address again.

**There is no way to read an invite back**, so sending needs the code you still
hold from the create. If it was lost, "reinvite" is 2 calls, in this order:
revoke the invite whose code was lost, which puts the slot back, then create a
new one and surface or send the new code. Minting a second one first spends a
slot you did not need to spend.

## 7. Membership — who can see your runs — is the team

Membership is `customer.team.*`, the team settings page's own actions over a
key. Reading it needs `team:read`; changing it needs `team:write`. Every call is
bounded by the current role of the person who created your key, whatever the
key's scopes say: any member may read the members list, but the invitations
list and every change also need that person to manage the team **now**.

- **`customer.team.members-list`** — who has joined: each member's `id` (their
  account id), `email`, `role`, and `joinedAt`, owners first. Paged: follow
  `nextPageToken` until it is `null`.
- **`customer.team.invitations-list`** — who has been invited and not yet
  joined: each invitation's `id`, `email`, `role`, `invitedAt`, and `expiresAt`.
  The invitation link is never listed.
- **`customer.team.invitations-create`** — invites an `email` with a `role`:
  `admin`, `billing`, or `member`. **A key can never invite an `owner`**: an
  owner invites a co-owner from the dashboard. The invitee is emailed the link,
  and the response's `acceptPath` is that link's path, revealed this once —
  hand it over if the mail may not arrive, and do not persist it. An address
  that is already a member, or already has a pending invitation, is `conflict`,
  so a reinvite is revoke-then-invite. Pass an `idempotencyKey` and keep it: a
  retry with the same key answers the first response, link included.
- **`customer.team.invitations-revoke`** — takes an invitation's `id` and stops
  its link at once. One already accepted, declined, or revoked, or another
  workspace's, is `not_found`. One past its expiry that nobody answered is
  still revoked, though the invitations list no longer shows it.
- **`customer.team.members-remove`** — takes a member's `userId` (their `id`
  from the members list) and ends their access at once; their keys and the
  invitations they sent are revoked with them. **The last owner is never
  removed**: that is `conflict`, and the way forward is a co-owner, invited from
  the dashboard, who has accepted. Removing the person who created your key
  revokes your key too, so do that one last, or from a different key.

The role limits are the page's. A Manager (role value `admin`) can invite,
revoke and remove managers, people with billing access and members, but never
an owner. A Manager is refused with `forbidden` for an owner's invitation or an
owner.

**The question underneath, which is the one actually worth asking before you
invite anyone:** a workspace is a trust unit. Every member of it sees everything
the product surfaces for that workspace's repositories — run history, issue and
pull request titles, failure contexts, and stored excerpts that can include
fragments of code — **regardless of that member's own GitHub access to those
repositories**. A member's role governs what they may change, not what they may
see. There is no per-repository visibility setting, and there is
no way to invite someone to one repository: **the unit of sharing is the whole
workspace.** If that is more than you meant to share, the answer is a separate
workspace, not a narrower invitation.

## 8. The refusal you will actually meet, and where the scope is written

A key without the scope an operation needs is refused **by the gate, before the
request reaches the operation**. How that reads depends on how you are calling:

- **Over HTTP, or anything built on it** — `403`, and its `detail` names the
  scope you were missing.
- **Through the tools, connected to the endpoint over HTTP** — the call is refused
  before it is sent, with a sentence that names the operation and the scope it
  wanted, and says that nothing was sent. Such a call leaves no audit row of its
  own, only the row of the tool request around it. A refusal that says nothing was
  sent is not a failure of the Descant service and retrying it unchanged fails identically.
- **Through the tools of `descant mcp` on your own machine** — the call is sent,
  and the answer is `forbidden` with the same `detail`.

Either way the meaning is the same and it is not a fault: **a credential's
scopes are fixed when it is created**. You cannot widen your own key, so this
needs whoever holds a wider key to create you one — step 1's rule, seen from the
other side.

**The audit row names the scope too.** A refusal the
API itself answered after it accepted the key is recorded, and the row carries the
`scope` the operation required beside an `outcome` of `refused`. That is the reliable way
to answer "which scope was I missing" after the fact — as long as the key you
read the audit with holds `audit:read`, which a key refused for a different
scope may not. Read it with a key that does.

## 9. End on the trail, because an undoable change is one you can see

`customer.audit.list` is the last step of every access change, not an optional
extra. An access change nobody can see later is one nobody can undo
confidently.

One row per authenticated call against this workspace, newest first, paged the same
way the key list is. Each carries the `principal`, the `operationId`, `method`,
`path`, `scope`, `status`, `outcome`, and `requestId`. 2 properties make it
useful for this task specifically:

- **A key an owner creates or revokes in the dashboard leaves a row too**, as
  `user:<userId>` rather than `api-key:<id>`, and so does a sign-in they approve
  that creates a key. A team change made in the dashboard leaves none: the members
  list and the invitations list show how things stand now, not who changed them. That matters precisely here: the first
  key that can create keys is usually created by an owner on the settings page (step 1),
  so a trail of credentials alone would be blind at the event that creates the
  authority every other row depends on.
- **Refusals are in it.** A `403` for a key outside its scope, and a `500` for a
  call that failed after it was admitted.

3 things it does not say:

- **A `401` is never in it.** A call refused before the credential was accepted
  has no workspace to attribute, so a revoked key being presented leaves nothing
  behind. This is step 3's argument for rotating rather than revoking first.
- **A `429` from the limit on the source is never in it** either: it refuses
  before a credential is read. A `429` answered later, such as an invite send over
  its budget, is in it.
- **A creation's row does not say which key it produced.** The row names the
  capability exercised and who exercised it — for `customer.keys.create` the
  path is the collection, with no id in it. Line it up with `createdAt` on the
  key in `customer.keys.list` to say which key that call made. A revoke or a
  rotate is different: the key's id is a segment of the path, so those rows do
  name their target.

And an **empty page is not an answer**. Calls with no workspace to attribute are
absent entirely, so "nothing is here" means nothing got far enough to belong to
this workspace — not that nobody tried.

## What NOT to do

- **Do not revoke a key and then deploy its replacement.** That is an outage for
  the length of the deployment, and it erases the audit evidence of who was
  still calling. Rotate, deploy inside the grace window, then revoke.
- **Do not create a key with the scopes you happen to hold.** Attenuation only
  bounds what you *can* grant; deciding what this key is *for* is step 1 and
  nothing does it for you.
- **Do not retry a creation or a rotation whose response you lost, unless you resend
  the same `idempotencyKey`.** With the same key and arguments within 24 hours,
  either answers its first response. Without one, a retry creates a second key,
  and a retried rotation creates a second successor while the deadline you never
  read keeps running. List, then revoke the extra.
- **Do not start a rotation you are not going to finish.** The retirement is
  scheduled by the rotate call itself, so an abandoned rotation is an outage on
  a timer rather than a spare key left lying around.
- **Do not go looking for a lost secret.** It exists in one response and is
  stored hashed. Rotate.
- **Do not read `customer.invites.*` as a way to add a colleague to your
  workspace.** It creates an account for somebody new and spends your own
  account's budget. Membership is step 7.
- **Do not invite someone to "just one repository".** Membership is
  workspace-wide; there is no per-repository visibility to grant.
- **Do not treat a `not_found` as proof a key or invite is gone.** Somebody
  else's and nothing at all are the same answer by design.
- **Do not revoke the key you are working with until everything else is done.**
  That call is its last, including the audit read.

## Where this ends

Every ending here is a decision, not a call that succeeded:

1. **A new capability is needed** — you created the narrowest key that covers it,
   the secret is in a credential store rather than a transcript, and you know
   its prefix.
2. **A secret is stale, leaked or lost** — you rotated it, deployed the
   successor inside the window `retired.expiresAt` names, and confirmed the old
   key's rows stopped. Revoking it now is optional; letting the window close is
   equally finished.
3. **A credential is finished with** — you revoked it, the row is still in the
   list with `revokedAt` set, and nothing is presenting it.
4. **Someone new should be on the product** — you minted an invite from the key
   whose account's budget you meant to spend, and handed over the code the one
   time it existed, or sent its link.
5. **Someone should see this workspace's work** — you accepted that membership is
   the whole workspace, invited them with a role short of owner, and their
   invitation is gone from the invitations list because they joined; or you
   removed someone, and they are gone from the members list.
6. **A call was refused for a scope** — you read the required scope off the
   response or the audit row, and asked whoever holds a wider key to create one.
   You did not retry it unchanged.

If you cannot tell which of those you are in because a read came back empty,
that is **unknown** rather than a verdict: an empty audit page means nothing was
attributable, and the key list is paged. Finish the pages before concluding
anything.

## Credential

Every operation here is authenticated by your workspace key — the one
`descant login` stores, or `$DESCANT_API_KEY`. The reads need `keys:read`,
`invites:read`, `team:read`, and `audit:read`; the creations, rotations, revokes,
invite sends, and membership changes need `keys:write`, `invites:write`, and
`team:write`. A key holding only the read scopes can walk steps 1, 4, and 9 and
the list halves of steps 6 and 7, and change nothing — which is the right key
for finding out what is going on before deciding to change it.
