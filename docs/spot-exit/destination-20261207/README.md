# SEAM destination preparation — 2026-12-07

Owner: `seam-0f6a0cad`, shephrd `eb0c04d0`; coordinator `a276e240`, lead
`257891d4`. Provider cutoff: **2026-12-08 23:00 UTC**. This packet records one verified off-Spot binary-image copy and destination
preparation. It does not certify provider-key/recovery-state custody, route
acceptance, activation approval or retirement signoff.
No deployment, source credential recovery, provider credential generation/value
read, provider POST, ACL change or source-file edit was performed. An anonymous
public image was copied and independently hash-validated off Spot.

## Authority and ownership

The operator released GLOBAL COMMIT QUIET after the actual Skills `2357b0127`
push. Skills final proof push `97b407b22` subsequently released Sensor SLOT9 too; this outcome never used that slot. The later Apex docs-only checkout window was honored until its actual `73ecc221f` origin push release. No QUIET or Sensor hold remains; app-repo/scratch work continued throughout.
`seam-7358ce50` retains source-prefix acceptance and its assigned owner;
`seam-87f0cb5a` retains source provider deployment/acceptance and its assigned
owner. Coordination comments `comment-3d08e182` and `comment-aa4cd570` explicitly
preserve those boundaries. Shared source files under
`declarative-config/k8s/rs-manager/seam/` and provider implementation are unchanged.

Q1–Q7, C03/quarantine, the actual Nov30 commitgraph recovery hold/rev5 and expired
contract, trading/provider/ACL and retirement holds remain in force. General
dispatch and QUIET release do not clear them. Private task `69722c82` remains needs-input. Route retirement, source secrets,
CI migration and ARMOR's eight reader/key scopes are outside this outcome.
Both coordinator and lead receive milestones for the **existing ONE operator
packet / root ONEask14**, even if runtime question display clears. Vista
`5368e6b3b` release confirms no obsolete checkout/Sensor9 quiet remains; Generic
SLOT10 stays exclusive and is not used. Private `69722c82` needs-input and
CI-state `83` manual block stay untouched. No source permission or retirement
approval is inferred.

## Observed state and limits

Evidence was collected read-only from codinghome at 22:02–22:07 UTC, against SEAM
`48c0214fd8a0568635bcdd0f737fec10d7395132` and declarative-config
`855e104b093d0a1b6eeb2896e18fafec8d94ceef`. Later commits do not inherit this
snapshot's freshness. See [evidence.json](evidence.json) and
[route-inventory.json](route-inventory.json); full filtered evidence is in
`/home/coding/scratch/seam-destination-20261207/`.

- Source rs-manager: SEAM, evaluator isolation canary, SEAM/evaluator boundary
  canary and vmagent each Ready 1/1. Source Subq and image-pull ExternalSecrets
  report SecretSynced, refreshed around 21:15–21:16 UTC. The four live route
  fragments' extension metadata matches maintained Git. These observations do
  not prove any source route resolved its credential.
- Destination ardenone-cluster: namespace `seam` returns NotFound. A successful
  list of its queried resource types is empty. The central ArgoCD list contains
  no SEAM destination namespace app. `ClusterSecretStore/openbao-v2` is Ready;
  there is no destination store named `openbao` in the successful complete list.
- The advertised source hostname `seam-rs-manager.tail1b1987.ts.net` and its
  short name do not resolve from this client. Six advertised-source GET checks
  failed at name resolution, before HTTP (one used the misdirected `/_seam/whoami`; the registered endpoint is `/whoami`). This is a client-path result, not a
  claim that the source process is stopped. The source Service reports
  TailscaleProxyReady/ProxyCreated but has no loadBalancer address in its status.
- Destination UniFi namespace app is Synced/Healthy; UniFi and recovered MongoDB
  each have one Ready replica and endpoints. This is no fresh UniFi API-key or
  gateway-route proof.
- Destination SEAM VictoriaMetrics and query Helm apps are Synced/Healthy, but
  their vmauth ExternalSecret is intentionally frozen on `c03-quarantined`,
  Ready=False/SecretSyncedError, last refresh Nov27. Retained Secret copies and
  healthy chart resources are not fresh reader/writer authority. Do not repair
  that boundary by copying old credentials or widening grants.
