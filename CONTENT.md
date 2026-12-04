# Content backlog

Post ideas for arbianshkodra.com, ranked by defensibility (how hard they'd
be for someone else to write). The strongest sit at the intersection of
messaging-at-scale, hands-on agent/LLM experimentation, and shipping my own
infra tooling.

Discipline reminder (see CLAUDE.md): one spine per post, verify every claim,
bias to cut, no em/en-dashes, first person from real experience. Frame
work lessons in the abstract as reusable principles; keep internals out.

## Written

- **Why zero-downtime deployments need a reverse proxy** (2026-07-24)
- **Your read-replica fallback only catches absence** (2026-08-02)
- **202 Accepted is a promise, not a receipt** (2026-08-21). Covers async
  accept vs. edge validation, parse-don't-validate, alerting on the failure
  reason mix rather than throughput, and the cost of failing fast. Anything
  below that restates one of those is a rerun and should be cut.
- **An auth gateway protects a path, not a service** (2026-09-19). A gate
  attached to a load balancer only sees traffic that traverses it; a second
  network path to the same backend is invisible to it, not blocked by it.
  Also argues closing a path beats adding a second auth mechanism, and that
  an environmental constraint filed as a per-component comment never
  generalizes. Do not restate any of those.
- **The call nobody picks up** (2026-10-29). Builds an after-hours dental
  front-desk phone agent on Sent voice agents: three verbs only, the model
  proposes and the code decides, and a templated text as the receipt. Also
  covers a turn racing the session setup, plus the two bugs real calls found
  that the test harness missed: a model that forgot what it had already done
  on the call, and `agent.clear` taking back words but not actions. Do not
  restate any of those.
- **Your audit log is a bucket listing** (2026-11-08). An event log in object
  storage has one index (the key) and one query (prefix in key order), so
  every real question is a scan. Covers a feature (notes) living in the log,
  key order grouping by type before time, the log failing the thing it logs,
  a purge that never reaches the bucket, a lifecycle rule deciding retention
  for the wrong data, and the one-table replacement with hash idempotency
  written at the chokepoint. Do not restate any of those.
- **Post-quantum migration lives underneath your app** (2026-12-04). When a
  cryptography panic hits, app teams ask what to rewrite in their code, when
  almost all of the post-quantum transition happens in browsers, edges,
  runtimes, and CAs underneath them. Covers asymmetric key exchange vs.
  unaffected symmetric crypto, the split between US NSS 2027/2030 timelines
  and commercial NCSC/NIST 2028/2031/2035 timelines, live hybrid TLS 1.3
  (`0x11ec`) vs. old distro OpenSSL, and the four things an app team actually
  owns (unpinning legacy TLS configs, watching handshake-size middleboxes,
  patching base images, and inventorying owned keys). Do not restate any of
  those.

## Tier 1 — highest leverage, write first

- **What high-throughput messaging teaches you about backpressure.**
  Where queues save you, where they lie to you, why "just add Kafka" isn't an
  answer. Principles, not internals. Most defensible post.
  **Narrowed after the 202 post:** that one already argued a queue accepts work
  you cannot deliver, and already made the alerting case (failure reason mix,
  not throughput). Do not restate either. What's left, and it is enough: where
  the pressure lands once the buffer absorbs it, lag and queue age as the only
  honest SLIs, and bounded vs. unbounded buffers. Needs a real incident where
  the queue hid the problem, plus how long until anyone noticed.
- **Propagating trace context across Kafka is the hard part nobody warns you
  about.** OpenTelemetry across a producer/consumer boundary; why HTTP
  propagation intuition breaks at the async hop; header injection patterns.
- **I gave an LLM my deploy tool and watched what it got wrong.** Agent
  experimentation meets accelero: what an agent does well vs. dangerously
  with a GitOps tool, where you'd never let it near prod.
- **Why I built accelero instead of using ArgoCD.** GitOps-for-Compose thesis:
  when k8s is overkill, who's stuck on Compose, what the real gap is. Natural
  companion to the reverse-proxy post.

## Tier 2 — strong, in the wheelhouse

- **Retention is a per-record decision, not a storage setting.** The bucket
  post shows one lifecycle rule deleting consent history and shared assets
  on the same schedule as a log, and stops there. This one is the other
  half: which records you must keep longest because you get asked to
  produce them, which you must delete on request, and why both belong in
  the schema next to the record rather than on the store. Bar to clear: at
  least two record classes with opposite retention needs that I have
  actually had to model; otherwise it restates the bucket post.

- **Causal consistency vs. declared read policy.** The fallback post names
  causal consistency as the better tool for read-after-write and then moves
  on. This one is the other half: carrying a write position forward, what
  `synchronous_commit = remote_apply` actually costs, and why "read your own
  write" is a different requirement from "this read must never be stale."
  Only write it with a real implementation behind it.

- **Stable addresses everywhere: the pattern I keep rediscovering.** The
  reverse-proxy post already names the principle in its closing paragraph, so
  this one is NOT a rerun of it. Spine: the same indirection shows up in three
  places that look unrelated until you line them up (deploy handoff, service
  discovery, agent tool routing), and the interesting part is where the
  analogy breaks. Only write this with at least two non-deploy examples I
  have actually built; otherwise it's a restatement and should be cut.
- **RED dashboards from traces, not logs.** "Traces over logs" as a concrete
  how-to: deriving rate/errors/duration from spans.
- **Provider abstraction layers: the interface you regret.** Messaging
  integration in the abstract; why SMS / WhatsApp / SMPP have irreconcilable
  models and the leaky-abstraction tax.
- **Running a local classifier on a single GPU.** Small-model-for-
  classification vs. a big API: latency, cost, and control tradeoffs.

## Tier 3 — lighter, good for cadence

- **Single-binary Go tools and why I keep reaching for them.** Craft post,
  ties to accelero.
- **The agent experiments that didn't work.** Honest failures from LLM
  tinkering. High trust, low effort, very shareable.
