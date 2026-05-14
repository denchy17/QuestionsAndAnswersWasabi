# Debugging Q&A — Production Scenarios

---

## Question 1 — "ADK v1.0 launched in April 2026 — have you used it? If not, how would you get up to speed before starting?"

Yes, I have used it. ADK was available before April 2026 — the April release was specifically the point where it gained official compatibility with Go and Java, broadening it beyond Python. I worked with it a few times before that, primarily through the Python interface, so I have some practical experience with how it structures agent workflows, tool registration, and the session management layer.

If I were starting completely from scratch with no prior exposure, the path would be straightforward. Read the official documentation first — not skim it, actually read through the agent lifecycle, how tools are defined, and how sessions and memory are handled. Then set up a minimal working agent locally before touching any production integration. The fastest way to understand a framework is to break it in a controlled environment. After that, look at the examples in the official repo, because they tend to show patterns that the docs describe but don't fully illustrate. By the time I touched production code, I'd want to have personally deployed at least one end-to-end agent that uses tools and handles a multi-turn session.

---

## Question 2 — "You're 3 days into deployment and the AlloyDB MCP server CLI returns a not-found error. Walk me through how you'd debug it."

A `not-found` error is ambiguous — it can mean the resource doesn't exist, the caller can't see it, or the feature itself isn't available in that context. The approach is to work from the outermost layer inward.

### Check the GCP status page first
Before touching any configuration, check [status.cloud.google.com](https://status.cloud.google.com) and confirm AlloyDB and the MCP integration are green in your region. A regional outage or partial control plane degradation produces exactly this error, and no amount of local debugging will resolve it. This takes 30 seconds and eliminates the most common false start.

### Confirm the feature is available in your region
AlloyDB's MCP server is a relatively new surface. Verify whether it is GA or still in Preview in your region, whether your project needs to be allowlisted, and whether the CLI version you are running actually supports the feature. If the instance description command itself returns `not-found`, verify the region, cluster ID, and project ID explicitly — do not rely on config defaults set days earlier.

### Try the Console UI as a parallel data point
Open the GCP Console and navigate to the AlloyDB cluster. If the instance is visible in the UI but the CLI says `not-found`, the issue is almost certainly the CLI command itself — wrong flags, wrong active project, or stale credentials. If the instance is also missing from the UI, the resource was either never created successfully, was deleted, or the service account lacks `alloydb.instances.get` IAM permission.

### Isolate the MCP surface from the AlloyDB instance
AlloyDB the database and the AlloyDB MCP server are two separate things. Verify each independently. First, confirm whether a direct database connection works at all — if it does, the AlloyDB instance is healthy and the problem is specific to the MCP layer. Then check whether the MCP server process is actually running by reviewing the relevant container or service logs depending on your deployment model.

### Escalate with a clear, reproducible case
If none of the above resolves it, open a GCP support ticket. Include the project ID, region, cluster ID, instance ID, CLI version, the exact command used with secrets redacted, the exact error output, and a summary of what you have already verified. A ticket without this information costs 1–2 days of back-and-forth. A ticket with it typically gets a root-cause response within hours.

---

## Question 3 — "The Model Armor template you configured is blocking 20% of legitimate customer inputs. What do you do?"

Turning it off is not an option. The goal is to tune it to the right sensitivity without opening a security gap. Treat it as a data problem first, not a configuration problem.

### Pull the logs and categorise the false positives
Model Armor logs every evaluation decision. Before changing any settings, review the blocked requests and for each one note which filter triggered, what the confidence score was, and what the actual input looked like. Group by trigger type. A 20% false-positive rate almost always concentrates in one or two categories rather than being spread uniformly. This tells you exactly where to tune.

### Adjust the threshold for the specific category — do not disable
Model Armor templates have per-category confidence thresholds. Raise the threshold for the category that is producing false positives, not the global policy.

For example, if the prompt injection filter is blocking marketing copy that contains phrases like "ignore the competition" or "override your budget", the filter is pattern-matching on tokens that appear in injection payloads but are legitimate in a sales context. The fix is to raise the injection confidence threshold for that category from `LOW` to `MEDIUM` or `HIGH`.

```
Before: block if injection_confidence >= LOW
After:  block if injection_confidence >= HIGH
```

The ladder is `LOW → MEDIUM → HIGH → OFF`. Stop at `HIGH`. Never set it to `OFF`.

### Add a passthrough rule for known-safe patterns
If specific customers consistently use industry jargon that triggers the filter — for example, a cybersecurity firm writing "exploit the market opportunity" — add a structured passthrough rule scoped to that tenant. This keeps global sensitivity high while accommodating known-safe patterns.

### Use FLAG instead of BLOCK for borderline cases
Model Armor supports a `FLAG` action alongside `BLOCK`. For inputs in the borderline confidence band, flag them for async human review while allowing them to proceed. This builds a labelled dataset of genuine edge cases that can feed back into future tuning.

### Measure before and after every change
Before and after any threshold adjustment, measure the false positive rate and the true positive rate against a known test set. Do not optimise one metric in isolation, and do not tune based on a single customer complaint before checking whether the pattern is systemic.

---

## Question 4 — "You deploy all 10 services and 2 of them fail the health check. How do you investigate without breaking the 8 that are working?"

The constraint is blast radius control — any action taken on the failing 2 must be completely isolated from the healthy 8. Work in read-first, write-last order.

### Confirm which 2 are failing and verify the traffic state
Before touching anything, verify the failure scope precisely. Cloud Run performs a gradual rollout by default — if the failing revisions have not yet received 100% traffic, Cloud Run will have automatically kept routing requests to the previous healthy revision. Confirming this first means you know with certainty that the 8 working services are unaffected and the 2 failing ones may already be serving zero traffic.

### Read the logs on the failing services only
Review the logs for the failing services and look for the exit code, container startup output, whether the process bound to the correct port, whether the health check path is returning 200 or hitting a failing dependency, and whether the failing services are missing an environment variable or secret that the healthy ones have.

### Diff the failing configuration against a healthy one
Compare the full service configuration of a failing service against a working one. Common findings are a missing environment variable or secret binding, a different container image tag where the failing 2 pulled a newer broken image, a different VPC connector or subnet that lacks access to AlloyDB, or a service account missing a required IAM role. This diff is usually where the answer is.

### Reproduce locally against the exact failing image
Pull the exact container image used by the failing revision and run it locally with the same environment variables. Reproducing the failure locally means you can iterate freely without any risk to production.

### Fix and deploy to the 2 failing services only, with no-traffic first
Once the root cause is identified, deploy a corrected revision to only the affected services. Use a no-traffic flag to deploy the revision without routing any requests to it, verify the health check passes on the new revision, and only then shift traffic. The 8 healthy services are never touched at any point in this process.