- Kubernetes issuer discovery and public JWKS GETs through the destination
  observer proxy return 200. Issuer is
  `https://kubernetes.default.svc.cluster.local`; advertised JWKS URI is
  `https://10.20.23.111:6443/openid/v1/jwks`, with one public signing key observed.
  This proves public discovery through that proxy, not a SEAM workload login. Additional 22:21Z unauthenticated GETs returned 200 from both surviving observer namespace endpoints, the ArgoCD read-only applications proxy and Subq models; UniFi info returned403. In particular, Subq models200 is a transport oracle, not authentication proof.

An eight-cluster Deployment/StatefulSet scan checked 824 workloads successfully
in seven clusters and found SEAM-named env references only in source rs-manager.
Apexalgo-iad's combined workload request failed; that is unknown, not empty.
The scan does not cover every ConfigMap, external client, interactive caller,
scaled-down machine or traffic stream. See `live-consumer-env-scan.json` in scratch.

## Actual binary-image custody receipt

[IMAGE-CUSTODY-RECEIPT.json](IMAGE-CUSTODY-RECEIPT.json) records the actual copy on
**codinghome** at `/home/coding/scratch/seam-destination-20261207/seam-0.1.21-oci/`:
**14,455,472 bytes** across the immutable manifest, config and one layer. Each
SHA-256 matches the registry descriptor; a separate disk readback pass verified
every blob and byte count. The extracted `/seam` binary is 38,121,634 bytes,
SHA-256 `6f2b4d55eaa67a7775d2f19a58ec0399bdf3c2b866950d07a583f28c9e6c6a96`.
The extracted pinned binary itself successfully linted all four candidate
fragments. A separate read-only reviewer independently followed all OCI
descriptors, checked sizes/digests and the decompressed layer diff_id, and hashed
the binary directly from its tar member; see
[independent-image-validation.json](independent-image-validation.json). Its CLI has no version/--version command; those attempts failed and
are recorded, not represented as version proof. The immutable digest binds this
receipt to the source Deployment's pinned image. No ambient Docker auth,
source secret, fallback authentication or application credential was used.

Custodian: operator `jedarden`, local task custody `eb0c04d0` on codinghome.
This is one independently checked off-Spot image copy, **not** a second-host
backup, provider-key custody, OpenBao recovery proof or functional service
migration. The public registry and local content-addressed copy are the exact
retrieval channels. No Spot workload or source writer changed.

## Consumers and route disposition

All existing source routes stay unchanged. These are preparation candidates,
not endpoint deprecations or consumer cutover decisions.

| Consumer/capability | Source contract | Destination preparation and acceptance |
|---|---|---|
| Human/agent ArgoCD readers | `/argocd/api/v1/{applications,applications/{name},clusters}`, `argocd:read`; upstream `https://argocd-ro-ardenone-manager-ts.ardenone.com:8444` | Retain surviving read-only upstream and scope; prove caller identity, allowed GET and denied under-scope caller. No embedded credential in this fragment. |
| Kubernetes observers | Ten map instances: agent-sandbox, ardenone-cluster, apexalgo-iad, ardenone-manager, rs-manager, iad-ci, iad-kalshi, ord-devimprint, iad-options, rs-manager-admin | Prepare only the two surviving observer instances ardenone-cluster/ardenone-manager. The inventory separates proposed destination observer references from observed source fragments. All other source entries remain unchanged and require their own owner disposition; no `_all` or admin canary. |
| UniFi readers | `/unifi/v1/info` and other GETs, `unifi:read`; source credential `secret/rs-manager/rs-manager/seam/routes/unifi/api-key` | Fresh issuer-created API key scoped to the destination UniFi controller, delivered through existing ESO into the existing file-source contract at `SEAM_CRED_UNIFI_API_KEY`. GET info must return 200 through SEAM. Source POST/PUT actions remain untouched and are excluded from destination read candidates. |
| Subq provider callers | GET `/subq/v1/models`, POST `/subq/v1/systemone`; env `SEAM_CRED_SUBQ_API_KEY`, bearer injection | Reuse existing env-source/ESO contract with a fresh issuer key. Candidate contains GET models only; no generation request or auth-grant expansion. Models responds200 anonymously, so the issuer must identify an authenticated non-generation oracle before key acceptance. Historical chat-completions instructions do not match the live native Decisions API fragment. Source fragment has no required scope; do not activate it on a wider destination boundary by inference. |
| NEEDLE optional tsnet provisioning | Maintained client POSTs `/api/v1/tailscale/ephemeral-key`; tsnet defaults disabled and dispatch can continue without identity | Optional surviving implementation is not enabled-use evidence. Contract diverges: client expects `expires_at`/`hostname`, server emits `expires`/`description`; default URL scheme/port and TTL also differ. Credential issuance is not a read canary. Keep provisioning inactive pending its owner and identity/grant acceptance. |
| Metrics/evaluator | vmagent writes; evaluator queries metrics and emits findings only | Reuse existing destination metrics operators. Preserve disjoint query/write credentials and evaluator deny probes; quarantine stays intact. No git-host write path or retirement activation. |
| subq-proxy, Vista and trading apps | subq-proxy explicitly operates independently of SEAM. Bounded tracked-file searches in Vista, ibkr-mcp, ibkr-broker and tradegraph-platform found no SEAM URL consumer | Do not declare them migrated through SEAM. Vista's rs-manager manifests are historical pointers to apexalgo-iad. These apps retain their own owners, data custody and trading/provider/session holds. |

