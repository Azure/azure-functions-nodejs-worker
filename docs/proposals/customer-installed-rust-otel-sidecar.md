# Proposal: Customer-Installed Rust OpenTelemetry Sidecar

| | |
|---|---|
| **Status** | Draft |
| **Area** | Azure Functions language packages (Node.js first), OpenTelemetry |
| **Goal** | Opt-in, platform-agnostic OTel with lower cold start, without making the host or worker own an OTel binary |
| **Related** | [Rust worker and opt-in OTel](./rust-worker-and-opt-in-otel.md) |
| **Prototype** | [`rust/opentelemetry-exe`](../../rust/opentelemetry-exe/README.md), [`rust/sample/otel-customer-exe`](../../rust/sample/otel-customer-exe), and the cold-start benchmark in [`rust/sample/otel-coldstart`](../../rust/sample/otel-coldstart/README.md) |

## 1. Summary

We'll ship OpenTelemetry for Functions apps as a **small Rust executable
(`azfunc-otel`) that the customer brings in**, wrapped in a thin package for each
language. For Node.js, that package is `@azure/functions-opentelemetry-native`.

- **Opt-in by design.** If the customer doesn't add the package, no OTel code
  loads and no process starts. If they do add it, each instrumentation (`http`,
  `dns`, `fetch`, `logs`, and so on) is still off until they turn it on.
- **Lightweight.** The SDK, batching, retry and export run in the Rust process,
  not in the language runtime. The language package only hooks events and writes
  compact records to the sidecar.
- **Platform-agnostic.** It exports OTLP and uses W3C Trace Context, so it works
  on Azure, in containers, locally and on other clouds, and can send to any
  OTLP backend. To reach Azure Monitor, it uses the OpenTelemetry Collector's
  `azuremonitorexporter`, which another team maintains.
- **No host or worker changes.** The Functions host and the language workers
  don't ship, version or patch the executable.

We also considered putting the executable in the **worker** or in the **platform
image**. Section 5 compares the three options. The main difference is who owns
the binary's lifecycle: who patches it, who versions it, and what has to be
redeployed across the cloud when one of its dependencies changes.

**This is a cross-language problem, not only a Node.js problem.** The supplied
Hello World comparison shows higher request p50 with OTel in every measured
language: Python, Node.js, Java, Go and C#. The increases range from 234 ms
(14.3%) for C# to 5,734 ms (436.7%) for Node.js (Section 2.1). This motivates
a shared Rust telemetry engine with opt-in language wrappers, rather than
repeating the full SDK and exporter dependency stack in each runtime.

## 2. Problem

- **OTel dependencies affect all five measured languages.** SDKs, exporters
  and instrumentation introduce dependency loading and initialization work.
  The cost varies by runtime and configuration; it is not unique to JavaScript.
  Today's Node.js benchmark setup loads the JavaScript SDK, exporters and
  selected instrumentations before the first invocation.
- Customers can't easily pick which instrumentations run. Each language does
  setup differently, and some paths only work on Azure.
- Every telemetry dependency the platform ships becomes something the platform
  has to keep patching. If the OTel SDK or an exporter has a security fix or a
  breaking change, that change has to roll out to every stamp.

### 2.1 Cross-language evidence

The following aggregate Hello World results were supplied on November 30,
2026 for `Cs_uri_stem = /api/hello`. Times are in milliseconds. This is a
separate dataset from the three-variant Rust prototype benchmark in Section 7;
the counts and timing values must not be pooled across the two experiments.

**Raw aggregate results**

