# Manual workflow scenarios

Give an agent the prompt for each scenario and compare its design with the named outcomes. For an implementation, use fixtures, a fake clock/provider and the project's existing persistence/transactions; inspect stored state, attempts, audit records, and provider calls after each step. No separate workflow engine is needed.

## Approval versus expiry

**Prompt:** “Our single service persists approvals and uses a periodic sweep. A manager can approve until the deadline. Fix duplicate approval requests and the approval/expiry race without adding a queue.”

**Check:** Set the clock just before, at, and after the deadline and submit both commands against the same revision. Define who can approve, which clock and exact inequality are authoritative, and what happens when the scheduler runs late. Exactly one compatible state revision and effect intent wins. Resubmit the same approval key after success: return its recorded outcome, without another effect. A distinct stale or unauthorized command must not change the result. A timer from a previous approval round cannot expire a reopened one.

## Timed-out provision and cancellation

**Prompt:** “The provisioning API sometimes times out after creating a resource. A customer can cancel during the wait. Make the flow resumable with our database and current worker.”

**Check:** Crash before calling, then after provider success but before saving the result. Restart and deliver the old completion after cancellation. Verify a stable provider key or query reference per logical step, a representable unknown outcome, and guarded late completion. If the resource exists, ensure the chosen explicit release/retention policy runs safely; a failed release remains visible and recoverable. If success cannot be queried and retry is unsafe, show the manual decision path instead of another create call.

## Deploy across active versions

**Prompt:** “Add a verification stage to applications. Old workers, pending timers, and already-approved applications exist. Roll back safely if the new worker is bad.”

**Check:** Seed an old in-flight instance with a pending timer, an old terminal instance, and a new instance. Confirm the plan pins/drains or migrates active instances explicitly, fences old writers from unsupported state, and treats rollback as a data compatibility question. Exercise a stale timer and persisted state across restart and rollback. Internal workflow revisions and public event schema versions need not change together.
