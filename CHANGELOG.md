# Changelog

## [0.1.15] - Unreleased

### Changed

- Keep the OTLP proxy rejection fixture deterministic (#165).
- Make the D-Bus listener factory synchronous; `create_listener()` no longer returns an awaitable.
- keep local instruction files out of git.
- add a navigation index for docs/.
- add line-ending and language attributes.
- isolate every auto-merge base edit (#155).
- preserve merge identity and withdrawn auto-merge requests (#154).
- validate the toolkit before scope regeneration (#148).
- limit documentation pull requests to relevant checks (#147).
- migrate dependency updates to Renovate (#146).
- reconcile lost creation responses (#143).

### Upgrade

Update the package or container using the committed dependency closure and preserve local configuration. Retain the previous immutable package for rollback, then verify MQTT alert delivery against the intended test broker. No stored-data migration is required; existing unavailable-sample conventions and alert rules still apply.

### Security

Keep MQTT credentials protected and retain the configured broker authentication and transport verification. The alert-bridge and image refresh does not change these trust requirements or establish production delivery/device acceptance; no additional vulnerability fix is claimed.

## [0.1.14] - 2026-10-27

### Changed

- Update the OpenTelemetry family together to 1.45.2/0.66b2 and mypy to 2.4.1; regenerate every committed dependency export from the same lock.

- Refresh the MQTT alert bridge to paho-mqtt 2.1.0 and the pinned Python 3.15 Alpine runtime.
- Preserve hash-locked wheel installation and validate the updated bridge and package dependency closure.

### Upgrade

Update the package or container using the committed dependency closure and preserve local configuration. Retain the previous immutable package for rollback, then verify MQTT alert delivery against the intended test broker. No stored-data migration is required; existing unavailable-sample conventions and alert rules still apply.

### Security

Keep MQTT credentials protected and retain the configured broker authentication and transport verification. The alert-bridge and image refresh does not change these trust requirements or establish production delivery/device acceptance; no additional vulnerability fix is claimed.

## [0.1.13] - 2026-10-24

### Security

- Upgrade the compatible OpenTelemetry API, SDK and OTLP exporters to 1.45.1,
  with instrumentation and Prometheus exporter 0.66b1. This fixes excessive CPU
  use while parsing untrusted W3C `tracestate` (GHSA-xcq7-p3pf-p88h).
- Keep the runtime, CI and fuzzing dependency exports aligned with the patched
  API. Non-OpenTelemetry runtime dependency versions are unchanged.

### Fixed

- Use the actual OpenTelemetry getter/setter interfaces and W3C propagator
  import path. Preserve explicit trace context during injection and extraction;
  verify propagation against real SDK carriers instead of bypassing the wrapper.
  Extraction returns isolated context without leaking correlation IDs into the
  caller; injection honors explicit context rather than an unrelated ambient span.
- Preserve unavailable measurements with the newer SDK: OpenTelemetry observable
  gauges omit lost or invalid samples, including through its Prometheus reader.
  The separate direct Prometheus gauges retain `NaN`. Other owners and phases
  stay intact, and a later measured zero is exported normally.
- Exercise OTLP requests through the public exporter API, including decoded wire
  payloads, verified TLS chains, mutual TLS, proxy boundaries and HTTP shutdown.

### Upgrade

Use the existing package or container update procedure and preserve local
configuration. The OpenTelemetry family upgrades together; do not install the
new API over an older pinned SDK. Retain the previous immutable package for
rollback. OpenTelemetry alert rules must treat absent samples as unavailable;
the direct Prometheus `NaN` convention is unchanged. No stored-data migration is
required; publication and automated tests do not establish physical-device
acceptance.

## [0.1.12] - 2026-10-24

### Fixed

- Receive per-service `ItemsChanged` batches at the root D-Bus object and select
  the requested measurement paths after owner resolution. Preserve interface
  boundaries, choose an eligible subscribed service alias and deduplicate
  repeated subscriptions, including overlap with global reception. The
  `create_listener()` factory now receives normal root batches.

- Coordinate D-Bus listener startup and shutdown, including a stop request before
  the GLib loop exists. Join the owned worker with a bounded timeout and prevent
  duplicate starts; blocking `run()` now waits for that same worker.
- Close the Prometheus HTTP socket and serving thread during service shutdown,
  direct meter-provider shutdown and failed startup. Continue cleaning up the
  other owned components if one shutdown operation fails.

### Changed

- Refresh the immutable Ubuntu 24.04 container image and update Ruff to 0.17.1. Install local validation dependencies from the same uv lock used by CI.

### Security

- Update locked `certifi` to 2026.10.19 for GHSA-6q48-6c7w-9gw2.
- Update development tools to `virtualenv` 21.14.13 and `filelock` 4.2.1 to address
  the Bash prompt-expansion regression (CVE-2026-115586) and unsafe lock-database
  path handling (CVE-2026-112940). Keep the CI requirements export synchronized
  with the committed lock. Service credentials and access policy are unchanged.

### Upgrade

- The public two-provider `setup_telemetry()` return value is unchanged.
  `prometheus-client>=0.20` is required for its HTTP lifecycle handles;
  the locked version remains 0.26.0.
- Use the existing update procedure, preserve local configuration and retain the
  previous immutable package for rollback. No configuration migration is required.
  Automated validation does not establish physical-device acceptance.

## [0.1.11] - 2026-10-18

### Fixed

- Restore the Grafana dashboard as valid JSON and retain the documented dashboard preview.

### Changed

- Route Dependabot metadata approval through the trusted default branch while preserving the existing author and review policy.
- Update the pre-commit development dependency to 4.7.0.

### Upgrade

Use the documented upgrade procedure and preserve configuration and monitoring data. Keep the previous immutable release for rollback.

### Security

This maintenance release preserves the existing security and release-validation requirements. Publication does not deploy the service or establish physical-device acceptance.

## [0.1.10] - 2026-10-17

### Changed

- Make alert setup examples reusable and document source-bound RC fuzzing evidence.

### Upgrade

Preserve current configuration and monitoring data when following the normal upgrade procedure. Review example values before applying them; publication does not deploy the service.

### Security

This documentation maintenance release introduces no new runtime vulnerability fix or authentication policy. Existing validation and device acceptance remain required.

## [0.1.9] - 2026-10-14

### Changed

- Validate each public release candidate with bounded, network-isolated fuzz campaigns against its exact source revision.
- Require positive engine execution counts, instrumented production code and validated seed corpora; retain source-bound reports and diagnostic evidence.
- Run deterministic seed and configuration checks in ordinary CI without starting mutation campaigns on betas.

### Upgrade

Use the existing installation procedure, preserve local configuration and keep the previous accepted package for rollback. This maintenance release updates release validation and does not change the application configuration format. Deployment and applicable device or integration acceptance remain separate from publication.

### Security

RC publication rejects absent or invalid source-bound fuzz reports. The fuzz runner bounds corpus paths, file types and size. No application vulnerability or new target-device acceptance is claimed by these tooling changes.

## [0.1.8] - Development line

### Release candidate validation

- Require bounded fuzzing on public release candidates, with source-bound reports and retained diagnostics; beta and ordinary CI do not run mutation campaigns.

### Changes

- Bound and validate Grafana webhook bodies and entire alert batches before forwarding notifications; document governance, security evidence and remaining OpenSSF requirements.
- Reject oversized, entity-bearing or malformed D-Bus introspection XML without interrupting service discovery.
- Close alert TLS sockets after fatal handshake errors while preserving nonblocking retries.
- Verify SMTP STARTTLS certificates and reject weak alert-relay TLS keys before sending credentials or alert data.
- Add explicit HTTPS OTLP/HTTP export with certificate and key checks; reject HTTPS gRPC with migration guidance.
- Verify locked Python dependency hashes across CI, packaging and container builds, retaining the supported Paho MQTT API.
- Separate metric routing predicates without changing published values, refresh build/security tooling, and fix release API status handling.

### Upgrade

Grafana webhook clients must supply one decimal Content-Length, stay within 1 MiB/1000 alerts, and use string labels/annotations. Empty alerts arrays remain supported; malformed batches are rejected before delivery. Rebuild alert relay environments with the locked TLS dependencies and replace certificates below the documented key minima. Migrate HTTPS gRPC exporters to an explicitly configured HTTPS OTLP/HTTP listener with `http/protobuf`; explicit local plaintext gRPC remains supported. See [the OTLP migration guide](docs/otlp-transport.md) and [alert relay TLS guidance](docs/alert-relay-tls.md). Hardware and in-place device upgrades require separate acceptance checks.

### Security

Verify peer certificates, hostnames and minimum key sizes before sending SMTP credentials, alert content or HTTPS OTLP data. Reject unsafe redirects and proxy routes. Replace weak certificates and retain explicit trust configuration; local plaintext exporters remain an operator-selected trust boundary.

## [0.1.7] - Development line

- Harden outbound alert relay TLS: reject undersized keys in the verified chain before SMTP authentication or Telegram data, and reject unprotected proxy/redirect routes. See `docs/alert-relay-tls.md`.

### Release overview

Exports D-Bus/MQTT observations to OpenTelemetry and Prometheus. The existing README documents configuration and external interfaces for this development line.

### Maintenance

- Add explicitly selected HTTPS OTLP/HTTP export with certificate-key minimums, verified names and CAs, and no redirects. Reject HTTPS gRPC with a migration instruction; retain explicit local plaintext gRPC.
- Verify hashes for locked CI, security-tool, release-build and container Python dependencies; build local packages without resolving an isolated backend.
- Preserve the alert relay’s Paho MQTT 1.6.1 API while verifying its source archive and building it with a locked backend in a separate container stage.
- Separate metric path predicates from publication while preserving gauge labels, unavailable-value handling and service invalidation.
- Publish reviewed release notes from the exact source commit used to build each candidate, preserving build provenance.
- Document contribution checks, confidential security reporting and the project-specific trust boundaries.

### Upgrade

Alert relay users must install the additional hash-locked TLS dependencies or rebuild the relay image. Reissue certificates below the documented key minima. HTTPS-proxy URLs are rejected; configure a direct route, NO_PROXY or an explicit HTTP CONNECT proxy with its documented metadata exposure. See `docs/alert-relay-tls.md`.

Contributors should recreate their check environment with `bash scripts/ci.sh --install` after updating the lock and exported requirements together. Container builders require supported prebuilt dependency wheels. Existing HTTPS gRPC exporters must migrate to the collector's explicitly configured HTTPS OTLP/HTTP listener and select `http/protobuf`; see [the transport migration guide](docs/otlp-transport.md). Local plaintext gRPC configuration is unchanged. Retain local configuration and credentials when using the documented update procedure. Validate the candidate on an isolated system before production use; automated checks do not establish hardware acceptance.

### Security

SMTP and Telegram now check exact keys on the verified connection before authentication or request data. This fixes acceptance of RSA-2047 roots under the tested OpenSSL security level. Telegram also refuses HTTP redirects and unprotected HTTPS-proxy handling.

Private vulnerability reporting and response policy are documented in SECURITY.md. The previous gRPC TLS backend accepted trusted chains containing RSA keys below 2048 bits on the tested runtime. HTTPS export now uses OpenSSL security level 2 or higher plus exact key-length checks on the same verified connection, and rejects redirects before sending data to another endpoint. This does not replace deployment authentication, network isolation or independent equipment safeguards. No new project CVE is announced by these changes.

## 0.1.5 - 2026-09-12

- Resolve D-Bus senders to stable Venus service names using asynchronous startup
  discovery and `NameOwnerChanged`; remove superseded owners instead of retaining
  transient process names in metric labels and the owner cache.
- Preserve startup signal batches until their service is resolved, with a bounded
  queue, expiry counter and rate-limited diagnostic. Retry failed discovery without
  blocking the GLib loop or scanning all owners for every measurement.
- Mark previously published Prometheus and OpenTelemetry gauges unavailable when
  their service loses or replaces its owner; keep stable counters cumulative and
  recover on fresh values, including valid zero readings.
- Register the message filter once across subscriptions and cancel owner lookups,
  pending batches and timer callbacks on shutdown. Include the new owner tracker
  in the validated native SetupHelper archive.

The alert relay, deployment configuration and installer behavior are unchanged.

## 0.1.4 - 2026-09-12

- Avoid recording D-Bus trace payloads when tracing is disabled and normalize
  D-Bus string attributes when tracing is enabled.
- Export invalid numeric D-Bus values as unavailable without dropping valid
  measurements in the same signal; preserve real zero readings.
- Load public helpers lazily and shut down telemetry only once.
- Preserve service and logger supervisor directories during repeat installs,
  check runtime dependencies before stopping the service, and place the boot
  hook before `exit 0` in `/data/rc.local`.
- Publish a validated SetupHelper source archive with SHA-256 checksums instead
  of invoking the unsupported historical IPK recipe.
- Publish wheel and source distributions on GitHub even when optional PyPI
  credentials are absent; report a skipped PyPI publication explicitly.

The source archive uses existing firmware D-Bus/GLib bindings and an existing
compatible Python environment. It does not bundle dependencies or provide a
universal ARM wheel set. Prepare matching offline wheels before a first install
or a Python ABI change. Container releases remain companion-host artifacts.