| `S_sitename` | `Cs_uri_stem` | `count_` | `percentile_Time_taken_50` | `percentile_UrlRewriteTime_50` | `percentile_ArrTime_50` |
|---|---|---:|---:|---:|---:|
| `csi5o7zeb-HelloOnly-ColdStartInvestPythonWithoutOTEL` | `/api/hello` | 135 | 1,469 | 1,093 | 375 |
| `csi5o7zeb-HelloOnly-ColdStartInvestPythonWithOTEL` | `/api/hello` | 134 | 2,969 | 1,765 | 1,188 |
| `csi5o7zeb-HelloOnly-ColdStartInvestNodeWithoutOTEL` | `/api/hello` | 135 | 1,313 | 1,063 | 250 |
| `csi5o7zeb-HelloOnly-ColdStartInvestNodeWithOTEL` | `/api/hello` | 137 | 7,047 | 6,125 | 937 |
| `csi5o7zeb-HelloOnly-ColdStartInvestJavaWithoutOTEL` | `/api/hello` | 136 | 1,328 | 1,015 | 313 |
| `csi5o7zeb-HelloOnly-ColdStartInvestJavaWithOTEL` | `/api/hello` | 136 | 2,149 | 1,235 | 922 |
| `csi5o7zeb-HelloOnly-ColdStartInvestGoWithoutOTEL` | `/api/hello` | 135 | 1,383 | 1,203 | 172 |
| `csi5o7zeb-HelloOnly-ColdStartInvestGoWithEmbeddedOTEL` | `/api/hello` | 135 | 1,688 | 1,375 | 312 |
| `csi5o7zeb-HelloOnly-ColdStartInvestCSharpWithoutOTEL` | `/api/hello` | 134 | 1,641 | 1,094 | 547 |
| `csi5o7zeb-HelloOnly-ColdStartInvestCSharpWithOTEL` | `/api/hello` | 135 | 1,875 | 1,125 | 758 |

**Request latency with and without OTel**