Maintained consumer evidence: NEEDLE `src/tailscale_api.rs:79,173,201` and
`src/tsnet.rs:79,270`; SEAM `internal/server/control_plane_handlers.go:353,401`;
subq-proxy `docs/plan/plan.md:5`. Extended references and bounded search coverage
are in scratch `consumer-research.md`. No external/manual consumer absence is
inferred from a repository or env scan.

## Credential delivery: what works and what is missing

**Existing legitimate channels work.** `bao-as openbao-v2-provision` successfully
authenticated and reports create/update at the proposed SEAM own-prefix data
path. `bao-as openbao-v2` reports read/list on its metadata path. Values can
travel from an authorized producer through stdin/pipe or a protected `@file`
directly into OpenBao with CAS, never through argv, chat, logs or this document.
Successful metadata checks, ESO SecretSynced and the actual consumer are the
verification chain. Routine internal key generation needs no new approval once
its real producer/consumer contract matches; random bytes cannot substitute for
an external provider's credential or constitute data custody.

| Material / proposed destination | Actual missing dependency and legitimate producer channel |
|---|---|
| Subq: `secret/ardenone-cluster/seam/providers/subq/api-key`, field `api_key`; ESO -> `seam-provider-credentials` -> `SEAM_CRED_SUBQ_API_KEY` | Exact destination leaf metadata NotFound. The Subq account's authorized issuer must supply a fresh API key through its existing account channel, delivered directly to OpenBao; no sanctioned issuer credential/channel was found in the inspected maintained configuration. A generated internal key would not authenticate to Subq. Source values remain held. |
| UniFi: `secret/ardenone-cluster/seam/routes/unifi/api-key` | Exact metadata NotFound. Destination controller administrator must issue a fresh scoped Integration API key. Operator `jedarden` must provide or name the authorized controller issuer channel; source route keys are agent-denied and are not an export channel. |
| Kubernetes: `secret/ardenone-cluster/seam/routes/k8s/{ardenone-cluster,ardenone-manager}-observer-token` | Not needed for the recommended destination contract: both existing observer proxies returned200 with no incoming credential. Prepare pass-through routes retaining `k8s-ro:get`; do not provision/copy observer or rs-manager-admin tokens. Token paths remain historical/conditional inventory only. |
| Immutable SEAM image: exact digest below | Anonymous retrieval succeeded with an isolated empty Docker auth directory, followed by a credential-independent public OCI download. All three blobs were hashed during download and independently reread. No GHCR grant or image-pull Secret is needed for this digest; source pull credentials remain untouched. |
| Optional Tailscale key issuer: `secret/ardenone-cluster/seam/tailscale/api-key` | Exact metadata NotFound. A fresh scoped tailnet issuer is needed only if worker-key provisioning is admitted. SEAM accepts `TS_API_KEY` from environment; default fallback is hardcoded to `rs-manager/tailscale/api-key` in `server.go:555`, so a new path alone does not wire the consumer. This API key creates worker keys; it cannot implement WhoIs. |
| Metrics query/write, proposed `secret/ardenone-cluster/seam/metrics/{query,write}` | Internally generated fresh tokens can use the working provision pipe, but the paired vmauth+ESO/evaluator consumer change crosses existing C03/authority holds. Do not generate or move auth grants without that matching authorized delivery contract. Existing frozen values are not a fresh channel. |

