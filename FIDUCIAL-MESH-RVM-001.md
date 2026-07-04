<!-- GENERATED from §0.5 annotations at `fea2b296dc2a177d94663fb30d5089c9d312d2fc` — hand edits fail CI; the annotations are normative, this matrix is derived. -->

# Fiducial Mesh — Requirements Verification Matrix (RVM-001)

> **GENERATED from §0.5 annotations at `fea2b296dc2a177d94663fb30d5089c9d312d2fc` — hand edits fail CI; the annotations are normative, this matrix is derived.**
>
> SPEC-001 v1.2.3 · 157 requirements · 136 Conformance-test-mandated. NASA/SP-2016-6105 Rev 2, Appendix D structure — `[FM-*]` identifier → method(s).

| `[FM-*]` | Requirement | Verification method(s) | Conformance-test |
|----------|-------------|------------------------|:----------------:|
| `[FM-INV-0001]` | No bypass — authenticated principal required | Conformance-test | ✓ |
| `[FM-INV-0002]` | Fail strict | Conformance-test | ✓ |
| `[FM-INV-0002.1]` | Fail-strict deadline | Static-check, Conformance-test | ✓ |
| `[FM-INV-0003]` | Capability provisioning is the primary defense | Inspection |  |
| `[FM-INV-0003.1]` | Extensions compose within the provisioned surface | Conformance-test | ✓ |
| `[FM-INV-0003.2]` | Net-new capability requires argued-case plus quorum | Inspection |  |
| `[FM-INV-0003.3]` | Decision test for new capability proposals | Inspection |  |
| `[FM-INV-0004]` | Quorum authority for catastrophic-class capabilities | Conformance-test | ✓ |
| `[FM-INV-0004.1]` | Asymmetric apply-vs-revoke thresholds | Inspection |  |
| `[FM-INV-0004.2]` | Time-bounded attestation windows | Conformance-test | ✓ |
| `[FM-INV-0004.3]` | Role-typed quorum membership | Conformance-test | ✓ |
| `[FM-INV-0004.4]` | Bootstrap at mesh initialization | Inspection |  |
| `[FM-INV-0004.5]` | Genesis event class — bootstrap exemption from IAM-attributed audit | Inspection, Conformance-test | ✓ |
| `[FM-INV-0005]` | Platform enforcement floor is authoritative | Conformance-test | ✓ |
| `[FM-INV-0005.1]` | Default-deny on declaration omission | Conformance-test | ✓ |
| `[FM-INV-0005.2]` | Divergence between declaration and enforcement is auditable | Conformance-test | ✓ |
| `[FM-INV-0005.3]` | Enforcement granularity | Inspection |  |
| `[FM-INV-0006]` | Reasoning-runtime substrate seam | Inspection, Conformance-test | ✓ |
| `[FM-INV-0006.1]` | Non-sovereign-reference reasoning — transitional deviation | Conformance-test | ✓ |
| `[FM-INV-0007]` | Registry sole-source — no plugin executes except via the Registry | Conformance-test | ✓ |
| `[FM-IBX-0001]` | PCT nine-field contract | Conformance-test | ✓ |
| `[FM-IBX-0002]` | PCT field-name stability | Static-check |  |
| `[FM-IBX-0003]` | Server-enforced Judge gate for action-priority messages | Conformance-test | ✓ |
| `[FM-IBX-0004]` | Message status workflow | Conformance-test | ✓ |
| `[FM-IBX-0005]` | Append-mostly substrate | Static-check |  |
| `[FM-IBX-0006]` | Identity-vs-session distinction in PCT | Inspection |  |
| `[FM-IBX-0007]` | Worker-pool claim dispatch semantics | Conformance-test | ✓ |
| `[FM-IBX-0008]` | Routing-audit storage seam | Conformance-test | ✓ |
| `[FM-IBX-0009]` | Worker-pool claim queue substrate seam | Conformance-test | ✓ |
| `[FM-IBX-0010]` | Identity verification seam | Conformance-test | ✓ |
| `[FM-IBX-0011]` | Telemetry emission | Conformance-test | ✓ |
| `[FM-IBX-0012]` | Audit emission per state-affecting operation | Conformance-test | ✓ |
| `[FM-IAM-0001]` | Issuance-runtime separation (dotted line) | Conformance-test | ✓ |
| `[FM-IAM-0002]` | Per-organization ARCA sovereignty | Inspection |  |
| `[FM-IAM-0003]` | Identity issuance — birth and lifecycle entry | Inspection, Conformance-test | ✓ |
| `[FM-IAM-0003.1]` | Identity-permanent / authority-mutable separation | Inspection, Conformance-test | ✓ |
| `[FM-IAM-0004]` | Identity lifecycle — suspend / resume | Conformance-test | ✓ |
| `[FM-IAM-0005]` | Identity revocation — terminate | Conformance-test | ✓ |
| `[FM-IAM-0006]` | Vault — in-boundary signing | Conformance-test | ✓ |
| `[FM-IAM-0007]` | Roster contract — non-secret identity store | Inspection, Conformance-test | ✓ |
| `[FM-IAM-0008]` | Publish pipeline — single privileged onboarding path | Conformance-test | ✓ |
| `[FM-IAM-0009]` | Pluggable IdP federation interface | Inspection, Conformance-test | ✓ |
| `[FM-IAM-0010]` | Principal-type stamp | Static-check, Conformance-test | ✓ |
| `[FM-IAM-0011]` | Identity-context contract for PGE consumers | Conformance-test | ✓ |
| `[FM-IAM-0012]` | Telemetry emission | Conformance-test | ✓ |
| `[FM-IAM-0013]` | Audit emission per state-affecting operation | Conformance-test | ✓ |
| `[FM-IAM-0014]` | IAM operational-state declaration | Conformance-test | ✓ |
| `[FM-IAM-0015]` | Delegation Token — cross-async-boundary capability transfer | Conformance-test | ✓ |
| `[FM-PGE-0001]` | Policy decision authority | Conformance-test | ✓ |
| `[FM-PGE-0002]` | Deterministic evaluation | Conformance-test | ✓ |
| `[FM-PGE-0003]` | Two-stratum rule corpus | Static-check |  |
| `[FM-PGE-0004]` | Per-rule stable identifiers + decision attribution | Static-check, Conformance-test | ✓ |
| `[FM-PGE-0005]` | Double-guardrail enforcement | Conformance-test | ✓ |
| `[FM-PGE-0006]` | No vendor-mediated bypass | Inspection |  |
| `[FM-PGE-0007]` | Hook integration | Conformance-test | ✓ |
| `[FM-PGE-0008]` | Audit emission per decision | Conformance-test | ✓ |
| `[FM-PGE-0009]` | Catastrophic-class enforcement | Conformance-test | ✓ |
| `[FM-PGE-0010]` | Platform enforcement floor | Conformance-test | ✓ |
| `[FM-PGE-0011]` | Divergence-event emission | Conformance-test | ✓ |
| `[FM-PGE-0012]` | Policy overlay consumption | Conformance-test | ✓ |
| `[FM-PGE-0013]` | Fail-strict on policy-engine unavailability | Conformance-test | ✓ |
| `[FM-PGE-0014]` | Telemetry emission | Conformance-test | ✓ |
| `[FM-PGE-0015]` | Quorum verifier — named PGE sub-component | Conformance-test | ✓ |
| `[FM-ACT-0001]` | Append-only event store | Conformance-test | ✓ |
| `[FM-ACT-0002]` | Unidirectional cognitive-event emission | Inspection |  |
| `[FM-ACT-0003]` | Session-granular attribution | Conformance-test | ✓ |
| `[FM-ACT-0004]` | Event-type taxonomy | Static-check |  |
| `[FM-ACT-0005]` | Per-session cryptographic chaining | Static-check, Conformance-test | ✓ |
| `[FM-ACT-0006]` | Hash algorithm policy | Inspection |  |
| `[FM-ACT-0007]` | Three-consumer-class access pattern support | Conformance-test | ✓ |
| `[FM-ACT-0008]` | Detect Layer (transitional clause) | Conformance-test | ✓ |
| `[FM-ACT-0009]` | Fail-strict on ACT unavailability | Conformance-test | ✓ |
| `[FM-ACT-0010]` | Cold-storage tier (deferred) | Inspection |  |
| `[FM-ACT-0011]` | Retention controls per regulatory regime | Static-check, Conformance-test | ✓ |
| `[FM-ACT-0012]` | ACT's own telemetry emission | Conformance-test | ✓ |
| `[FM-AKB-0001]` | Two-tier delivery | Conformance-test | ✓ |
| `[FM-AKB-0002]` | Tier-0 size cap (hard) | Static-check, Conformance-test | ✓ |
| `[FM-AKB-0003]` | Tier-0 source provenance | Conformance-test | ✓ |
| `[FM-AKB-0004]` | Deterministic pre-filter before vector similarity | Conformance-test | ✓ |
| `[FM-AKB-0005]` | Role projection at retrieval | Conformance-test | ✓ |
| `[FM-AKB-0006]` | Self-review exemption | Conformance-test | ✓ |
| `[FM-AKB-0007]` | Cross-role per-document cap | Conformance-test | ✓ |
| `[FM-AKB-0008]` | Stratified promotion gates | Conformance-test | ✓ |
| `[FM-AKB-0009]` | Bootstrap pre-write gate | Conformance-test | ✓ |
| `[FM-AKB-0010]` | Hook trigger domains | Conformance-test | ✓ |
| `[FM-AKB-0011]` | Fail-open on AKB unavailability with status | Conformance-test | ✓ |
| `[FM-AKB-0012]` | AIRs as Tier-1 corpus; security AIRs excluded | Conformance-test | ✓ |
| `[FM-AKB-0013]` | Audit emission via ACT | Conformance-test | ✓ |
| `[FM-AKB-0014]` | AKB telemetry emission | Conformance-test | ✓ |
| `[FM-DPG-0001]` | Three architecturally distinct components | Inspection |  |
| `[FM-DPG-0002]` | Five ephemeral-isolation properties (non-negotiable) | Conformance-test | ✓ |
| `[FM-DPG-0003]` | Single attested return channel | Conformance-test | ✓ |
| `[FM-DPG-0004]` | Four mandatory validation gates | Conformance-test | ✓ |
| `[FM-DPG-0005]` | PGE double-guardrail — Gate-2 enforcement | Conformance-test | ✓ |
| `[FM-DPG-0006]` | DPG runner identity | Conformance-test | ✓ |
| `[FM-DPG-0007]` | Worker-pool dispatch | Conformance-test | ✓ |
| `[FM-DPG-0008]` | Substrate substitutability via Exit Test | Conformance-test | ✓ |
| `[FM-DPG-0009]` | Registry-bound executable validation | Conformance-test | ✓ |
| `[FM-DPG-0010]` | Deterministic execution with declared determinism level | Conformance-test | ✓ |
| `[FM-DPG-0011]` | Reconciliation sweep for lost completions | Conformance-test | ✓ |
| `[FM-DPG-0012]` | Audit emission via ACT | Conformance-test | ✓ |
| `[FM-DPG-0013]` | Subagent-worktree precursor (transitional clause) | Conformance-test | ✓ |
| `[FM-DPG-0014]` | DPG telemetry emission | Conformance-test | ✓ |
| `[FM-CRB-0001]` | Three architecturally distinct components | Inspection |  |
| `[FM-CRB-0002]` | Workload classification taxonomy (bounded) | Conformance-test | ✓ |
| `[FM-CRB-0003]` | Dispatch policy contract | Conformance-test | ✓ |
| `[FM-CRB-0004]` | Hardware topology model | Static-check, Conformance-test | ✓ |
| `[FM-CRB-0005]` | CRB broker identity | Conformance-test | ✓ |
| `[FM-CRB-0006]` | Reasoner archetype — no worker-pool claim seam | Inspection, Conformance-test | ✓ |
| `[FM-CRB-0007]` | Clean seam — no isolation, no validation, no content policy | Inspection |  |
| `[FM-CRB-0008]` | Substrate substitutability via Exit Test | Conformance-test | ✓ |
| `[FM-CRB-0009]` | DPG seam — isolation-tier as eligibility input | Conformance-test | ✓ |
| `[FM-CRB-0010]` | Operational-state transitional clause | Conformance-test | ✓ |
| `[FM-CRB-0011]` | Convention-codification fidelity | Conformance-test | ✓ |
| `[FM-CRB-0012]` | Audit emission via ACT | Conformance-test | ✓ |
| `[FM-CRB-0013]` | CRB telemetry emission | Conformance-test | ✓ |
| `[FM-MCC-0001]` | Pluggable host-frame model | Inspection, Conformance-test | ✓ |
| `[FM-MCC-0002]` | Single endpoint | Conformance-test | ✓ |
| `[FM-MCC-0003]` | IAM auth hook on every call | Conformance-test | ✓ |
| `[FM-MCC-0004]` | Centralized substrate handles | Inspection, Conformance-test | ✓ |
| `[FM-MCC-0005]` | IAM-first load order | Conformance-test | ✓ |
| `[FM-MCC-0006]` | Plugin contract (minimum-viable surface) | Conformance-test | ✓ |
| `[FM-MCC-0007]` | Operator surface — web admin UI | Inspection, Conformance-test | ✓ |
| `[FM-MCC-0008]` | CLI-first / UI-second discipline | Conformance-test | ✓ |
| `[FM-MCC-0009]` | Agent-out-of-secret-path enforcement at frame | Conformance-test | ✓ |
| `[FM-MCC-0010]` | Judge-gate hook (frame-level) | Conformance-test | ✓ |
| `[FM-MCC-0011]` | Eight pillars; MCC is the host | Inspection |  |
| `[FM-MCC-0012]` | Operational-state transitional clause | Conformance-test | ✓ |
| `[FM-MCC-0013]` | Audit emission via ACT | Conformance-test | ✓ |
| `[FM-MCC-0014]` | MCC telemetry emission | Conformance-test | ✓ |
| `[FM-PCS-0001]` | Cardinal rule — strict superset of vendor plugins | Conformance-test | ✓ |
| `[FM-PCS-0002]` | Plugin on-disk structure | Static-check, Conformance-test | ✓ |
| `[FM-PCS-0003]` | Executable artifact classes | Inspection, Static-check |  |
| `[FM-PCS-0004]` | Skill spec — stateless capability declaration | Static-check, Conformance-test | ✓ |
| `[FM-PCS-0005]` | Runbook spec — substrate-aware operational primitives | Conformance-test | ✓ |
| `[FM-PCS-0006]` | Workflow spec — composed, parameterized, lifecycle-bound | Static-check, Conformance-test | ✓ |
| `[FM-PCS-0007]` | Per-artifact metadata + `policy:` block | Static-check, Conformance-test | ✓ |
| `[FM-PCS-0008]` | Tiered validation harness | Conformance-test | ✓ |
| `[FM-PCS-0009]` | Registration gate | Conformance-test | ✓ |
| `[FM-PCS-0010]` | Pre-execution gate | Conformance-test | ✓ |
| `[FM-PCS-0011]` | Pre-promotion gate | Conformance-test | ✓ |
| `[FM-PCS-0012]` | Plugin lifecycle states | Conformance-test | ✓ |
| `[FM-PCS-0013]` | Registry contract — mesh-internal, BOM-pinned | Conformance-test | ✓ |
| `[FM-PCS-0014]` | Namespace + prefix reservation | Conformance-test | ✓ |
| `[FM-PCS-0015]` | PCS-Daemon — runs the action layer | Conformance-test | ✓ |
| `[FM-PCS-0016]` | Operational-state transitional clause | Conformance-test | ✓ |
| `[FM-PCS-0017]` | Audit emission via ACT | Conformance-test | ✓ |
| `[FM-PCS-0018]` | PCS telemetry emission | Conformance-test | ✓ |
| `[FM-PKG-0001]` | Pillar-distribution artifact class + frame-compat | Inspection, Conformance-test | ✓ |
| `[FM-PKG-0002]` | Build-provenance attestation + artifact-signing root | Conformance-test | ✓ |
| `[FM-PKG-0003]` | Mesh-internal distribution + ingress trust-conversion | Conformance-test | ✓ |
| `[FM-PKG-0004]` | Supply-chain operation authorization | Conformance-test | ✓ |
| `[FM-PKG-0005]` | Artifact lifecycle + quarantine | Conformance-test | ✓ |
| `[FM-PKG-0006]` | BOM pinning, staged activation, eligibility-checked rollback | Conformance-test | ✓ |
| `[FM-PKG-0007]` | Standalone installability vs MCC composition | Conformance-test | ✓ |
| `[FM-PKG-0008]` | Language neutrality | Conformance-test | ✓ |
| `[FM-PKG-0009]` | Artifact-signing-root trust-bootstrap ceremony | Conformance-test | ✓ |