![Grouped bar chart comparing request p50 in milliseconds without and with OTel: Python 1469/2969, Node.js 1313/7047, Java 1328/2149, Go 1383/1688, and C# 1641/1875.](./images/otel-cross-language-request-p50.svg)

Bars show `Time_taken` p50 on a shared zero-based scale; lower is better.
Go's OTel-enabled variant uses embedded OTel. These are aggregate request
latencies, not independently verified cold-start timings.

| Language | Without OTel request p50 | With OTel request p50 | Increase | Increase vs. without OTel |
|---|---:|---:|---:|---:|
| Python | 1,469 ms | 2,969 ms | 1,500 ms | 102.1% |
| Node.js | 1,313 ms | 7,047 ms | 5,734 ms | 436.7% |
| Java | 1,328 ms | 2,149 ms | 821 ms | 61.8% |
| Go (embedded OTel) | 1,383 ms | 1,688 ms | 305 ms | 22.1% |
| C# | 1,641 ms | 1,875 ms | 234 ms | 14.3% |

**Every measured language has higher total request, URL rewrite and ARR p50
with OTel enabled.** Python's total request p50 more than doubles, and Node.js
shows the largest increase. Go and C# show smaller but still measurable
increases. The architectural concern therefore applies across language stacks:
each in-process SDK/exporter stack adds dependencies to initialize, version,
patch and test.

These are associations in the supplied aggregate results, not an attribution
of all additional latency to dependency loading. The screenshot does not
include the query, measurement window, runtime/package versions, hosting
configuration, cold-start classification or failure counts. Counts differ,
and component p50 values are not additive. Controlled per-language tests are
needed to isolate loading, instrumentation, export and platform contributions.

**Design implication:** share SDK, batching and export in the customer-installed
Rust executable, and keep only runtime-specific hooks in opt-in language
packages. This reduces duplicated SDK/exporter dependency management without
claiming to eliminate all language-side instrumentation or startup cost.
The Node.js prototype provides initial evidence for this direction; Rust-wrapper
performance gains for Python, Java, Go and C# remain to be implemented and
measured.

## 3. Proposed solution

```text
Customer app (standard language worker, unchanged)
  └─ language package, e.g. @azure/functions-opentelemetry-native
       ├─ enable({ instrumentations: [...] })  ← customer opt-in
       ├─ invocation hooks + selected observers (http / dns / fetch / logs)
       │      compact NDJSON records over stdin (fire-and-forget)
       ▼
     azfunc-otel  (Rust, static binary, bundled in the package)
       ├─ OTel SDK: spans, logs, sampling, batching, retry
       ├─ OTLP/HTTP ─► OpenTelemetry Collector ─► azuremonitorexporter ─► Application Insights
       ├─ optional: direct Azure Monitor (build feature, off by default)
       └─ console (local development)
```

### 3.1 Customer experience

```js
// First line of the app entry point.
require('@azure/functions-opentelemetry-native').enable({
    instrumentations: ['http', 'fetch'], // or OTEL_NODE_ENABLED_INSTRUMENTATIONS=http,fetch
});
```

Customers configure the package with standard `OTEL_*` settings, plus a small
set of Functions-specific settings documented in the
[prototype README](../../rust/opentelemetry-exe/README.md).

### 3.2 Design rules for the executable

| Rule | Why |
|---|---|
| Static binary with no runtime dependencies (musl on Linux, `rustls` instead of OpenSSL) | Runs in any image and doesn't depend on the system TLS library |
| OTLP/HTTP by default, Collector-first | Smallest exporter surface. The Collector team owns the Azure Monitor mapping. |
| Feature flags for optional exporters | Customers who don't need an exporter don't pay for it in size |
| Size budget of 5 MB per platform | The prototype is about 4.2 MB for both `linux-x64-musl` and `win32-x64` |
| Start lazily (after the first invocation or an idle delay) | Keeps process spawn off the first-request path |
| The app never waits on the sidecar | If the sidecar fails, telemetry is lost but the app keeps working |
| Wrapper and executable ship in one package version | The IPC contract between them never drifts (see 6.2) |

### 3.3 Other languages

The executable doesn't depend on any language. Each language ships its own thin
wrapper, for example on PyPI, NuGet or Maven, that bundles the same `azfunc-otel`
build and adds that runtime's hooks. Most of the code lives in the one Rust
binary, so the language packages stay small.

Section 2.1 motivates this cross-language design, but only Node.js has a
prototype comparison here. Each additional wrapper needs its own correctness,
context propagation, telemetry export and cold-start validation.

## 4. Options considered

| | **A. Customer-installed (proposed)** | **B. Bundled in the worker** | **C. Bundled in the platform image** |
|---|---|---|---|
| Where the executable lives | In the app's dependencies (npm, PyPI, etc.) | In each language worker's payload | In the Functions base or host image |
| Who chooses the version | Customer | Worker release | Image release |
| How a fix reaches apps | Package release, then customer updates | Worker release, host bundle, cloud-wide deployment | Image build, cloud-wide deployment, then customer rebuilds for custom containers |
| Cost when OTel is off | None | Disk and image size only | Disk and image size only |

## 5. Pros and cons

### 5.1 Option A: customer-installed executable with a language package (proposed)

**Pros**

- **Opt-in is structural.** Without the package, no OTel code exists in the app
  at all. Apps that don't use OTel get no cold-start or size cost.
- **No platform dependency management.** The host and workers carry no OTel
  crates, so OTel or exporter CVEs never force a host or worker release.
- **Release cadence is separate from the cloud.** We can ship a fix the same day
  through a package release, with no stamp-by-stamp rollout.
- **The customer controls the version.** They can pin, upgrade or roll back per
  app, so one app's upgrade doesn't affect any other app. Rollback only affects
  that app.
- **There's no version-skew matrix.** The wrapper and executable ship together,
  so their IPC protocol always matches (see 6.2).
- **Platform-agnostic.** The same package works on Functions (Consumption, Flex,
  Premium, Dedicated, containers), in Core Tools locally and outside Azure.
- **It reuses maintained components.** The Collector and `azuremonitorexporter`
  come from the OpenTelemetry and Azure Monitor teams, not from us.
- **The ecosystem fits.** This is how tools like esbuild, SWC and Prisma already
  ship native binaries.

**Cons and mitigations**

| Con | Mitigation |
|---|---|
| Customers have to update to get security fixes. The platform can't patch them automatically. | Dependabot and Renovate support, security advisories, a startup warning when the version is below the minimum supported, and a published support window |
| More versions run in the field, which makes support harder | Support only the latest N minor versions. The sidecar reports its own version as a resource attribute. |
| The deployment package grows by about 4–5 MB per bundled platform | Include only the needed platform. Keep exporters behind feature flags. Strip and use LTO. |
| A cross-platform build can miss the right binary (for example, `npm install` on Windows and deploy to Linux) | Per-platform optional dependencies, plus a `--target linux-x64` install helper, a remote build or an all-platforms option. If the binary is missing, warn clearly and continue without telemetry. |
| Executable permissions can be lost in the zip (seen in the prototype) | Packaging tooling keeps mode 0755. The wrapper runs `chmod` again before it spawns the sidecar. |
| Some sandboxes may restrict child processes | Validate every SKU. Disable telemetry gracefully, and never fail the app. |
| The sidecar can't start until the app process starts, so it can't be pre-started in the placeholder | Use a lazy or idle start. The benchmark measures the remaining cost (section 7). |
| We maintain one wrapper per language | Wrappers are thin, and the shared logic lives in the Rust binary |

### 5.2 Option B: executable bundled in the language worker

**Pros**

- Customers add no dependency. They turn OTel on with app settings only.
- Each worker release runs one known, tested version.
- The worker could start the sidecar early, or reuse a prewarmed one.
- It could integrate directly with worker internals, such as invocation context
  and the gRPC channel, instead of using wrapper hooks.

**Cons**

- **The worker has to manage OTel's dependency tree.** OTel SDK, OTLP, TLS and
  HTTP client crates become worker dependencies. A CVE or breaking change in any
  of them needs a worker release.
- **Every fix needs a cloud-wide deployment.** Workers ship inside the host
  bundle, so a fix goes through the worker release, host integration, then
  rollout to every region and stamp. That takes weeks, not hours.
- **Versions are coupled.** The exe version is tied to the worker version, which
  is tied to the host version. Customers can't upgrade or roll back OTel on
  their own. If the worker is written in Rust, its crate versions (`tonic`,
  `prost`, `tokio`) also have to stay compatible with the OTel crates.
- **Version skew still exists.** Customer code that calls an OTel API still has
  to match whatever exe version the worker shipped. That means a compatibility
  window and version negotiation.
- **Every app pays.** Apps that never turn on OTel still carry the binary in the
  worker payload and image.
- **Work is duplicated across languages.** Each worker (Node.js, Python, Java,
  PowerShell, .NET isolated) would bundle, test and patch its own copy.
- **A bad release has a large blast radius.** A regression hits every app on
  that worker version, not just the apps that chose to upgrade.
- **Local parity depends on the tooling.** Core Tools and custom images have to
  ship the same build.

### 5.3 Option C: executable bundled in the platform image

**Pros**

- One binary serves every language. Each image has one copy.
- The platform could pre-start it in the placeholder (standby) process, which
  may give the best cold-start result.
- It can be patched centrally without customer action, at least for platform
  images.
- Customers add no dependency.

**Cons**

- **Fixes ride the slowest release train.** Image builds, then validation, then
  regional rollout per OS, runtime and SKU. Every OTel or TLS dependency update
  needs a cloud-wide deployment.
- **Customer containers don't get fixes automatically.** Customers who build
  from our base images only get the fix when they rebuild and redeploy. That
  leaves a long tail of vulnerable versions that we still own.
- **It isn't platform-agnostic.** The binary only exists on our images. Local
  development, other clouds and non-Functions hosting need a separate
  distribution, so we end up shipping it twice.
- **We'd need a version matrix.** Customer-side wrappers ship on their own
  schedule, but the exe version comes from the image. We'd need a versioned IPC
  protocol, capability negotiation, and support for N-k image versions against
  M wrapper versions.
- **Ownership is unclear.** Image, host, worker and OTel teams all touch it.
  Incident routing and SLAs are harder to set.
- **Every app pays the image size,** and possibly a background process if it's
  pre-started for everyone.
- **Breaking changes can't be opted into.** An exporter or semantic-convention
  change would flip for every app at once.

## 6. Managing the executable

### 6.1 Dependency management

`azfunc-otel` depends on the OTel SDK, the OTLP exporter, an HTTP client and
TLS. These crates change often, and TLS gets security fixes.

| | A. Customer-installed | B. Worker | C. Image |
|---|---|---|---|
| Who updates the crates | Package owners (OTel team) | Worker team | Image and platform team |
| Who has to redeploy after a CVE | Customer, after a package release | Every stamp, after worker and host releases | Every stamp, plus customer container rebuilds |
| Time to fix (typical) | Hours to days | Weeks | Weeks or longer |
| Effect on host and worker dependency graph | None | OTel crates in worker | OTel binary in image inventory |

### 6.2 Versioning

- **A:** One package version contains both the wrapper and the executable, so
  their IPC contract always matches. We only need semver on the public API
  (`enable()` options and settings). If a customer pins an old version, that's
  their choice.
- **B and C:** The executable and the code talking to it are released
  separately. We'd need:
  1. A versioned IPC protocol with a handshake and a capability list.
  2. A support policy for wrapper N against executable N-k (and the other way).
  3. A test matrix for those combinations.
  4. A deprecation process that waits for every stamp to update before an old
     protocol can be removed.

### 6.3 Downstream dependency changes

If OTLP, semantic conventions or the Collector exporter change:

- **A:** We release a new package version. Customers move on their own
  schedule. Old and new versions can run in different apps at the same time.
- **B and C:** We need a coordinated release and cloud-wide deployment. Every
  app on the new host or image gets the change at the same time.

## 7. Cold-start validation

The benchmark in [`rust/sample/otel-coldstart`](../../rust/sample/otel-coldstart/README.md)
runs three otherwise identical Flex Consumption apps. A timer probe calls them
every 30 minutes.

| App | Variant |
|---|---|
| `otel-coldstart-baseline-*` | No OTel |
| `otel-coldstart-exe-*` | Option A: Rust executable |
| `otel-coldstart-node-*` | npm Node.js OTel SDK with HTTP, DNS and Undici instrumentation |

### Reading the timing metrics

| Metric | Meaning and interpretation |
|---|---|
| `Time_taken` / `TimeTaken` | HTTP request duration recorded by the logging component, in milliseconds. This is the overall request timing reported in these tables, not necessarily the client's complete network-observed latency or isolated function execution time. |
| `UrlRewriteTime` | A platform timing associated with the URL rewrite/routing stage. URL rewriting maps an incoming URL to its backend route. The supplied data does not define this field's exact start/end boundaries; do not assume it measures only rewrite-rule CPU work or equate it directly with worker initialization. |
| `ArrTime` | A platform timing associated with Application Request Routing (ARR), the reverse-proxy layer that forwards requests to a backend. Exact boundaries depend on the source log schema; this is not necessarily network-only overhead or function execution time. |
| `percentile_*_50` (p50) | The median of that metric across the selected requests: approximately half the observations are at or below it. For example, a `Time_taken` p50 of 2,250 ms means a median recorded request duration of 2.250 seconds. It is not the arithmetic mean or a tail-latency measure. |
| `count_` | Number of records in the aggregate group. It does not by itself establish the number of verified cold starts. |

[Azure Monitor's HTTP log reference](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/appservicehttplogs)
documents `TimeTaken` as HTTP request time in milliseconds, but does not define
the supplied `UrlRewriteTime` and `ArrTime` fields. Confirm those fields against
the originating platform log schema before attributing latency to a particular
stage. In particular, adding or subtracting separate p50 values does not
produce a valid request-stage breakdown.

### 7.1 Initial benchmark results

The following updated aggregate results were supplied on November 30, 2026 for
`Cs_uri_stem = /api/hello`. Times are in milliseconds; each timing column is
the reported 50th percentile (p50).

| Variant | `S_sitename` | `count_` | `Time_taken` p50 | `UrlRewriteTime` p50 | `ArrTime` p50 |
|---|---|---:|---:|---:|---:|
| No OTel baseline | `otel-coldstart-baseline-86a4` | 267 | 2,203 | 2,032 | 149 |
| Customer-installed Rust executable | `otel-coldstart-exe-86a4` | 297 | 2,469 | 2,343 | 156 |
| npm Node.js OTel SDK | `otel-coldstart-node-86a4` | 264 | 3,265 | 2,992 | 328 |

**The customer-installed Rust executable performs better than the Node.js OTel
SDK in these measurements:**

- **Total request time:** p50 is 796 ms lower (24.4%), at 2,469 ms versus
  3,265 ms.
- **URL rewrite time:** p50 is 649 ms lower (21.7%), at 2,343 ms versus
  2,992 ms.
- **ARR time:** p50 is 172 ms lower (52.4%), at 156 ms versus 328 ms.
- **Remaining overhead versus baseline:** Rust's total request p50 is 266 ms
  (12.1%) above the no-OTel baseline. Its URL rewrite p50 is 311 ms (15.3%)
  above the baseline.

Percentage reductions compare the difference in reported p50 values against
the Node.js OTel p50, not the median of per-round percentage reductions.
The baseline comparisons use the baseline p50 as the denominator.

These initial results support **Option A: customer brings the executable**:
the prototype is closer to no-OTel baseline request latency than the npm
Node.js OTel SDK, while still adding measurable overhead versus the baseline. This
performance evidence complements the dependency ownership and independent
versioning benefits; it does not require bundling OTel into the worker or image.

#### Earlier snapshot: proposed-solution visualization

The following is the earlier 36/33/36-request snapshot, supplied again for
visualization. It is retained separately from the updated 267/297/264-request
results above; it does not replace them or change the recommendation's figures.
All timings are milliseconds.

| `Cs_uri_stem` | `count_` | `percentile_Time_taken_50` | `percentile_UrlRewriteTime_50` | `S_sitename` | `percentile_ArrTime_50` |
|---|---:|---:|---:|---|---:|
| `/api/hello` | 36 | 2,219 | 2,063 | `otel-coldstart-baseline-86a4` | 156 |
| `/api/hello` | 33 | 2,250 | 2,016 | `otel-coldstart-exe-86a4` | 172 |
| `/api/hello` | 36 | 3,219 | 2,891 | `otel-coldstart-node-86a4` | 328 |

![Grouped bar chart of the earlier snapshot, comparing no OTel, customer-installed Rust executable, and Node.js OTel SDK across request p50, URL rewrite p50 and ARR p50.](./images/otel-proposed-solution-p50.svg)

Each bar is an independent p50 on the same zero-based scale, not a stacked
component of total time. In this snapshot, Rust's request p50 is 30.1% lower
and URL rewrite p50 is 30.3% lower than Node.js OTel. The updated larger
snapshot above reports reductions of 24.4% and 21.7%, respectively.

### 7.2 Interpretation and remaining validation

The supplied aggregates do not include the query, measurement window,
per-request worker-first classification, error counts or p95. The sample counts
also differ between variants. Treat them as initial request-latency evidence
from the cold-start benchmark, not as verified paired cold-start results or
proof that the executable alone caused the improvement. The timing columns
are separate aggregate percentiles and should not be added or subtracted to
derive a component breakdown.

Confirm the finding with the benchmark's paired, scheduled worker-first query,
excluding manual and past-due runs, and report p50, p95, failures and successful
telemetry export across enough rounds. The current benchmark uses console
export; production OTLP/Collector export also needs validation. Options B and C
have not been measured. They could reduce startup cost if the sidecar is
pre-started in the placeholder, but that benefit must be demonstrated rather
than assumed.

## 8. Recommendation

Choose **Option A** as the delivery model:

- It's the only option that is opt-in by construction and platform-agnostic.
- It keeps OTel dependencies out of the host and workers, so OTel fixes don't
  need cloud-wide deployments.
- Its maintenance is mostly the OTel team's package plus the Collector team's
  exporter.
- Initial benchmark results (Section 7.1) show 24.4% lower total request p50 and
  21.7% lower URL rewrite p50 than the npm Node.js OTel SDK, with total request
  p50 12.1% above the no-OTel baseline. These support the customer-installed
  model, subject to the validation limits in Section 7.2.

Revisit B or C only if the benchmark shows a material cold-start penalty that
placeholder pre-start could remove. Even then, a hybrid is better: the platform
keeps a cache of approved executables, but the version still comes from the
customer package.

## 9. Risks

| Risk | Mitigation |
|---|---|
| Customers run old, vulnerable versions | Minimum-version warning, advisories, Dependabot, documented support window |
| Child-process limits on some SKUs | Validate each SKU. Fall back to telemetry-off. |
| Missing platform binary after a cross-platform build | Clear warning, install helper, remote-build guidance |
| No official Rust Azure Monitor exporter | Collector-first. The direct exporter stays an optional feature. |
| Telemetry lost if the sidecar crashes | Supervise and restart once. Record a drop counter. Never block the app. |

## 10. Open questions

1. Who publishes the language packages: the OTel team, the Functions team or
   both?
2. Which platforms do we support first: `linux-x64` and `linux-arm64` only, or
   Windows too?
3. Should the platform ever provide a Collector endpoint, or do customers always
   configure their own?
4. What minimum-version policy do we enforce, and do we warn or disable when a
   version is below it?
5. Do we need an all-platforms package for customers who deploy from a
   different OS than they run on?