Proposed paths are explicit targets, not claims that material was provisioned.
The incident authority is operator **jedarden** through lead `257891d4`'s ONE
operator packet. The exact unresolved choice is who controls each external
issuer and how its fresh scoped output reaches these targets; no generic
"custodian needed" substitutes for the missing issuer/path above.

### Recommended contract: ESO delivery, no gateway OpenBao role

The recommended candidate uses **ESO env Subq + ESO file UniFi + pass-through
observer/ArgoCD routes**. Existing `ClusterSecretStore/openbao-v2` logs in as
`auth/kubernetes/role/external-secrets-ardenone-cluster`, with audience
`openbao-v2`, and its policy permits `secret/data/ardenone-cluster/*`. No app
OpenBao role, foreign-prefix recovery, new auth grant or old observer token is
needed for these credential sources. No external provider key has been minted.

This also matches the binary's startup contract: the destination candidate omits
both OpenBao address variables and its OpenBao token volume, while retaining
`SEAM_OPENBAO_SA_TOKEN_PATH=/var/run/secrets/openbao/token` as an **unmounted**
path. `internal/server/server.go:1818–1828` (also present in pinned release
`aaf119b3`) therefore returns false from `isOpenBaoConfigured`, and `:1849`
does not start direct-vault login. The distinct default-audience Kubernetes token
remains mounted for the existing lease-probe RBAC; it is not the configured
OpenBao token path. No developer token or test-identity override is supplied.
The optional Tailscale issuer has no key/address/token and remains unavailable;
its default vault fallback cannot authenticate through this configuration.
Actual pinned-image readiness/route rehearsal remains required before activation.

`route_table.go:1969–1980` selects env/file resolution without the vault client;
`credential_source.go:110–160` reopens the existing mounted credential file.
Thus fresh UniFi key delivery can use ESO target `seam-provider-file-credentials`
and file `SEAM_CRED_UNIFI_API_KEY` without gateway access to OpenBao.

For comparison, **preserving the old direct-vault contract** would need a valid
workload binding: source Deployment sets `SEAM_OPENBAO_ADDR`, auth mount and
projected token; `server.go:1619,1848–1864` starts Login and gates readiness;
`vault.go:654` POSTs role+JWT to `/v1/auth/<mount>/login`. Agent capability at
`auth/kubernetes/role/seam` is denied, but that neither proves a live role is
absent nor makes role creation necessary for the recommended ESO contract.
Only if a direct-vault route is actually retained should operator `jedarden`
inspect/establish that specific role and `sys/policies/acl/seam` through OIDC.
No such management permission is requested to write a provider key.

Old `rs-manager/*`/`seam/*` denies remain unchanged. No replica write or old
iad-ci recredentialing is proposed.

## Exact destination resource plan

Potential maintained directory: **declarative-config/k8s/ardenone-cluster/seam/**.
Its existing ApplicationSet would own `seam-ns-ardenone-cluster`; do not add a
second hand-written plain-manifest Application. No files have been added there.
Thirteen review-only candidates are in scratch `candidate-manifests/`, generated
by `prepare.py` then `refine-eso-only.py`; [desired-resources.json](desired-resources.json) records their
kinds, names, SHA-256 and exact intended paths.

The candidate Deployment is **replicas 0**, pinned to the existing
`ghcr.io/jedarden/seam:0.1.21@sha256:08a4edb569c7d8bba0b5c355ee5d1674a211fbfe051cd20d644c5f118b27b827`,
100m/256Mi requests and 500m/512Mi limits, with existing hardened container and
lease RBAC. No PVC, Job, CronJob, new operator or CI definition is needed. It
retains separate 8080 caller and 8081 operator ports and proposes a distinct
`seam-ardenone-cluster` hostname; tag/ACL proof is still required. No hostname or
DNS cutover occurred. All built-in credential-issuance handlers also stay
inactive with zero replicas; a read-only fragment subset alone is not a fence.

Destination references: `openbao-v2` ESO store; own-prefix Subq and UniFi
ExternalSecrets; existing schema/allowlist; two credential-free surviving
observer proxies. No destination public-CA export or direct gateway OpenBao role
is needed for this contract: ESO already owns its CA/auth configuration.
The candidate file Secret mount is required; absent fresh material cannot silently
turn into source fallback. Use the maintained SEAM schema, leaving the older
source ConfigMap unchanged.

The initial direct-vault draft exposed a schema mismatch between the old map's
root probe and per-instance-only credentials. The recommended pass-through
observer candidate has no credential source/probe, which matches both the live
credential-free channel and the maintained schema. Its two existing Tailscale
HTTP hops produce transport warnings; those are not waived by migration dispatch.

## Preservation and verification sequence

1. Keep source writer/authority fences and all holds. Record exact allowed
   consumers and fresh external issuers in the ONE operator packet. Resolve
   identity ingress before considering activation: current `identity.go:96`
   still has a WhoIs TODO; operator proxying also replaces caller RemoteAddr.
   API-key provisioning cannot fix it. Scoped routes reject unresolved callers;
   the no-scope branch means Subq is not categorically denied for every possible
   Tailscale-range connection. Do not enable test identity or relax denial.
   Historical `seam-b8d15a04` and `declarat-24c63fc6` are mutually closed
   duplicates, not evidence that the underlying feature was implemented.
2. Preserve route/config/schema and this plan as ordinary versioned Git data;
   keep exact digest, source file references and sanitized runtime records.
   Credentials are references only. Source OpenBao physical snapshot/recovery
   custody belongs to `declarat-adaaf9a4`; coordinate its exact receipt rather
   than exporting source auth here. SEAM has no observed application PVC in its
   namespace; OpenBao and metrics persistence are separate dependencies.
3. Once the real fresh issuer/consumer contracts are available, use existing
   provision+ESO channels directly. Internal producer-generated keys use stdin
   with CAS and metadata verification; no extra approval is invented. Do not
   copy held source credentials or seed fresh production material into Spot.
   Require ESO SecretSynced at the destination and actual consumer acceptance.
4. Any admitted destination manifests follow maintained paths/main/normal hooks/
   origin push and ArgoCD. Re-check live capacity before any active replica.
   Standby is the maximum while writer fence, source-owner overlap or functional
   acceptance is unproven. No direct kubectl mutation or source retirement.
5. From a legitimately authorized caller, require destination process/readiness
   GETs, `/whoami` with real identity, appropriate `/scopes`, GET models plus the provider-approved authenticated oracle, UniFi
   info, ArgoCD applications and one explicit surviving observer GET. Record
   response status and expected body shape without headers/credentials; prove
   under-scope denial. Separately require evaluator deny probes on legacy and
   destination route paths, query-only/write-only metrics boundaries and fresh
   `/health/credentials` results. A Synced/Healthy app alone does not pass.
6. Record independent off-Spot custody with artifact ID, version, byte count,
   hash, custodian, access channel and actual read/validation receipt where
   specifically authorized. The binary-image receipt above covers only that immutable artifact;
   metadata/provision-channel proof does not cover provider or recovery material. Keep the bead open until substantive custody/cutover checks
   are satisfied or the dispatcher explicitly narrows the acceptance boundary.

Verification on codinghome:

- The actual digest-extracted pinned binary linted four candidate fragments with
  zero errors and two inherited plaintext-hop warnings. The 13 files/16 objects
  passed static zero-replica/source/reference checks. A separate reviewer
  independently verified all image bytes, descriptor links and candidate hashes.
- `scripts/definition-of-done.sh --all` in the shared checkout exited1 only at
  corpus setup: its pre-existing ignored `corpus/` directory contains no Go
  package. All other checks, including race, differential/capture tests and
  benchmark gate, passed. That ignored directory was preserved.
- The same complete script in
  `/home/coding/scratch/seam-destination-20261207/verify-tracked/`, a supported
  `git archive` extraction of source HEAD `48c0214` plus the owned-doc overlay,
  exited0. Corpus was correctly skipped because no corpus directory is tracked.
  This verifies the tracked code without adopting peers' uncommitted changes.
  Final receipt/document-only additions receive targeted pointerguard, JSON/link
  and secret scans; their evidence and delivery references belong on the bead.
- The remote legacy `scripts/ci-gate.sh` remains pending (exit3, no run for the
  revision), not green. No CI port or hook bypass was performed.

Full command outcomes are in [evidence.json](evidence.json) and on
`seam-0f6a0cad`. None proves runtime activation. No source DNS, issuer, provider,
broker or retirement write was made. The substantive outcome remains open.
