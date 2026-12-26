# Circadian HMS implementation plan

## Current checkpoint — 26 December 2026: proc-anchor probe blocked before execution

The first remaining probe step received a coordinator source review. Two fail-closed issues were corrected in the ignored local test artifact: preview inspection is now inside the fixed-error boundary, and service state is parsed exactly instead of substring-matched. Local SHA256: `322c7c0f5f91889a0afdf704d7a4875e896a4cce5634e9b44602f08e3fee6896`. Python 3.12 syntax parsing passed for all three literal source layers. The probe plan still requires an independent exact-source review before execution.

The only remote attempt stopped at SSH authentication (`Permission denied (publickey)`); no remote command or probe executed. No application tests, host changes or deployment occurred. Current authenticated usage was 78% on the 300-minute window and 86% on the weekly window. Next gates are independent source review, owner-authorized SSH access, then one bounded synthetic run. The result cannot establish a production launcher or ingestion feature.

## Fresh weekly safeguard stop — 18 December 2026

Authenticated usage at this check exposes rateLimitsByLimitId.codex.primary: windowDurationMins=10080, usedPercent=97, remaining=3%; no 300-minute window was returned. Checkpoint_at_utc=2026-12-18T06:08:56Z; resume_not_before_utc=2026-12-18T11:38:56Z (18 December 5:08:56 PM IST). This is the project weekly safeguard, not a measured five-hour reserve. Weekly quota was verified above 10% on 17 December (76% remaining), so this is a fresh stop. Preserve all earlier stops and the unresolved 18 November five-hour visibility hold. Repeated low readings must not extend this deadline. Resume only after the deadline with all applicable windows above 10% and five-hour visibility restored or explicitly revised by the owner; weekly recovery may take longer.

No implementation, source review, delegation, application test, VPS access or deployment started. Entry 0bb8ed412847d4b077dcc5666b1b6ada34b86e34 was clean. Only HMS.md, plan.md, docs/implementation/ledger.md and docs/operations/USAGE-CHECKPOINT.md change for this minimal save. Documentation/API/link, whitespace and staged credential checks are publication verification only; application acceptance and CI are not newly verified. No reset credits, account/model bypass, new team or owned test/deploy process.

Next after all gates: final exact-source review of the saved ignored .local/proc_anchor_probe_20261118.py against document-ingestion-proc-anchor-probe-plan.md, then the bounded test-only experiment. The probe remains syntax-only and unexecuted. Last full app proof remains e7ab28f on 13 November, with narrow preservation comparison on 18 November; no fresh live attestation. Completed checker/S0/S1/B3 deliveries are not repeated. Documentation-only publication does not restart the app. Update the same heartbeat for 330-minute checks; no duplicate automation.

## Fresh weekly safeguard stop —4 December2026

Authenticated checkpoint2026-12-04T11:34:09UTC: rateLimitsByLimitId.codex.primary duration10080 used98%, remaining2%; secondarynull and no300minute window. Weekly safeguard triggers the project any-applicable-window rule, not a measured fivehour reserve. Prior21November stop and18November visibility hold remain historical. Weekly readings had recovered above10% between stops; this is a fresh low reading, not extension of an active cooldown. No new implementation/review/assignment/application test/VPS access/deployment began; minimal save only. No resetcredit/account/model-bypass tool called or attribution of shared account usage.

Earliest resume2026-12-04T17:04:09UTC (4December10:34:09PM IST), then only all applicable windows available above10% AND fivehour visibility resolved or explicit owner preference change. Weekly recovery may take longer. Repeated low readings must not extend this deadline. Same heartbeat rescheduled330minutes; no duplicate automation or app restart.

Entry19aafb0dcefa46a3d53a268a605fbb43c246439a tree clean. Only HMS.md/plan.md/ledger/USAGE changed; documentation/API/link/whitespace/privatecredential publication checks are verification scope, not application acceptance. Existing CI remains unchecked this turn. Saved probe remains syntax-only/unexecuted/finalsource-review pending at .local/proc_anchor_probe_20261118.py; after all gates first review exact source against document-ingestion-proc-anchor-probe-plan.md, then bounded experiment. No new source/runtime feature, host change or live proof. Existing e7 app and completed checker delivery are not repeated. No owned test/deploy process or new team launched.


## Fresh weekly safeguard stop —21 November2026

Authenticated checkpoint2026-11-21T01:06:24UTC: rateLimitsByLimitId.codex.primary duration10080 used95%, remaining5%; secondarynull and no300minute window. Weekly safeguard triggers the project any-applicable-window rule; this is not a measured fivehour-reserve trigger. No implementation/review/assignment/application test/VPS access/deployment started. Prior18November usage-visibility hold and all historical stops remain; no resetcredit/account/model-bypass tool called or attribution of shared account usage.

No new substantive work before2026-11-21T06:36:24UTC (21November12:06:24PM IST), then only all applicable windows available above10% AND the existing fivehour visibility requirement resolved or explicitly revised by owner. Weekly recovery may take longer. Repeatedlowreadings do not extend this deadline. Minimal documentation save/verification/publication only; no app restart or release change.

Entry9d1d71b37311d729b643c7c9899d9ac161ccbdfc tree clean; prior docCI remains unchecked this turn. Completed checker/private-tool delivery and e7 app source are not repeated. Saved probe .local/proc_anchor_probe_20261118.py remains syntax-only and unexecuted, finalsource review pending. Next after gates: exactsource review against document-ingestion-proc-anchor-probe-plan.md, then bounded isolated experiment, followed by unresolved proc/nsfs/syscall/credential/unit/ControlSQL production design gates. HMS/plan/ledger/USAGE are the only changed files in this stop; no new application verification claimed. Existing source remains recoverable, no new owned process/team launched.


## Save proc-anchor probe at usage-visibility hold —18 November2026

Reviewed observation-design768cf0b076e607cbac2d5a21281fd49cc0ed99d5 was pushed and remote fullSHAexactverified. Narrow test-only probe plan accepted by independent scope/security review; ignored local synthetic source saved and allthree literal source layers syntax compiled only. Final exactsource review is PENDING after preview-preservation amendment; reviewer pending_init was interrupted when visibility hold applied. No executable application test or VPS access/run/deployment occurred. Last full application sourcee7ab28f remains unchanged; do not infer runtime/ingestion acceptance.

At2026-11-18T15:27:14UTC checkpoint, two consecutive authenticated usage results expose primaryduration10080 used0 and secondarynull, with no300minute window. The last visible300minute reading was80%remaining/weekly12%; it is historical, not a currentfivehour guarantee. Fivehour reserve cannot be verified, so substantial phases are held pending restored visibility or explicit owner preference revision. This is NOT a fresh<=10stop and creates no330minute cooldown. No resetcredit/account/model-bypass tool called; no attribution of account-wide service/window changes.

Next: resolve usage visibility, fresh exactsource review of saved probe, then actual bounded test-only drop/exec/FD4/fork/CLOEXEC experiment under reviewed scope; no host mounts/users/packages/DB/config changes. Production syscall/namespace/credential/unit/Control agreement and leaf freeze still pending. All agents stopped/completed; no active owned test/deploy process. [Probe plan](docs/implementation/document-ingestion-proc-anchor-probe-plan.md) and [checkpoint](docs/operations/document-proc-anchor-probe-checkpoint-2026-11-18.json) preserve changedfiles/actualverification/remaining steps. Doc-only publication does not restart unchanged app.


## AVCTL kernel-observation boundary candidate —18 November2026 afternoon

Scheduled13:36UTC continuation authenticated rolling300minute100%/weekly10080minute15% remaining; bounded87%/13%. Saved cooldown elapsed, no waiver/reset-credit/account/model-bypass tool called. Entryb02bf296ed1ad4dd76ed46e8053e962466659c94 exactCI44260998773 completedSUCCESS observed; logs/jobs not decoded. Checker/code delivery is complete and was not repeated.

Independent security/scenario reviews selected a consumed root-to-post-drop startup path instead of another unused facts helper. New proc-anchor DRAFT proposes exact own-task FD4 beside sealed FD3, direct own-process checks, constrained ordinary-file traversal and a separately constrained namespace magic-link exception. It explicitly records changing proc task ownership, missing boot_id under a task directory, child fork/exec custody, AVCTL-only current projection scope and the absence of atomic observations/OS or DB authority. Scoped independent security/scenario review incorporated root/runtime descriptor baselines, all temporary-handle cleanup and same-native-thread confinement; no blocking DRAFT contradiction remains. Related launch/OS drafts link the amendment; earlier one-FD/path assumptions are not silently treated as replaced or implemented.

No production leaf frozen, app/source/API/schema/dependency/role/unit/host configuration changed, executable test run or VPS access/deployment occurred. No full live attestation this phase; applicatione7ab28f/core0009/metadataFalse remains last verified13November, with only service/symlink preservation comparison18November morning. Exact syscall/ABI/read bounds, secure proc/ns acquisition, boot-lifetime review, consumed launcher image/credential/unit/child custody and typedControlSQL agreement remain before RED/code. Full ingestion/browser/staff/clinical/finance/MCP/dataops/hospital release remains unfinished. [Observation candidate](docs/implementation/document-ingestion-proc-anchor-contract.md) records concrete scenario/threat/acceptance gates. Documentation-only changes do not restart unchanged app.


## Documentation checker delivery verified —18 November2026

Source2cb316db9f7d0e42e74773284357df325b9c315a is pushed/remoteSHA verified. Exact CI44259948825 all three jobs SUCCESS, decoded40root tests/0skip5.170s,38edge0.163s,2076PGpass/7SQLite-onlyskips/4warnings/1218subtests178.66s/check0/no drift,132frontendtests/typecheck/build112ms plus schema/Compose/docs. Earlier Windows40methods39pass1FIFOskip remains historical; actual Linux now exercises FIFO and ancestor-symlink regressions without skips.

Reviewed private tool delivered at2026-11-18T07:38:52.309121UTC to /opt/hms/validation/profile-data-check-20261117-2cb316db9f7d. Five exact committed Git-blob files/hashmanifest passed; existing Python3.12.3/jsonschema4.10.3 ran21tests/0skip and exact CLI71/55structural,71/63semantic,5/5wire,authority0. No package installation. Archive same-byte hash/parse and owned-process timeout cleanup were independently reviewed; no timeout fault was triggered. Package removed after success, private tool/evidence retained.

Application remains /opt/hms/releases/preview-20261113-e7ab28f: current symlink, active service PID906629 and start timestamp identical before/after. Runtime diff against e7 is empty for backend/frontend/hostinger/edge. This is a developer-tool delivery, not a hospital app release or new ingestion capability. No app restart/database/schema/key/policy/auth/flag/group/role change, supported live document invocation or other-app mutation. Service comparison is not full fresh HTTP/security/browser acceptance. Last full application proof remains13November; no documentation-only restart.

Checker slice complete; do not repeat it or S0/S1/B3/bootstrap/rollout. Next incomplete is actual privileged OS/procfs/nsfs/namespace/child/credential/unit enforcement and typedControlSQL/schema/migration/native/API agreement under the unfrozen ingestion parent; freeze an independently reviewed exact runtime leaf before RED/code. Browser/staff/phone/clinical/finance/MCP/dataops/fullhospital release remain open. Bounded authenticated quota at07:40UTC rolling300minute35%/weekly10080minute20% remaining, no new cooldown/waiver/reset-credit/account/model-bypass tool called. All specialists finished; no owned test/deploy process remains.

Evidence: [private-tool delivery and decoded CI](docs/operations/document-profile-checker-delivery-evidence-2026-11-18.json). Documentation publication verification/remoteSHA is recorded separately; new doc-only CI must not be assumed successful.


## Canonical/semantic documentation checker implemented —18 November2026

Scheduled resume after saved17November18:25:14UTC deadline authenticated rolling300minute92%/weekly10080minute29% remaining; bounded07:33:02UTC55%/23%. No waiver/reset-credit/account/model-bypass tool called. Entry0aa05a2 CI44088020763 failed as expected for tests-only missingmodule; it was never a release candidate. Sourceapp stillunchanged.

Implemented scripts/check_ingestion_profile_data.py as a consumed repository/CI developer gate, with explicit workflow step and existing jsonschema4.26.0 checks dependency pin. It enforces bounded canonical ASCII bytes/duplicates/floats/nonfinite/negativezero, closed local-only reference evaluation, role UID/GID/group semantics, exact ProjectAvctl sourcehash/wholeprojection equality and launch-data copies. Fixed input reads reject ancestor/leaf symlinks/nonregulars before bounded nofollow/nonblock reads; closed generic reports disclose no fixture IDs/paths/values. No authority object/currentControl/OS authentication or runtime loader is supplied.

TDD completed from the prior literal missing-module RED: implementer19testsGREEN9.450s, then independent review added two concrete filesystem regressions. Root full scripts/tests run40methods27.137s,39passed/1WindowsFIFOskip; CLI reports71structuralcases/55rejects,71semanticcases/63rejects,5wireexamples/5rejects,authority_checks0. Actual Windows leaf+outside-ancestor symlink cases passed. FIFO must still execute on Linux. Fresh independent source/security/test reviews found no Important defect. Documentation/API and whitespace checks passed. No backend/frontend/hostinger/edge runtime diff against e7; no unrelated backend/frontend rerun. ExactpushCI and reviewed privateVPS tool delivery are pending and must not be inferred from localGREEN.

This is developer tooling only: no hospital page/API/MCP/job capability, database/schema/key/network/policy/role/group/profile/service change or application restart. Planned delivery is only committed tool/schema/syntheticfixture files to a new root-private HMSvalidation directory, with actual Linux/jsonschema4.10.3 compatibility/FIFO tests and beforeafter e7symlink/service comparison. No packages are installed to force validation. Runtime ingestion/OS/SQL/clinical/browser/staff/phone/finance/MCP/dataops release gates remain open; existing restricted synthetic application source stays e7ab28f.

[Tool scope and remaining delivery gates](docs/implementation/document-ingestion-data-checker-plan.md).


## Document-checker tests-only WIP and rolling stop —17 November2026

Scheduled12:43UTC continuation authenticated rolling300minute48%/weekly10080minute54% after saved07:31:38UTC deadline elapsed. No waiver/reset-credit/account/model-bypass tool called. Entry9af0840 exactCI44000083528 completedSUCCESS observed; logs/jobs not decoded. Prior historical stops remain intact.

The next bounded plan selects an actual repository/CI developer checker for canonical profile bytes and semantic bundle equality, not another unused runtime facts helper. Independent pre-code scenario/threat/test review required no external/dynamic schema references, symlink/escape/nonregular fixed-input rejection before reads, bounded inputs and closed generic status/count output. Focused tests independently rederive Q/L after P changes to avoid false stalehash-only failures. Plan specifies existing local/CI4.26 versus server4.10.3 compatible-subset verification with no dependency install to force success.

Saved tests-only WIP: scripts/tests/test_ingestion_profile_data.py has19AST-confirmed test methods; catalogue71cases now has semantic_valid8true/63false plus5wire examples. LiteralRED ran `.local/checks-venv/Scripts/python.exe -m unittest discover -s scripts/tests -p test_ingestion_profile_data.py -v`: ONE loader error ModuleNotFoundError for absentcheck_ingestion_profile_data, not19executed test failures. Implementation/CIstep/dependency pin are NOTwritten, noGREEN/review/sourceCI/tooldeploy acceptance. Tests-author interrupted at threshold after saving; all other agents completed. Do NOTdeploy this WIP; newCI expectedRED until implementation.

Fresh stop2026-11-17T12:55:14UTC rolling7%(used93)/weekly47%(used53); earliestresume2026-11-17T18:25:14UTC (17November11:55:14PM IST), then all applicable windows available above10%. No new implementation/review/assignment/test/deployment after threshold; minimal safecheckpoint only. Repeatedlowreadings neverextenddeadline. Next resume review savedtests/fixture contract, implement minimal checker under frozen tooling scope, focusedGREEN/fullrootchecks/freshreview/exactpushCI, then reviewed private HMS-tool deployment/live-preservation/MD. RootaloneGitVPS.

Readonly VPSpreflight saw currente7 symlink and previewserviceactive; corrected stdin versionprobe observed systemPython jsonschema4.10.3, privatevalidationvenvhasnone. Initial inline Python versioncommand failed quoting (no mutation), corrected without install. No live app/source/schema/config/key/policy/auth/group/role/package change, database or supported document call or deployment. Only new developer-tool plan/tests exist; existing e7 application remains unchanged, no full live/security/other-app attestation. Parent ingestion/OS/SQL/API/clinical gates stillopen. Historic structural artifact GREEN evidence is for prior9af snapshot; added semantic expectations are WIP, not new passing application tests.

[Frozen tooling scope and pending gates](docs/implementation/document-ingestion-data-checker-plan.md).


## Fresh rolling reserve stop —17 November2026

Authenticated rolling300minute remaining8%(used92), weekly10080minute71%(used29) triggers STOP at2026-11-17T02:01:38UTC. No new work/review/delegation/application tests/deployment; minimal safe publication only. Earliest resume2026-11-17T07:31:38UTC (17November1:01:38PM IST), then all applicable windows available above10%. Earlier scheduled resume predates this fresh stop; preserve every historical stop, no deadline extension on repeated low readings, no reset-credit/account/model-bypass tool called.

All specialists completed; no active test/deploy/VPS process. The bounded DOCstructural artifact checks and independent review finished before this stop:71cases(55expectedrejections,9schema-limitpositives)+5raw-wire information-loss examples GREEN0.0999s, application tests0. Schema/fixtures are documentation data, not an app consumer/parser, profile/provisioning or capability. Publication/doc gates and remoteSHA must be truthfully recorded; new CI remains pending verification. Next incomplete is canonical/semantic equality enforcement and real OS/procfs/nsfs/child/credential/unit plus typedControlSQL/schema/migration/API/native agreement before production leaf freeze/RED/code. Do not repeat completed S0/S1/B3 or these unchanged fixtures without a new finding. Last full live proof e7ab28f13November remains unchanged/unattested this turn. No docs-only app restart or WIP deployment.


## Executable profile contract-data checks —17 November2026

Scheduled resume after the saved16November00:41:53UTC deadline authenticated rolling300minute85%/weekly10080minute83% remaining. No waiver or reset-credit/account/model-bypass tool was called; account-wide usage/credit changes are not attributed. Entry028c34b CI43751142254 and a668eac CI43721361429 completedSUCCESS observed; logs/jobs not decoded. Entry tree was clean.

The bounded documentation-data slice now has a reviewed exact6-key root profile and8-key AVCTL-only projection contract, deterministic ProjectAvctl(P,B) whole-byte derivation and the existing14-key launch shape. A local-only Draft2020-12 schema bundle and synthetic fixture catalogue make structural constraints executable without adding a parser/helper or app consumer. Other-role projections/child launch and the parent remain DRAFT. Schema acceptance is never authority.

Literal RED: existing checksPython3.13.5/jsonschema4.26.0 loaded/applied71prepared fixture cases before failing only the missing schema artifact. GREEN after schema:71cases,55expected structural rejections,9schema-limit positives and5additional raw-wire information-loss examples;0failures,0.0999s; application tests0. The five raw examples show ordinary json.loads acceptance after information loss, NOT canonical-wire enforcement. Independent design/scenario/threat/test and final artifact reviews found no remaining Important defect; coverage is representative, not exhaustive. No package install, VPS access, actual OS/permission/namespace/SQL/scanner test, source/model/API/service/key/role/flag change or deployment occurred.

Documentation schema/fixtures are not imported by the app and do not change50HTTP operations or preview source. Last full live proof remains13Novembere7ab28f/core0009/metadataFalse; no fresh host attestation. Next is semantic/canonical profile enforcement plus actual OS/procfs/nsfs/child/credential/unit and typedControlSQL/schema/migration/API/native/runtime gates before an independently frozen production leaf. Do not add another unused facts helper. Living docs/public fixture artifacts preserve the actual result; documentation-only publication does not restart the app.

References: [bounded data contract](docs/implementation/document-ingestion-profile-data-contract.md), [shape execution plan](docs/implementation/document-ingestion-profile-shape-plan.md), [structural schema](docs/implementation/schemas/ingestion-profile-data-v1.schema.json), [synthetic fixtures](docs/implementation/fixtures/ingestion-profile-data-v1.json).


## Weekly-window safeguard stop —16 November2026 IST

At2026-11-15T19:11:53UTC authenticated rolling300minute used57%/remaining43%, weekly10080minute used97%/remaining3%. The project any-applicable-window safeguard blocks continuation; the rolling five-hour reserve is NOT the trigger. No implementation, review, delegation, application test, VPS access or deployment began. Minimal safe checkpoint/publication only. Earliest resume2026-11-16T00:41:53UTC (16November06:11:53AM IST), then only all applicable windows available above10%; weekly recovery may take longer. Preserve all historical stops; repeated low readings do not extend this deadline. No reset-credit/account/model-bypass tool called; no attribution of account-wide usage changes.

Entrya668eac3151e90e4ba858960645e6381a977aa58 was clean and previously remote-verified; its CI remains unchecked this turn. No new source changes or active delegated/test/deploy operation. Existing OS profile/14-key launch/projection contracts remain DRAFT, with exact profile/projection schemas, kernel namespace/procfs/child enforcement, typed Control SQL/roles/migration and whole API/native/runtime agreement pending before leaf freeze/RED/code. Do not repeat S0/S1/B3 or deploy drafts. Last full preview proof remains13Novembere7ab28f/core0009/metadataFalse; no fresh host attestation. Documentation-only checkpoint does not restart unchanged app. Publication verification is limited to documentation/API links, whitespace and staged private-credential checks, not application acceptance.


## OS access profile and namespace review —15 November2026

Scheduled continuation authenticated rolling300minute100%/weekly10080minute27% remaining; bounded13:51:16UTC59%/21%. No threshold stop, cooldown waiver, reset-credit/account/model-bypass tool called. Entryb941fb4 exactCI43693336419 run/allthreejobsSUCCESS observed, logs not decoded. All three specialists completed. No VPS access, source/runtime/model/API/schema/role/package/service/group/key/flag change, executable test or redeployment occurred in this batch.

The DRAFT OS access profile now enumerates exact role-specific private IPC/object/signature groups, numeric allocation through future collision-checked root installation, UID-private credential leaves, guard ownership and non-group-writable socket directories. Launcher clears inherited groups then installs the exact approved whitelist. Runtime receives a readable metadata-only own-service projection bound to the manifest; it never reopens the root0600 profile. Raw profile/projection hashes and relative image closure bind without a self-hash cycle.

Independent review found and corrected three material design gaps: guard-only/empty-group wording versus four supervisor groups; root-only profile versus runtime context checks; and missing USER-namespace proof behind namespace-relative UID0 metadata. The launch record candidate now has14 closed canonical ASCII JSON keys, explicit user/pid/mnt/cgroup namespace inode map, fixed FD3, exact sealed-root/O_RDONLY metadata and bounded reads. Host user/PID/cgroup+boot anchors are profile-bound; private mount identity is dynamically root-captured. Reboot requires manual closed-maintenance profile/manifest refresh, never automatic adoption. Scoped rereview found no further Important contradiction in those fixes. This is design review, not executable namespace/authentication evidence.

No new helper or user capability is introduced. Existing synthetic probes never tested this14-key parser, real service groups, namespace attacks or live Control agreement. Exact Linux/procfs/nsfs/child/credential/unit enforcement, canonical profile/projection schema, typed Control SQL/schema/roles/migration and complete API/native/runtime agreement remain freeze gates before production code. S0/S1/B3 delivery and lastfullyverified13Novembere7ab28f/core0009/metadataFalse are unchanged; no fresh service/release attestation today. Full hospital/browser/staff/clinical/finance/MCP/dataops release remains unfinished.

References: [OS access profile](docs/implementation/document-ingestion-os-access-profile.md), [launch format and trust boundary](docs/implementation/document-ingestion-launch-proof-draft.md).


## Scanner lifecycle and same-PID launch design —15 November2026

Scheduled continuation authenticated rolling300minute100%/weekly10080minute41% remaining. Bounded08:10:18UTC31%/30%; no fresh usage stop, waiver, reset-credit/account/model-bypass tool called. Entry46547ab exactCI43643748472 run and all three jobs SUCCESS observed; logs not decoded. All specialists finished, no owned test/deploy process remains.

Independent scenario/threat reviews refined the existing DRAFT contracts: new scanner registration uses retained-state predecessor CAS/server UUID/current-operation status without another history table; normal readiness renewal rotates only with scans=0 under the common Control lock, while safety invalidation may fence busy work without releasing capacity. Claims preserve original attempt time and require attempt_end strictly before readiness expiry after final lock waits. Bounded Control field/privilege candidates now include publication operation/fingerprint/current-status reconciliation; exact SQL/role/migration and production acceptance remain unfrozen. The previous startup/renewal ambiguities have concrete candidate resolutions, not passing executable concurrency evidence.

The launch candidate is simplified to one fixed root wrapper that commits its own expected instance, drops privileges and execs the supervisor in the same PID. No custom fork/SCM handshake or permanent root helper is selected. Restart=no/no automatic boot registration, immutable root code/import closure, private credential closure, failed-exec/unknownACK handling, cgroup escape prevention and fixed runtime UID/GID/IPC mapping remain explicit acceptance gates. Parent ingestion is still DRAFT; no new leaf/production capability is frozen.

A pre-reviewed synthetic root-owned descriptor/drop/exec probe ran once at08:01:40UTC via isolated systemPython3.12.3/server timeout. Six child groups plus parent exact-child reaping passed, exit0: real/effective/saved IDs65534 and four capability setszero; root-owned O_RDONLY/seals survive exec; PID/start/boot match; no root regain; sealed unprivileged copy cannot acquire rootowner. Selected descriptor deliberately remains inheritable after this probe's handoff; no future-child custody, cgroup/real app/SQL/PIDreuse/reboot/production launch claim. Preview service active afterwards; no persistent file/user/group/unit/config/key/DB/runtime change or restart. No supported live document calls, app test rerun or full live/other-app release attestation. Root-owned system interpreter was stat0755/version3.12.3 checked, no package install.

Next: exact launch-record grammar/cgroup/UID-GID-privateIPC profile and Control SQL/schema/ownership leaf review, whole native/runtime/API alignment before literal RED/code. S0/S1/B3 remain delivered; runtime last fully verifiede7ab28f/core0009/metadataFalse from13November unchanged by this work. Security/UI/browser/staff/phone/clinical/finance/MCP/dataops/fullhospital release gates remain open. Documentation checks/whitespace/staged-credential comparison are publication checks only, not application acceptance.

References: [launch candidate](docs/implementation/document-ingestion-launch-proof-draft.md), [generation mapping](docs/implementation/document-ingestion-generation-map.md), [publisher schema/privileges](docs/implementation/document-ingestion-publisher-db-boundary.md), [reviewed exec probe/result](docs/implementation/document-ingestion-launch-exec-probe-plan.md).


## Launch primitive feasibility and permission review —15 November2026 IST

Scheduled continuation authenticated rolling300minute44%/weekly10080minute47% remaining, later38/46,33/45 and25/44; no cooldown/waiver/reset-credit/account/model-bypass tool called. Entry3ad301f exactCI43614136679 completedSUCCESS observed (logs/jobs not decoded this check). Existing worktree was clean. Three independent specialist roles covered identity mapping, publisher SQL boundary and pre-execution probe safety.

New DRAFT candidates: generation-map proposes one expected supervisor launch instance (no redundant launch-generation UUID) and separate scanner_generation across Control/claim/attempt/IPC; publisher-db-boundary proposes a dedicated EXECUTE-only login and typed restricted functions. Neither SQL nor matching UUIDs proves OS/scanner evidence. Cross-review found scanner-registration-before-readiness bootstrap and renewal-versus-inflight exact-token semantics still blocking. The SQL candidate explicitly leaves protected schema/role ownership, receipt/status and actual function contracts open; existing app database-owner compromise is outside publisher-login isolation. Parent and all candidates remain UNFROZEN; no production code or migration authorised by these documents.

A reviewed test-only feasibility probe ran once via pinnedPython3.12.3 under server timeout30s/kill-after2s. All seven reported assertions passed: four memfd seals, EPERM write/truncate denial, CLOEXEC flags, self pidfd open, inherited bytes readable by distinct fork child, normal exact-child reaping/FD closure. This verifies primitive behavior and demonstrates descriptor possession is insufficient for process identity; no root provenance/actualexec/PIDreuse/cgroup cessation/PG/clinical acceptance. Read-only inventory observed Linux6.8.0-90/systemd255/cgroup2fs/currente7 symlink, preview service active before/after. No persistent remote file, DB, key, service/config/package/runtime mutation or app restart. Full release/other-app preservation was not re-attested. Evidence and plan are linked below; previous2076backend/132frontend tests were NOT rerun.

Next: freeze scanner-registration transition, renewal/claim timing policy and exact trusted launch handshake/DB role contracts, then reconcile whole schema/API/accounting/native/runtime design before the next leaf freeze/RED/code. S0/S1/B3 remain delivered; existing preview remains restricted synthetic/no ingestion capability. This documentation-only publication does not redeploy unchanged source.

References: [probe plan/result](docs/implementation/document-ingestion-launch-feasibility-plan.md), [generation map](docs/implementation/document-ingestion-generation-map.md), [publisher boundary](docs/implementation/document-ingestion-publisher-db-boundary.md).


## Scheduled continuation — 14 November 2026 evening

Saved08:10:57UTC rolling-stop deadline13:40:57UTC elapsed. Scheduled check authenticated rolling300minute97%/weekly10080minute69% remaining; bounded reading91%/68%. No waiver or reset-credit/account/model-bypass tool called. Historical stop records remain. Entry914bb3458eeb8d674eee31a50b02def3ff71a896 has exactCI43574639247 completedSUCCESS with contracts-and-docs/frontend/backend-postgres allSUCCESS; logs not decoded and no new application tests run.

Bounded next work is a DRAFT launch-provenance design, not another S1 implementation. The [new launch-proof candidate](docs/implementation/document-ingestion-launch-proof-draft.md) compares a root launch descriptor with Unix peer credentials, proposes the missing expected-instance tuple and records exact descriptor/process/DB-privilege gates. It remains DRAFT and does not authorise production code. Independent read-only review found missing expected-instance/installation Control fields, scanner-generation versus supervisor-lifetime ambiguity, and descriptor inheritance/same-UID/PID-reuse/unknown-ACK acceptance gates. No source, schema, API, OS service, dependency, setting or VPS change. Last verified live source remains13Novembere7ab28f; no fresh host attestation today.


## Rolling five-hour reserve checkpoint — 14 November 2026

Authenticated usage at the scheduled check: rolling300minute used95%, remaining5%; weekly10080minute used15%, remaining85%. The prior weekly stop deadline elapsed, but the rolling reserve now blocks continuation. Checkpoint2026-11-14T08:10:57Z; earliest resume2026-11-14T13:40:57Z (7:10:57PM IST), then only all applicable windows available above10%. No implementation, review, assignment, test or deployment started. Historical stops remain intact; this is a newly observed rolling-window trigger, not an extension of the former weekly stop. No reset credit/account/model-bypass tool was called by this agent; account-wide usage changes are not attributed.

Existing source e7ab28f remains last verified live on13November; no fresh VPS attestation today. S1 remains delivered and parent ingestion remains DRAFT. Next work is the exact OS launch proof/expected-instance/schema/API/accounting/native/runtime contract before another leaf freeze/RED/code. Documentation-only checkpoint does not restart the app. Prior publication bd9deb2 was remote-verified; its CI has not been checked this turn. Verification for this checkpoint is documentation/API links, whitespace and staged private-credential checks only; no application test claims.


> **For agentic workers:** REQUIRED SUB-SKILL: use Superpowers `executing-plans` or, when selected, `subagent-driven-development` task-by-task. Use `writing-plans`, `test-driven-development`, `systematic-debugging`, `verification-before-completion` and review skills as applicable. Apply UI/UX Pro Max to UI planning, implementation and review. Checklist status must reflect evidence, not intent.

**Goal:** Build a secure cloud HMS for the operating hospital, with connected Ayurveda/OPD/IPD/finance workflows, expandable branches/capacity, a master-admin control plane, controlled MCP and future call-center integration boundaries.

**Architecture:** API-first modular Django/DRF core with PostgreSQL, simple professional React/TypeScript staff frontend, protected files and bounded background workers. Every application capability has a versioned documented API; all clients/adapters share its authorised capability contracts and business services. Independent workload limits protect hospital operations from imports, reporting and integrations.

**Tech stack:** Python/Django/DRF; React/TypeScript/Vite; PostgreSQL; proposed Celery/RabbitMQ and Redis; private object storage. Supported compatible versions pinned before scaffolding. Hostinger existing VPS selected for restricted preview; identity/OAuth products not yet selected.

**Spec:** [HMS.md](HMS.md), [consolidated research](docs/research/HMS_CONSOLIDATED_RESEARCH_BASELINE.md), latest owner instructions.

## Fresh project weekly-window checkpoint —13 November2026

At2026-11-13T14:11:33UTC rolling300minute has19%remaining and weekly10080minute has10%. The rolling reserve is NOTtriggered; the project handoff's additional any-applicable-window<=10 safeguard triggers this STOP. No new implementation/review/assignment/deployment: minimal safe documentation/publication only. Earliestprojectresume2026-11-13T19:41:33UTC (14November01:11:33AM IST) ANDallapplicablewindowsavailable>10; weekly recovery may take longer. No reset-credit/account/modelbypass tool called, originalmorningstop/historyretained, no repeatedlow extension.

S1sourcee7 IS LIVE and verified; no WIProllout remains. Allspecialistsfinished, ownedhelpersremoved, no activetest/deployprocess. [Deliverycheckpoint](docs/operations/document-guard-record-delivery-checkpoint-2026-11-13.json) records nextwork/openlimits. Save/push/remoteSHA and sameheartbeat330min only; do not repeat S1 or redeploydoc-onlyupdates.

## S1 facts decoder verified and preview deployed —13 November2026

Restricted synthetic https://hms.praritsidana.com now runs e7ab28fdd9976c4e4491fa32f01538c726ec46f8 at `/opt/hms/releases/preview-20261113-e7ab28f`, switched2026-11-13T14:08:19.709910562UTC. All282canonicalGit files/two candidateworkers/old workersgone/core0009/actualmetadataFalse verified. ExactCI43393175625/allthreejobsSUCCESS decoded2076PG/7SQLite-onlyskips/4warnings/1218subtests156.49s,132frontend/typecheck/build121ms,19root38edge/schemaComposeDocs. Separate rootactualTLS PG17.11 full2076passed/7SQLite-onlyskips/7warnings/1218subtests228.29s/check0/no drift, four EXPLAIN properties retained. Warnings cover isolated maintenanceDB unavailability, deliberate settings overrides and JUnitpropertycompatibility; no live DB fallback. Existing checks-venv schema and docs/API map passed.

Canonical105filetestartifact was separate from282filecommittedrelease. Independent validation/helper review, fresh consistent34table/currentkey backuprestore, candidate18facts tests/ownerauth, separate disabledrealHTTP503 retainedcount1 and enabledsevenHTTPcalls/nonempty1intent2receipts7events, exact prior1976auth/read/logout compatibility allpassed. Same-instance owned cleanup/fresh18test proof gated preclose. HMS-only protected switch changed zero rows across34tables before intentional ownerauth. Live Basic/MFA/session/CSRF/CurrentUser/scopedreads/foreign denial/network/static/no304/private-spoof/logout and only documentHEAD/OPTIONS405 passed. NO supportedlive documentGETPOST/admission/business/guard/helper call, flag/policy/key/schema/grant/recovery/enrollment mutation.

Postchange backup/checksum/list/pristineTLS restore preserved all34tables/current factor key/password/recovery/operator/policy; helper/container/network removed and portsclosed. Fresh53otherNginxhashes/23existingcontainerIDs/HBA/env/keys/static/venv preserved. Windows observed maintenance503 then Basic401/shell200/no304/private404 underforgedheaders/origin+helperportsclosed and fiveothersites200 (reachabilityonly). [Measured evidence](docs/operations/document-guard-record-preview-evidence-2026-11-13.json) records exactCI/rootPG/clone/live/postrestore/limitations. One inline Windows quoting error was corrected before the successful external closed proof; a stale descriptive release label was fixed beforetransfer, executable targets were alreadycorrect. No repeated98caseframingrun under reviewed unused-module/no-transport-delta scope.

S1 is implemented/sourceverified/previewdeployed: a pure bounded JSON facts decoder, NOT an OSreader/GuardObservation/access grant. Syntaxvalidactive+restore intentionallyreturns data only; allfuture authoritative use must independentlyrejectrestore and require trustedfreshOS/Control/currentrights. Parent ingestion, realguard/group/key provisioning/scanner/storage/worker/upload/download/UI remainUNFROZEN/unimplemented. Browser/keyboard/staff/phoneimport/retention/recovery/capacity/publicTLSspill/clinical/finance/MCP/dataops/fullhospitalrelease remainOPEN. Sharedwww-data trust and rootprivatebackups withoutencryptedoffhostDR remainexplicitlimits. Next is fullparentexpected-instance/OSlaunch/schema/API/accounting/native/runtime contract, notrepeatS1/S0/B3delivery. Documentation-only publication does not restart unchangede7source.

## S1 delivery validation resumed —13 November2026 afternoon

Saved13November13:53:22UTC cooldown elapsed; authenticated entryrolling98%/weekly22%, bounded13:57:53UTC rolling88%/weekly21%. No waiver/reset/account/model bypass tool called; historical08:23:22 stop remains. Exactsourcee7ab28fdd9976c4e4491fa32f01538c726ec46f8 CI43393175625/allthreejobsSUCCESS decoded2076PG/7SQLite-onlyskips/4warnings/1218subtests156.49s,132frontend/typecheck/build121ms,19root38edge/schema/Compose/docs. This verifies CI, not new live deployment. No repeated unchanged Windows portable tests.

The [S1 preview amendment](docs/implementation/document-guard-record-preview-plan.md) and concrete canonical test/release artifacts were independently reviewed before execution;105-file isolated test package is never a deployable artifact,282-file complete Git archive is separate. Same-instance cleanup protects both fullPG and future clone cycles; explicit18group success receipt gates preclose. One stale descriptive release label was corrected before transfer; executable assertions already targetede7. Root readonly preflight found current1976release active/pinned3.12.3/Django5.2.18/pytest9.1.1 and free candidate/helper paths. Full isolated PG/check/drift is running, not yet acceptance. No appsource switch/schema/key/flag/guard provisioning or live document invocation occurred at this resumption. Parent remains UNFROZEN.

## Fresh rolling-quota checkpoint; S1 verification incomplete —13 November2026

Authenticated rolling300minute remaining10% (used90) at2026-11-13T08:23:22UTC triggers STOP; weekly24% is separate. No new assignments/review/implementation/deployment, minimal safe publication only. Project earliestresume2026-11-13T13:53:22UTC (13November7:23:22PM IST), then available authorisedquota above reserve/project gates. Earlier resumedwork predates this stop. Preserve all history, no reset-credit/account/model bypass or repeated-low deadline extension. All specialists completed; no active test/deployment process.

S1 WIP adds `backend/apps/core/document_guard_record.py` and `backend/tests/test_document_guard_record.py`: one pure bounded JSON facts decoder/frozen dataclass, no GuardObservation, IO/clock/authority/DB/caller/API/settings/dependency/flag. Syntax-valid active+restore remains non-authoritative facts. Root literal missing-module RED preceded code; final root18unittestgroups0.380s/Python3.13.5 and fresh independent review18groups0.322s passed/no findings. Worker manual19count corrected by actual18/AST18distinctmethods, no duplicate loss. No fullPG/check/drift/repository/exactsourceCI/reviewedpreview acceptance yet; code is NOT deployment-complete and MUST NOT be deployed as WIP.

[Checkpoint evidence](docs/operations/document-guard-record-checkpoint-2026-11-13.json) records changed files/hashes/commands/remaining gates. First resume full source-compatible isolated PG/check/no drift and repository acceptance, exact pushCI, canonical reviewed HMS-only preview rehearsal/backup/rollback/live/postrestore/preservation and MD. Do not repeat closed S0/B3/bootstrap/schema or rerun portable18 without changed code/findings. Last actual live proof remains11November1976cba/core0009/False/271files; no host was accessed or changed13November. Docs-only changes do not restart it; parent ingestion stays UNFROZEN/unavailable.

Five validator rulings and guard readiness/discovery/bootstrap are reconciled/scoped-reviewed at DRAFT level; independent S1 leaf freezeb8691a77f3a6a60f3d0c7e75cc6af5b41eee4977 was pushed/remoteverified, CIunchecked. Native engine/OS/timing/phone/clinical capacity/recovery acceptance and full typed model/API/OS launch proof remain open. Source18unit results are not scanner/guardIO/PG/clinical tests.

## Validator reconciliation and S1 facts leaf freeze —13 November2026

Five saved validator rulings are reconciled in the validator/runtime/persistence DRAFTs and independently approved at draft level: closed limit-family precedence before generic FOUND, bounded JPEG structural responsibilities distinct from native compressed-image semantics, one preclaim45second attempt with absolute5/10/15/35/40/45 boundaries nested under cycle/lease, unchanged synthetic12M pixel proposal and unadopted16,777,216 candidate, and conjunctive decode/same-original scanner clean/current promotion. Official tagged sources rechecked; actual engine/native/OS/PG/timing/staff acceptance remains unexecuted. Parent is not frozen and no capability is enabled.

Scoped guard review confirms readiness/discovery amendments and corrected bootstrap wording: API-enabled is not read-only; ordinary ingress and HTTP/UI/MCP/direct-job/byte callers remain stopped through bootstrap, only the owned readiness publisher runs, then readiness and separately approved intake/download gates precede ordinary startup. Exact OS launch provenance/expected-instance persistence remain gates. Guard metadata now uses exact six-fraction ASCII UTC; every future authoritative use must reject reason=restore even if mode active.

The [S1 guard-record plan](docs/implementation/document-ingestion-guard-record-plan.md) is leaf-only frozen after independent scenario/threat/test review and coordinator alignment. One pure bounded JSON decoder returns immutable facts, not GuardObservation or access permission. No caller/IO/clock/DB/API/page/schema/settings/dependency/flag change is permitted. Syntax-valid active+restore deliberately parses data only. Next literal missing-module unittest RED, minimal code and fresh verification/review before source publication/CI/reviewed preview; nothing is implemented or deployed by this freeze.

## Scheduled review reconciliation resumed —13 November2026

Saved12November13:04:48UTC cooldown elapsed; authenticated entry rolling300minute100%/weekly38%, then08:06:37UTC rolling94%/weekly37%. The separate weekly value is not the five-hour reserve. No reset-credit/account/model bypass tool called. Original12November07:34:48 stop/history retained, guard permits continuation. Working tree clean at945c8dccd61265eec49a7bec23347d654a13cc07 and exact remoteSHA matched. ExactcheckpointCI43176665147/allthreejobsSUCCESS observed; earlier7d3c17d CI43174116278SUCCESS observed bySHA. Logs not decoded for these documentation runs.

First incomplete work is the five saved validator-review rulings, with disjoint draft edits for limit classification, bounded parser responsibility, whole attempt deadline, unchanged unmeasured pixel/phone policy and conjunctive clean evidence. A separate scoped reviewer checks the two amended readiness/discovery guard boundaries. Parent remains DRAFT; no new implementation/OS provisioning is authorised by a proposal. No repeat of completed S0/B3/bootstrap/schema/rollout. Last actual live attestation remains11November source1976cba/core0009/metadataFalse; no fresh13November host verification, runtime change or app restart is implied by this planning.

## Fresh rolling-quota stop —12 November2026

Authenticated five-hour windowDurationMins300 has10% remaining (used90) at2026-11-12T07:34:48UTC; weekly70% is a separate window and not the reserve trigger. Stop starting work/assignments/reviews now; minimal safe checkpoint/publication only. Existing project cooldown earliest2026-11-12T13:04:48UTC (12November6:34:48PM IST), then only authorised continuation with available windows above reserve. Earlier morning resume predates this fresh stop. No reset-credit/account/model bypass tool called; all history remains, never extend on repeated low readings.

All specialist authors/reviewers finished and no test/deploy process is active. Guard/validator DRAFTs and exact pending review rulings are preserved; no parent freeze, new tests, implementation or live activation. Recovered prior checkpoint7d3c17d5494d29bf8a5fb84108b518499e502c20 was pushed/remoteverified; its CI is unchecked. [Fresh checkpoint](docs/operations/document-ingestion-planning-checkpoint-2026-11-12.json) is authoritative for next work. Last verified deployed source1976cba remains unchanged. Safe Git publication and same-heartbeat update preserve recovery without restarting the app.

## Guard-authority and image-validator candidates —12 November2026

New [guard-authority DRAFT](docs/implementation/document-ingestion-guard-authority-contract.md) proposes outside-lock fresh observations, locked Control identity/gates as database authority, and a fresh postcommit read before a patient projection/first byte. It explicitly disclaims atomic filesystem/DB selection and instantaneous revocation. Known commits survive suppressed replies; cleanup only reduces authority after proven cessation. Root maintenance closes DB gates, closes the external guard, confirms all owned processes/streams stopped, then durably changes the closed restore epoch before any offline replacement. No first-slice restore reopening is added.

Independent review approves the core guard-I/O resolution but found missing readiness-publication fencing and optional CurrentUser discovery boundaries. Author amended these with owned immutable supervisor launch identity (never adopt a queried current UUID), no automatic gate opening, staged read-only API startup, and G/locked selection/postselection G suppression of only the optional discovery field. Exact OS launch-proof transport, durable expected-instance schema and final scoped rereview remain pending; parent is not frozen.

New [validator DRAFT](docs/implementation/document-ingestion-validator-contract.md) researches official Pillow13.0.0/ClamAV1.4.6 releases/APIs/advisories and proposes restricted original-byte JPEG/PNG/container/metadata/decode/scanning/resource rules. It preserves originals, forbids silent resizing/re-encoding and claims neither sanitisation nor universal harmlessness. Independent review returns five rulings: distinguish internal scanner limit FOUND from generic rejection; bound JPEG parser responsibilities without another decoder; one complete attempt deadline including handoff/IO/transactions/cessation; explicitly evaluate common-phone compatibility (4032x3024 exceeds12million) before adopting a larger pixel ceiling; retain conjunctive full decode/same-original scanner clean/current promotion. These rulings are saved but NOT yet reconciled or tested. Proposed16,777,216 pixels/same256MiB is unmeasured and not adopted.

No application/schema/API/UI/dependency/guard/group/scanner/provider/worker/key/flag/live change or executable app/validator/PG/OS test occurred for this planning. Current source1976cba live proof remains dated11November; doc-only changes do not redeploy it. [Planning checkpoint](docs/operations/document-ingestion-planning-checkpoint-2026-11-12.json) records actual work and first resume. Complete those precise rulings, scoped review and full parent contracts before next freeze/RED/code; do not repeat delivered S0/B3 or broad initial triage.

## Scheduled continuation and recovered checkpoint —12 November2026

After saved11November22:12:10UTC deadline elapsed, live usage12November07:15:35UTC showed98% remaining in the300minute five-hour window and84% weekly; the bounded07:19:11UTC reading showed81%/81%. No reset-credit/account/model-switch tool was called. Earlier stop/history remains; guard permits continuation. The owner-confirmed rolling five-hour reserve is identified by windowDurationMins=300, not the weekly percentage; quota is shared across work/agents and checked before substantial phases.

The interrupted11November save had left thirteen documentation files uncommitted. They were rechecked, committed/pushed as7d3c17d5494d29bf8a5fb84108b518499e502c20 and exact remoteSHA verified before new planning. Postcommit documentation/API gate and staged private-credential comparison passed; its new CI is not yet verified. No application source or live runtime was changed/redeployed by recovering this checkpoint. Last actual live proof remains11November source1976cba/271files/core0009/metadataFalse, not freshly attested today.

First incomplete planning now tackles exact external-guard read placement versus no filesystemIO under business locks; a separate primary-source validator contract defines original JPEG/PNG handling and decoder/scanner acceptance. Two disjoint document owners are working on these DRAFTs only. Parent/API/model/runtime/OS/schema freeze and executableRED remain prerequisites for new implementation. Do not repeat completed S0/B3/bootstrap/schema/rollout. No new ingestion capability, scanner/provider/dependency/flag/group/guard/runtime is installed or enabled.

## Fresh usage checkpoint —11 November2026

Authenticated primary6%/weekly54% remaining triggers a NEW mandatory stop at2026-11-11T16:42:10UTC. No implementation, review, assignment or deployment before2026-11-11T22:12:10UTC (12November03:42:10AM IST), then only all applicable coding windows available and>10%. Earlier resumed work predates this fresh stop. Preserve every historical stop; no waiver/resetcredit or repeated-low deadline extension. All specialists completed, no active runtime validator/owned helper remains.

Completed S0 source1976cba IS LIVE, verified271canonicalfiles/twoworkers/core0009/metadataFalse/34tablekeypostrestore/53otherconfigs23containers/Windows checks. ExactsourceCI43056339113all3SUCCESS and separate rootPG results are in rollout evidence; deployment recordsdbfff74remoteverified with exactdocCI43058804681SUCCESS observed, logs notdecoded. Do not repeat S0/B3/bootstrap/schema/rollout. Current parent transport/retention candidates and four scoped review resolutions are saved DRAFT only; no ingestion implementation/activation. [Fresh checkpoint](docs/operations/document-ingestion-checkpoint-2026-11-11.json) names remaining guard-read/lock and full contract/runtime/release gates. Safe documentation publication updates this same heartbeat330minutes; no runtime restart for docs.

## Ingestion transport and retention candidates —11 November2026

Two concrete DRAFTs complete further parent planning: [transport](docs/implementation/document-ingestion-transport-contract.md) specifies five operations/CurrentUser/page actions/closed projections/headers/state/errors/timing/replay; [retention ceiling](docs/implementation/document-ingestion-retention-contract.md) chooses retain-all, logical withdrawal, no destructive purge/refund/key retirement/rewrap/restore reopening for the first synthetic slice. They are not frozen, implemented, tested or activated. Proposed immutable Control.installation_id and external guard do not exist in source/runtime.

Independent review found four exact inconsistencies; coordinator alignment and final scoped reread resolve them at draft level: narrow readonly guard group with root-only mutation/fresh bounded nofollow reads; context after genuine auth/realCSRF/global action and before scalar/admission; known-bound replay bypasses only first-reservation intake/storage/queue/write-key gates; eligible held-terminal old-intent logical withdrawal follows unchanged B3 gate/grants/creator/pending/expiry/version, never byte deletion or quota refund. An initial silent text replacement missed the operative ordering paragraph; exact whole-paragraph correction was subsequently verified. No whole-parent freeze is inferred from that scoped rereview.

Next exact technical gate is guard-read placement/freshness versus no filesystem I/O under business locks, then complete API/model/accounting/runtime/validator/OS acceptance agreement and fresh scenario/threat/test reviews before another freeze/RED/code. Retain-all finite1GiB synthetic quota deliberately exhausts; no clinical capacity/DR/retention compliance claim. Public TLS-front spill/swap/core custody, owner retention/hold/recovery and representative workload remain real-data release gates. Old B3 contracts remain unchanged; OpenAPI0.7.2/50HTTP operations and metadataFalse stay as deployed. No new API/model/migration/dependency/worker/scanner/storage/guard/group/UI/flag/provider/live change or new ingestion test occurred. See [checkpoint evidence](docs/operations/document-ingestion-checkpoint-2026-11-11.json).

## S0 passive envelope helpers deployed —11 November2026

Restricted synthetic `https://hms.praritsidana.com` now runs source1976cbad660e8a336fad4376a2367779220815df at `/opt/hms/releases/preview-20261111-1976cba`, switched2026-11-11T16:24:17.344925969UTC. All271canonicalGit files verified, two candidate workers/old workers gone, core0009/actual metadataFalse. Exact push/remoteSHA and CI43056339113/allthreejobsSUCCESS verified; decoded2058PG/7SQLite-onlyskips/4warnings/978subtests142.28s,132frontend/typecheck/build157ms,19root38edge/schema/Compose/docs. Separate root actual2058PG/7skips/7warnings/978subtests204.58s/check0/nodrift remains distinct.

Fresh consistent34table/key restore, disabled genuineHTTP503 retaining count1, separate enabled sevenHTTPcalls/nonempty1intent2receipts7events and exact priorbdbe auth/read/logout compatibility passed. Candidate19format tests and same-instance owned cleanup passed; explicit fresh success receipt gated maintenance. Source-only switch changed zero rows across34tables before intentional owner auth. Live Basic/MFA/session/CSRF/current-user/scoped reads/foreign denial/network/static/hash/wildcardno304/private-spoof/logout and only safe document HEAD/OPTIONS405 passed. NO supported live document GET/POST, admission/business/helper invocation or flag/policy/key/schema change.

Postchange backup/checksum/list and pristine actualTLS restore preserved all34tables/current key/password/recovery/operator/network state. Fresh53otherNginxhashes/23existingcontainerIDs/HBA/env/keys/static/venv preserved; these measured counts supersede historical52/21, not forced values. Owned helpers removed/ports closed. Windows independently observed maintenance503, normal Basic401/shell200/no304/private404underfakeheaders/origin+helperportsclosed and five other sites200 (reachability only). [Measured rollout](docs/operations/document-envelope-preview-evidence-2026-11-11.json) records concrete outcomes and limits. Separate source/review evidence is not silently promoted into scanner/HTTP-ingestion acceptance.

S0 is implemented/sourceverified/previewdeployed, with no caller or user capability; shape validity is not authentication. Broader ingestion/storage/scanner/worker/API/UI/hold/recovery/isolation contracts remain DRAFT. Browser/keyboard/staff/phone import, clinical/finance/MCP/dataops/fullhospital release remain open. Next finish the first incomplete parent-contract gates with exact design/scenario/threat/test review before another leaf freeze/RED/code. Do not repeat S0/B3/bootstrap/schema/rollout. This publication is documentation-only and does not restart unchanged source1976cba.

## S0 envelope-format source verified; rollout pending —11 November2026

The frozen leaf now has three unused stdlib helpers in `backend/apps/core/document_envelope_format.py`:180byteAAD,78byteheader and strict shape validation over immutable bytes with a shared readonly ciphertext/tag view. No caller, authentication, encryption, IO, page/API/permission/schema/dependency/UI/flag changes. Shape-valid tampered ciphertext deliberately passes this layer; later authenticated decryption remains mandatory. Parent ingestion is still DRAFT and unavailable.

Root observed literal missing-module RED before production. Final root portable19groups passed0.033s/Python3.13.5; fresh independent source/test review clear,19groups0.039s and four independent literal vectors verified. Actual isolated TLS PG17.11 full backend2058passed/7SQLite-only skips/7warnings/978subtests204.58s, check0/no drift. Four EXPLAIN properties retained in XML. Warnings cover intentionally unavailable maintenance postgres DB, DATABASES overrides and JUnit compatibility; isolated default identity was pinned and no live fallback existed. Root19checks11.188s,38edge0.750s, schema in existing checks-venv and links/API map/whitespace passed. Global validator absence was not hidden or repaired. No frontend suite rerun yet; exact pushed CI remains pending.

[Source evidence](docs/operations/document-envelope-source-evidence-2026-11-11.json) and [reviewed operations amendment](docs/implementation/document-envelope-preview-plan.md) preserve rejected runner/RED, four synthetic cleanup checks, fresh new runner review and actual isolated cleanup/15549closed/liveactive. Readonly251-file live manifest matches its retained manifest, including a documented canonical-vs-deployed helper newline difference; candidate helper uses canonical pinned bytes. No live source switch, document invocation, flag/policy/schema/key change or other-app mutation. Next normal push/exactCI then canonical reviewed preview rollout/rehearsal/live/restore and MD; S0 is not deployment-complete. Last live source remainsbdbe8c6/core0009/False.

## S0 format leaf frozen —11 November2026

The [S0 envelope-format plan](docs/implementation/document-envelope-format-plan.md) is leaf-only frozen after independent security and scenario/test-design reviews and coordinator approval. It specifies three pure stdlib helpers, exact180byteAAD/78byteheader, bounded immutable-byte inputs, trusted expected facts and fixed validation errors. Success establishes shape only, never cryptographic integrity, authority or safe disclosure. No page/action/API/model/migration/caller/flag changes; OpenAPI0.7.2/50HTTP operations remain unchanged. Parent ingestion stays DRAFT.

Ruling: approve exact runtime types, immutable bytes-only input and a readonly shared view to avoid coercion and mutable-buffer races; cost is future callers must canonicalise trusted facts before invoking helpers. Fixed errors contain no supplied values. Literal vectors must be independent of the implementation and tests must deliberately accept ciphertext/tag tampering at this shape-only layer. No executable format test or production code exists at freeze. Next write/run missing-module RED before minimal code; full actualPG/source review/exactCI/reviewed HMS-only rollout/live preservation remain completion gates.

## Scheduled envelope-format planning resume —11 November2026

Continuation authenticated primary93%/weekly67% remaining at2026-11-11T15:55:36UTC after the saved10November14:49:44UTC deadline elapsed. No waiver/reset credit; original09:19:44 stop and all history remain. Guard now permits continuation. Exact entry9b7d2b247e0017434d0d664902c7bd47cc33013f CI42790338446 and all three jobs observed SUCCESS; job logs not decoded. Working tree was clean at entry. No new live attestation or application change is implied.

First incomplete work is the bounded S0 envelope-format leaf plan, then independent scenario/threat/test review before freeze and executable RED. Broader ingestion remains DRAFT; no crypto/storage/worker/API/UI/flag activation is inferred. The interrupted reviewer resumes only its unfinished plan; completed B3 and prior rollout are not repeated. Historical6November previewbdbe8c6/core0009/False remains the last verified live baseline. Documentation-only changes do not restart it.

## Fresh usage checkpoint —10 November2026

Authenticated primary10%/weekly21% remaining triggers a NEW mandatory stop at2026-11-10T09:19:44UTC. No implementation, review, assignment or deployment before2026-11-10T14:49:44UTC (10November8:19:44PM IST), then only all applicable coding windows available and>10%. Earlier08:33 continuation predates this stop; no waiver/resetcredit. All previous history remains. Do not extend this deadline for repeated low readings.

Concrete persistence/sealing/runtime DRAFTs, independent six-point review and coordinator alignment are saved in the [completion evidence](docs/operations/document-ingestion-completion-evidence-2026-11-10.json). Actual18libraryprimitive assertions plus2layout widths have limited design-feasibility scope, not app/codec/filesystem/scanner/PG/API/clinical results. No new application code, model, migration, dependency, UI, capability, provider, live configuration or deployment occurred. Recovered8Novemberdrafts/checkpoint were safely published92075c2 with exactremoteSHA verified; its CI is not checked here.

Active reviewer was interrupted immediately at threshold while preparing a narrowly scoped S0 pure envelope-format plan. No `document-envelope-format-plan.md` existed at checkpoint; it is NOT frozen and no production code is authorised by that unfinished task. All other specialists finished; no live test/deploy/resource process remains. [Checkpoint](docs/operations/document-ingestion-checkpoint-2026-11-10.json) records first resume: finish/review exact S0 leaf plan for180byteAAD/78byteheader shape-only stdlib helpers over immutable bytes and trusted expected facts, then executableRED before code. No encryption/storage/authority/IO side effects or capability exposure belongs to that leaf. Broader ingestion remains DRAFT with recovery/hold/isolation/fullAPI gates; do not repeat completed B3 or broad gap triage.

Historical recorded previewbdbe8c6/core0009/False from6November remains unchanged by this work, not freshly attested today. Doc-only commits do not restart it. Sameheartbeat330minutes remains best effort; no new work during cooldown even if primary recovers sooner.

## Ingestion contract completion work —10 November2026

Scheduled continuation authenticated99%primary/35%weekly at2026-11-10T08:33:57UTC after saved8November12:53:43UTC deadline elapsed. No waiver/resetcredit; original history retained. Recovered pending8November drafts/checkpoint were checked, committed/pushed as92075c242db715ed1ca761e3dc1feb0d96920802 and remoteSHA verified before further design. Source files were not changed or redeployed.

Three specialists completed concrete [persistence](docs/implementation/document-ingestion-persistence-contract.md), [one-use sealing](docs/implementation/document-ingestion-sealing-contract.md) and [runtime](docs/implementation/document-ingestion-runtime-contract.md) DRAFT contracts. A fresh independent cross-review found six precise consistency issues; coordinator alignment records terminal-unbound projection, durable purge-check evidence, post-auth/precommit cutoff, external restore epoch, deferred recovery authority and UUID/cycle timing. These contracts still require full API/schema/page-action/resource consistency and scoped review before implementation freeze; they are not delivered models, services or upload capability.

Actual design-only primitive evidence: installed pinnedcryptography50.0.2 passed18synthetic1byte/10MiB assertions for AES-KW key wrapping, AES-GCM one-use payload/tamper/scope rejection and rewrap feasibility. Two stdlib assertions confirm proposed180byteAAD/78byteheader widths. [Primitive receipt](docs/operations/document-ingestion-primitive-feasibility-2026-11-10.json) explicitly excludes canonical encoder/parser, filesystem/crash, database, HTTP, scanner, totalRSS/cgroup/swap and clinical-capacity acceptance. Rewrap mutation remains deferred despite primitive feasibility; no keys or patient data were persisted.

The runtime proposal researches ClamAV1.4.6LTS/Pillow13.0.0 and corrects the unverified2GiB scanner assumption to a proposed4GiB scanner/6GiB aggregate isolated envelope. No dependency or resource was installed/provisioned. Public shared TLS-front buffering/swap/core custody is an activation gate that isolated test Nginx cannot prove; other applications/globalswap/proxy settings were not changed. Complete recovery grants and hold-registry/purge authority remain explicit future gates. Restored copied-ready flags can never automatically re-enable downloads.

[Completion evidence](docs/operations/document-ingestion-completion-evidence-2026-11-10.json) distinguishes actual assertions from proposals. OpenAPI remains0.7.2/50implemented HTTP operations. No ingestion API/model/migration/worker/UI/code/flag/storage/scanner/provider/live change occurred. Historical B3 sourcebdbe8c6/core0009/False and2039PG/132frontend/98ingress are not new ingestion tests or a fresh10November live attestation. Next reconcile exact contracts and remaining gates, then freeze and executableRED before production; do not repeat completed B3/rollout or initial gap triage.

## Fresh usage checkpoint —8 November2026

Authenticated primary5%/weekly39% remaining caused a NEW mandatory stop at2026-11-08T07:23:43UTC. No implementation, review, assignment or deployment before2026-11-08T12:53:43UTC (8November6:23:43PM IST), then only all coding windows available and>10%. Earlier07:06 continuation predates this stop; no waiver/resetcredit. Preserve history and do not extend this deadline on repeated low readings. All five proposal/review specialists finished; no active runtime test or deployer remains.

Completed planning is saved: three concrete DRAFT proposals, two independent reviews, coordinator reconciliation and six explicit remaining gate groups. [Design evidence](docs/operations/document-ingestion-design-evidence-2026-11-08.json) and [checkpoint](docs/operations/document-ingestion-checkpoint-2026-11-08.json) distinguish completed review from unclosed design. No API/schema/page-action freeze or ingestion code/worker/scanner/storage/UI/test/activation occurred. Do not rerun initial gap triage; resolve exact reservation/crypto/accounting, scanner supervision/isolation and restore contracts, then fresh review before freeze/OpenAPI/RED/code.

Entrydc33feb exactCI42237488535SUCCESS was observed by SHA run, not decoded. Last verified application remains6Novemberbdbe8c6/core0009/False; no live source/configuration/flag change was made. Historical2039PG/132frontend/98ingress results are B3 evidence, not new ingestion tests. Source-compatible local test environment must be explicit: inspected backendvenvDjango5.2.7 and globalDjango6.0 differ from pinned5.2.18. Sameheartbeat330minutes is best effort; no new work during cooldown even if primary recovers early.

## Ingestion proposals and independent design review —8 November2026

Three disjoint specialists wrote concrete [API/persistence](docs/implementation/document-ingestion-api-proposal.md), [security/operations](docs/implementation/document-ingestion-security-proposal.md) and [R04](docs/implementation/document-ingestion-ui-proposal.md) proposals. Two fresh reviewers then identified eight API/scenario and seven crypto/operations contradictions. These are completed planning/review tasks, not implemented APIs or approved architecture. The [coordinator reconciliation](docs/implementation/document-ingestion-design.md) records choices and specific remaining blockers; it remains DRAFT.

Direction: preserve all four closed B3 metadata contracts and add linked content/work with a separate unified projection; keep the existing patient dialog. Reconcile one branch-specific discovery shape, separate intake readiness from existing-file availability, verify same-key replay bytes without another encrypted object, and bind durable crypto identity before one-use sealing. Ordinary logout need not cancel accepted work; current epoch/grant/origin-policy checks still gate promotion. Initial intake and download use separate bounded contexts, never an extended B3 context. Download authority is final current authorisation/audit before first byte; no continuous-revocation or whole-HTTP delivery guarantee is inferred. Historical scan attempts cannot be reset to clear restored content.

Exact reservation/key/fence/counter schema, crash/recovery protocol, owned scanner supervision, pinned real parser/scanner limits and isolation, restore-epoch authority, complete API/page-action/error/state/test tables and fresh review remain open before freeze/RED/code. Proposed numerical limits are not measured capacity; resource policies must accommodate555+OPD/day and coexist with clinical work. Source OpenAPI stays0.7.2/50 implemented operations; no new ingestion operation, capability or R04 control is added. [Planning evidence](docs/operations/document-ingestion-design-evidence-2026-11-08.json) records findings, actual readonly host inventory and incompatible local test-environment observations.

No application/scanner/decoder/crypto runtime test, dependency install, schema/model/worker/UI/code change, provider provisioning, live flag/configuration change or deployment occurred. Recorded6November previewbdbe8c6/core0009/False remains a historical verified baseline, not a fresh8November attestation. Earlier2039PG/132frontend/98ingress counts are completed B3 evidence, not ingestion results. Root alone Git/VPS; doc-only publication does not restart the app.

## Scheduled ingestion design continuation —8 November2026

Entry heartbeat2026-11-08T07:06:44UTC authenticated80%primary/51%weekly remaining after saved6November20:18:06UTC deadline elapsed. No waiver/resetcredit; original stop/history retained. Cleantree atdc33feb8fce7064a8c0700c6d71bb3939c335f96, exactcheckpointCI42237488535SUCCESS observed by SHA run (job logs not decoded). All prior specialists finished; three disjoint proposal owners resume API/schema, storage/scanner/worker security and R04UI contract design. No ingestion production code or runtime configuration is authorised by draft status; root alone Git/VPS.

Root readonly host resource inventory:4CPU,15992MiBtotal/10961MiBavailable memory,4095MiBswap and122259MiBdiskavailable; no clamd/clamscan binary on PATH. This is a dated availability snapshot, not reserved capacity or scanner feasibility. Local backendvenv reportsDjango5.2.7 while requirements pin5.2.18; cryptography50.0.2 matches pin, Pillow/clamd modules absent. No package/environment was changed, and no local test result is claimed from the drifted venv. Existing deployed sourcebdbe8c6/core0009/False is historical verified baseline, not freshly reattested by these resource checks.

## Fresh usage stop and ingestion planning draft —6 November2026

Authenticated primary8%/weekly63% remaining triggers NEW stop at2026-11-06T14:48:06UTC. No new implementation/review/assignment/deployment before2026-11-06T20:18:06UTC (7November01:48:06AM IST), then only all applicable windows available>10. No resetcredit/waiver; all previous stops/history retained, never extend this fresh deadline for repeated low readings. All specialists finished; no duplicate team or test process remains.

Completed B3/budget sourcebdbe8c6 is live/core0009/metadataFalse with sourceCI42234437948SUCCESS,2039PG/132frontend/98actualingress/251canonicalfiles/34tablepostrestore/currentkey/fresh52otherconfigs21containers/Windowspreservation verified. Final MD publication4e031ca remoteverified; exact4eCI42236483685SUCCESS observed by SHA run, not decoded. Do NOT repeat completed B1/B2a/B2b/B3/bootstrap/schema/rollout.

New [private ingestion reconciliation](docs/implementation/document-ingestion-design.md) is DRAFT ONLY, written before this usage stop. Independent bounded contract/security and UIUX triage completed; nine backend/contract and eight UX decision groups are preserved in [planning checkpoint](docs/operations/document-ingestion-planning-checkpoint-2026-11-06.json). Actual UIUXProMax query and officialOWASP/ClamAV research inform planning, not implementation or scanner acceptance. Old24October PDF/clinical/offset-count/awaiting_upload suggestions must not override current registrationJPEGPNG/keyset/no-count/pending-expired-withdrawn contracts. R04entry/bytes/ready/scan/storage/download remainunimplemented/disabled; no newAPI/schema/flag/worker/provider/dependency/livechange/testresult.

First resume: reconcile this draft and triage; complete exact page/action/API/permission/state/schema/storage/scanning/worker/resource/failure/acceptance contract and independent gates before RED/code. No numerical parser/scanner/resource limits, productionprovider or usefulUI acceptance is frozen by this checkpoint. Browser/keyboard/staff/phone, clinical/finance/MCP/dataops/fullhospitalrelease remainopen. Sameheartbeat330min best effort; stop duringcooldown even if primaryrecovers sooner.

## B3 HTTP and budget correction deployed —6 November2026

Restricted synthetic https://hms.praritsidana.com now runs bdbe8c65625c726a8af1cce3b83f0e7d86296c16 at `/opt/hms/releases/preview-20261106-bdbe8c6`, switched2026-11-06T14:36:52.623096513UTC, core0009 and actual metadataFalse (environment key absent/defaultFalse). Exact source push/remoteSHA and CI42234437948 allthreejobsSUCCESS verified; decoded2039PG/7SQLite-onlyskips/168subtests177.89s,132frontend/typecheck/build126ms,19root/38edge/fullschema/Compose/docs. Rootseparate full2039PG/168subtests182.26s/check0/no drift. Oldc0CI42232041716 failure remains historical; it was not retried into a false pass.

Final canonical Git source251files passed98actual isolated Nginx/Gunicorn HTTP1.1/H2 checks, manifest5eafd8e67a5676b64b4e63bec2115cbd227f0c2960153f64bc89993928c4d0a1. [Final ingress](docs/operations/document-http-framing-final-evidence-2026-11-06.json) supersedes earlier working-tree/c0 proofs only for final-source acceptance. Ingress limits remain: canonical missing-client-lengthH2 became4096/201, valid first framed entity may commit; no hidden-byte rollback or complete protocol-security certification.

Fresh backup/retained-key restore verified exact34tables before separate disabledHTTP and enabledHTTP rehearsals. Ordinary synthetic reception real password/session/CSRF: valid disabled collectionGET503 retained independent count1 with no business/audit access; enabled sevenHTTPcalls/keyedreplays produced exactly1intent/2receipts/7linked disclosureevents with per-call admission/frozenprojections/attribution/fingerprints/unrelated rows preserved. Rehearsed exact prior260 against retained nonempty rows/CurrentUser and realownerMFA/session/reads/logout. Clone-only actor/fixture changes were never promoted to live; prior mode-markerfalse fields are not failed equality checks.

HMS-only protected source switch verified all251hashes/twoworkers/oldworkersgone/34tableszero-rowchange before auth; noDDL/install/migrate/bootstrap/flag/policy/key/grant/MFAreset. LiveBasic/session/password/TOTP/CSRF/network/scopedreads/foreignbranch/bed101+/logout/statichash/HEAD/range/wildcardno304/privateforwardspoof checks passed. New document routes verified with empty HEAD/OPTIONS405/exactAllow/no-store/VaryCookie/nosniff/fixederror only; NO supported live document GET/POST or admission/business invocation. All four metadata tables unchanged; expected owner auth deltas checked byrow/field, recovery/password/operator/network retained.

Postchange dump/checksum/list restored into fresh receipt-owned TLS PG: exact34tables/current factor decryption/password/recovery/operator/policy matched; helper/container/network/runtime/listeners removed. Fresh inventory preserved52otherNginxhashes/21existingcontainerIDs/HBA/env/keys/static/venv; these actual owner-era counts supersede historical48/18 as the comparison baseline. Windowsindependently verified maintenance503 then Basic401/shell200/wildcardno304/private404underfakeheaders/origin+helperportsclosed and5othersites200 (reachability only). [Rollout evidence](docs/operations/document-http-preview-evidence-2026-11-06.json) carries observed CI/source/runtime/clone/live/restore limits. No complete host/per-appUID isolation or encrypted off-host DR claim.

OpenAPI/page map0.7.2 now50sourceimplementedHTTP, four B3 operations `synthetic-preview-deployed-feature-disabled`; R04controlfalse. [Rollout plan](docs/implementation/document-http-preview-rollout-plan.md) executed after concrete review/reclose/receipt-gate corrections. Next first incomplete slice is useful private document ingestion design (exact page/action/API/permissions/bytes/storage/scanning/failure contract before RED/code), not a repeat of B1/B2a/B2b/B3/bootstrap/schema/rollout. Browser/keyboard/staff/owner-phone import and remaining clinical/finance/MCP/dataops/fullrelease stayOPEN. This records completed code->verifiedpush->reviewedpreview->liveverify->MD; documentation-only publication does not restart this runtime.

## Shared budget boundary correction —6 November2026

Exactc0cc636 CI42232041716 backend failed one prior final-before-commit deadline case:2019pass/1fail/7skips/168subtests171.84s; frontend/contracts jobsSUCCESS. Rootdecoded job logs, did not retry to hide failure. Independent genuine-context reproduction found rounded subtraction may turn representable deadline into4.999999999999886. The specific captured CI origin is unavailable, so direct attribution remains an inference. Root froze a narrow shared-budget amendment before production: one absolute deadline comparison, no epsilon/remint/longer budget or authority/timeout/API/schema change.

Permanent portable2RED13pass2.54s; actualTLS PG old production6RED15pass4.17s, including real before-commit rollback/after-ACK retained-count assertions. Minimal fix focused120pass36PGskips6.68s; independent review clear51pass42PGskips6.77s. RootactualPG21focusedGREEN4.01s and final2039pass/7SQLite-onlyskips/168subtests182.26s, check0/no drift, helper/DB/container/network removed15549closed/live active. [Budget evidence](docs/operations/document-budget-boundary-evidence-2026-11-06.json) records precise limits. A separate canonical c0 package also passed98ingress checks/248Gitblobfiles/manifest71f7d565ddeb577f2fdcfffaedf52a472ed63bb2c0e89a67fcb8d28dc85e681d; it predates the budget fix and cannot establish final-source runtime acceptance.

Concrete HTTP rollout helpers reviewed with genuine ordinary-reception HTTP restored-clone proofs, safe live HEAD/OPTIONS only, exact nonempty receipt/call/count gates, and verified503 reclose on any post-open failure. No helper has staged/switched live. New source publication/CI/canonical ingress/restored clones/prior260 compatibility/HMS-only live/restore remainOPEN. Current recorded260eeb9/core0009/False unchanged. No resetcredit, live document call, flag/policy/schema change or claim of full HMS release.

## B3 source and actual ingress accepted —6 November2026

Continuation after the elapsed4November cooldown authenticated94primary85weekly on5November; after host continuation6November14:07:26UTC authenticated94primary76weekly, no new cooldown/waiver/resetcredit. Historical stop retained. Corrected HTTP adapter source passed337actualTLS PG17.11 cases37.08s and full2020pass/7explicitSQLite-onlyskips/168subtests157.00s, Django check0/no drift; helper/container/network removed15549closed/live active. Independent adapter source review clear; focused39/76local checks overlap, not added to backend totals. Root19projecttests10.262s.

Framing review reproduced six safety defects plus process-group closure, nested-result shape, child inherited signal mask and safePATH; literal RED/GREEN is saved in [validation](docs/operations/document-http-validation-2026-11-05.json). Root38pureedge2.005s/independent38pure3.315s. Corrected runner then passed98actualisolated Nginx1.24/Gunicorn26.2/TLS PG17.11 HTTP1.1/HTTP2 checks with47fixed observations and complete247file manifest783bcb1e4642879cc0c971a201fe8eae35ff49e9c42800f57b3f3455f5e2c061. [Actual ingress receipt](docs/operations/document-http-framing-evidence-2026-11-06.json) proves ordinary reception real session/CSRF/four-operation lifecycle, finite4096success/4097=>413, ambiguous headers400/no effects, malformed/incomplete denial and owned process/listener/runtime/DB cleanup. Chunked and missing-client-lengthH2 were delivered canonical4096 and201; valid first entity also201/may commit. These scoped observations are not hidden-byte rollback or complete protocol-security certification.

OpenAPI/page map0.7.2 now50sourceimplementedHTTP/zero planned, separately synthetic-source-verified-not-deployed for four B3 operations, no R04 controls/ingestion/activation. New [source-only rollout amendment](docs/implementation/document-http-preview-rollout-plan.md) received independent ops review; concrete helpers/exact source pushCI/restored HTTP clones/prior260 compatibility/live preservation/postrestore remainOPEN. Current recorded restricted preview260eeb9/core0009/False remains unchanged; no live document/admission/business/flag/schema/policy operation. Every completed code still requires reviewed preview rollout; this source acceptance is not deployed/full HMS completion.

## Scheduled B3 validation resumed —5 November2026

At2026-11-05T07:41:04UTC scheduled continuation authenticated94%primary/85%weekly remaining after saved4November10:09:52UTC deadline elapsed. No waiver/resetcredit; original weekly stop/history retained. HEAD8baa374 exactCI41774931456 SUCCESS observed by run head/conclusion (job details and logs not yet checked). Clean checkout and no running team at entry. Resume post-fix adapter review/final337HTTP actualPG/fullbackend and independent framing safety review before any protocol execution. Current live remains recorded260eeb9/core0009/False; no rollout or live command invocation. FourHTTP statuses remainplanned until frozen acceptance gates close.

## Fresh weekly usage stop and HTTP implementation WIP —4 November2026

Authenticated at2026-11-04T04:39:52UTC:36%primary/10%weekly remaining. NEW mandatory stop; no implementation/review/assignment/deployment before2026-11-04T10:09:52UTC (4November3:39:52PM IST), then only available all applicable windows>10. Earlier4November resume followed the elapsed3November deadline and predates this fresh stop; historical stops/resumes remain, no resetcredit/waiver. Framing engineer interrupted at threshold; other specialists finished, no running test team. Same heartbeat330minutes best effort, never extend this deadline from repeated low readings.

Completed before stop: expanded329-case HTTP suite, genuine per-call/minute-safe allowance observer and frozen raw-CSRF/transport/scope/replay/audit/ACK coverage. Portable corrected precode215RED/1pass/113skip9.59s; actual isolatedTLS PG328RED/1pass/0errors40.04s before adapter production. Eight framing safety tests literalRED absent runner. Test review corrected28 JSON cases to PG-only and added genuine unsupported-method operation spies. Exact test failures/evidence are in the [recoverable WIP receipt](docs/operations/document-http-checkpoint-2026-11-04.json).

WIP adapter/3routes then passed329actualPG46.35s (one known isolatedmaintenanceDBfallback warning), helper/container/network removed15549closed/live active. Independent source review found two contract issues: missingAllow on early framing error and TooManyFieldsSent503 instead of400; root reproduced8RED3.14s, minimal fixes passed8GREEN2.84s and finalportable224pass/113PGskip14.81s. Final337actualPG/fullbackend on these correctedbytes is NOT run. Framing runner source exists; worker reported8pureGREEN0.248s but Linux/protocol/process/cleanup acceptance and independent source review remainOPEN. KnownH2missingCL expectation must be reconciled with the frozen canonical-delivered-length rule before execution; do not weaken strict ambiguous-framing gates.

This is incomplete, NOT a completed/deployable B3/API release. OpenAPI fourHTTP statuses stayplanned, although WIProutes nowexist. No live source/flag/admission/business/policy/schema change; recordedpreview260eeb9/core0009/False remains separate. No newframing process was launched; existing previewservice active. First resume: scopedpostfixreview/final337PG/fullbackend, independentframingreview/knownH2fixture and actualisolatedHTTP1.1/H2 evidence, then exactCI/reviewedHMSpreview/live/restore/MD. No repeatB1/B2a/B2b/bootstrap/schema/rollout. Fullingestion/UI/browser/staff/phone/hospitalrelease remainopen.

## Scheduled HTTP test continuation —4 November2026

At2026-11-04T04:24:32UTC authenticated remaining95%primary/20%weekly after the saved3November14:33:44UTC deadline elapsed. No waiver/resetcredit; historical stop retained. Latest checkpoint6d700db exactCI41608152189 FAILURE is expected for tests-only missing routes, not a verified source release. Clean checkout and no running team at entry. Resume frozenB3 remaining test matrix/fixture review before production; no repeat completed internalservices/rollout. Current live remains recorded260eeb9/core0009/False, not freshly reattested by this note.

Three disjoint test owners cover existing contract file, new real-CSRF/raw body file, and shared fixture+actualPG file. Coordinator retains Git/VPS/records and remaining framing safety gates. No production adapter/route or live operation is authorised by a failing-test result alone. Subsequent usage boundaries still enforce anywindow<=10 stop/330minutes; weekly20% is a real budget constraint, not presumed100%.

## Fresh usage stop with initial HTTP RED checkpoint —3 November2026

Authenticated remaining9%primary/26%weekly at2026-11-03T09:03:44UTC triggers a NEW mandatory stop; no implementation/review/assignment/deployment before2026-11-03T14:33:44UTC (3November8:03:44PM IST), then only all available applicable windows>10. Earlier scheduled continuation followed an elapsed2November deadline and predates this fresh stop. Preserve historical stops/resumes; no reset credit or waiver. All specialists finished; no duplicate team or owned test process remains.

Frozen B3plan64e5234/OpenAPI0.7.1 exactCI41607310566 allthreeSUCCESS includes fullschema validation. Initial tests-only portable32RED/1pass/6skip5.12s and actualTLS PG38RED/1pass/0errors8.16s all fail absent-route404 (not collection/setup errors). Owned DB/container/network cleaned/15549closed/live active. No document_api.py/route/parser/framingrunner implementation exists. Complete remaining frozen test matrix/fixture review and minute-boundary-safe allowance assertions before corresponding production code. This incomplete tests-only checkpoint is expected CIRED and MUST NOT be deployed as a finished change.

Live remains verified260eeb9/core0009/False from earlier3November rollout; no live writer/flag/policy/schema change during this turn. First resume: read currentcheckpoint/GitCI/frozen HTTPplan and initialRED receipt, continue remaining raw-CSRF/query/media/header/byte/fault/harnesssafety REDs, then minimal adapters/harness/fullactualPG/protocol/review/exactCI/reviewedpreview/live/MD. No repeatB1/B2a/B2b/bootstrap/schema/rollout. Same existing heartbeat rescheduled330minutes; best effort PC/Codex/repository/credentials availability.

## Initial metadata HTTP executable RED —3 November2026

Frozen plan64e5234 passed exactCI41607310566 allthreejobsSUCCESS, including fullOpenAPI validator/contracts (logs not decoded). Initial tests-only batch adds shared real DBSession/CSRF synthetic fixture, unsupported-method/action/anonymous/CSRF rejection cases and six actualPG disabled/lifecycle/real-password-login cases. Portable32FAIL/1pass/6PGskips5.12s; actual isolatedTLS PG17.11:38FAIL/1pass/0errors/39cases8.16s. JUnit review confirms everyfailure is absent-route404 versus201/403/405/503, not collection/setup/dependency errors. One content-subpath ordinary404 case passes. Known isolatedmaintenanceDBfallback warning only; helper/container/network removed/15549closed/live active.

See [initial RED receipt](docs/operations/document-http-initial-red-2026-11-03.json). No document_api.py, routes, parser, framing runner or production change exists. This is not the full frozen matrix: query/media/header/raw-stream/opaque-parser/JSON/realCSRF/fault/harness safety tests still precede corresponding code. Shared fixture/test review remains; cumulative lifecycle allowance needs meaningful per-call/minute-boundary handling before GREEN. Do not claim API acceptance from expected failures or deploy this tests-only checkpoint. Live260eeb9/core0009/False unchanged; no repeat completedbusiness/bootstrap/schema/rollout.

## Freeze metadata HTTP transport contract —3 November2026

Next B3 is frozen in [the HTTP plan](docs/implementation/document-http-plan.md) after three independent contract/security/test reviews, scoped parser/precedence/schema review and concrete ingress-design review. The plan consumes completed internal services; it adds no source route, API success, UI, runtime change or deployment. Prior documentation6f8f9d9 exactCI41603878866 SUCCESS was verified by run head/status (logs not decoded). Live260eeb9/core0009/False remains unchanged by this documentation work. Authenticated start54%primary/33%weekly, later31%/29%; no cooldown/resetcredit.

OpenAPI/page map0.7.1 retain50catalogued/46HTTPimplemented/fourplanned. Corrected stale internal-service descriptions, disabled allowance semantics and separate anonymous403 schema; ended-session401 unchanged. Exact scoped interfaces:document-local opaque zero-read parser with ordinary realCSRF, fixed negotiation/error/headers, one context/service call, direct committed bytes, explicit unsupported-method ceilings and bounded framing safety before authentication. Five-second budget begins context capture after transport/authentication, not entireHTTP. No new grants/schema/service behavior.

Actual local Django5.2.18 WSGIRequest probe verified4097 underlying bytes become visible0/missinglength,8/declared8,4097/correctlength. [Saved design evidence](docs/operations/document-http-framing-feasibility-2026-11-03.json) distinguishes this from actual protocol acceptance. Required Content-Length, chunked-not-guaranteed and valid-first-frame limitations are explicit; no impossible hidden-byte/rollback guarantee. Concrete isolated harness source/runtime/ports/process/cleanup/HTTP1.1+normalHTTP2 matrix is frozen; actual runtime acceptance remains a strict release gate.

No executableRED or production adapter/route was written yet. Local JSON/semantic schema mapping/link checks precede commit; full OpenAPI validator CI and later literal RED must pass before production code. Test ownership/fixtures/actualPG/realCSRF/rawframing acceptance are pinned. No documentation-only app restart. Next validate this contract CI then implement frozen test files and observe literal RED, followed by minimal adapters/harness, fresh review, actualPG/edge/sourceCI and reviewed preview rollout. Browser/staff/phone/ingestionUI/fullrelease stayOPEN.

## Audited metadata business services preview deployed —3 November2026

Restricted synthetic preview now runs `260eeb9a6ed3b1af8824ef821cfc23205bde4d2b` at `/opt/hms/releases/preview-20261103-260eeb9`, core0009 and actual boolean False (environment key absent/defaultFalse). Exact remote SHA and GitHubCI [41602149023](https://github.com/prarit0097/HMS-MANAGEMENT/actions/runs/41602149023) head identity/all three jobs SUCCESS were verified; CI logs were not decoded, so test counts below are separate coordinator results. Final actual isolatedTLS PG17.11:1683pass/7SQLite-onlyskips/168subtests181.11s/check0/no drift; business153pass/1skip59s, four review regressions4pass3.63s, root19/edge15. Four measured query plans are retained. Fresh bounded source/test reviews and corrected concrete ops review found no remaining Critical/Important defect.

233 canonical committed files and exact archive/initial extracted file sets verified. Runtime source-set checks exclude inherited frontend/dist and generated interpreter __pycache__ only. No migration/DDL/install/build/bootstrap/policy/grant/key/MFA-reenrollment change. Prior833 source remains the rehearsed rollback app retaining0009/all current rows. A database identity preflight initially rejected PostgreSQL inet text `/32`; diagnosis proved address formatting, exact normalized address/Docker-IP verification then passed. Failed preflights cleaned resources and never switched live.

Two separate fresh restores preserved all34 tables and decrypted the actual retained factor key. Disabled public-wrapper proof committed one allowance then503 with no business query/result; all existing rate rows and other tables preserved. Separate enabled synthetic clone exercised list/create/detail/withdraw plus keyed replays:one intent/two receipts/seven required events, per-call admission and event operation/count/digest/linkage, closed detached projections, withdrawal attribution/receipt binding and unrelated row preservation. Flag returnedFalse, then exact prior833 passed realpassword/TOTP/session/scopedreads/logout with all four nonempty metadata tables retained, including afterlogout. These are isolated proofs, not live feature activation.

HMS-only maintenance08:23:58.289311–08:24:22.326508UTC; source switched08:24:09.174629457UTC. Two candidate workers/source paths and oldworker absence verified. All34 tables/rows/catalog identical across the quiesced switch. Live Basic/MFA/session/CSRF/securityheaders/scopedreads/network/history/bed101+/foreignbranch/logout/statichash/HEAD/range/wildcard-no304/private-spoof checks passed. Planned metadata routes still404. NO live admission/business invocation; rate/intents/receipts/events unchanged. Expected auth changes were checked by row/field:owner last_login/TOTP controls only, other user/security fields and oldsessions/challenges/audits preserved, newchallenge/audit owner-only, at most one network budget delta. Actual credentials/key/policy/operator/recovery state preserved.

Postchange backup/checksum/list restored into a fresh receipt-owned TLS PG target:exact34-table row hashes/key/password/recovery/operator/network matched. Helper/container/network cleaned/listeners closed; app remainsTLS/NOCREATEDB/NOSUPER and backup timer enabled.48 other Nginx hashes/18 container IDs/HBA/env/keys/static/venv preserved. Protected socket parent0750root:www-data/final0660/no extraACL, actualwww-data access/nonmember denial passed. Independent Windows confirmed maintenance503/reopenedBasic401/shell200/private404, origin/helperports unreachable and five other sites200 (reachability only).

See [deployment evidence](docs/operations/document-business-preview-evidence-2026-11-03.json) and [source evidence](docs/operations/document-business-source-evidence-2026-11-03.json). Narrow B2b/B2c internal services are implemented/sourceverified/previewdeployed; feature remains disabled. Four metadata HTTP operations/B3 transport, useful ingestion/UI, browser/keyboard/staff/owner-phone import, clinical/finance/MCP/dataops/full hospital release remain OPEN. Next freeze B3 page/action/API/permission/failure contract with scenario/threat/test reviews before executableRED/code. No completed foundation/bootstrap/schema/admission/business rollout repetition. This final documentation-only record does not restart the app.

## Audited metadata business services source verified —3 November2026

Scheduled continuation authenticated primary98%/weekly39% remaining after the saved2November09:50:43UTC cooldown elapsed; subsequent85%/37%, no waiver/reset credits. Fresh review verified the prior creator403-before-receipt409 and patient-scoped intent-lock fixes with no new Critical/Important finding. Actual four regression tests now4pass3.63s. The corrected lost-ack test and full154-case business suite passed153/1SQLite-onlyskip59.00s, including real races/LOCAL controls/constraint/final-selection and labelled acknowledgement fault cases. Root final isolated TLS PostgreSQL17.11 backend:1683pass/7SQLite-onlyskips/168subtests181.11s, check0/no migration drift. Helper/container/network removed/15549closed/live service active. Root19tests21.965s and15edge-source tests0.180s passed.

Implemented narrow B2b: four raw-input services, current exact-branch authority, serialized quota/idempotent receipt/state logic, mandatory disclosure events and bounded detached JSON after known phase-B commit; three fixed409 errors and generic429retry ceiling3600. Admission/B1/schema/settings/grants/HTTP/OpenAPI/frontend runtime remain unchanged. Four JUnit EXPLAIN properties were retained and inspected on31060synthetic rows; timings active20=0.080ms, rolling1000=0.918ms, firstkeyset=0.093ms,nextkeyset=0.087ms. These measurements are not capacity promises. Known isolated maintenance fallback/intentional settings warnings and xunit2 property warnings are recorded; properties actually exist.

See [source evidence](docs/operations/document-business-source-evidence-2026-11-03.json) and [query plans](docs/operations/document-business-query-plans-2026-11-03.json). This supersedes the old WIP verification status, not historical RED/stop evidence. Exact completed-source push/CI and [reviewed source-only preview rollout](docs/implementation/document-business-preview-rollout-plan.md) remain pending. Recorded live833ffc67/core0009/effectiveFalse is still separate; no new code deployment, live business/admission invocation or activation occurred. B3 four HTTP operations/ingestion/UI/browser/staff/phone/full release remain open.

## Fresh usage stop and business-service WIP —2 November2026

Authenticated at2026-11-02T04:20:43Z: primary10%/weekly44%remaining. Mandatory stop: no new implementation/review/assignment/deployment before2026-11-02T09:50:43Z (2November3:20:43PM IST), then only if all applicable windows>10. Owner NOW CONTINUE predates this fresh stop; no waiver/reset credits. Historical stops/resumes remain preserved. Active implementation agent interrupted; other specialists finished, no running team to duplicate. Existing heartbeat is updated for best-effort continuation under the deadline; no cloud/PC-availability guarantee.

Before stop: B2b frozen5293141/CI41386382492success,144literal precodeREDcases; actualisolatedTLS PG17.11 RED2133fail/10pass/1skip12.08s/noerrors. Initial new business engine plus exact three409/generic429extension passed portable187/30PGskips8.47s/check0/nodrift. Initial actual-service150-case run148pass/1fail/1skip40.69s. The failure was an invalid zero-rollback expectation after actualCOMMIT+simulatedlostACK: DjangoAtomic attempts an idle rollback that cannot undo the commit. Fixture corrected to one framework attempt while retaining independent persisted-state/driverdiscard/retry assertions; actual rerun pending. This is not full acceptance.

Independent source review found two Important defects: withdrawal creator403 ordering versus receipt409 and foreign-patient intent locking without a patient predicate. Four new actualPG regressions reproducedRED2.27s before fixes. Minimal edits are present at interruption, but coveringGREEN/re-review is NOT performed. Static test review also added6genuine interphase identity races and pre-first-business-User LOCAL control inspection; minute-boundary clocks fixed without replacing real monotonic/server timers. Current suite154cases. Two actual quota/keysetEXPLAINtests passed with31060syntheticrows, but raw record_property plans must be retained on rerun using JUnit before query acceptance.

[Recoverable WIP receipt](docs/operations/document-business-checkpoint-2026-11-02.json) pins source hashes/results/gaps. First resume: verify the4review regressions on current edits, scopedre-review, actual154business/race/fault/query suite with savedplans, fullactualbackend/check/nodrift and finalsource review. Then exact completed-sourcepush/CI/reviewedpreview/live/restore/MD gates. This checkpoint is NOT a release candidate or completed code change; do NOT deploy it. No duplicate B1/B2a/schema/bootstrap/admission work. Recorded live stays833ffc67/core0009/flagFalse, with no live business/admission/activation/migration/policy mutation; helper/container/network15549 cleaned and service active after completed runs. B3HTTP/ingestion/UI/browser/staff/phone/fullrelease remain open.

## B2b executable RED verified —2 November2026

Five business test files now precede production:70rules/services,50actual-service races,24fault/encoder/query cases. Portable rules/services36expectedFAIL/10pass/24PGskips2.92s; race50PGskips3.27s and fault24PGskips2.48s establish collection only. Existingadmission36pass6skip4.44s after the sole obsolete generic constructor-negative parameter61→3601, with phaseA emissions unchanged. RootactualisolatedTLS PG17.11 RED2:133expectedFAIL/10pass/1SQLite-onlyskip/0errors/1knownmaintenance-fallbackwarning12.08s.127 failures are absent businessmodule, six are the narrow safe-error extension. EarlierRED1 had two queryfixture setup imports and was corrected/rerun before code. See [literal RED evidence](docs/operations/document-business-red-evidence-2026-11-02.json).

GREEN implementation is assigned only new document_services.py and three409/generic429constructor amendments in document_authority.py; no completed code/actual-service acceptance is claimed. Actual race/fault/EXPLAIN scenarios remain unverified until they execute against production behavior, followed by full regressions/source review/exactCI/reviewedpreview/live/MD gates. The guarded helper/container/network was cleaned,15549closed and existing preview service active. Recorded live source833ffc67/core0009/flagFalse unchanged; no live admission/business/activation/deployment. Four metadata HTTP operations stay planned.

## B2b business contract frozen —2 November 2026

Owner requested CONTINUE after five-agent MD reconciliation d4ec830/CI41384525175success. Completed B1/B2a-S/A/L are consumed unchanged. Three disjoint read-only contract, transaction/security and scenario/test reviews approved the [new B2b plan](docs/implementation/document-business-plan.md) after coordinator rulings; no Critical/Important design blocker. This freeze is not implementation or runtime acceptance.

Four raw-input services in new document_services.py will call admission once and privately own the second durable transaction, current exact-branch authority, quotas/replay, mandatory disclosure audit and known-commit detached JSON. Only the shared safe error vocabulary/range is amended: three existing-contract409 tuples and generic retry1..3600, while actor limiter actual emission stays1..60. Read authority does not imply write capabilities; final exact-branch write conjunction is materialised separately. Fingerprint mismatch409 precedes matching-receipt linkage corruption503. Original budget/lock order/final constraints and sampled session/network guarantees remain; postcommit flag/budget withholding retains actual effects. No single-use proof or5second COMMIT/HTTP promise.

Task1/3 actual executable RED tests precede production. No service success/race/fault/query-plan result exists yet; prior1530PG/132frontend are foundation evidence only. Current recorded preview833ffc67/core0009/flagFalse is unchanged. No model/migration/dependency/settings/grants/HTTP/OpenAPI/frontend/activation change is planned. B2b/B2c source tests/review/CI/reviewed preview/live/records remain pending; four metadata HTTP operations and ingestion/UI/full release remain open.

## Current task completion map —2 November 2026

Owner requested an existing-MD-only consolidation with five agents (coordinator plus four independent reviewers, in batches within the active-slot limit). No new application work or runtime change is included. [HMS current inventory](HMS.md#consolidated-current-status-2-november-2026) lists all delivered capabilities and limits; dated checkpoints below remain historical evidence.

| Task | Current disposition | Remaining work |
|---|---|---|
| 00 Documentation | Baseline complete; current consolidation under verification/publication | Keep records synchronised for each change |
| 01 Foundation/tooling | Implemented and verified; included in restricted preview | Future dependency changes and release gates remain separate |
| 02 Identity/access/MFA/audit | Bounded staff, session/MFA/recovery-code and history APIs/UI implemented, verified and preview deployed | Human recovery, comprehensive read/immutable audit, full role/field matrix and staff acceptance |
| 03 Network policy/edge | A–D and bounded preview StageE implemented/verified/deployed | Browser/keyboard/staff, broader recovery and future file/MCP enforcement |
| 04 Reception/documents | Reception/retry/check-in delivered; dormant schema/B1/B2a-S/A/L delivered | B2b audited business services, B3 four metadata HTTP operations, safe ingestion/storage/scanner/UI, broader queue/merge/payer scope |
| 05 Clinical approval/events | Planned; check-in encounter record is only a primitive | Full clinical drafts/signing/orders/event lifecycle |
| 06 Therapy | Planned | Courses, resources, execution and source-linked charges |
| 07 Admissions/transfers | Bed inventory and initial atomic allocation primitive delivered | Full stay, transfer, reservation, exclusivity and accommodation lifecycle |
| 08 Nursing/discharge preparation | Planned | Reviewed nursing and discharge workflows |
| 09 Stock/procurement | Planned | Custody, ledger, batches, expiry and procurement |
| 10 Dispensing/returns | Planned | Source-linked supply/return and charge reconciliation |
| 11 Finance | Planned | Tariffs/packages/bills/payments/refunds/accounting controls |
| 12 Coverage/discharge | Planned | Payer cases, settlements and safe operational clearance |
| 13 Full/module data recovery product | Planned; operator database+key restore drills verified separately | Privileged jobs/manifests/module dependency and restore workflow, encrypted off-host recovery |
| 14 Import/export | Planned | Staging, validation, permissions, bounded export and migration |
| 15 Remote MCP | Planned | Scoped auth/transport/tools and real compatible-client tests |
| 16 Reporting/integration | Planned; research/definitions and deferred boundaries documented | Validated metrics/projections; actual call-center integration deferred |
| 17 Hardening/rollout | Restricted synthetic preview infrastructure and bounded security/restore gates verified | Mixed-load/capacity, full recovery/security/usability and authorised real-data cutover |

Latest application source/recorded preview `833ffc67b1d2f0cc0ffcd1b228d2afa33023154c`, core0009; latest audited documentation baseline `ae09652ac66dba4d981961687d52861910f1bca7`. Exact source CI41307928230 and documentation CI41308824615 passed all three jobs. Source totals1530PG/6SQLite-onlyskips/168subtests;132frontend/typecheck/build;19root/15edge/schema/Compose/docs. No suites or live probes are newly rerun by this consolidation. [Latest preview evidence](docs/operations/document-admission-preview-evidence-2026-11-01.json) records the actual1November runtime verification. Metadata flag stays False;46implemented HTTP/fourplanned unchanged.

First unfinished development, only after the latest cooldown deadline and all windows>10: four review-regression GREEN checks on preserved WIP, scoped review and full actual-service/whole-backend acceptance. Initial B2b RED is complete; current edits are not accepted/deployed. Do not repeat B1, B2a-S/A/L, bootstrap or completed rollout. Document business/disclosure success is not granted by the internal admission proof. Full hospital release and live browser/staff/owner-phone acceptance remain unchecked.

## Durable admission preview deployed —1 November 2026

The restricted synthetic preview now runs application source `833ffc67b1d2f0cc0ffcd1b228d2afa33023154c` at `/opt/hms/releases/preview-20261101-833ffc6`, retaining core0009. The document metadata flag is an actual boolean False under the retained environment (key absent, default False). No migration, DDL, build, dependency install, policy change, reenrollment or live admission invocation occurred. This closes the narrow B2a-L implementation, source verification and preview deployment gates; audited business services and metadata HTTP remain planned.

Exact source CI [41307928230](https://github.com/prarit0097/HMS-MANAGEMENT/actions/runs/41307928230) passed all three jobs with decoded checkout identity: 1,530 PostgreSQL tests, six SQLite-only skips, 168 subtests in79.55s;132 frontend tests plus typecheck/build;19 root and15 edge tests plus schema/Compose/docs checks. Separate actual isolated TLS PostgreSQL verification passed the same1530/6/168 in105.29s. Final independent post-fix review approved the rollback-only/closed guard and known-commit semantics with no Critical/Important findings; it did not rerun tests.

All220 committed files were verified against canonical Git blobs before and after rollout. Windows archive line-ending conversion was caught before staging and replaced; artifact SHA256 `9dcc834fd5b79826030b17e763db1a7db75396a8bae783c5dd8fbbc4d359b0d9`. The restored rehearsal exactly matched all34 source tables before auth. A genuine default-False admission committed one allowance, independently observed as count1, then returned503 without a token or patient/document/receipt/event/audit access; all other tables remained unchanged during that call. Prior dfaf source then passed real password/TOTP/session/read/logout with the nonempty allowance retained. These writes occurred only in the isolated restore.

HMS-only maintenance ran from 2026-11-01T12:52:59.188496+00:00 to 2026-11-01T12:53:18.185052+00:00; source switched at 2026-11-01T12:53:09.507952220Z. Two candidate workers, exact source paths and old-worker absence passed. All34 tables and rows matched the quiesced baseline across the source switch before expected auth probes. Existing live allowance rows remained exactly unchanged (zero rows), and the flag stayed False. Live HTTPS checks passed Basic/session separation, MFA challenge/TOTP, pending denial, secure cookies, CSRF denial, CurrentUser grants, network/history/scoped reception reads, bed101+ pagination, branch denial, logout, protected static hashes/HEAD/range/wildcard-no304 and private-route spoof denial. Planned metadata paths remain404.

The post-change backup checksum/list and fresh TLS restore passed exact row-hash equality across all34 tables, current password/recovery/operator/network state and actual factor decryption. Live120 beds/zero patients/nine recovery-code rows/network revision6/no pending were preserved as the fresh baseline; no historical count was imposed. Expected authentication/session/last-login/audit deltas are separate from source-switch preservation. Fresh48 other Nginx hashes,18 container identities, retained HBA/env/keys/static/venv and socket parent0750/final0660/no extra ACL passed. www-data access and nonmember denial passed; isolated resources were cleaned. Independent Windows checks confirmed maintenance503, reopened shell/Basic/private routes, private backend/DB/helper port isolation and five other sites reachable200. These reachability checks do not prove response-body equality or a live outage matrix.

See [preview evidence](docs/operations/document-admission-preview-evidence-2026-11-01.json) and [source evidence](docs/operations/document-admission-source-evidence-2026-11-01.json). B2b business/disclosure audit, B3 metadata HTTP, ingestion/UI and full hospital release remain OPEN. Browser/keyboard/staff walkthrough and owner phone authenticator import remain OPEN.46 HTTP operations implemented/four metadata operations planned are unchanged. Next work is fresh B2b design/contract and scenario, threat and test gates before RED/code. This documentation publication does not restart the verified application.

## Historical source-publication snapshot —1 November2026 (superseded by deployment above)

Frozen B2a-L is implemented in document_access.py using prior portable preparation/error/preflight/defaultFalse foundation. The single rawarg factory rechecks original session/global authority, validates B1 scalars before flag/network, owns default-only PostgreSQL17 outerdurable phase with LOCAL2s/3s/5s controls, UserNOKEY→existingIdentity→rate locks and fixedUTCminute60. It forces constraints before final fresh authority/network/expiry/budget/typedflag checks, including saturated decisions, and writes nothing afterward. Knowncommit alone can mint immutable exact-object proof. ValidFalse seen atentry/precommit/postcommit retains the committed increment then503; saturatedFalse429 requires the same finalauthority pass. Unknown COMMIT/rollback closes the suspect connection with no result/refund/retry. No patient/document/receipt/event query, business success, HTTP or disclosure authority is provided.

Routerfixture badimport was corrected afterresume; freshportableRED5missingpublicfactory/31pass/6skip8.00s preceded writer. Initial actualPG74pass/1skip39.12s passed. Independent review then expanded missing flag/budget and in-flight identity/grant/constraint/ack acceptance. Root reproduced a real Django silentrollback bug: normal atomic exit could mint without COMMIT, literalPG1RED1.75s; pre-exit rollback-only/closed guard now refuses503. Finalcorrectedsource actualisolatedTLS PG17.11 full1530pass/6SQLite-onlyskips/168subtests105.29s/check0/nodrift includes all finalcases. Timeoutsubset12pass19.95s proves realservercontrols, synthetic-labelled deferred-trigger wait with actual savednetwork graph and injected wallclock crossing, and separately labelled realcommit/rollback plus lost-ack exceptions. Finalportable153pass/6PGskips18.04s. One known isolatedmaintenanceDBfallback and two intentionalDATABASESfixture warnings documented; no live DB/HBA/role touched. Helper/container/network/15549 cleaned, priorpreviewactive.

See [source evidence](docs/operations/document-admission-source-evidence-2026-11-01.json). Source review was bounded before the root-found correction; reproducingRED/finalfullGREEN verifies its fix, not an invented post-fixapproval. Schema/core0009, B1, grants, HTTP/OpenAPI/page-map/UI/dependencies/infra unchanged.46HTTPimplemented/fourmetadataoperationsplanned remain. Currentrecordedpreview remainsdfaf3e0/core0009: new admission code is NOTYETDEPLOYED at sourcepublication. Next exactpush/CI then [reviewed source-only admission rollout](docs/implementation/document-admission-preview-rollout-plan.md), isolated defaultFalse-retainedcount503/prior-app nonempty-rate proof, live no-invocation/rate preservation and postrestore/key gates. B2b/B3/ingestion/UI/browser/staff/phoneimport/fullreal-data release remainOPEN.

## Owner resume —30 October2026,17:11:32IST

Owner explicitly requested CONTINUE. Authenticated primary98%/weekly81%remaining at2026-10-30T11:41:32Z; saved28October13:35:33UTC deadline elapsed. No cooldown waiver/resetcredit required; originalstop/history preserved, sameheartbeatACTIVE. Previous specialists finished before newdisjoint assignments. Resume pendingB2a-L fromaa69a69WIP; fixconcrete routertestfixture thencomplete durableadmit/proof underfrozenplan. Portablefoundation is notrepeated. Recordedpreviewdfaf3e0/core0009 stays separate; completed schema/authority/bootstrap/rollout are not newassignments. Futurefresh<=10 still mandates330minutes.

## Fresh usage stop and partial admission checkpoint —28 October2026

Authenticated at2026-10-28T08:05:33Z: primary10%/weekly86%remaining. Fresh mandatory stop, no new implementation/review/assignment/deployment before2026-10-28T13:35:33Z (28October7:05:33PM IST), thenonlyallwindows>10. Earlier07:17:44explicitownerresume waivedONLYold10:40deadline and predates this stop. Originalhistorypreserved/noresetcredit; sameheartbeatACTIVE330minutes best-effort. Allspecialistsfinished; ownedtestprocessescompleted. Onlycheckpointverification/publication followsstop.

Completed earlierthisresume: authorityB2a-A dfaf3e0/core0009 implemented/verified/deployed with exactCI40650311525SUCCESS1445PG/5SQLite-skips/168subtests,211file/twoworker/noDDL/34tablepreservation/liveMFA-CSRF-CurrentUser/read/logout/static/private/metadata404/postrestore/key/other48configs18containers/HBA evidence. Deploymentrecord6f51ba8 and frozenadmissionpland035b0e pushed/remoteverified. Live remainsdfaf; no repeatbootstrap/schema/authority rollout.

NextB2a-L has TESTSONLY initialRED: portable31fail5pass6PGskips12.77s; actualisolatedPG57fail5pass1SQLite-onlyskip10.14s missingfeatures, not race/timeoutacceptance; concurrency13PGskips6.71s/timeouts8PGskips5.43s locally. KnownisolatedmaintenanceDBfallback warning, helper/container/network/15549 cleaned/liveactive. Bounded WIPportablefoundation thenimplemented: private immutable commandprep, exact8error table/read-onlyoriginalcontextpreflight, defaultFalse setting. No publicadmit, limiter/commit/token/business/HTTP writer or fake stub was added. Focus31GREEN/11deselected11.41s, existingauthority/grant/B1regressions735pass15.29s/check0/nodrift. WholeadmissionstillRED5fail31pass6skips11.69s: fourmissingpublicadmit plus one routerfixtureimportbug maskedbyinitialmissingmodule. Rootattemptedfixturefixfromwrongcwd didNOTapply; routerstillusesnonexistent synthetic.unsupported.Router. Correcttoaconcreteinertunsupportedrouter afterresume, thenverifyguardwithoutimportfailure. Laterrepeatlogfilename contains 'fixed' but is not evidenceoffix; rawresultretained. See [WIP checkpoint](docs/operations/document-admission-checkpoint-2026-10-28.json).

This is incompleteWIP, NOT a completedadmissioncapability or releasecandidate. CIisexpectedREDuntilremainingwriter/testsareGREEN; doNOTdeploythischeckpoint orrestartunchangedverifiedpreview. Firstresume: fixrouterfixture, inspectpreservedpartialsource/tests/frozenplan and currentGitCI, thenimplement durableadmit/limiter/knowncommitproof underexactcontract; actualPGcounts/races/LOCALtimeouts/labelledunknownack, freshreview/fullregression/push/exactCI/reviewedpreview/live/MD follow. DoNOTrepeatalreadyGREENportablefoundation or completedB1/schema/A. ParentB2b/B3/ingestion/UI/fullHMS and browser/staff/ownerphoneimport remainOPEN. Preserveprivatehandoff/Basic/network/keys/otherapps.

## Freeze durable document admission —28 October2026

After authoritydfaf3e0/core0009 liveverification and record6f51ba8 push/remoteverification, coordinator froze [B2a-L admission plan](docs/implementation/document-admission-plan.md) after independent scenario/test and security review. Next files: document_access.py; narrowlyscoped authoritypreflight/error extensions; defaultFalse settings boolean; three disjoint newtestmodules. No schema/B1/role/business/HTTP/UI work. DefaultDB/no routers/PG17, rawargpublicfactory, immutableprivateprep, originalbudget, actorNOKEY/identity/rate locks, knowncommit-only proof and sampledfinalselection are pinned.

Rulings: freshunlocked preflight keeps SAMEcontext and returns only detachedobservation, not lock/patient/admission proof. Validation precedes flag/network (afterauth/global). ValidFalse observed at anyofthreeentry/precommit/postcommit samples yields retained503 afterknownincrementcommit; saturatedFalse429 onlyafterfinalauthoritypass. Explicit body/exit/ack markers prevent assuming rollback from DatabaseError; uncertainrollback/COMMIT discardsconnection/noresult/noautorefud/retry. Isolatedconstraint-wait and lost-ack simulations must be labelled; realtransaction5s timeout is distinguished from statement3s timeout. All executableRED/GREEN/actualPG/review/push/preview/live/docs gates remain OPEN. Currentpreviewdfaf unchanged by planning.

## Read-only document authority deployed —28 October2026

Restricted synthetic preview now runs source/releasedfaf3e0a508863293e4d7fa1aeae7642cf5526de at /opt/hms/releases/preview-20261028-dfaf3e0, retaining core0009. Source switch 2026-10-28T07:36:08.871713597Z; maintenance 2026-10-28T07:35:47.752088+00:00 to 2026-10-28T07:36:39.262785+00:00.211committed files/archive digest verified before/after switch; actualtwo candidateworkers/sourcecwd and oldworkerabsence verified. No migrate/DDL/build/bootstrap/reverse/reenrollment/policy mutation occurred. All34tables/rows/catalog were identical across the quiesced switch before expected auth probes; static/venv/env/keys/Basic/trustednetwork/proxy remained retained.

Exact candidatepush/remote verified and GitHubCI40650311525 all3jobsSUCCESS with decoded checkoutSHA:1445PGpass/5SQLite-onlyskips/168subtests58.91s/check0/nodrift;132frontend/typecheck/build;19root/15edge/OpenAPI/Compose/docs. Coordinator separate actualTLS PG run1445/5skips/168subtests86.14s and fresh source/security review precede rollout. Candidate restore check/no-drift/empty migrationplan and real prior+candidate password/TOTP/session/scopedread/logout passed retaining0009. Candidate clone also exercised genuine existing-owner raw context/locked samples/pure selection and exact CurrentUser delta against prior source. Earlier schema rollout is not repeated.

Live HTTPS passed Basic/session separation, MFAchallenge/TOTP/pendingdenial, securecookies, CSRF denial with otherwise-valid network command, exact receptiondocumentstrings and unchanged branchgrants, network/history/reception/bed101+/scope403/logout, protectedstatic HEAD/range/wildcard-no304/JS hash and private404 with spoofedheaders. Planned document paths remain404; grants expose ceilings, not HTTP readiness or clinicalsigning. Final revision6/noPending/rate0/120beds0patients and current9recovery-code rows preserved; nine is the legitimate post-owner-use baseline, never resettohistorical ten. No recovery code was consumed by rollout. Expected password/TOTP/session/last-login/audit deltas are distinct from switch preservation.

Post-change dump/checksum/list restored into receipt-owned TLS PG with exact rowhash equality across all34tables, retained currentpolicy/operator/password/recovery state and actual keyring decryption. Helper/container/network cleaned/portsclosed; liveNOCREATEDB/nonsuper/TLS and backuptimer enabled.48other Nginx hashes/18container IDs/HBA/privatekey/config/static hashes unchanged. Parent0750root:www-data/no extraACL and finalsocket0660, actualwww-data access/nonmember denial verified. Windows independently provedmaintenance503, reopenedBasic401/shell200/private404/spoofdenial,443reachable and backend/DB/helperports unreachable; fiveexistingpublicsites200 is reachability only.

See [live evidence](docs/operations/document-authority-preview-evidence-2026-10-28.json) and [source evidence](docs/operations/document-authority-source-evidence-2026-10-28.json). B2a-A is implemented/sourceverified/deployed for its narrow helper/grant scope. B2a-L durableadmission/defaultfalseflag, B2b audited businessservices, B3 fourmetadataHTTPoperations, useful ingestion/UI, clinical/finance/MCP/dataops and real-data release remainUNIMPLEMENTED/OPEN. Actual live browser/keyboard/staff walkthrough and owner phoneimport remainOPEN.50catalogued/46HTTPimplemented/4planned unchanged. Next freeze remaining admission/error/preflight/commit interfaces against verified helpers, then literalRED before code. Documentation-only records do not restart this app.

## Read-only document authority source verified —28 October2026

Implemented frozen B2a-A in new document_authority.py plus exactlytwo reception permission strings. Genuine configured DBsessions/defaultModelBackend are sampled read-only with current/fallback signed data+authhashes, activeactor/currentepoch/global same-branch conjunction, already-resolved actor/livecache and mintbinding. No auth.get_user/SessionStore.load/save/cycle/flush or read-side profile creation. Missing-onlylegacyepoch accepted onlycurrent0; explicitnull/bool/negative/string reject. Per-issued-object weakref proof rejects copy/replace/directly constructed context/samples. Policy descriptors are detached immutable tuples with sensitive repr suppression; final selection is pure (no clock/request/DB), selecting exact pending deadline and strict session expiry. Caller-owned transaction/actor NO KEY→existingIdentity lock precondition is explicit; helpers acquire no locks. Reception CurrentUser advertises onlythetwo planned grantstrings, without document readiness/clinical authority.

Literal RED reconfirmed63fail9pass6.12s before production. Independent review expanded missing permission/revocation/sampler-forgery/network-read-only/visibility tests and reproduced unresolvedSimpleLazyObject subclass evaluation:1RED7.61s, then minimal isinstance check GREEN. Final portable117pass8PGskips14.42s; independent117/8skips17.97s and freshsecurity15pass/90deselected6.40s. Root exactfinalsource actual isolated TLS PG17.11 full1445pass/5SQLite-onlyskips/168subtests86.14s/check0/nodrift, including8real identity/firstprofile/session/policy order cases. One known isolatedmaintenanceDB warning falls back onlyto receipt-owned appDB; no liveprivilege/HBA change. Helper/container/network/listener cleaned, liveactive. PriorfullSQLite1396/41skips/168subtests182.58s predates finalfix/testexpansion; finalPG+targeted evidence is authoritative. Root19tests30.616s/docs/API-map/links/whitespace passed. See [source evidence](docs/operations/document-authority-source-evidence-2026-10-28.json).

No schema/B1/flag/limiter admission/patient/document/receipt/audit service/HTTP/UI/storage/dependency/infra change.50catalogued46HTTPimplemented4metadataAPIsplanned unchanged. ParentB2a-L/B2b/B3 remainsDRAFT/unimplemented; helper samples alone neverauthorise patient disclosure. Source review is bounded; it does not attest live/browser/staff/recovery. Historical source-publication state (superseded by the latest deployed section): live was3dd803f/core0009 pending exactpush/CI and [reviewed source-only rollout](docs/implementation/document-authority-preview-rollout-plan.md), backup/restore/live checks complete. Fresh inventory found9recovery-code rows after owneractivity (previous10 historical),120beds0patients/network6nopending/rate0/TLS/NOCREATEDB/nonsuper, actualretained-key decryption/password/operator passed; preserve currentstate, neverresettohistorical counts. No new app deployed by source tests.

## Explicit owner resume —28 October2026,12:47:44IST

Owner explicitly requested `CONTINUE` after the saved cooldown notice. Authenticated primary99%/weekly100%remaining at2026-10-28T07:17:44Z. This later owner instruction waives ONLY the current10:40:38UTC earliest-resume deadline from05:10:38UTC stop; original stop/deadline/history retained. Recovery alone did not waive it; explicit owner resume supplies authority. No reset credit consumed. Same heartbeat ACTIVE; future fresh<=10% still requires330minutes. No duplicate team; all previous specialists completed.

Resume frozen B2a-A from literalRED checkpoint83f4e5b, not repeated schema/bootstrap/rollout. Live recorded3dd803f/core0009 remains separate from tests-only branch. Next authority module/two reception grants -> GREEN/actualPG/freshreview/fullregressions/verifiedpush/exactCI/reviewedpreview/live/MD. ParentB2a-L/B2b/B3 remain unfinished; preserve otherapps/keys/Basic/network and openbrowser/staff/import gates.

## Fresh usage stop and authority RED checkpoint —28 October2026

Authenticated at2026-10-28T05:10:38Z: primary9%/weekly76%remaining. Fresh mandatory stop; no new implementation/review/assignment/deployment before2026-10-28T10:40:38Z (28October4:10:38PM IST), then only allapplicablewindows>10. Earlier explicit continue lifted the manualhold but predates this newstop. Noresetcredit; historicalpause/deadlines/resumes retained. Same heartbeat ACTIVE330minutes for best-effort continuation; all specialists finished, no owned worker/test process remains. Checkpoint publication only follows this stop.

Firstpending work now has literal TESTS-ONLY RED: portableauthority60fail5.32s all absentmodule (inside test bodies, no collection/setup failures); grants3fail9pass3.20s missing exactlytwo reception strings; actualisolated TLS PG17.11 fourfail1.74s absentmodule before any raceexecution, one documented isolatedmaintenanceDBfallback warning. PortablePGmodule4explicitSQLite skips3.74s. Initial seedednetwork singleton testfixture duplicate was corrected before final portableRED. No document_authority.py, permission productionchange, flag, limiter/service/API/UI implementation was written. Test-only checkpoint is expected to fail CI until GREEN; do not call this completed source capability or deploy failing-test state as a new app. See [RED checkpoint](docs/operations/document-authority-red-checkpoint-2026-10-28.json). Frozenplan ownership now has three disjoint test modules.

Live preview remains verified3dd803f/core0009 from this turn; rolloutad6abbd and authoritydesignf53b911 were pushed/remoteverified. ActualPG RED ran only in receipt-owned isolatedhelper and was cleaned (port15549closed); live service active, no live DB/source/config/migration/grant change from tests. Prior202sourcefiles/MFA-CSRF/read/logout/static/network/postbackup34tablerestore/keys/48otherconfigs18containersHBA evidence stands. Browser/staff/authenticatorimport remainOPEN; owner asked loginhelp and was directed privately to saved recovery/authenticator handoff, no secret published or code consumed by agent for that request.

Resume: inspect latestcheckpoint/currentGitCI/frozen document-authority-plan.md and preservedtests/REDreceipts, then implement only frozen authority helper plus receptionstrings, run GREEN/actualPGraces/fullregression/freshreview/exactCI, verifiedpush and reviewedpreview/live/docs. Do not repeat B1/schema0009/bootstrap/rollout. ParentB2a-L/B2b/B3/fullHMS remainunfinished. Preserve secrets/Basic/network/otherVPSapps. No new work until deadline and authenticatedusage recovers.

## Freeze document authority foundation —28 October2026

After completed3dd803f/core0009 rollout, coordinator reconciled parent metadata/admission/service plans and froze [B2a-A authority-only plan](docs/implementation/document-authority-plan.md) following fresh scenario/test and threat review. Scope: new read-only document_authority.py, two reception permission strings in authorization.py, genuine-session/currentgrant/immutable-network/pure-selection tests. No limiter/flag/business/schema/B1/HTTP/UI change. Existing owner-selected shared feature checkout retained; root alone Git/VPS.

Decisions: genuine exact DBSessionStore/defaultModelBackend only; no auth.get_user or SessionStore.load/writes; already-resolved actor plus existing live session cache, absentcache401; missing-only legacy epoch versus explicitnull401; current/fallback signed-session and auth hashes checked read-only. Per-issued-object weakref proof rejects copy/replace contexts and samples; immutable policy tuples/repr suppression; pure selected_at check performs no clock/request/DB I/O. Sampler verifies transaction presence but caller lock ownership remains a trusted precondition, not a fabricated proof. ParentB2a-L remainsDRAFT with provisional saturated decision followed by final authority pass and postcommit false/malformedflag retaining allowance503.

This is design freeze only. LiteralRED, implementation/GREEN, actualPG/source review/fullregression and mandatorypush/preview/live/docs gates remain OPEN. Current preview stays3dd803f/core0009. No implementation or new runtime result claimed.

## Dormant rate schema deployed —28 October2026

Restricted synthetic preview now runs application source3dd803f844b47aaa67fbd0cdc6be22185bba344c at /opt/hms/releases/preview-20261026-3dd803f with core0009. Maintenance ran 2026-10-28T04:57:58.145169+00:00 to 2026-10-28T04:58:43.251315+00:00. All202committed candidate files/archive digest were verified before and after switch; two candidate workers and old-worker absence checked. Existing venv/static/env/keys/roles/Basic/network/proxy remained unchanged. This supersedes the dated26October pending-rollout record; original pause/history stays preserved.

Fresh three-role review and decoded exactCI40267300944 bound3dd803f:1320PGpass/5SQLite-onlyskips/168subtests43.76s/check0/nodrift;132frontend/typecheck/build;19root/15edge/contracts/Compose/docs. This is newly inspected CI evidence, not a new local full-app suite. Fresh isolated restored0008→0009 and quiesced live migration each preserved all33preexisting tables/rows; only expected migration1/contenttype1/permissioncatalog4 additions, no user grants. Actual new table has3columns/5constraints/zero rows. Isolated old-source realpassword/TOTP/session/network/history/reception/logout closes the earlier probe-only rollback evidence gap; rollback retains0009 and never automatically reverses/restores older DB history.

Live HTTPS checks passed Basic/session separation, real password challenge/TOTP, pending-session denial, secure cookies, CSRF denial with valid authorised network command, private-route404 despite spoofed headers, protected shell/static HEAD/range/wildcard-no304/hash, scoped reception reads/bed101+/foreign-branch403/logout. No policy apply/confirm/revert, reenrollment, recovery-code consumption or role change occurred; final revision6/noPending,120beds/0patients/10recovery hashes retained. Expected authentication/session/last-login/audit changes are separated from migration preservation. Post-change dump restored into receipt-owned TLS PG17.11 with exact row-hash equality across all34tables,0009/emptyrate/password/recovery/operator/policy and actual enrolled-secret decryption. Helper resources/ports cleaned, live app NOCREATEDB/nonsuper and backup timer enabled.

48other Nginx config hashes/18existing containerIDs/sharedHBA preserved. Windows separately verified maintenance503, reopened Basic401/shell200/no304/private404, public443 reachable and backend/DB/helper ports unreachable; five existing public sites returned200 (reachability only). Socket preflight0666root:root under unchanged protected0750root:www-data parent follows the approved effective-principal recreation model; final0660root:www-data and www-data success/nonmember denial verified. One preservation assertion initially counted enabled-site symlink maintenance bytes as unrelated drift: kept503 closed, proved exact alias/expected bytes, repeated readiness/preservation then reopened. Windows inline probe quoting failed initially; corrected script passed while closed. No schema/source/security fix or database retry/reverse was needed.

See [redacted live evidence](docs/operations/rate-schema-preview-evidence-2026-10-28.json) and [bounded rollout plan](docs/implementation/rate-schema-preview-rollout-plan.md). The dormant schema adds no documentAPI/grant/admission/UI capability;50catalogued/46implemented/4planned operations unchanged. Actual live browser/keyboard/staff walkthrough and owner authenticator import remain OPEN; full clinical/finance/MCP/dataops/ingestion/real-data release unfinished. Next: reconcile parentB2a authority/admission contract with deployed schema, fresh scenario/security/test review, then freeze before RED/code. Documentation publication does not restart unchanged verified app.

## Owner resume —28 October 2026,10:24:49IST

Owner explicitly requested `continue` at2026-10-28T04:54:49Z. Authenticated primary99%/weekly90%remaining lifts26October04:10:34UTC manualhold. No active cooldown waived or reset credit consumed; history retained. Same heartbeat ACTIVE. First task is pending staged3dd803f/core0009 reviewed rollout, preserving522f00d until gates pass; parentB2a remainsDRAFT. Three disjoint read-only specialists review source/CI/security/acceptance; coordinator alone Git/VPS. Future fresh<=10% retains330minute stop rule.

## Owner pause —26 October2026,09:40:34IST

Owner explicitly requested save/stop to preserve remaining usage at2026-10-26T04:10:34Z. Authenticated primary22%/weekly33%remaining. This is a manual hold, NOT a fresh<=10% stop; no new330minute deadline. No implementation, review, assignment, deployment or automatic continuation until later explicit owner resume. All specialists completed; no owned test process remains running. Native continuation is PAUSED; historical threshold/scheduling records retained, no reset credit.

Source3dd803f844b47aaa67fbd0cdc6be22185bba344c is committed/pushed/remoteSHA verified, exactCI40267300944 completedSUCCESS (run status verified; logs not newly decoded). Root actualPG1320pass/5SQLite-onlyskips/168subtests51.85s/check0/nodrift withone documented isolated-maintenance warning; focusedSQLite744pass/2PGskips10.55s, independentreview744/2skips10.26s/no ImportantCritical. Local19root9.719s and docs/link/whitespace/privatecredential checks passed. B2a-S dormant schema/0009 verified; no new API/grants/flag/admission/UI capability. ParentB2a remainsDRAFT.

LATEST CODE IS NOT YET DEPLOYED: running preview remains522f00d/core0008, active and unchanged. Candidate /opt/hms/releases/preview-20261026-3dd803f is staged; sourcearchiveSHA427ec1392f1bbcc867aeb1e54445a5016cec50f052ec1d724b4e248bc2af3ce2. Fresh private backup/baseline and successful restored-copy rehearsal are under /opt/hms/backups/rate-rollout-20261026. Actual clone upgrade0008→0009 preserved all33preexisting tables/rows, with expected catalog additions only (migration1/contenttype1/permissioncatalog4, not user grants); empty rate table, nonempty reverse refusal, actual key decryption, prior-source compatibility retaining0009, networkrevision6/noPending verified. Receipt-owned temporary PG resources removed/live service active. No live maintenance/migration/source switch was started. Existing static/venv/env/roles/keys/network/proxy/otherapps preserved.

First explicit owner-resumed task: authenticate limits/read currentGitCI/checkpoint and inspect exact candidate/backup receipts plus current runtime; do not rerun staging/bootstrap or assume an existing path is empty. Complete reviewed bounded0009 rollout under rate-schema-preview-rollout-plan.md: fresh final backup, short HMS-only maintenance, additive migrate, coherent source switch reusing unchanged venv/static/security configuration, MFA/session/network/read/logout verification, post-backup restore and other-app preservation; publish actual deployedSHA/evidence. Recheck policy/credential drift instead of overwriting it. Standing per-code rollout requirement is pending because the later owner stop takes precedence. Only then continue parentB2a authority/admission design/RED/code. No secrets/real data published or paid resources provisioned.

## Dormant rate-window schema source verified —26 October2026

Added DocumentMetadataRateWindow plus permanent ActorField/MinuteAligned, model discovery and additive0009 final reverse guard. Required actor cannot silently auto-allocate onSQLite; exact finiteUTCminute, count1..60, required fields/no defaults, FK/PROTECT and guarded quiesced reversal tested. Existing models/old migrations unchanged; old0008 refusal test now restores actual graph leaves in finally while retaining historical0007 target. No auth/grants/flag/admission algorithm/services/API/UI changed;50catalogued46HTTPimplemented4metadataAPIplanned unchanged. Parent admission stays DRAFT.

Actual literalRED39fail3.63s then actorRED49fail3.32s preceded code. SQLite744pass2PGskip10.55s; independent744pass2skip10.26s/check0/nodrift/no ImportantCritical finding. Root actual isolated PG1320pass5SQLite-onlyskip168subtests51.85s/check0/nodrift; one expected maintenance-db warning fell back only to the exact isolated app-owned DB, no live privileges/HBA touched. FirstPG1319pass1testfail60.80s was driver/server timezone mismatch in test hydration, fixed to exactSQLepoch without relaxing constraints. Fullwriter numeric-localguard manual-porting limitation explicitly tested; schema-only writer production imports and actual complete MigrationExecutor replay/guard pass. See document-rate-schema-source-evidence-2026-10-26.json. Source publication/exactCI and separate live0009 rollout are NEXT, not already deployed; current runtime remains522f00d/core0008.

## Required actor pre-GREEN correction —26 October2026

Tests-only literal RED39 failures3.63s verifies absent model/expression/0009; existing foundation79passed9.62s after true-leaf finally amendment. Production remained untouched. Isolated SQLite revealed ordinary integer PK silently auto-allocates missing actor, violating identity binding. Independent review and actual SQLite/PG revised probes approved permanent OneToOne subclass SQLitebigint-only type correction;25SQLite/25UTC+25ISTPG plus7required-column/actor cases, ProtectedError/replay/cleanup passed. Frozen plan amended before GREEN; NULL/omitted tests retained, PG type unchanged, no broader API/auth scope. Production stable-path acceptance remains to be implemented/tested.

## Owner resume and B2a-S schema freeze —26 October2026,09:06:11IST

Owner requested continue at2026-10-26T03:36:11Z; authenticated primary100%/weekly45%remaining, active/no cooldown/reset credit. Historical stops retained. Exact1edab14 CI40239798825 completedSUCCESS (run status verified; no new decoded count claim). Current deployed app522f00d/source66bfa remains unchanged; do not repeat rollout. Three independent roles handled schema plan, isolated prototype and scenario/threat review.

Frozen narrow document-rate-schema-plan.md adds only dormant actor-window model/permanent minute expression/0009/discovery plus tests and required historical0008 refusal-test leaf restoration. No runtime grants/settings/admission/API/UI changes. Actual isolated SQLite25 and PostgreSQL25cases in each UTC/AsiaKolkata connection timezone passed plus importable prototype serialization/DDL/replay/duplicate checks; isolated resources cleaned/live active. Initial SQLite fixture-format failure corrected without weakening SQL. Real production import/model/migration evidence must follow literal RED before code; parentB2a remains DRAFT. See document-rate-schema-feasibility-2026-10-26.json. Standing push->testedpreviewdeploy->liveverify->MD rule applies to the completed code change.

## Latest implemented source is live —26 October2026

The restricted synthetic preview at https://hms.praritsidana.com was switched at2026-10-25T22:12:49.774761Z (26October03:42:49IST) to release522f00d184165249b522c0c3a89bb782458e45e6, containing unchanged application source66bfa10160eae5342b0b64a601ad05b992d40753.195committed archive files were individually hash-verified against the running release; served JS bytes match the built artifact. Runtime is /opt/hms/releases/preview-20261026-522f00d with separate immutable venv, two loopback Gunicorn workers, core0001→0008 migrations, durable keyring, explicit existing security owner and separately audited network operator. No unfinished feature is enabled by deployment. Four metadata APIs stay planned;46HTTP operations are source-implemented.

Actual candidate evidence: old preview backup restored into receipt-owned isolated TLS PostgreSQL; migrations/check0/nodrift preserved120beds/zero patients/one org. Fresh isolated edge matrix363PASS includes actual baseline wildcard304RED, denial/fault/fallback/cleanup; same-worker socket lifecycle10PASS reproduces unsafe-parent access then root:www-data0750 denial through reload/recreate. Final live socket0660/privateparent0750. No privileged rollback worker is needed; fixed-deadline fallback is intrinsic. First live socket existence check raced asynchronous reload; maintenance stayed503, confirmed readiness/rights before opening, no repeated bootstrap/reverse migration.

Actual live HTTPS checks passed Basic+session separation, CSRF denials, no-store/security headers and static wildcard-no304/hash, private endpoints404, real own-account MFA enrollment/private recovery handoff, fresh password+TOTP202 and pending-challenge denial before verification, secure cookies, scope403, reception reads/bed101+, equivalent-policy preview/apply/confirm and apply/revert/history, final revision6/no pending, logout. No password rotation occurred. External Windows probes cannot reach8185/5548/18185/18186/15549.48other Nginx file hashes and18existing container IDs are unchanged; shared HBA hash unchanged. Daily backup timer enabled; post-change backup restored in an isolated TLS DB, actual enrolled secret decrypted with retained private keyring, password hash and10recovery-code hashes verified. Temporary DB/container/network cleaned; live app role remains NOCREATEDB.

Evidence: docs/operations/preview-update-evidence-2026-10-26.json and updated Hostinger/identity runbooks. Owner login/authenticator/recovery handoff is private, excluded from Git. Actual live browser/Basic-prompt/keyboard/staff walkthrough and owner importing the authenticator remain OPEN; API/byte checks are not React/browser proof. Destructive live denial/outage/deadline behavior remains isolated evidence. Restricted synthetic preview is NOT real-data hospital release; off-host encrypted recovery/clinical/finance/MCP/ingestion remain open. Documentation-only evidence commits do not restart this unchanged verified application. Next development: B2a final stable-path/PG ORM schema proof and exact freeze before RED/code. Final local publication checks:19root tests passed23.825s; links/page-action mapping and whitespace passed. External Windows HTTPS independently verified Basic401, shell200/no304/no-store and private routes404 under spoofed headers; five existing public sites each returned200 (reachability, not baseline body equality).

## Preview rollout plan approved —26 October2026

Three independent roles completed source/security/design/CI reviews; coordinator approved docs/implementation/preview-update-2026-10-26-plan.md for gated execution. Existing source exactCI3634a98 allgreen1276PG/132frontend/19root15edge. Fresh frontend build24modules1.41s completed locally. Actual isolated root-master/www-data socket lifecycle passed10checks, including unsafe-parent bypass reproduction and guarded-parent denial through reload/recreation; no global Nginx/TCP/live change. Existing www-data group remains trusted OS boundary, not per-app isolation. Stable parent root:www-data0750 plus finalsocket0660 selected. No privileged rollback worker needed because effective fallback selects persisted deadline intrinsically.

Candidate restore/migration/keys/owner/operator/live acceptance remain gates, not completed deployment. Plan uses separate venv, immutable source, canonical real static directory, existingorg/master, audited bootstrap, retained Basic/network restriction and failclosed recovery without reverse-history deletion. Next execute isolated backup-restore rehearsal and candidate checks before live maintenance/switch. New app source remains unchanged from66bfa.

## Scheduled rollout resume —26 October2026,03:30:14IST

Authenticated at2026-10-25T22:00:14Z after the owner's22:00UTC deadline: primary99%/weekly53%remaining; all windows>10, no resetcredit. Historical20:22:58stop and owner03:30override are retained. Resume is active. Owner's first task is the latest implemented-source update of the restricted synthetic Hostinger preview. Three independent specialist roles review rollout security/design, source readiness and exactCI/acceptance; coordinator alone Git/VPS.

Exact HEAD3634a98817e454b277e0786cddb0d99ad35d4ea8 GitHubCI40230849210 verifiedSUCCESS all3jobs, decoded1276PG/168subtests39.33s/check0/nodrift,132frontend/typecheck/build155ms,19root/15edge/schema/Compose/docs. Read-only VPS inventory confirms /opt/hms/current->releases/preview-20261023, hms-preview active, only core0001 applied; single existing synthetic previeworg/master. Existing runtime lacks MFA keys/owner/probe config. New owner/operator/keys/migrations/private-static lifecycle must be reviewed/provisioned before switch. Shared globalNginx workers arewww-data; do not change global identity or other sites. No deployment yet from this resume.

## Owner workflow and schedule override —26 October 2026,01:56:25IST

Owner explicitly requires every completed code change to follow verified GitHub push -> reviewed/tested VPS deployment -> live verification -> MD deployment record. Apply this to the existing restricted HMS preview at hms.praritsidana.com under /opt/hms, preserving all other VPS apps, credentials and access restrictions. Push is never proof of deployment; record actual source/runtime SHA and open gates. Failed checks stop rollout and are documented; do not bypass security, backup or rollback checks. Documentation-only commits do not require restarting an unchanged application.

Owner schedules work for26October2026 at03:30AM Asia/Calcutta (2026-10-25T22:00:00Z). This explicitly replaces ONLY the current01:52:58UTC earliest-resume deadline from20:22:58UTC stop; retain the original stop/history. Authenticated at2026-10-25T20:26:25Z: primary9%/weekly54%remaining. Expected recovery at03:30 is unverified; resume then ONLY if every applicable coding window is available and>10%. No new implementation/deployment before then, no reset credits and no fresh330minute deadline from this unchanged low reading. Future fresh<=10 stops still require330minutes. Same native heartbeat scheduled for03:30 local; execution is best effort requiring PC/Codex/repository/credentials available.

Owner requests maximum agents for faster completion: use all available concurrent slots for independent, disjoint tasks (currently4 including coordinator, hence up to3 child agents), with specialist roles in batches and no duplicate team. Coordinator alone handles shared Git and VPS mutations; never run conflicting deploy/migration agents. First resumed task remains latest-code preview rollout preflight/candidate/security/backup/rollback and actual live verification; then continue remaining implementation. No deployment happened during this scheduling update.

## Fresh usage stop and authorised deployment request —26 October 2026

Owner explicitly requested deploying all currently implemented code to hms.praritsidana.com and updating MD files afterwards. This authorises an update of the existing restricted synthetic HMS preview, preserving its separate /opt/hms boundary and all other VPS apps; it does not make unfinished features implemented or permit real-patient release. Deployment is now the first pending task, ahead of B2a development.

Authenticated usage at2026-10-25T20:22:58Z: primary10%/weekly55%remaining. Fresh mandatory stop; earliest resume2026-10-26T01:52:58Z (26October07:22:58AM IST), only with all applicable windows available and>10%. The earlier01:18IST resume predates this stop. No reset credit consumed; preserve historical deadlines. No new assignments, implementation, deployment or VPS mutation was performed after this reading. All specialist work had finished.

Latest published source/documentation b5ea87e857b9a17b37ae6c045bf1113c8f6179c4 was pushed and remoteSHA verified in the preceding turn. Application source66bfa remains distinct from last recorded deployed preview47b3618. This turn did not inspect the VPS and does not newly attest its runtime SHA. Latest-code deployment is NOT COMPLETE; no migration/config/key/policy/edge change was made. New checkpoint CI must be checked separately.

First resume: verify exact current Git/CI and read-only VPS inventory/version; review existing hostinger-preview-plan and completed network acceptance against remaining StageE worker/socket/proxy/rollback gates. Freeze the exact update/migration/config/backup/rollback steps, preserve Basic+session/network isolation, and test the candidate before changing HMS only. Preserve all other applications and private credentials. Do not blindly replace the old runtime with code whose required identity/network configuration is unprovisioned. Then perform the owner-authorised update, verify actual HTTPS/API/session/CSRF/MFA/IP guard/worker/rollback/backup behavior and other-app preservation, and publish accurate HMS.md/plan.md/ledger deployment evidence with source SHA. No new real-data release or paid provisioning. B2a final schema/contract/RED work remains later and unimplemented.

## B2a admission design progress —26 October 2026

Saved the narrow admission contract and reconciled its parent/service plan: existing DB Session/ModelBackend current+fallback hashes without session mutation or lazy-user resolution; preliminary unlocked authority followed by locked revalidation; strict epochs/same-branch grants; valid disabled calls commit an allowance before503; concealed malformed path404 versus invalid command key400 and preserved413; descriptor repr suppression; sampled final session/network semantics. Two bounded independent reviewers covered session/security and schema; security amendments are incorporated. B2a remains DRAFT, not implementation-frozen: stable importable migration expression/replay and final PostgreSQL ORM finite/timezone acceptance are open. B2b/B2c/B3 and staff document ingestion remain unimplemented.

An ignored in-memory SQLite ORM planning prototype reproduced bare-equality CHECK allowing malformed text. Its `IS TRUE` candidate passed four aligned/precision cases and rejected five malformed raw-SQL values; MigrationWriter serialized a prototype `__main__` class, which is explicitly NOT permanent migration replay proof. Redacted evidence is saved in docs/operations/metadata-minute-orm-feasibility-2026-10-26.json. No project database, production source, migration, HTTP, role, setting, frontend or VPS change. Local19root tests passed10.117s; page-action/link and whitespace checks passed. Existing checkpoint f130454 exact CI40172862420 is success by observed status, not newly decoded logs. No unchanged app suite rerun locally. Next: isolated stable-path/schema proof, exact freeze, literal RED before B2a production code.

## Owner resume —26 October 2026, 01:18:20 IST

Owner explicitly requested `continue`; authenticated at 2026-10-25T19:48:20Z with primary29% and weekly57% remaining. This lifts the25October07:25:27UTC manual hold; no cooldown waiver or reset credit is needed. Preserve all historical stops/resumes. The same native heartbeat was updated ACTIVE, without a duplicate. Future fresh<=10% still requires checkpoint+330minutes. No running team existed at resume.

Published checkpoint f1304545226d4f530ee31810301697774ec0633c has exact GitHub run40172862420 completed SUCCESS (observed run status, logs not newly decoded). Application source66bfa10160eae5342b0b64a601ad05b992d40753 remains unchanged. Resume the B2a admission contract and independent session/schema reviews; B1 helpers are complete, four metadata HTTP operations remain planned. No new source deployment or real-data release; preserve preview47b3618 and other VPS applications.

## Owner pause —25October2026,07:25:27UTC

Owner explicitly requested stop/save to preserve remaining limit. Authenticated primary19%/weekly87%remaining at pause; this is NOT a fresh<=10stop and creates NO new330minute cooldown. Automatic continuation is PAUSED; do no implementation, assignment or review until a later explicit owner resume. Historical24October17:29:37threshold stop/22:59:37deadline and25October06:44:43resume remain preserved. One drafting agent interrupted; no admission-contract file was written. Broad B2service plan/review are saved DESIGN ONLY/UNFROZEN; never claim B2a ready from agent memory. No source/process/test work remains running.

Verified source66bfa10160eae5342b0b64a601ad05b992d40753 pushed/remoteSHA matched. ExactCI40171838097 all3jobs SUCCESS decoded1276PG/168subtests42.74s/check0/nodrift,132trackedfrontend/typecheck/build147ms,19root15edge/schema/Compose/docs. Root actualcandidate1276PG/168subtests54.63s and combined717helpers/probes4.43s are separate evidence. Per-file collection confirms618tracked+99ignored probes; prior reviewer's614+103 arithmetic was stale, without source change.50catalogued/46source-implemented HTTP operations,4metadata operations stillplanned. B1purehelpers complete; no actual upload/ready/download/service/HTTP feature implied. Unchanged frontend rerun occurred in CI, not a new local UI task.

[Redacted feasibility evidence](docs/operations/metadata-feasibility-2026-10-25.json): five isolated actualPG probes passed2.82s/check0/nodrift, statement timeout57014 about101.62ms/reusable connection; server transaction timeout25P04 about123.46ms/reconnect; deferredFK forced before selection/rolled back.10,000synthetic metadata rows/100patients/2organisations: active query0.141ms; organisation quota2.155ms using sequential scan/filter8000historical rows. Temporary global time index used bitmap scan but2.505ms with12cold reads; NOT adopted/no speedup claim. LIMIT bounds output, not all scanned work; no production/million-row capacity claim. Raw three-argumentPG UTC DATE_TRUNC correctly accepts aligned/rejects second/microsecond in UTC andAsia/Kolkata; naïve timezone comparison rejects aligned IST. Additional isolated in-memorySQLite raw UTC-function comparison passed3cases. Actual custom ORM constraint/migration stillunimplemented. Probe index removed/testDBabsent/appNOCREATEDB/previewactive independently checked; no live schema/HBA/globalproxy changes.

First owner-resumed task: reconcile B2service-plan/review and write/review exact B2a admission contract before production RED/code. Required rulings: read-only existing DBSession/backend/auth-hash validation (auth.get_user mutates); persisted session final-sample with honest concurrentLogout limitations; valid disabled calls commit allowance then503 outside phaseA/noPatientlookup; strict false-default flag; global no-action403 vs concealed targetscope404; portable minute constraint using verifiedPG3argUTC andSQLite semantics; final statement-consistent network graph plus pure rollback-deadline reselection, no operator locks. Session mutations/network changes committed after final sample may be in-flight; no instant revocation promise. B2a limiter/auth/admission, B2b audited fourbusinessservices, B2c actual races/fault/query acceptance remain unimplemented/unfrozen. No automatic resumption or fresh deadline from this manual pause. Preview47b3618/allotherVPSapps unchanged.

## Metadata B1 pure helpers — source verified25October2026

Added only backend/apps/core/document_contracts.py and tests/test_patient_document_contracts.py. Public interfaces parse_create/parse_withdraw/canonical_uuid/parse_list_query/encode_cursor/command_fingerprint and fixed DocumentContractError implement the frozen standard-library-only rules. Exact original-byte4096 limit, strict JSON/scalars/depth/decoded duplicates/nonfinite inputs, controls BEFORE trim, Gregorian UTC timestamps, canonical fixed-order cursor/base64 round-trip, and recursively sorted ASCII command fingerprints are independently executable. Fingerprints revalidate normalized payloads without incorrectly reapplying wire-size to ASCII escape expansion. No Django/DRF/DB/IO import or permission/route/schema/UI change; helper validation is not HTTP ingress, CSRF, authorisation, idempotent execution or file safety.

LiteralRED614module-missing errors26.20s preceded all production code; root verified module absent and approved GREEN. Final tracked618passed4.69s after strengthening four non-vacuous duplicate/cursor cases, no production relaxation. Fresh independent review found no Important/Critical source defect; root reran combined tracked+ignored probes717passed4.43s, moduleSHA256961c42ad69b41a2b6ccb3e13e415fd5a03b82e460b6979f982e60c7cdc2b6096 matched reviewed source. Root actualPostgreSQL1276passed/168subtests54.63s, Django check0/no migration drift. Candidate archive3cb84bdd5e18f8340969066ca0b7c57c5ef02760e9c2d1f4aec9ee46cff8b68b and private durable document-contracts-20261025.log bind actual validation. Cleanup independently appCREATEDB=f/testDBabsent0/previewactive. No unchanged frontend/browser suite rerun locally; publication CI remains separate until observed.

B1 complete within this bounded contract;50catalogued/46source-implemented HTTP operations remain unchanged. NextB2service plan is DESIGN ONLY until independent review/exact freeze: durable actor limiter/schema, current scoped context/epoch/grants, audited two-phase transactions, quota SQL plans and final time/policy projection need actual PostgreSQL races/timeout/COMMIT evidence. B3HTTP/real-CSRF/role/API acceptance and usable ingestion/UI remain planned. No source deployed to initial47b3618preview; no real records/resources or other VPS app changes.

## Patient-document metadata B1 contract frozen —25October2026

Planning verification before code:19root tests passed20.349s; OpenAPI validator, page-action/link, whitespace and staged private-credential checks passed. Isolated Node schema probe12RED then12GREEN and fresh independent recheck resolved the Unicode pattern issue. Existing46operation IDs/permissions/structures and all prior component schemas preserved; no live API exercise. Legacy39operations have no per-operation implementation tag;7network operations are tagged implemented and4new metadata operations planned. Source inventory, not a naive tag-count, establishes46implemented.

Three independent API/transaction/UI reviews and a fresh B1 review reconcile the metadata design. OpenAPI0.7.0/page map catalogue50operations:46source-implemented plus4planned metadata operations, all four deferred UI/no implemented control. Existing46operation identities/permissions/schema semantics are preserved; stale network planned prose corrected. API-only ruling keeps R04 document entry, eager fetch, SHA256 forms, Upload/Download and new frontend controls absent until useful ingestion exists.

First execution is ONLY [pure contract helpers](docs/implementation/patient-document-metadata-execution-plan.md): strict bounded4096 original-byte JSON, Unicode scalar/control validation before trimming, canonical UUID/query/cursor/calendar, and validated canonical command fingerprints. One standard-library module/two-sourcefile boundary including tests; no HTTP, transport reader, CSRF, authorization, DB, migration, limiter, role grant or capability advertisement. RED must precede production helpers; no test/runtime result inferred from this design. [Freeze review](docs/implementation/patient-document-metadata-freeze-review.md) records independent scope and final catalogue parity approval after isolated Unicode-pattern12RED then12GREEN correction.

B2/B3 remain execution-gated: one durable fixed-UTC-minute60actor limiter (explicit minute-edge burst), separately committed admission then audited outermost business transaction; current epoch/branch/grants/expiry after waits. PG17 transaction-local controls and cooperative5s work budget are not a COMMIT acknowledgement/HTTP SLA. Unknown commit is503 without projection when driver returns, connection discarded and explicit keyed reconciliation; never assert rollback after uncertainty. API-local JSON negotiation/error normalization and string-path UUID checks preserve unchanged pre-view401/network errors, no global handler change. Real-PG limiter/quota plans/timeout/audit/races, actual HTTP/CSRF and full ingestion/storage/scanner/keys/UI/release remain unimplemented. No source deployment.

## Owner resume —25October2026,06:44:43UTC

Owner requested continue; authenticated primary96%/weekly99%remaining. Prior2026-10-24T22:59:37UTC deadline has elapsed, so no waiver/reset credit needed. Historical17:29:37UTC stop/deadline remain preserved. Guardcontinue; all applicable coding windows available and>10%. Current Git739da246b0d7532018827e83a36a07ec5c25830b, clean at resume; exact checkpoint CI40116508123 verified successful:658PG/168subtests31.82s/check0/nodrift,132frontend/typecheck/build157ms,19root15edge/schema/Compose/docs. Existing source5aee4d2 foundation and network/reception/Encounter are complete within bounded contracts; do not repeat them. No active team existed; three independent API/transaction/UI reviews now address metadata DRAFT freeze gaps, with five specialist roles in batches. No new API/code/deployment from this resume record. Futurefresh<=10% requires a new actualUTC+330minute checkpoint; same heartbeat, no reset credits.

## Fresh usage checkpoint —24October2026,17:29:37UTC

Authenticated coding windows: primary10%remaining, weekly26%remaining. Stop new implementation/assignments under owner rule. Checkpoint2026-10-24T17:29:37Z; resume not before2026-10-24T22:59:37Z (25October2026,04:29:37AM IST), then only all applicable windows available and>10%. Earlier16:43:13owner resume waived only the old17:05:08deadline and does not waive this fresh stop. Historical11:35:08stop and all earlier history remain preserved. Ignored usage guard records checkpoint_and_stop with this exact330minute deadline; no reset credit consumed, no repeated-reading extension.

Verified source5aee4d29939161e09f53e862f407325daad02589 was pushed and remoteSHA matched, clean at source publication. Exact CI40115929521 all3jobs SUCCESS decoded658PG/168subtests54.36s/check0/nodrift,132tracked frontend/typecheck/build24modules142ms,19root/15edge/OpenAPI/Compose/docs. Root candidate658PG/168subtests47.16s and independent cached-FK review4GREEN are distinct actual evidence. AppCREATEDB=f/testDBabsent0/initialpreviewactive independently checked. No new source/runtime/live migration deployed; original47b3618preview and all other VPS apps remain unchanged.

All specialists finished; no active work to redispatch. Foundation plan publication boxes now reflect verified source/CI. [Next metadata contract](docs/implementation/patient-document-metadata-contract.md) is saved DESIGN ONLY/UNFROZEN: four proposed metadata APIs, schemas, grants, expiry/replay, audit/lock/race/UI matrix; no API catalogue or code change. First resume task: fresh independent contract review and resolve measured COMMIT/deferred-check/driver timeouts, shared limiter/quota queries, runtime activation/discovery and metadata-only R04 usefulness, installed DRF/auth/network error normalization. Then freeze exact OpenAPI/page-actions/service execution contract before RED-first implementation. Do not repeat dormant foundation, reception/Encounter, completed network tests or initial deployment. No working uploads/scanner/ready/download, clinical/finance/MCP/backups or production release inferred. Whole HMS remains unfinished; roughly20% was a scope-based status estimate, never measured by test counts.

Checkpoint publication is documentation-only; verify its remote SHA and exact CI separately. Same native heartbeat is rescheduled330minutes later, best effort requiring PC/Codex/repository/credentials. No implementation during cooldown; no duplicate automation or new deadlines on unchanged low readings.

**Status:** Version1.48.0 COOLDOWN weekly10stop4November04:39:52UTC; no newworkbefore10:09:52UTC/allwindows>10. B3WIP adapter329PGpre-reviewGREEN, twofixes224portableGREEN/113skip; final337PG/fullbackend/protocol/review/CI/rollout OPEN. Initial B3 tests-only actualPG38literalRED/1pass/0errors, production adapters absent. Complete remaining frozen tests/fixture review before code.  Frozen B3 HTTP plan/OpenAPI0.7.1; fullschemaCI/executableRED/code/actualPG+framing gates pending.  B2b/B2c internalservices implemented/sourceverified/previewdeployed260eeb9/core0009/False after exactCI41602149023 and live/restore gates. Next B3 contract/scenario/threat/test freeze before RED/code; ingestion/UI/browser/staff/phone/fullrelease open. Historical cooldown record: Historical owner-resume record: Owner explicitly requested continue after recovery, verified2026-10-24T16:43:13UTC (10:13:13PM IST), primary97%/weekly39%remaining. This waives ONLY the saved17:05:08UTC deadline from the fresh11:35:08UTC primary9%/weekly41% stop. Recovery alone did not waive it:16:40heartbeat performed checkpoint recovery only. Originalstop/deadline/history preserved in docs and ignored guard archive; no reset credits. Guardcontinue, same native heartbeat to be updated. Futurefresh<=10% still requires new actualUTC+330minutes.

Exact source44a7dcd2d5064e42c922a0315e49b5f115127504 pushed/remote SHA verified. GitHubCI40114749901 completed all3jobs success; decoded579 PostgreSQL tests/168subtests46.14s/check0/no migration drift,132tracked frontend tests/typecheck/build24modules153ms,19root/15edge/OpenAPI/Compose/docs. Earlierfc2ec628 CI40113062043 independently decoded577PG/168subtests45.70s,132frontend/build159ms,19root/schema/docs; it predates final depth fix. These are CI/source evidence, not deployment.

Source5aee4d29939161e09f53e862f407325daad02589 published and remote SHA verified, clean tree at publication. Exact GitHubCI40115929521 all3jobs successful, decoded658PG/168subtests54.36s/check0/no drift,132tracked frontend/typecheck/build24modules142ms,19root/15edge/OpenAPI/Compose/docs. Root candidate658PG/168subtests47.16s is distinct actual validation evidence. No source deployment.

## Patient document foundation — verified dormant source

Implemented PatientDocumentIntent, DocumentIntentReceipt and DocumentAccessEvent through core/document_models.py/discovery plus migration0008. Registration JPEG/PNG declarations, bounded exact digest/filename/size/version/30minute expiry, pending/withdrawn completeness, protected references, unique retry identity and bounded dedicated audit shapes are enforced/tested. Supported reverse refuses any nonempty new table before DDL using historical models/alias; historical network migration tests still target their original boundary and restore actual graph leaves. No existing patient data rewrite. Direct SQL cross-patient agreement remains outside ordinary CHECK capability; model validation queries persisted patient scope through the active Django write alias rather than trusting mutable cached relations. Schema is not append-only against database operators or concurrent live rollback protection.

Planningd8feaad was pushed before code. Literal70RED absent-model tests preceded implementation. MissingFK and independently reproduced cached-FK validation defects each received failing regression then fix; final112focused (79foundation+33network)/17.72s and independent unchanged cached probe plus relatedcases4passed1.92s. Root actual PostgreSQL658passed/168subtests47.16s, Django check0/no migration drift; cleanup independently appCREATEDB=f/testDBabsent0/previewactive. Backend archiveSHA25651c0558d356a6ba9975bcb7d31c649635ee87b1f178e55fe07c0df4aafa9168a pins candidate verification; private durable log retained. No new frontend test run for unchanged UI, no new routes/role grants/capabilities: OpenAPI remains46 source operations. Publication CI is separate until observed.

Next: reconcile the [metadata locking/audit proposal](docs/implementation/patient-document-metadata-lock-design.md), exact four metadata HTTP contracts/page actions, readiness/quotas/grants/time bounds and PostgreSQL race design before service/API code. Byte ingestion, private encryption/storage, structural validation, scanner, ready/download, clinical/PDF and real-data backup/recovery remain unimplemented. Whole Task04 is incomplete; live preview47b3618 and other VPS apps unchanged.

## Patient document foundation — planning gate frozen

Architecture, UI and security proposals plus fresh independent review are recorded in [document review](docs/implementation/patient-documents-independent-review.md). Ruling: choose application-mediated private delivery later; next source unit is ONLY the [frozen three-model foundation](docs/implementation/patient-document-foundation-contract.md), executed through [its plan](docs/implementation/patient-document-foundation-plan.md). PatientDocumentIntent holds registration JPEG/PNG declared metadata/pending-or-withdrawn/fixed30minute expiry; DocumentIntentReceipt holds actor+operation+key/result pointers; DocumentAccessEvent provides a bounded dedicated disclosure-accounting schema. All parent references PROTECT; guarded reverse refuses nonempty tables before DDL. Digest length AND shape and precise withdrawal/event-state constraints receive RED tests before code. No branch duplication/encounter link, role grant, endpoint, OpenAPI change, page, storage/scanner/outbox/ready state or deployed migration. Later document capability requires exact API/page contracts, current branch/category authority, committed read audit and actual storage/parser/scanner/key/worker verification. Clinical references/PDF/delivery remain planned. No application tests run for this documentation gate.

## Network source acceptance — 24 October 2026

The bounded Task03 B2/C/D source slice is synthetically verified, not deployed. Six management APIs and the private probe retain the frozen owner/master/OS-operator/recent-MFA ceiling, environment AND durable policy, fixed rollback, no-store and session/CSRF requirements. No new endpoint, migration or permission widening accompanies this closure.

Fresh final transport review reproduced deeply nested bounded JSON causing DRF CSRF parsing to raise RecursionError before the strict handler. Two tracked regression cases failed before the fix; only the captured network POST super.initial call now maps that parser recursion to generic validation400, without echo or writes. Normal CSRF remains enforced. Focused78 tests passed12.58s; independent original probe plus15CSRF cases passed16/5.53s. Root final actual PostgreSQL579passed/168subtests39.95s, Django check0/no migration drift. Earlier post-CSRF rerun577/43.46s predates these final two tests. Private durable logs retained; appCREATEDB=f, testDBabsent0 and initial preview active independently verified.

Frontend review resolved three independently reproduced findings (late mutation generation, malformed error fields, offline read gate). Specialist135tests/9files69.79s includes132tracked plus3ignored independent probes; typecheck/build24modules190ms. Actual synthetic browser completed password/TOTP freshness, keyboard validation, add-current-IP draft without policy write, draft navigation persistence, preview/apply/keep, second apply/restore, revision/history/filter and clear status feedback. Final local revision6 has no pending candidate. This is representative synthetic task acceptance, not real-staff or real-patient release validation.

Actual isolated Nginx/Gunicorn/TLS PostgreSQL matrix passed363 checks, preserving literal baseline wildcard304 RED and strict candidate no304. [Runtime evidence](docs/operations/network-edge-evidence-2026-10-24.json) pins its exact archive. [External active-listener proof](docs/operations/network-external-origin-2026-10-24.json) records sourcefc2ec628, confirmed private listeners15549/18185/18186 while external attempts timed out and public443 connected. Those runtime checks predate the final POST parser-only fix; they are not a whole-matrix rerun of that fix. Cleanup found no candidate listeners/container/database prefix; shared HBA unchanged and old preview active.

Production StageE remains open: worker/socket ownership, reviewed rollout/migration/bootstrap/recovery and real staff/live verification. No new source deployment, paid resources or patient data. Full clinical/finance/MCP/data operations remain unfinished. Patient-document architecture/UI/security proposals are DESIGN ONLY pending reconciliation and exact contract freeze. CI now also runs the15 pure edge/lifecycle source tests; source checks do not replace the363 actual runtime checks.


Publication: Source checkpoint725234547a5063264be44f2e0ac58c83d00e4586 committed and pushed to feat/hms-foundation; remote SHA exactly matched, working tree clean at source publication. Actual source CI40066986031 observed in_progress, not a pass. Same native heartbeat successfully updated ACTIVE330minutes with fresh11:06:20UTC deadline and exact pending tasks; no reset credits. Root confirmed all specialists completed; no local visual servers launched. This follow-up is documentation-only publication evidence; verify its own remote SHA at handoff.

## Frozen read-time correction

Frozen narrow read-time amendment: read_network_state captures started_at before preliminary authority and selected_at after owner-label/environment reads; backwards movement fails503. Final authority receives selected_at and its returned coherent snapshot supplies ALL policy/revision/pending fields and identical server_time, with initial/final owner equality. No GET writes/new schemas/permission widening. Real API RED4failed/3passed2.94s reproduced equality/after rollback candidate, backwardclock and stale revision after real reconciliation before code. Existing exact API schema and fixed300second deadlines remain. Remaining4actualPG race scenarios are frozen in network-read-time-plan.md; new code awaits this gate.

- [x] [Read-time plan](docs/implementation/network-read-time-plan.md) exact design/scenario/threat/RED gate.
- [ ] Correct read-time implementation, remaining actual-PG races and fresh independent review.

## Frozen independent UI repairs

Frozen independent UI review repair: all network request success/error settlements bind their dispatch context generation; navigation/reload/offline invalidate them. Stale POST releases only its busy lock and cannot overwrite newer GET state, show old messages/errors or trigger reload. Offline cannot be cleared by a prior GET; reconnect requires an explicit successful Reload status. Draft memory is retained. Local bounded validation of error message/code/known field-array projections prevents .join/.startsWith crashes; malformed POST is unknown outcome, malformed GET unavailable. No shared API helper, endpoint/schema or permission changes. Independent executable REDs reproduced all3Important findings before production changes; portable regressions and fresh independent review required.

- [x] Exact UI repair/scenario/threat/RED design frozen in [UI notes](docs/implementation/network-ui-notes.md).
- [ ] Portable regressions, implementation, fresh reviewer and browser acceptance.

## Frozen isolated gateway D2 amendment

D2 edge amendment frozen after independent design/security review: guarded noncached outer Nginx proxy forwards only fixedHost/Range over private0600 Unix socket to sibling static server; strips all conditional/session/auth/body headers to prevent inner304, explicit proxy_cacheoff prevents outerconditionalfilter. PreserveBasicANDauth_request/no-store/CSP/HSTS for every public static route. Separate exact ephemeralTLS PG17.11 container/network/path/loopback15549 with app-only private config replaces rejected sharedPG connection; no sharedHBA/globalmodule/liveproxy changes. Token+ID+mount receipts and scoped interrupted-lifecycle cleanup mandatory. Exact files/resources/startup/HBA/socket fault/test contracts in network-edge-validation-plan.md. Source-backed inference requires actual wildcard/no304 RED and runtimeHTTP proof; not deployment approval.

- [x] Independent D2 design review and exact amendment frozen before code.
- [ ] Source/lifecycle RED, implementation/review, dedicated TLS PG and actual full HTTP/fault/cache/isolation evidence.

## Latest bounded implementation and open gates

Network source corrections implemented under frozen plans: final read-time/authorised snapshot coherence and backward-clock503; seven real service-race cases including both serial orders with observed PostgreSQL blocking; exact-boolean OOB apply rejection before any expiry maintenance; UI generation-bound mutation/error settlements, offline reload gate and bounded error envelopes. Independent backend reviewer84focused source tests found one OOB issue, fixed via8RED/30trackedGREEN and independently34GREEN; no remaining bounded finding. Independent UI reviewer3Important findings reproduced and rechecked3GREEN. Final frontend specialist135/9files69.79s includes132tracked+3ignored probes; typecheck/build24modules190ms. Full actual browser tasks remain incomplete.

Real-browser positive CSRF preview originally400. Installed DRF CSRF parsing drained request stream; literal5RED/4pass proved valid and exact-limit failures plus unbounded early parser read. Bounded capture/replay now precedes ordinary auth/CSRF, strict original-byte parsing after authority; no CSRF relaxation/global parser change. Local76focused/542full+35explicitPG/indexskips/168subtests47.88s, check0/nodrift. Actual synthetic password+TOTP login, Network access, draft-currentIP/no policy change and post-fix preview success were observed; screenshot retained privately. Apply/keep/revert/history/keyboard task walkthrough and fresh CSRF source review pending. Root actualPG564passed/168subtests40.30s/check0/nodrift verified BEFORE final CSRF patch; the subsequent full post-CSRF command started before usage stop, but its completion output was lost on process-session interruption. Do not claim577/any unobserved post-CSRF pass; rerun or verify exact new CI.

D2 edge source implemented: isolated ephemeralTLS PostgreSQL17.11 container, fixed app-only role/config and identity-checked receipt lifecycle; public guarded noncached proxy to0600 private static UDS. Source/lifecycle11GREEN then canonical fixture RED/fix and cleanup-identity2RED/fix, independent5lifecycleGREEN. First actual D2attempt had noncanonical fixture ValueError before HTTP, safely cleaned. Corrected actualrun363checksALLPASS: actual baseline wildcard304RED, candidate no304/security headers/BasicANDnetwork/real socket denial/API/privateprobe/range/traversal/UDSprivacy/backendstop-timeout/DBfault-restoration/fixedfallback and cleanup. DedicatedPGup TLS/app restrictions and down verified; live HBAhash d2d4b94383868aefa5559e6061b3324d8766d4db8c007e46afe1fa1293789b70 unchanged/previewactive/portsclosed. [Redacted source/runtime evidence](docs/operations/network-edge-evidence-2026-10-24.json) contains archive digest/statuses; it predates final CSRF patch. External active-listener probes stillPENDING; no live installation or full edge/release approval. Source templates require separately reviewed StageE worker/socket ownership for production.

Fresh recovery16:40read-only checks appCREATEDB=f/testDBabsent0/previewactive/15549+18185+18186notlistening/dedicatedPGprefixabsent. Local visual8000/5173listenersabsent; all agentscompleted. Source was uncommitted at7105016; this publication preserves it on feature branch with explicit open gates. Fullclinical/finance/MCP/dataops/humanrecovery/staff/production gates remain; preview47b3618 and other VPS apps unchanged. No realpatientdata/secrets/paid resources.

- [x] Read-time fix/seven actual-PG service races, strictOOBbool, three independent UI repairs and D2isolated363checks.
- [ ] Fresh post-CSRF PG/CI and source review; finish actual browser write/history/keyboard walkthrough.
- [ ] Active-listener external probes for15549/18185/18186 and final edge source/evidence review.
- [ ] Separate production/socket-worker/rollout/recovery/staff gates.

## Frozen real-CSRF transport repair

Frozen real-CSRF JSON-body correction: actual synthetic browser validPreview400 reproduced by real APIClient(enforce_csrf_checks=True). Installed SessionAuthentication CSRF checker reads DRF Request.POST, draining raw JSON before strict handler; observed5RED/4pass includes valid32768 bytes and real raw read(-1) before bound with understated length. For listed management POSTs only, NetworkView.initial inside dispatch exception boundary captures at most32769 bytes before super.initial, rejects>32768/invaliddeclaredlength, stores exact bounded server-only bytes/cache and BytesIO replay. Standard session authentication/CSRF unchanged. Strict handler parses original captured bytes, never request.data; duplicate keys/constants/field/media checks preserved. Early DRF ParseError maps genericvalidation400 without rawecho. Size limits may reject beforeauth only as no-state resource boundary. No new endpoint/schema/permission or live deployment.

- [x] [Body capture plan](docs/implementation/network-csrf-body-plan.md) frozen after source/rootcause/scenario/threat/realRED.
- [ ] Fix, fresh real-CSRF/PG/source review and actual browser retry.

## Current network B2/C/D checkpoint

Network B2/C source exists, acceptance incomplete: environment ceiling AND durable overlay, explicit owner/master/OS operator/fresh MFA, six strict management APIs and session-free private probe, fixed preview/rollback transactions and typed OS operations are implemented. Current-user capability and effective deployment summary are wired. OpenAPI/page actions now distinguish46 source-implemented operations from release acceptance; the seven network operations carry explicit pending-security-ui-edge-acceptance. No live operator/owner/policy/schema or runtime deployment changed.

Root actual PostgreSQL frozen run:520 passed/168subtests41.80s, including12 new concurrency cases; Django check0/no migration drift. First run516passed/1failed39.23s: test reused existing trusted-proxy setting so no actual drift; corrected to assert a genuinely different fingerprint, without weakening production enforcement. Local backend492passed/28explicitPG-indexskips/168subtests43.37s. Reviewer69focused passes fixed mixed-owner GET, summary state short-circuit and unsupportedOPTIONS; independent overflow probe led2RED->503/no-write2GREEN. Final fixes lack complete fresh source re-review. Known read response timing concern: server_time selected after coherent snapshot may cross rollback; add exact RED then coherent projection fix before acceptance. Broader staff-service/operator/owner-transfer/activation-event race cases remain.

Frontend source implements memory drafts, preview/apply/keep/restore, permission navigation, deadline/conflict/unknown-write gates and pinned history. Valid-JSON malformed envelopes reproduced17RED plus enum-array regression; local guards prevent crashes/false success. Specialist full115 tests (72 existing+43 network), typecheck/build pass; root rerun recorded separately. Independent frontend review and actual synthetic browser/staff walkthrough are pending.

Edge source/harness is WIP NOT DEPLOYABLE. Seven source/safety tests pass; actual run failed at private PostgreSQL HBA rejection before Nginx/Gunicorn/HTTP launch. No shared HBA change made. Exact disposable DB/private config removed after zero-connection check;18185/18186 listeners absent and old preview active. Candidate-only Gunicorn26.2.0 installed in validation venv, not live venv. Independent Nginx1.24 source inspection confirms If-None-Match:* can still produce304 despite etag off; strict no304 acceptance is retained. Future explicit isolated-PG and conditional-cache design amendment needed before actual edge matrix. No runtime edge claim.

- [x] B2/C source implemented with bounded automated evidence above.
- [ ] Complete read-time boundary regression, remaining actual-PG matrix and fresh source review.
- [ ] Independently review frontend and perform synthetic browser/staff tasks.
- [ ] Redesign isolated PostgreSQL access/no304 edge handling before actual HTTP matrix; no live HBA changes.
- [ ] Separately authorised deployment/recovery/release acceptance.

## 1. Global constraints and owner requirement mapping

| ID | Owner instruction | Planning coverage |
|---|---|---|
| O-01 | HMS.md explains product and tracks every change | HMS.md sections 1–18, AGENTS.md, Task 00 and every task closeout |
| O-02 | plan.md covers every page, feature and function before development | Page catalogue, contracts, tasks and planning gate |
| O-03 | Planning -> multiple testing -> coding | Section 2 and per-task red/green/review workflow |
| O-04 | Push every completed change to specified GitHub repo | Section 17 and AGENTS.md; remote SHA verification |
| O-05 | Security is main focus | Threat/control/test catalogue, Tasks 01–05, release gates |
| O-06 | MCP connectivity for compatible AI clients | MCP contract, pages M17/M18, Task 15 |
| O-07 | Cloud-hosted authorised remote access | Cloud/deployment and Task 17 |
| O-08 | Configurable whitelist/blacklist and whitelist-only access | Pages M06/M07, IP contract, Task 03 |
| O-09 | Full/portal backups and imports/exports | Pages M09–M13, recovery/data-movement contracts, Tasks 13–14 |
| O-10 | Master admin above all portals | Master-admin catalogue and permission ceiling |
| O-11 | Superpowers and UI/UX Pro Max | Skill workflow, design checks, per-task closeout |
| O-12 | End-user frontend must be simple, professional and minimise confusion | Common UI contract, role-task walkthroughs and Task 17 usability acceptance |
| O-13 | Entire application API-based; top architectural priority | API-contract-first gate, OpenAPI, all-capability coverage and independent API/parity tests |
| O-14 | Five-agent team; stop at10%usage remaining; resume after5h30 | Team/ledger contract, tested usage guard, native continuation heartbeat and durable checkpoint |

Carry forward C-01–C-20 from the original baseline, explicitly mapped below. No 100-bed hard limit. Call-center product investigation/implementation deferred; IDs/events/permissions prepared now. Premises rent/norms owner-managed. Preserve green booked/occupied and red available beds with accessible labels. UI/API/MCP/file paths enforce the same security ceiling. No live patient data in Git or ordinary test environments.

### Original confirmed-requirement traceability

| ID | Pages / owning tasks | Required acceptance |
|---|---|---|
| C-01 | M02 / 01–02 | Hospital identity configured and consistently displayed/printed |
| C-02 | R02–R06 / 04 | Intake/history provenance and doctor assignment preserved |
| C-03 | R01–R12 / 02/04/07 | Reception portal/action scope enforced |
| C-04 | D01–D07 / 05/08 | Consultation and approved prescription version retained |
| C-05 | D03/D08 / 05 | Typed/upload/voice draft reviewed before release; voice timing agreed |
| C-06 | D03/P01/R07 / 05/06/10 | Medicine-only, therapy-only and combined routes produce correct independent worklists |
| C-07 | R07/T02 / 06 | Reception schedules approved therapy without editing clinical order |
| C-08 | P01/P02/P06 / 10 | Actual partial supply/remaining/return quantity traceable |
| C-09 | A01–A10 / 11 | Accounts portal and controlled payment/adjustment workflows |
| C-10 | M02–M05/M14/A08 / 02/09/11 | Staff/rules/rates configurable with audit/versioning |
| C-11 | R08–R11/N01–N05/D04/D06 / 07/08/12 | Connected first-release IPD journey supported |
| C-12 | R09/M14 / 07 | All five accommodation categories including exclusive villa |
| C-13 | M14/R09/A08 / 07/11 | Room identifiers/categories/effective rates configurable |
| C-14 | R09 / 07 | Unique bed identity and valid room mapping enforced |
| C-15 | R09/G01 / 07/16 | Current capacity reconciles; expansion beyond 100 supported |
| C-16 | R09 / 07 | Green booked/occupied, red available and distinct accessible labels |
| C-17 | R04/I02 / 04/12 | Insurance/government/employer declaration and evidence capture |
| C-18 | I02 / 04/12 | Payer, reported/verified limit and AYUSH status; unknown not zero |
| C-19 | I01–I06/A03 / 12 | Cashless/reimbursement status and claim/settlement kept separate |
| C-20 | R04/D02/P01/P02/N02/T04/A03/I02 / 04/05/10/12 | Shared permitted payer strip follows encounter across portals; forbidden fields/docs withheld |

Every implementation task includes its mapped C/O acceptance cases in addition to named regression tests. A desired capability whose release is undecided remains visibly undecided, never silently removed.

## 2. Workflow and the planning gate

### Project planning gate — required before product scaffolding/code

- [x] Owner reviewed the direction and explicitly requested team implementation; current active slice frozen separately, later release details remain reviewable.
- [ ] For each active-release page/action below, field rules, permissions, state transitions, data ownership and failures are reviewed. A future-only page is explicitly deferred, not silently missing.
- [ ] Security/access/IP/MCP/backup design receives an independent review and findings are resolved.
- [ ] Role/branch/data-category matrix, financial/stock invariants and API contracts are frozen for the first vertical slice.
- [ ] Each active capability/page action is mapped to a versioned OpenAPI operation with request/response/errors/permission rules; no hidden UI-only feature or frontend-authoritative business rule.
- [ ] Representative role-task walkthroughs validate plain labels, clear next action and understandable errors; identified confusion is addressed before release.
- [ ] Business parameters for that release are supplied or a configurable safe behaviour is explicitly agreed; no hidden clinical/accounting guesses.
- [ ] Multiple pre-code scenario/threat/test-design reviews are recorded, including negative cases and fixtures.
- [ ] Supported dependency versions, initial cloud strategy, local/staging isolation and tooling are documented before related implementation.
- [ ] Remaining pages have explicit deferred release status or complete detail; no unplanned page/feature is coded.

This document is allowed to be drafted now. Unreviewed proposed defaults do not become owner approvals. Do not use questions about deferred call-center details or premises compliance to hold this gate open. Rented premises do not determine patient room tariffs.

### Per-task execution sequence

1. Complete/update the task's exact design and interfaces in plan.md and HMS.md.
2. Check requirements/permissions; check threats/failure paths; design fixtures/assertions; write failing executable tests and verify the intended failure when the runtime exists.
3. Code the smallest implementation that fulfils those tests and contracts.
4. Run relevant unit/integration/UI/security tests, review, repair, and rerun affected checks.
5. Update actual evidence and status in both documents; review diff/secrets; commit/push and verify remote SHA.

Multiple testing before coding includes specification/scenario/threat/test-design validation and the red-test stage. It does not imply runtime tests can pass before the feature exists. Documentation-only work gets coverage/link/review checks, not invented application test results.

## 3. Review focus: cross-cutting failure classes

| Failure class | Required behaviour | Owning task/test |
|---|---|---|
| Spoofed IP/proxy chain or direct-origin access | Deny network-policy bypass across HTTP, MCP, assets and reconnects | Task 03 / `test_forwarded_header_does_not_bypass_policy` |
| Shared identity crossing branch/agent boundaries | Authorise both matching and disclosed fields; no guessed-ID leak | Tasks 02/04/16 / `test_branch_and_agent_projection_isolation` |
| Duplicate/out-of-order delivery and concurrent writes | One valid outcome; no double bed/stock/receipt; reject stale writes | Tasks 05/07/10/11 / concurrency/idempotency suites |
| Module restore missing shared dependencies or credentials | Reject unsafe snapshot; never blind-overwrite live data | Task 13 / `test_module_restore_rejects_missing_dependencies` |
| AI/client/attachment asking to expand privilege | Treat content as data; server permissions/confirmation remain authoritative | Task 15 / `test_tool_content_cannot_grant_authority` |

## 4. Planned repository map

All paths are proposed until implemented. Keep feature logic together; no dependency installation or source scaffolding occurs in the documentation task.

```text
HMS.md                         living product/architecture/change reference
plan.md                        reviewed catalogue, contracts, tasks and evidence
AGENTS.md                      enforceable developer/agent workflow
docs/research/                 preserved research provenance
docs/decisions/                dated decisions referenced from HMS.md
backend/pyproject.toml         pinned Python dependencies/tooling
backend/config/                environment config, root URLs, jobs, ASGI
backend/apps/platform/         organisations, branches, staff, access context
backend/apps/security/         IP policies, MFA/session orchestration, auditing
backend/apps/patients/         identity, contacts, duplicate review, documents
backend/apps/reception/        appointments, check-in, queues
backend/apps/clinical/         notes, orders, prescription versions, rounds
backend/apps/admissions/       beds, reservations, allocations, transfers, exit
backend/apps/therapy/          courses, resource bookings, performance
backend/apps/nursing/          care tasks, administrations, handover
backend/apps/inventory/        products, batches, locations, movements, returns
backend/apps/finance/          tariffs, packages, charges, invoices, money ledger
backend/apps/coverage/         payer verification, pre-auth, claims, settlements
backend/apps/operations/       cleaning, maintenance, diet instructions
backend/apps/dataops/          backup manifests, restore staging, import/export
backend/apps/integrations/     outbox, external IDs, delivery/reconciliation
backend/apps/mcp/              MCP transport, scoped tools, confirmations
backend/apps/reporting/        bounded reporting/projections and definitions
backend/tests/                 cross-module access/concurrency/recovery tests
frontend/package.json          pinned frontend dependencies and commands
frontend/src/app/              route tree, authenticated shell, providers
frontend/src/features/         one folder per portal/domain, API and components
frontend/src/shared/           UI primitives, forms, state/error handling
frontend/tests/                component/accessibility/contract tests
docs/api/                     versioned OpenAPI contracts and compatibility policy
e2e/                          connected patient and platform journeys
infra/                        reviewed cloud/network/IaC/deployment config
scripts/                      safe validation/operations tooling
.github/workflows/            checks, documentation gate, controlled delivery
```

Each backend app owns `models.py`, `services.py`, `selectors.py`, `api.py`, `tests/` or an equivalent focused split. API handlers validate/authorise and call services; database mutation is not duplicated in MCP tools/import jobs.

## 5. Common UI contract for every page

- Non-negotiable owner requirement: simple, professional and role-focused. Familiar hospital vocabulary, consistent navigation/actions, restrained visuals, readable spacing and one clear primary next step per task.
- Show essential fields first, optional details on demand; explain results/corrections/next steps in plain language. Never hide patient identity, safety alerts, financial consequences or required confirmations to make a page look simpler. Keep implementation jargon out of end-user flows.
- Authenticated shell: explicit organisation/branch, staff identity, role, navigation, task notifications and session status; master-admin cross-branch context is conspicuous.
- Patient pages: UHID and two appropriate identifying details visible before care/financial actions; identifiers never imply authority to view.
- Relevant patient/encounter views share a permission-filtered payer strip: payer label, payment mode, verification/AYUSH/pre-auth status and checked-at time. Doctor sees relevant coverage/document tasks; pharmacy sees authorised item-billing restrictions. Policy numbers, claim amounts and attachments require separate grants. Unknown/absent coverage is explicit; financial denial cannot change a clinical order.
- Tables: server-side filters, sort allowlist, pagination, bounded result counts, saved view only within the user's scope, column visibility without privilege escalation.
- Forms: labelled fields, required/optional rules, unit/date/currency cues, validation summary plus field errors, draft/unsaved-change handling and explicit success/conflict outcomes.
- Every page plans loading, empty, denied, validation, server failure, stale/conflict, expired-session and offline states. Do not show private record existence in unauthorised errors.
- Keyboard navigation and visible focus; normal text contrast at least 4.5:1; no colour-only state; reduced motion; usable 375/768/1024/1440 widths where the workflow is offered.
- Desktop-first dense clinical workspaces with responsive task views; mobile does not expose unsafe truncated actions. Accessible alternative to drag/drop and calendar interaction.
- Printing has approved content, version/author identity, page breaks and controlled access. Production self-hosted/approved fonts/assets; no unnecessary third-party requests from clinical screens.
- Preview/confirm for high-impact operations; server rechecks authorisation, version and confirmation. Disabled buttons alone are not enforcement.

UI/UX Pro Max research: healthcare query's marketing/neumorphic output rejected; narrower enterprise minimal/high-contrast style considered suitable as a direction. Specific branding/palette remains a review decision. Use outcome-focused validation guidance from its UX search; do not copy landing-page layouts into staff portals.

## 6. Page catalogue — master admin and shared access

Legend: `MA` master admin; `SEC` delegated security operator; `DATA` delegated backup/import/export operator; `CLIN` clinician; `REC` reception; `ACC` accounts; other abbreviations match portal names. Permission is always action + branch + data category, not the abbreviation alone. UI tests use page ID; control suites are in section 11.

| ID / route | Fields and information | Actions/functions | Access and acceptance emphasis |
|---|---|---|---|
| S01 `/login` | Identifier, password, generic errors, challenge status | Authenticate, MFA transition, throttled retry | No user enumeration; network policy applies before private content |
| S02 `/auth/mfa` | Challenge, recovery option | Verify, enrol when required, controlled recovery | Replay/expiry/rate limits; never bypass MFA with a recovery link |
| S03 `/auth/recover` | Account request, verified recovery step | Request/reset through selected identity flow | Generic response, expiring one-use tokens, revoke affected sessions |
| S04 `/me` | Profile, assigned roles/branches, preferences | Edit permitted profile/preferences | Cannot self-grant roles or change verified identity unchecked |
| S05 `/me/security` | MFA, session/device list, last activity | Revoke session, rotate credentials, MFA management | Step-up, protect current admin recovery, audit |
| S06 `/work` | Scoped due work, alerts and handoffs | Filter, acknowledge, open task | No cross-portal/branch disclosure; retries do not double-acknowledge |
| S07 `/notifications` | Scoped notifications and timestamps | Read/acknowledge, retry failed delivery if delegated | No patient data in unauthenticated notification links |
| S08 `/access-denied` | Generic policy outcome and support reference | Return, sign out | No whitelist contents, patient existence or infrastructure leak |
| M01 `/admin` | Branch/portal health, work queues, security/job summaries | Drill into permitted pages | MA aggregate permission; no full clinical chart by default |
| M02 `/admin/organisation` | Display/legal-document identity config, timezone, numbering | Edit/version approved settings | Step-up for critical numbering; no historical bill rewrite |
| M03 `/admin/branches` | Branch code/name/contact/status, scope | Create/edit/activate/archive, assign access | New branches need no code/database fork; protect referenced history |
| M04 `/admin/staff` | Staff identity, department, employment status, branch grants | Invite, activate/deactivate, session revocation | Individual identity; cannot disable last recovery-capable MA blindly |
| M05 `/admin/permissions` | Role/action/data/branch matrix, grant history | Preview/grant/revoke, simulate access | Least privilege, delegated ceilings, no self-escalation |
| M06 `/admin/security/ip-rules` | Mode, IP/CIDR, scope, purpose, expiry, denies | Validate/add/edit/disable, allow verified current IP | Trusted client address, deny precedence, IPv4/IPv6, audit |
| M07 `/admin/security/policy-preview` | Effective policies, current-path impact, rollback deadline | Test selected identity/path; confirm timed change | Step-up; lost access triggers rollback; no unauthenticated bypass |
| M08 `/admin/security/events` | Login/access/grant/IP events, redacted metadata | Filter, investigate, revoke session | SEC scoped access; bounded export requires own grant |
| M09 `/admin/backups` | Full/module jobs, scope, encryption/checksum/version metadata | Request, monitor, cancel pending jobs, authorised download | DATA privilege, step-up, private archives; no secrets in downloads |
| M10 `/admin/backups/:id` | Manifest, dependency counts, protected file inventory | Inspect/verify, initiate restore preview | Same access ceiling as backup contents; manifest tamper detection |
| M11 `/admin/restores` | Staged archive, compatibility, conflicts, impact and approval | Validate/preview/approve isolated restore/cutover | No direct live overwrite; pre-restore recovery point; failed checks block |
| M12 `/admin/imports` | Dataset/template/schema version, scope, rows/errors/mapping | Upload scan, dry-run, deduplicate, approve/resume | No direct signed-order/final-invoice override; transactional/chunked policy |
| M13 `/admin/exports` | Dataset/columns/scope/purpose, status/expiry | Preview/request/download/revoke | Row/field restrictions, formula-injection protection, no blanket MA data grant |
| M14 `/admin/masters` | Departments, doctors, products, therapy/resources, service masters | Scoped editors, effective-dated activation/versioning | Referenced records archive; record field/unit constraints per master |
| M15 `/admin/templates` | Prescription/consent/discharge/billing templates, version and language | Draft/preview/publish/retire | Clinical templates published only with clinical authority; safe rendering |
| M16 `/admin/integrations` | Connector status, scopes, delivery failures, external ID namespace | Register/disable, rotate references, replay permitted events | Secrets stored securely, not displayed; call-center connector deferred |
| M17 `/admin/mcp/clients` | Client identity, grant/scopes, allowed tools, network context | Authorise/revoke/disable, view compatibility results | OAuth/user delegation and organisation ceiling; no shared MA token |
| M18 `/admin/mcp/activity` | Redacted tool calls, actor, branch, confirmation/result | Filter, investigate, revoke client/tool | No raw clinical prompt logging by default; no SQL/shell tool |
| M19 `/admin/jobs` | Import/report/backup/event jobs, progress and failure reason | Cancel/retry authorised job | Idempotent retry; no arbitrary job payload editing/execution |
| M20 `/admin/audit` | Sensitive access and immutable change references | Filter/drill/restricted export | Audit reader cannot amend history or access all referenced charts |
| M21 `/admin/platform` | Settings versions, service/queue/backup health, runbooks | View/check, reviewed maintenance actions | No public environment dump, credentials or command console |
| M22 `/admin/retention` | Dataset policy, archive/legal-hold flags where supplied, expiry jobs | Preview/approve policy and pending actions | No blind automatic clinical deletion; DATA/SEC separation and audit |

Permission/masters/template editors are named subviews of the listed pages; adding a new editor requires its own field/action/test details before coding. No hidden unplanned settings page is exempt.

## 7. Page catalogue — hospital portals

| ID / route | Fields and information | Actions/functions | Access and acceptance emphasis |
|---|---|---|---|
| R01 `/reception` | Today queue/appointments, unscheduled therapy, admission requests | Open task, doctor/date filter | Branch scope; clear stale/live status |
| R02 `/patients` | Name/contact/legacy/UHID search, matching suggestions | Bounded search, create patient | Shared phone allowed; authorised matching, no automatic merge |
| R03 `/patients/new` | Name; DOB or approximate age if known; contact/address and optional context | Quick register, duplicate review | No fake DOB for unknown age; mandatory clinical fields reviewed |
| R04 `/patients/:id` | Permitted demographics, visits, allergies/alerts by grant, documents and payer summary | Edit demographics, open encounter, upload permitted document | Reception history labelled patient-reported; sensitive tabs separately granted |
| R05 `/appointments` | Branch/doctor/date/time/type/status, referral ID | Book/reschedule/cancel/check-in | Slot policy, duplicate/retry protection, no forced CRM lead |
| R06 `/queue` | Token/check-in/doctor/wait/state | Assign/reassign/call/mark no-show | Encounter separate from appointment; audit reassignment |
| R07 `/reception/therapy` | Approved sessions awaiting schedule, count/resources | Book/reschedule, contact task | Cannot change clinical procedure/dose |
| R08 `/admissions/new` | Patient, treating doctor/reason, attendant, payer, estimate/deposit references | Create/confirm admission | Exact authority configurable; bed allocation atomic |
| R09 `/beds` | Room/category/floor, beds, current/future reservations, restrictions | Filter/reserve/allocate/open transfer | Green booked/occupied, red available plus labels; exclusive capacity correct |
| R10 `/reservations` | Resource/date interval/expiry, patient/reference, status | Create/expire/convert/cancel | Future reservations do not replace present occupancy |
| R11 `/admissions/:id` | Stay, bed history, approved care, running financial/coverage summaries | Handover/transfer/coordinate discharge | Permissions per action; no early bed availability |
| R12 `/follow-ups` | Due appointment/therapy callback, assigned staff/outcome | Assign/complete/rebook | Basic operational follow-up only; no call-center build implied |
| D01 `/doctor` | Assigned OPD/IPD and pending review work | Open consultation/rounds | Care-context and branch restrictions |
| D02 `/doctor/encounters/:id` | Reviewed history, vitals, allergies, diagnosis, notes, previous orders and permitted payer/verification strip | Draft/save/review/sign/amend consultation; open permitted evidence tasks | Signed versions immutable; no auto-sign; financial status does not alter clinical authority |
| D03 `/doctor/encounters/:id/prescription` | Medicine strength/dose/unit/route/frequency/duration/quantity; Anupana/instructions; therapy course | Draft typed/upload/voice, validate/approve/amend orders | Extraction remains draft; independent medicine/therapy routes |
| D04 `/doctor/admissions/:id/rounds` | Daily notes, vitals, current instructions and pending care | Add/sign rounds, revise/stop future orders | Preserve already delivered/dispensed/administered records |
| D05 `/doctor/reviews` | Nursing/therapy/test alerts and documents needing acknowledgement | Review/acknowledge/request action | Ownership and urgent escalation policy configurable |
| D06 `/doctor/admissions/:id/discharge` | Course, diagnosis, follow-up, take-home orders and summary | Draft/review/sign/amend summary | Clinical sign-off does not clear finance or free bed |
| D07 `/doctor/templates` | Permitted clinical templates and optional Ayurveda assessments | Save personal draft/use approved template | Review per patient; no uncontrolled mandatory-field expansion |
| D08 `/doctor/drafts` | Upload/voice drafts, source, extraction status/errors | Compare/edit/approve/discard, retry allowed job | No external processor disclosure without approved configuration |
| T01 `/therapy` | Assigned sessions, readiness and escalation | Open/start eligible session | Assignment/context permissions |
| T02 `/therapy/calendar` | Staff/room/equipment/time, buffers and leave | Schedule/move/cancel resources | All required resources reserved atomically; keyboard alternative |
| T03 `/therapy/courses/:id` | Ordered/scheduled/completed/missed counts and order version | Review schedule, follow-up task | Counts distinct; future stop does not erase completion |
| T04 `/therapy/sessions/:id` | Readiness, actual start/end, actual procedure/material quantity, observations | Start/complete/stop/escalate/correct | Clinical protocol supplied by leadership; correction attributable |
| T05 `/therapy/materials` | Session materials by batch/location and wastage | Record use/return/request stock | Unit conversion and stock/finance policies respected |
| N01 `/nursing` | Ward census, shift tasks, pending admissions/discharges | Accept handover/open care | Branch/ward/context grants |
| N02 `/nursing/admissions/:id` | Vitals/charts, orders, precautions, care plan | Record observations/care, escalate | Actual time separate from entry time; versioned correction |
| N03 `/nursing/medications` | Due/given/held/refused/missed/PRN dose, reason, authorised order | Record administration or reason | Supply is not administration; duplicate prevention and changed-order handling |
| N04 `/nursing/handovers` | Shift, patient problems/tasks, handover acknowledgements | Prepare/acknowledge/escalate | Retain historical sign-off and actual identity |
| N05 `/nursing/discharges` | Preparation, take-home instruction acknowledgement and tasks | Complete checklist, flag pending care | Does not substitute doctor approval/financial clearance |
| P01 `/pharmacy` | Approved pending issues, shortages, alerts and permitted payer status per encounter | Open prescription/issue | No independent clinical change; claim attachments hidden without grant |
| P02 `/pharmacy/issues/:id` | Order, pending quantity, product/batch/location/expiry, actual supply, payer strip and authorised item billing restrictions | Partial/full dispense, request substitution | No oversupply/expired batch; atomic stock/charge handoff; no automatic order change on rejection |
| P03 `/pharmacy/stock` | Product, units, batch, expiry, usable/quarantined/location quantity | Filter/count/transfer | FEFO preference; no negative stock via race |
| P04 `/pharmacy/products` | Formulation, strength, units/conversions, price/tax references | Create/version/retire | Clinical/product master edit authority separate |
| P05 `/pharmacy/purchases` | Supplier, received items/batch/expiry/quantity/cost, discrepancies | Draft/approve receipt, supplier return | Receive once; preserve movements; stock opening separately identified |
| P06 `/pharmacy/returns` | Original issue, quantity/reason, inspection status | Accept/quarantine/restock/credit request | Financial credit independent from usable restock |
| P07 `/pharmacy/movements` | Purchase/issue/ward transfer/use/return/write-off ledger | Trace/reconcile/authorised adjustment | No ledger deletion; reasons and permissions |
| P08 `/pharmacy/alerts` | Expiry, low stock, recall/block status | Acknowledge/block/reorder task | Blocked batch cannot issue through API/import |
| A01 `/accounts` | Charges, collection, advances, dues, refunds and closing | Drill into separate metrics | No misleading combined revenue/collections figure |
| A02 `/accounts/estimates` | Patient/encounter, tariff, services/packages, validity | Draft/version/issue estimate | Estimate not invoice; no automatic payment obligation |
| A03 `/accounts/admissions/:id` | Running charges, deposits, allocations, payer split | Review/reconcile/request charge adjustment | Source links, no duplicate package charge |
| A04 `/accounts/invoices` | Draft/final/credited invoices, series, scope | Draft/review/finalise/issue adjustment | Final versions preserved; decimal rounding and branch series |
| A05 `/accounts/payments` | Method, reference, amount, allocation and state | Receive/allocate/reconcile | Idempotent callback/manual entry; advance distinct |
| A06 `/accounts/refunds` | Original transaction, amount/reason, approver/beneficiary | Request/approve/execute/reconcile | Authority limits, step-up, no self-approval if policy requires separation |
| A07 `/accounts/packages` | Versioned inclusions/exclusions/nights/sessions/extras | Configure/assign/consume/review unused entitlement | Agreed cancellation/upgrade rules before execution |
| A08 `/accounts/tariffs` | Self-pay/payer rates, effective periods and rules | Draft/approve/version | No retrospective rewrite of final bills |
| A09 `/accounts/closing` | Shift opening, method totals, expected/actual variance | Close/reconcile/approve variance | Receipts retained; controlled reopening |
| A10 `/accounts/discharge-clearance` | Pending issues/returns/charges/deposits/payer decisions | Reconcile/record clearance or authorised exception | Not physical exit or payer settlement |
| I01 `/insurance` | Verification/pre-auth/query/claim follow-ups | Assign/open cases | Claims desk grant only; scoped clinical evidence |
| I02 `/insurance/coverage/:id` | Policy/member/relation/validity, limits, AYUSH, entitlement, evidence/verifier | Record/verify/version snapshot | Unknown is not zero; patient-reported versus verified |
| I03 `/insurance/authorisations/:id` | Estimate, submitted documents/ref, query, approved amount/expiry | Submit manually/record query/respond/enhance | No implied live payer API or guarantee of payment |
| I04 `/insurance/claims/:id` | Submitted lines, evidence, status/query, deductions | Assemble/submit/reconcile/appeal | Patient liability reviewed, no automatic rejection-to-patient assignment |
| I05 `/insurance/settlements` | Claim, remittance, allocation/deduction/outstanding | Record/allocate/reconcile/close | Approval distinct from received amount; survives discharge |
| I06 `/insurance/payers` | Payer/TPA/scheme, agreement validity/service scope/tariff refs | Configure/version supplied agreement | No independent premises/empanelment investigation |
| H01 `/operations/cleaning` | Bed/room, departed patient reference restricted, staff/times | Assign/start/complete/confirm ready | Physical exit first; avoid clinical info on housekeeping screen |
| H02 `/operations/maintenance` | Resource restriction, reason, start/expected end/status | Block/request repair/reopen | Occupancy and restriction can coexist; audited override policy |
| H03 `/operations/diet` | Doctor-approved meal instructions and restrictions | Acknowledge service/instruction | Minimum scope only; detailed kitchen stock deferred |
| G01 `/management` | Defined OPD/IPD/therapy/stock/finance/claims metrics | Scoped filter/drill/report request | Census denominator and time filters explicit |
| G02 `/reports` | Allowed report catalogue, parameters, queued jobs | Preview/generate/download | Bounds, permissions, fresh/stale label; background isolation |

### Future-only call-center/patient pages — planned boundaries, not current implementation

| ID / conceptual route | Intended future capability | Current work |
|---|---|---|
| F01 `/crm/agent` | Assigned referrals and patient journey outcomes | Define permitted projection and event contracts only |
| F02 `/crm/referrals/:id` | Origin/current agent, campaign, appointment/visit outcome and authorised financial summary | Stable IDs and immutable attribution history; connector deferred |
| F03 `/patient` | Approved patient documents/appointments/receipts | No patient portal build in the initial slice; separate auth/privacy review |

Before activating any future page, add complete fields/actions/states/tests and review it through the same gate. No call-center product/API question is required for current hospital design.

## 8. Proposed service/API contracts

These are design contracts to review/freeze before implementation. Function bodies are intentionally not written in a planning task. Exact endpoint naming belongs to the owning task and must be recorded before coding; no generic catch-all mutation endpoint.

**API-first for every feature, not only external integrations.** Before each task, add/update `docs/api/openapi-v1.yaml` with operation IDs, paths, schemas, permission rules, error cases, pagination/filter limits, idempotency/version handling and job/file lifecycle. Map each page action to an operation ID. UI components consume typed API clients; no direct database access or authoritative clinical/financial state mutation in frontend code. Asynchronous work has authenticated job-status/cancel/result contracts as appropriate; private files use authorised upload/download flows.

MCP maps its bounded tools to the same capability contracts and services. In-process adapters/jobs may call services without HTTP loopbacks, but cannot bypass authentication context, IP/branch/data permissions, validation or audit. The capability's API must still exist and be tested independently of the UI. Internal infrastructure-only code is not exposed as an unnecessary public operation.

Version OpenAPI and generated client types together; gate contract-breaking changes and require an explicit version/migration plan. APIs are authenticated/authorised by default; 'API-based' never means anonymous public data access. Django admin is not an alternative unplanned product workflow.

### Shared types and response rules

`UUID`, timezone-aware `datetime`, decimal quantity/money, `CurrencyCode`, enumerated status and explicit version integer. Proposed immutable request/result dataclasses below are owned by `backend/apps/platform/contracts.py` or the owning domain's `contracts.py`.

- `AccessContext(actor_id, organisation_id, branch_ids, permissions, auth_strength, client_id?, verified_client_ip, request_id)` is server-derived, never trusted from request JSON.
- `PageRequest(cursor?, limit, filters, sort)` -> `PageResult(items, next_cursor, freshness_at)`; default 25, maximum 100 as an initial engineering choice, subject to review.
- `MutationResult(entity_id, version, audit_event_id)`; stale `expected_version` returns conflict without partial writes.
- `ConfirmationIntent(id, actor_id, action, payload_hash, expected_version, expires_at, consumed_at?)` is server-stored and one-use.
- API errors use stable `code`, safe `message`, optional authorised field errors and `request_id`; deny responses do not disclose private record existence. Financial webhooks use their own signed/idempotent contracts.
- All lists/objects require object and field authorisation, not only a global 'logged in' check. Browser transport uses secure session/CSRF flow; remote MCP uses reviewed OAuth.

| Owning path | Function signature / result | Invariants |
|---|---|---|
| `security/ip_policy.py` | `evaluate_ip(ctx: NetworkContext, policy: EffectiveIPPolicy) -> IPDecision` | Normalise addresses; deny overrides; trusted proxies only; no per-visitor auto-allow |
| `security/policy_changes.py` | `preview_policy_change(ctx: AccessContext, command: PolicyChange) -> PolicyPreview`; `confirm_policy_change(ctx, preview_id: UUID, confirmation_id: UUID) -> MutationResult` | Step-up, current-path test, rollback deadline, audit |
| `platform/authorization.py` | `authorize(ctx: AccessContext, action: str, resource: ResourceRef) -> None` | Reject unauthorised branch/data/action; no user-supplied context escalation |
| `patients/services.py` | `register_patient(ctx, command: RegisterPatient, idempotency_key: str) -> PatientResult`; `search_patients(ctx, query: PatientQuery, page: PageRequest) -> PageResult` | Shared phones; safe matching; stable IDs; field masks |
| `reception/services.py` | `book_appointment(ctx, command: BookAppointment, idempotency_key: str) -> AppointmentResult`; `check_in(ctx, appointment_id: UUID, expected_version: int) -> EncounterResult` | No duplicate visit on retry; walk-in supported |
| `clinical/services.py` | `save_draft(ctx, command: NoteDraft, expected_version: int) -> NoteResult`; `approve_orders(ctx, draft_id: UUID, expected_version: int, idempotency_key: str) -> ApprovedOrderSet` | Clinical signer, immutable approved version, atomic departmental event handoff |
| `admissions/services.py` | `allocate_bed(ctx, command: AllocateBed, idempotency_key: str) -> AllocationResult`; `transfer_bed(ctx, command: TransferBed, expected_version: int) -> AllocationResult` | Conflicts/exclusivity rejected; historical intervals preserved |
| `therapy/services.py` | `schedule_session(ctx, command: ScheduleSession, idempotency_key: str) -> SessionResult`; `record_performance(ctx, command: SessionPerformance, expected_version: int) -> SessionResult` | Resource conflict protection; ordered/actual separate |
| `nursing/services.py` | `record_administration(ctx, command: Administration, idempotency_key: str) -> AdministrationResult` | Authorised order/dose, held/refused reason, no duplicate administration |
| `inventory/services.py` | `dispense(ctx, command: Dispense, idempotency_key: str) -> DispenseResult`; `inspect_return(ctx, command: InspectReturn, expected_version: int) -> ReturnResult` | Lock usable batch stock; partial supply; no automatic unsafe restock |
| `finance/services.py` | `post_charge(ctx, command: Charge, source_event_id: UUID) -> ChargeResult`; `record_receipt(ctx, command: Receipt, idempotency_key: str) -> ReceiptResult` | Decimal amounts; one source charge; explicit funding/allocation; immutable corrections |
| `coverage/services.py` | `record_authorisation(ctx, command: AuthorisationUpdate, expected_version: int) -> AuthorisationResult`; `allocate_settlement(ctx, command: Settlement, idempotency_key: str) -> SettlementResult` | Verified evidence and state tracks; approval != receipt |
| `coverage/selectors.py` | `get_coverage_summary(ctx: AccessContext, encounter_id: UUID) -> CoverageSummary` | Server grants choose returned fields; includes explicit unknown/pending state, payer/mode/status/check time and permitted item restrictions; no clinical mutation |
| `operations/services.py` | `record_exit(ctx, admission_id: UUID, expected_version: int) -> ExitResult`; `confirm_ready(ctx, cleaning_task_id: UUID, expected_version: int) -> ResourceResult` | Exit/cleaning/readiness sequence, authorised exceptions audited |
| `dataops/backups.py` | `request_backup(ctx, command: BackupRequest) -> JobRef`; `validate_archive(ctx, archive_id: UUID) -> ArchiveValidation` | Scope/dependency manifest/checksums; no key exposure |
| `dataops/restores.py` | `preview_restore(ctx, command: RestoreRequest) -> RestorePreview`; `execute_restore(ctx, preview_id: UUID, confirmation_id: UUID) -> JobRef` | Isolated validation, approved cutover, conflicts not silently overwritten |
| `dataops/transfers.py` | `dry_run_import(ctx, command: ImportRequest) -> ImportPreview`; `commit_import(ctx, preview_id: UUID, confirmation_id: UUID) -> JobRef`; `request_export(ctx, command: ExportRequest) -> JobRef` | Row/field scope; preview hash; bounds; no final-record bypass |
| `integrations/outbox.py` | `append_event(transaction, event: DomainEvent) -> UUID`; `deliver_event(event_id: UUID) -> DeliveryResult` | Durable handoff, retry/dedup, ordering/version checks |
| `mcp/services.py` | `invoke_tool(ctx, tool_name: str, arguments: dict, idempotency_key: str | None) -> ToolResult` | Typed validated catalogue, same authorisation/services, never arbitrary execution |

### State lifecycle planning

- Clinical draft -> approved -> amended/superseded; new version rather than overwrite.
- Session ordered -> scheduled -> arrived -> started -> completed/stopped; missed/postponed/cancelled with reasons; no false completion count.
- Admission pending -> active -> discharge-in-progress -> physically exited; clinical/financial/claims subtracks independent.
- Resource physical occupancy, reservation and restriction stored separately; derive a mutually exclusive current display bucket including exclusive-blocked capacity where needed.
- Dispense pending -> partially supplied -> supplied; return is a linked movement/inspection flow.
- Invoice draft -> final -> linked credit/adjustment; receipt initiated -> confirmed/failed/reversed, with separate refund flow.
- Backup queued -> running -> verifying -> complete/failed/cancelled; restore cannot begin from unverified archive.
- Import uploaded -> scanning -> preview -> approved -> applying -> completed/failed/reconciled; partial commit policy must be explicit per dataset.

## 9. IP/network and cloud design

Production proposal: private data plane; HTTPS edge with WAF/rate limits; trusted proxy overwrites forwarded headers; origin reachable only from approved edge/service paths. Browser/MCP paths require authenticated identity and effective network permission. Cloud access is remote access through these controls, not public anonymous access.

`allow_authenticated` still enforces identity/permissions and blocklist. `allowlist_only` adds address/CIDR membership. Deny takes precedence; inherited policies intersect. Initial production bootstrap requires explicitly supplied approved admin network and recovery process before enforcement; never auto-open the system if no list is configured.

Provide 'allow my verified current public IP', address validation, scope/expiry/purpose, effective-policy preview and timed rollback. The phrase 'app IP' is not implemented as trusting the server's IP or automatically allowing all incoming users. Confirm meaning only when configuring a real rule.

Test IPv4, IPv6, mapped-address normalisation, CIDR boundaries, disabled/expired rules, simultaneous updates, spoofed headers, changing user IP, direct origin, nested policy restrictions, long-lived streams, file downloads, MFA/bootstrap and lockout recovery.

MCP clients may use different egress than browser users. Require an approved gateway/network path or narrow explicitly approved integration setting that respects organisation policy. If unavailable, connection is denied; no wildcard rule to make ChatGPT/Claude work.

Cloud provider selection must document network topology, regional storage, key/secrets services, availability/recovery targets, logging, costs and operations owner. No paid resources/deployment occurs in this documentation phase. Protect CI identities; isolate environments; no real production records in previews.

## 10. MCP tool plan

Remote HTTP MCP must implement the supported protocol's authorisation/discovery/audience/resource requirements; pin SDK/protocol and validate selected clients. Reference: [MCP authorisation](https://modelcontextprotocol.io/specification/latest/basic/authorization) and [security guidance](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices). No promise of compatibility with every client/version.

| Planned tool | Scope / arguments | Output / mutation limit |
|---|---|---|
| `patients.search` | `patients:read`; bounded query, cursor, permitted branch | Masked allowed identities; no bulk clinical chart |
| `patients.summary` | `patients:summary`; patient ID and context | Only approved permitted summary fields |
| `appointments.list` | `appointments:read`; branch/date/patient filters | Bounded appointments |
| `appointments.create` | `appointments:write`; reviewed slot/patient/type, idempotency key | Booking through shared service; explicit user-authorised action |
| `appointments.reschedule` | `appointments:write`; ID/version/new slot/key | Conflict checked, audited history |
| `beds.availability` | `beds:read`; branch/category/date interval | Availability, no unrestricted named census |
| `finance.summary` | `finance:summary`; permitted patient/encounter | Defined billed/collected/advance/outstanding fields |
| `tasks.create_followup` | `tasks:write`; permitted subject/assignee/due/reason/key | Operational task only, no care order |
| `clinical.create_draft` | `clinical:draft`; authorised encounter, draft content/key | Unsigned draft, never approval/prescription release |
| `jobs.status` | `jobs:read`; caller-owned/permitted job | Safe status, no credentials/unrestricted download URL |

Clinical signing, refund execution, restores, broad exports and access/IP changes initially require controlled interactive approval through authorised APIs and are not autonomous MCP tools. No capability bypasses the API-first contract. Additions require dedicated design, scopes, server-enforced approval and tests. Server-stored confirmation binds actor/action/payload hash/state version/expiry and is single-use; clients cannot grant themselves authority with a flag. Tool descriptions and data never override policy.

## 11. Security/test catalogue

Use OWASP authorisation guidance as a reference, not a compliance badge: [authorisation cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

| Suite | Pre-code multiple-check topics | Post-code required evidence |
|---|---|---|
| V01 identity/access | Role/data/branch matrix; grant escalation and recovery scenarios | Unit/API tests, guessed IDs, field masks, session revocation, MFA recovery |
| V02 network/IP | Proxy trust boundaries, deny precedence, lockout/recovery | Request-level spoofing/origin/download/MCP/IPv6 tests |
| V03 clinical | Draft/approval/amendment, wrong patient/version, changed future care | API/UI tests; delivered history preserved; no unreviewed extracted order |
| V04 resources | Overlapping beds/rooms/villas/therapists/equipment and time boundaries | Real PostgreSQL concurrent tests, atomic failure/no duplicate allocation |
| V05 inventory | Units/batches/expiry/returns/ward custody and retries | Real transaction/concurrent issue tests, movement reconciliation |
| V06 finance | Decimal rounding, packages, deposits, retries, discounts/refunds and payer splits | Ledger/receipt/reversal reconciliation, concurrency and duplicate-callback tests |
| V07 dataops | Archive dependencies, keys/files, restore collisions, import/export abuse | Tamper/cross-branch tests, isolated restore drill, formula-injection and signed-download authorisation |
| V08 MCP | Scope/audience/token/IP/client threats, prompts, confirmation replay | Protocol/client tests, revoked/expired/wrong-audience tokens, unauthorised tool/field denial |
| V09 UI/accessibility | All page states, patient identity, plain labels, next-action clarity, keyboard/error/print flows | Component/e2e checks, manual keyboard/contrast/print review and representative staff-task walkthroughs with confusion/wrong-turn findings resolved |
| V10 reliability/scale | Mixed clinical/CRM/import/report peaks, queue backlog, recovery targets | Realistic-cardinality latency/error/queue/connection results, worker failure/replay and restore/failover exercises |
| V11 supply chain/cloud | Secrets, dependency sources, IaC/edge/storage and CI identities | Secret/dependency/static scans, staging DAST, cloud configuration review |
| V12 documentation | Owner ID/page/task coverage, links, status and no sensitive data | Link/coverage/diff review; HMS.md updated in every change set |
| V13 API-first coverage | Every page action/capability maps to a documented operation; no adapter bypass or UI-only mutation | OpenAPI validation, typed-client/schema checks, independent API journeys, backward-compatibility checks and API/UI/MCP permission/result parity |

Release criteria: no unresolved access bypass, critical/high security defect or data-integrity defect; passing relevant checks; independent review; tested backups/recovery; scope-specific staff acceptance. A 'zero breach' promise is not a valid test result. Record residual risks and operational ownership explicitly.

## 12. Dataops and recoverability plan

Full backup covers database/files/versioned manifests and secure configuration/key recovery references. Encrypt at rest/in transit; use isolated credentials/destinations and retention with deletion/immutability policies agreed before production. Proposed manual and scheduled jobs, monitoring and failure alerting. No actual retention/RPO/RTO is invented here.

Portal snapshot scope examples: pharmacy products/batches/movements plus required identifiers; accounts charges/invoices/receipts and referenced encounters; clinical orders/notes plus necessary patient/context; master configuration excluding secret values. Each dataset has an owned schema version, shared dependency list, exportability and restore strategy. Reject 'standalone restore' when dependencies/permissions cannot be satisfied safely.

Import datasets initially proposed: patient identities, branch/resource masters, products/opening stock, active admissions/orders through verified migration paths, opening deposits/receivables and policy references. Each has its own validators; signed notes/final bills never accepted as blind editable CSV records.

Exports initially proposed: scoped patient demographics, pharmacy stock/movements, financial statements, coverage case lists and approved documents. Clinical extraction requires separate permission; portal association does not imply all columns are available.

Restore preview compares schema/app versions, checksums, organisation/branch IDs, parent references, existing final records, units and counts. Require isolated recovery, record-level conflict decisions, step-up approval and an undo/recovery plan. Full cutover uses maintenance mode and prevents concurrent writes; portal reconciliation uses controlled services/transactions. A restore must not replay historical payment/notification events as new live actions.

## 13. Implementation tasks and interfaces

Tasks are proposed delivery boundaries. Each task owns the listed files/tests and the service contracts in section 8. Feature creation waits for the project gate; future task details must be completed/reviewed before their implementation. Examples below name exact regression assertions, not fabricated test results.

### Task 00 — Documentation baseline and publication

Files: create `HMS.md`, `plan.md`, `AGENTS.md`, `.gitignore`; retain `docs/research/*.md`.
Produces: documented scope, workflow and reviewable design inventory; no product runtime.

- [x] Consolidate baseline and latest owner instructions, including O-01–O-11.
- [x] Draft living reference, page catalogue, security/IP/MCP/dataops contracts and staged tasks.
- [x] Check coverage/local links, inspect for secrets/private data and review consistency; final staged check repeated before commit.
- [x] Independent documentation/security-design review; one Important C-20 traceability gap and two Minor references fixed and corrections verified. This is not an application security audit.
- [x] Record actual verification in HMS.md; initialise/connect Git safely; commit/push and verify remote SHA. Initial local/remote main both `17df5ef52750cfb55ad9d146dbeba1d9d4820699`.

### Task 01 — Foundation, tooling and documentation gate

Implemented paths: `backend/hms/`, `backend/apps/core/`, `backend/apps/security/`, `frontend/src/`, `docs/api/`, `.github/workflows/checks.yml`, `scripts/check_project_docs.py`. The original per-domain package map remains a future architecture proposal, not the actual foundation layout.

- [x] Runnable synthetic-only Django/React foundation, pinned manifests, explicit production configuration validation and session/CSRF API client.
- [x] Versioned OpenAPI/page-action map, documentation-change/link/coverage gates, CI and safe credential-ignore boundaries.
- [x] Backend/frontend/contract/doc verification and restricted-preview runtime exercised; latest exact evidence is linked in the current map above.
- [x] Foundation publication and normal remote-SHA verification recorded in Git/ledger. Future changes require their own evidence.

These are bounded implementation dispositions, not claims that every original illustrative test name or future package path exists. Full product security/usability/capacity remains Task17.

### Task 02 — Organisation, branches, identity, permissions, MFA and audit

Delivered scope: scoped staff/branch grants, organisation suspension/versioning, current selected-branch permissions, password/session/CSRF, nine self-security APIs/TOTP/recovery-code/session revocation, privileged fresh-MFA and bounded administration/self activity UI are implemented and included in the recorded833ffc67 preview. Original staff213PG/49frontend and identity259PG/64frontend are dated slice evidence; latest full suite is1530PG/132frontend. Human recovery, full clinical role/field scope and comprehensive read/immutable audit remain open, so Task02 is partial. Actual core/identity/staff paths supersede the proposed package paths below.

Files: `backend/apps/platform/{models,contracts,authorization,api}.py`, `backend/apps/security/{models,sessions,audit}.py`, `frontend/src/features/{auth,admin}/`, `backend/apps/platform/tests/test_access.py`, `backend/apps/security/tests/test_sessions.py`.
Consumes: AccessContext and reviewed identity provider/session strategy; produces `authorize()` and server-derived context for every later task. Pages S01–S08, M01–M05, M08/M20/M21.

- [ ] Review role/action/field/branch matrix and recovery threats; design session/grant fixtures.
- [ ] Write red tests asserting `test_branch_and_agent_projection_isolation`, `test_user_cannot_self_grant`, `test_deactivation_revokes_sessions`, `test_master_admin_cannot_sign_without_clinical_grant`.
- [ ] Implement context, secure session/MFA integration, grants and safe audit primitives.
- [ ] Verify direct API/guessed-ID/session/MFA/field tests plus UI states and audit metadata.
- [ ] Update documentation and commit/push `feat: add scoped identity and access controls`.

### Task 03 — IP policy and cloud-edge trust boundary

Execution contract: [frozen network-access contract](docs/implementation/network-access-contract.md) supersedes the [original proposal](docs/implementation/network-access-design.md). StageA originally froze7 network operations/OpenAPI0.6.0; current OpenAPI0.7.0 catalogues50operations/46implemented HTTP and4planned metadata operations with bounded synthetic acceptance, page actions, closed schemas/limits, owner+separateOSoperator+unconditionalMFA, post-wait effective policy/authority, immutable linked snapshots/fixed rollback, private history/OOB recovery and actual fullportal edge acceptance. Bounded preview provisioning, runtime management and live API/security checks were verified26October and retained in the1November833ffc67 rollout; full hospital release remains separate.

- [x] StageA exact scenario/permission/threat/test design and independent bounded pre-code security/edge review; corrected probe middleware/HTTPS/cookie semantics, corrupt snapshot links, owner errors, effective summary and API IDs. Root schema/map/link verification before code; full security/production approval not inferred.
- [x] StageB1 RED-first `apps/security/network_policy.py` canonical_policy/policy_digest/validate_saved_policy; `core/network_models.py`, model discovery and migration0007 with singleton/unique/revision/time constraints. Individual saved-policy validation only. Test migration/constraints on actual PostgreSQL. No runtime wiring, advertised capability or new route in this bounded foundation. Exactfieldmap in docs/implementation/network-foundation-schema.md; parser17RED and modeldiscoveryRED,33targetedschema/39parser+resolver/168subtests, finalactualPG351/168subtests19.98s/check/nodrift and boundedfreshreview approved after reversebool/intregressionfix.
- [x] B2a [exact internal snapshot contract](docs/implementation/network-snapshot-contract.md) frozen after independent pre-code review: onejoinedread/strictgraph/pendingfinishmetadatanull/independentpolicies/fixedfallback/no runtimeactivation.
- [x] B2a RED-first network_snapshot.py/test_network_snapshot.py:81RED->81GREEN, localfull416pass16PGskip168subtests, finalactualPG432pass168subtests20.22s/check/nodrift; freshreview81+11probes no unresolvedboundedfinding. No endpoint/capability/middleware/OOBactivation.
- [x] Remaining B2 [module/lock/outcome/test execution plan](docs/implementation/network-integration-plan.md) frozen after independent pre-code security review;6environment/14HTTP RED observed, no runtimecompletion claim.
- [x] StageB2 exact API/service/OOB and middleware integration, runtime state graph validation, private history, effective summary/current-user ceiling and full permission/CSRF/expiry/replay/real-PG race checks. Only then advertise/activate network management.
- [x] StageC API client Network access UI and named page-action tests/representative synthetic walkthroughs.
- [x] StageD [isolated validation plan](docs/implementation/network-edge-validation-plan.md) reviewed and frozen before source: exact disposable DB, private input, loopback paths/ports, fault restoration and coordinator-only VPS lifecycle. Runtime checks below completed within the bounded synthetic source contract; production remains StageE.
- [x] StageD isolated actual Nginx module/config/HTTP tests across BasicANDnetwork, HTML/assets/SPA/API/HEAD/range/conditional/private probe/forged headers/DBfailure/rollback/HTTPS/direct-origin; templates alone are insufficient.
- [x] StageE bounded owner-authorised restricted-preview rollout/provisioning/live API/security/backup-key restoration, verified26October and retained in1November833ffc67; other VPS apps preserved.
- [ ] StageE full hospital recovery/security/usability/cutover approval, actual live browser/keyboard/staff and future file/MCP paths.

Historical partial evidence23October2026 (superseded by bounded preview acceptance above): pure resolver/evaluator complete and independently rerun22 tests/25 subtests passed. Request middleware and preview edge/network integration are verified; policy-management UI and timed rollback/recovery remain open; do not mark Task03 fully complete.

Files: `backend/apps/security/{ip_policy,policy_changes,middleware}.py`, `backend/apps/security/tests/test_ip_policy.py`, `frontend/src/features/admin/ip-policy/`, proposed `infra/edge/` config.
Consumes: Task 02; produces section 8 IP evaluation/preview functions. Pages M06/M07 and access-denied behaviour.

- [ ] Review exact/CIDR/inheritance/recovery examples, proxy trust diagram and MCP-egress conflict cases.
- [ ] Write red tests `test_forwarded_header_does_not_bypass_policy`, `test_deny_overrides_allow`, `test_ipv6_boundary`, `test_unconfirmed_policy_rolls_back`, `test_private_download_enforces_policy`.
- [ ] Implement policy, trusted-address resolver and audited timed change workflow; no automatic visitor whitelisting.
- [ ] Exercise browser/API/MCP paths, direct-origin restriction and recovery in staging topology.
- [ ] Update docs and commit/push `feat: enforce trusted network access policies`.

### Task 04 — Patients, protected files, appointments and queues

Delivered scope: registration/search/demographic correction, appointment scheduling/versioned status/check-in, retry keys and initial bed allocation are implemented. Document core0008/core0009, B1 helpers and B2a-S/A/L are implemented/source verified/recorded preview deployed; the flag remains False and no metadata HTTP/file capability exists. The next bounded unit is B2b audited business/disclosure services under fresh design gates, then B3 APIs and later ingestion/UI. Full Task04 remains partial; no merge, payer or full queue/file product is claimed.

Files: `backend/apps/patients/{models,contracts,services,selectors,documents,api}.py`, `backend/apps/reception/{models,contracts,services,api}.py`, initial `backend/apps/coverage/{models,contracts,selectors}.py`, their `tests/`, `frontend/src/features/{patients,reception}/`, shared payer-strip component, `e2e/reception.spec.ts`.
Consumes: access/IP/audit; produces register/search/book/check-in and initial `get_coverage_summary()` contracts for downstream portals; Task 12 extends case management. Pages R01–R06/R12.

- [ ] Review fields/duplicates/unknown age/shared phone/document disclosure; design patient and walk-in fixtures.
- [ ] Write red tests `test_shared_phone_is_not_unique_identity`, `test_check_in_retry_creates_one_encounter`, `test_file_access_rechecks_patient_permission`, `test_upload_is_quarantined_until_validated`, `test_payer_summary_filters_ungranted_fields`.
- [ ] Implement scoped identity/search/merge-review, safe uploads, booking/check-in and queue state transitions.
- [ ] Verify record/field isolation, file limits/scan errors, invalid sort/filter, conflict/empty/offline UI and keyboard flow.
- [ ] Update docs and commit/push `feat: connect patient registration and OPD reception`.

### Task 05 — Clinical drafts, approval and reliable event handoff

Files: `backend/apps/clinical/{models,contracts,services,api}.py`, `backend/apps/integrations/{models,contracts,outbox}.py`, their `tests/`, `frontend/src/features/clinical/`, `e2e/clinical.spec.ts`.
Consumes: patients/encounters; produces approved immutable orders and durable source events. Pages D01–D03/D05/D07/D08, M15.

- [ ] Finalise clinical fields/templates and voice/upload processing policy; review signing/amendment and extraction threats.
- [ ] Write red tests `test_draft_does_not_release_order`, `test_approval_routes_medicine_and_therapy_independently`, `test_amendment_preserves_approved_version`, `test_event_retry_is_idempotent`, `test_doctor_sees_permitted_payer_summary`, `test_rejected_cover_does_not_change_order`.
- [ ] Implement typed/upload draft and approval; voice draft only after its trial/release decision, never silently drop the desired capability.
- [ ] Verify clinical signer access, concurrency/stale edits, extraction errors, outbox failure/replay and source/version traceability.
- [ ] Update docs and commit/push `feat: add approved clinical orders and durable handoff`.

### Task 06 — Therapy courses, resources and performance

Files: `backend/apps/therapy/{models,contracts,services,api}.py`, `backend/apps/therapy/tests/{test_booking,test_performance}.py`, `frontend/src/features/therapy/`, `e2e/therapy.spec.ts`.
Consumes: approved orders/resource masters; produces schedule/performance contracts and source events. Pages R07, T01–T05 and relevant M14 subviews.

- [ ] Review staff/room/equipment buffers, course counts, actual materials and interruption rules.
- [ ] Write red tests `test_required_resources_cannot_overlap`, `test_stopped_course_keeps_completed_sessions`, `test_performance_correction_is_attributable`.
- [ ] Implement atomic resource scheduling and actual session/observation recording.
- [ ] Run real database conflict tests and accessible calendar/start/stop/material flows.
- [ ] Update docs and commit/push `feat: manage therapy courses and delivered sessions`.

### Task 07 — Expandable admissions, accommodation and transfers

Files: `backend/apps/admissions/{models,contracts,services,api}.py`, `backend/apps/admissions/tests/test_allocations.py`, `frontend/src/features/admissions/`, `e2e/admission.spec.ts`.
Consumes: identity/access/resource masters; produces allocate/transfer/history contracts. Pages R08–R11/R09–R10 and admission portion of D04.

- [ ] Review configurable capacities/exclusive units, time intervals, transfer and rent-boundary examples.
- [ ] Write red tests `test_two_allocators_cannot_claim_same_bed`, `test_villa_blocks_sibling_beds_without_false_occupancy`, `test_capacity_can_exceed_100`, `test_future_reservation_keeps_current_occupancy`.
- [ ] Implement admission/reservation/allocation/transfer services with real database invariants.
- [ ] Verify concurrency, overlapping intervals, branch scope, capacity reconciliation and required colours/text.
- [ ] Update docs and commit/push `feat: support expandable inpatient accommodation`.

### Task 08 — Nursing, rounds and discharge preparation

Files: `backend/apps/nursing/{models,contracts,services,api}.py`, `backend/apps/nursing/tests/test_administration.py`, clinical rounds/discharge modules, `frontend/src/features/nursing/`, `e2e/ward.spec.ts`.
Consumes: active admission and approved orders; produces administration/care/handover records. Pages N01–N05, D04/D06.

- [ ] Review dose schedule/PRN/held/refused/late entries and changed-order responsibilities with clinical leads.
- [ ] Write red tests `test_dispense_does_not_imply_administration`, `test_dose_retry_is_not_duplicate`, `test_changed_order_updates_future_tasks_only`, `test_discharge_signing_does_not_free_bed`.
- [ ] Implement care/administration/rounds/handover and approved summary workflows.
- [ ] Verify actual/entered timestamps, correction history, shift scope and discharge handoffs.
- [ ] Update docs and commit/push `feat: record inpatient care and clinical discharge`.

### Task 09 — Stock custody and procurement

Files: `backend/apps/inventory/{models,contracts,procurement,units,movements,api}.py`, `backend/apps/inventory/tests/test_stock.py`, `frontend/src/features/pharmacy/stock/`.
Consumes: product/location masters and scoped context; produces immutable location/batch ledger and usable stock. Pages P03–P05/P07/P08.

- [ ] Review units/receipts/opening stock/transfers/expiry/quarantine; confirm preparation/manufacturing excluded unless explicitly added.
- [ ] Write red tests `test_receipt_retry_posts_once`, `test_unit_conversion_preserves_quantity`, `test_transfer_is_not_patient_consumption`, `test_expired_or_quarantined_batch_is_unusable`.
- [ ] Implement procurement/receipt, batches, location movements, block/expiry and authorised corrections.
- [ ] Verify movement reconciliation and scoped stock/expiry UI, including simultaneous transfers.
- [ ] Update docs and commit/push `feat: establish traceable pharmacy stock custody`.

### Task 10 — Actual dispensing, returns and downstream charges

Files: `backend/apps/inventory/services.py`, `backend/apps/inventory/returns.py`, `backend/apps/inventory/tests/test_dispense.py`, `frontend/src/features/pharmacy/{issues,returns}/`.
Consumes: approved orders, usable stock and outbox; produces dispense/return contracts and charge source events. Pages P01/P02/P06/T05.

- [ ] Review partial issue, substitution authority, actual material use and refund versus restock separation.
- [ ] Write red tests `test_dispense_20_of_30_leaves_10`, `test_concurrent_issue_cannot_overdraw`, `test_return_credit_does_not_auto_restock`, `test_retry_has_one_source_charge_event`, `test_pharmacy_sees_item_restrictions_without_claim_documents`.
- [ ] Implement atomic actual supply and inspection-led return flow through shared services.
- [ ] Verify real stock contention, expiry, source links and permission/UI cases.
- [ ] Update docs and commit/push `feat: link actual dispensing and inspected returns`.

### Task 11 — Tariffs, packages, bills, deposits and payments

Files: `backend/apps/finance/{models,contracts,services,tariffs,packages,ledger,api}.py`, `backend/apps/finance/tests/{test_ledger,test_packages,test_payments}.py`, `frontend/src/features/accounts/`, `e2e/billing.spec.ts`.
Consumes: source events/admissions/actual delivery; produces charge/receipt/allocation contracts. Pages A01–A10 and tariff/package M14 subviews.

- [ ] Review accountant-supplied entity/series/tax/rounding, room-cycle, inclusions, discounts/refunds and payment policies.
- [ ] Write red tests `test_source_event_creates_one_charge`, `test_package_inclusion_not_double_billed`, `test_duplicate_payment_callback_one_receipt`, `test_rate_change_keeps_final_invoice`, `test_transfer_rent_periods_do_not_overlap`.
- [ ] Implement versioned rates, explicit entitlement/ledger and approved payment/adjustment flows; no unverified external gateway enabled.
- [ ] Verify decimal totals, advances/unapplied receipts, payer splits, concurrency, refund approval and cashier reconciliation.
- [ ] Update docs and commit/push `feat: reconcile hospital billing and collections`.

### Task 12 — Insurance case management and operational discharge

Files: `backend/apps/coverage/{models,contracts,services,api}.py`, `backend/apps/operations/{models,contracts,services,api}.py`, their `tests/`, `frontend/src/features/{insurance,operations}/`, `e2e/discharge.spec.ts`.
Consumes: admissions/clinical/finance; produces separate authorisation/claim/settlement and exit/readiness contracts. Pages I01–I06/H01–H03, clearance handoffs.

- [ ] Review hospital-supplied agreements/documents and clearance/physical-exit/cleaning responsibilities; no premises due diligence.
- [ ] Write red tests `test_unknown_limit_is_not_zero`, `test_approved_unpaid_claim_remains_due`, `test_rejection_not_auto_patient_liability`, `test_exit_then_cleaning_before_ready`, `test_coverage_status_visible_only_in_authorised_portals`.
- [ ] Implement manual verification/pre-auth/query/claim/settlement and controlled exit/cleaning/restriction flows.
- [ ] Verify liability allocations, invoice links, room upgrade reviews and resource readiness under failure/retry.
- [ ] Update docs and commit/push `feat: track payer cases and safe discharge readiness`.

### Task 13 — Full/module backup and controlled restore

Files: `backend/apps/dataops/{models,contracts,backups,manifests,restores,api}.py`, `backend/apps/dataops/tests/test_recovery.py`, `frontend/src/features/admin/{backups,restores}/`, `infra/recovery/` runbooks.
Consumes: scoped shared-data ownership maps and cloud storage/key strategy; produces backup/archive validation/restore contracts. Pages M09–M11/M19/M22.

- [ ] Review dataset dependency graphs, access ceilings, keys, isolation/cutover and historic-event suppression.
- [ ] Write red tests `test_module_restore_rejects_missing_dependencies`, `test_archive_tamper_rejected`, `test_backup_does_not_include_ungranted_clinical_fields`, `test_restore_does_not_send_old_payment_events`.
- [ ] Implement encrypted jobs/manifests, isolated validation and confirmation-bound restore orchestration.
- [ ] Perform full database+files restore and at least one shared-dependency module recovery drill with recorded counts/checksums and elapsed time.
- [ ] Update docs and commit/push `feat: provide verified scoped backup and recovery`.

### Task 14 — Controlled import/export and migration

Files: `backend/apps/dataops/{transfers,templates,mapping,validators}.py`, `backend/apps/dataops/tests/test_transfers.py`, `frontend/src/features/admin/{imports,exports}/`, `docs/operations/cutover.md`.
Consumes: service contracts and permitted dataset registry; produces import preview/commit/export jobs. Pages M12/M13/M19.

- [ ] Review synthetic templates, duplicate/branch/unit mapping, chunk/rollback policy, formula injection and download expiry.
- [ ] Write red tests `test_import_dry_run_has_no_writes`, `test_preview_changed_payload_rejected`, `test_import_cannot_overwrite_final_invoice`, `test_export_masks_forbidden_columns`, `test_expired_or_revoked_download_denied`.
- [ ] Implement staged scan/dry-run/approval and bounded scoped export, using domain services for imports.
- [ ] Rehearse synthetic opening census/stock/deposit migration and reconciliation; do not publish actual hospital data.
- [ ] Update docs and commit/push `feat: control data transfer and migration workflows`.

### Task 15 — Scoped remote MCP

Files: `backend/apps/mcp/{transport,oauth,tools,services,confirmations}.py`, `backend/apps/mcp/tests/{test_authorization,test_tools}.py`, `frontend/src/features/admin/mcp/`, `docs/operations/mcp-clients.md`.
Consumes: actor/network permissions, clinical/appointment/finance services and integration framework; produces section 10 tools. Pages M17/M18 and consent/error views required by the selected OAuth integration.

- [ ] Pin protocol/SDK and review selected-client auth/discovery, disclosure, scope, network path and threat cases before code.
- [ ] Write red tests `test_wrong_audience_denied`, `test_revoked_client_denied`, `test_tool_content_cannot_grant_authority`, `test_confirmation_replay_denied`, `test_tool_respects_same_branch_and_ip_policy`.
- [ ] Implement bounded catalogue, user-delegated OAuth, field filtering, audited idempotent writes and kill switches; no SQL/shell/high-impact autonomous tools.
- [ ] Run protocol tests and selected ChatGPT/Claude client connection tests where available; document unsupported combinations accurately.
- [ ] Update docs and commit/push `feat: expose permissioned MCP workflows`.

### Task 16 — Reporting and future-integration boundaries

Files: `backend/apps/reporting/{definitions,selectors,jobs,api}.py`, `backend/apps/integrations/{external_ids,projections,reconciliation}.py`, associated `tests/`, `frontend/src/features/management/`.
Consumes: scoped domain events; produces G01/G02 and reviewed external-ID/event schema only. F01/F02 are not built.

- [ ] Review metric definitions, cache/projection freshness, source/current-agent history and bounded reporting; defer actual call-center product.
- [ ] Write red tests `test_collection_not_equal_to_invoiced_revenue`, `test_projection_respects_authorised_fields`, `test_stale_event_cannot_regress_status`, `test_report_limit_and_branch_scope`.
- [ ] Implement hospital reporting plus versioned external-ID/outbox contracts and synthetic projection fixtures.
- [ ] Verify reporting isolation/freshness and replay consistency; do not enable an unreviewed connector.
- [ ] Update docs and commit/push `feat: add bounded reporting and integration contracts`.

### Task 17 — Cloud hardening, mixed-load validation and rollout

Files: `infra/` provider-specific reviewed configuration, `.github/workflows/deploy.yml`, `backend/tests/load/`, `e2e/`, `docs/operations/{deployment,recovery,incident-response,go-live}.md`.
Consumes: chosen provider, approved recovery/availability/performance targets and all released features; produces verified staging then explicitly authorised production release.

- [ ] Complete environment/network/key/access diagrams, deployment/rollback, staff cutover and mixed-workload scenarios; set measurable acceptance targets with owner.
- [ ] Write/run negative configuration/access and load harness checks first; verify missing controls are detected.
- [ ] Implement reviewed staging infrastructure, private dependencies, CI identity controls, migrations, monitoring and recoverable deployments.
- [ ] Run V01–V13 as applicable: staging security review, independent API journeys/adapter parity, concurrent patient journeys, realistic-cardinality mixed load, queue retry, backup/restore/failover and representative staff-usability acceptance. Record actual results and fix confusing steps, not a capacity/usability guarantee.
- [ ] Update docs; commit/push; deploy only within explicit production authorisation and record release/rollback evidence.

## 14. Test commands and expected outcomes

Backend pytest and Django checks, frontend typecheck/test/build and documentation checker are implemented. Frontend lint currently aliases typecheck; e2e command is still planned. Use actual package scripts, not every proposed interface below:

```text
backend: python -m pytest
backend: python manage.py check --deploy   (review environment-specific output)
frontend: npm run typecheck
frontend: npm run lint
frontend: npm run test -- --run
frontend: npm run build
e2e: npm run test:e2e
documentation: python scripts/check_project_docs.py
```

Expected evidence is zero failed relevant tests, clean build/type checks, reviewed deployment checks, no unresolved required security findings and passing documentation gate. A missing command is a setup gap, not a test pass. Real PostgreSQL tests are required for locking/constraint claims; SQLite-only tests do not prove them. Performance/recovery thresholds are approved before measuring.

Per-task test names above define their assertions. Additional narrow tests are added for discovered behaviour; do not mirror implementation just to inflate counts.

## 15. Decisions and proposed defaults

| Topic | Proposed/required handling before related coding |
|---|---|
| Backend/frontend/database | Current Django/React/PostgreSQL direction; owner review and compatible version pinning |
| Build approach | Custom modular core proposed; record comparison with extend/configure and final choice |
| Cloud/OAuth provider | Select from security/operations/client compatibility; no paid resources assumed |
| Patient/clinical fields | Minimal registration plus configurable intake; clinician-reviewed clinical templates |
| Room billing/packages | Hospital supplies cycles/inclusions/refund policy; model configurable rules, do not invent charges |
| Payer/tax configuration | Hospital/accounts supplies terms and formats; manual verified workflow initially |
| Voice | Desired; agree launch priority and doctor trial; draft-and-approve mandatory |
| Data limits | Initial page default 25/max 100 proposed; file/import sizes and time budgets set from threat/load analysis before upload/import code |
| IP initial mode | Whitelist-only capability required; bootstrap approved admin network/recovery before enforcement |
| Backup/retention/recovery | Agree targets/dataset policies before scheduling/deployment; no clinical deletion by default |
| MCP clients | Pin protocol/OAuth strategy and test selected supported clients; no blanket compatibility claim |
| Branches | Configurable identity/access/resources now; actual branch onboarding later |
| Call center | Integration boundaries only now; do not request product/API details as current blocker |
| Premises/norms | Owner-managed; no further investigation required for this software task |

### ICTHospital reference dispositions —24October2026

Source-pinned [comparison and evidence](docs/research/2026-10-24-icthospital-comparison.md) is planning input, not permission to copy code or add an unreviewed release. Existing 92-page catalogue/39implemented APIs remain unchanged. Keep the API-first stack; resolve GPLv3/MIT metadata and provenance before any material reuse. Public-disk clinical files, global roles, reusable verification codes, unauthorised reminder jobs and destructive/unlocked corrections are not acceptable patterns for our requirements; source concerns are not executed exploit findings.

- [x] Review actual source against existing pages/tasks, architecture, licensing and exact upstream CI outcomes; fresh independent documentation review and Minor corrections.
- [ ] Task05/11 contract design: pin historical medicine/service labels, clinical units and tariff values alongside stable IDs; regression `test_catalogue_rename_does_not_rewrite_signed_order_or_final_bill`. Existing signed/final correction invariants remain mandatory.
- [ ] Task16/G01/G02 design: define invoice-wise remaining receivable ageing (`test_mixed_due_dates_age_remaining_invoice_allocations`), source-linked compatible-unit ordered/dispensed/returned quantities (`test_supply_report_compares_same_units_and_order_sources`), census or bed-time occupancy/historical usable capacity (`test_same_day_turnover_does_not_inflate_occupancy`) and explicit length-of-stay cohort/day rounding. Freeze metric/API permissions/freshness/limits before code.
- [ ] Candidate only, no release commitment: decide whether in-house laboratory, external-lab handoff or neither belongs in a later release. D05 alerts are not a laboratory portal. If activated, first add complete page/action/API/specimen/result/verification/amendment/critical-result permissions and acceptance, then its own task; do not implement from this note.
- [ ] Candidate only, unconfigured: review outbound appointment/payment reminders under S07/R12/M16/M19 with consent/preferences, minimum disclosure, Indian numbers, provider/cost, quiet hours, idempotent delivery/retry and service authority. This does not authorise external messages, paid provisioning or call-center implementation.

### Verified network foundation —24October2026

- [x] StageB1 only: strict canonical grammar/individualsaved-policy digests;5models/core0007constraints/unboundbaseline/safereversal; fieldmap and observedREDs beforecode. No HTTP/runtime/capability/OOB/UI activation.
- [x] Fresh independent B1review: Important reversebool/intJSONcomparison defect reproducedRED thenfixed; final33schema tests/658parserprobes, no unresolvedboundedfinding. RootfinalactualPG351passed168subtests19.98s, check0/nodrift; testDBremoved/CREATEDBrevoked/livepreviewserviceactive. Earlier346PG and330local/16skips predate final5cases/fix, notcurrentfullresults.
- [x] StageB2/C/D source and bounded StageE restricted-preview rollout522f00d: live HTTPS/API/MFA/network/scope/static and backup/key restore verified26October2026.50catalogued/46HTTPimplemented/4metadata planned. Actual livebrowser/staff/hospital real-data release remains unchecked; see latest rollout evidence.

### Verified B2a / fresh usage cooldown —24October2026

- [x] Frozen B2a contract and precode review,81RED beforecode, singlejoinedread/strictgraph/digests/fixedfallback/independentpolicies; no writes or requestintegration. Freshreview81passes4.56s+11probes noC/I/Minor.
- [x] RootfullactualPG432passed168subtests20.22s/check0/nodrift, temporarytestDBremoved/CREATEDBrevoked/oldpreviewserviceactive; local416passes16PGskips168subtests101.17s. No frontendchanges. ExactB1CI40039667570decoded351/72/19green; newsourceCIawaitscheck.
- [ ] After05:04:44UTC/10:34:44AM IST withallwindows>10: resumeparentB2 exactenvironment/authority/transaction/API/OOB integration, thenUI/actualisolatededge/releasegates. No newassignments/code afterfresh9%stop23:34:44UTC; allagentscompleted. Sameheartbeat330min/noresetcredits, oldownerschedulewaivedonlyolddeadline.

## 16. Evidence log and readiness

### Verified administration history / own activity —23October2026

- [x] audit-history-contract.md/OpenAPI0.5/page-map3GEToperations frozen39total; independent pre-code privacy review, scalar/type/date/UUID/currentMFA/pureGET refinements resolved.
- [x] Backend3read APIs/current masterauditread+MFA/selfscope/projections/windows/index0006 implemented. Initial18RED plus hostile2/offset2/shape3REDfixes; actualPG301passed25subtests/check0/nodrift/indexEXPLAIN. No rawclinical/global/privatepayload/GETwrites.
- [x] Lazy named history/detail/filters/pinnedwindow and selfactivity,8newtests. Rootserial72passed26.75s/typecheck/build; earlier parallel stafftimeout recorded/isolated18passed withouttimeoutchange. Spacing-only followupbuild/browsercheck.
- [x] Fresh bounded privacy review/probes approved after offset/formatfix; rootactualPG301/25subtests/front72/API/docs/root checks, livingdocs and publicationSHA in handoff. ActualnewCI checked separately. Localfixture MFArecoverylogin/history/detail verified; fullstaff/liveVPS/immutable/read-audit/recoveryrelease remain incomplete, preview47b3618unchanged.

### Verified bounded identity security —23October2026

- [x] Exact identity-security-contract.md and OpenAPI0.4/page-map9operations frozen36total; official PyOTP/Fernet/Django/NIST/OWASP research and separate pre-code threat review. Existing-factor proof, anonymous CSRF and locked revocation design explicit.
- [x] Bounded backend identity verified: core0005five state models/9self APIs/login202/CSRFlogout/encryption/hash recovery/DB budgets/epochs. Proof age checks after final locks/audit with5RED regressions; negative security cases and8actualPGrequest races. Root259passed/25subtests/check/nodrift, local244passed15PGskips. Full human recovery/read audit remains separate.
- [x] Frontend source login202/Account security/all9APIs, transient setup/recovery codes with acknowledgement/secret clearing/plain policy guidance;15new tests,64total/typecheck/build. Source-only; full security integration/browser/staff acceptance incomplete.
- [x] Fresh bounded review found bed-lock freshness gap, independently reproducedRED then confirmedGREEN; no remaining Important/Critical established. Root actualPG259passed/25subtests; frontend64/typecheck/build after inventory-query repair; full API/docs/root checks at publication. ActualCI for new commit tracked separately. Source-only; preview47b3618unchanged, no fullhospital/read-audit/recovery release approval.

### Active staff access —23October2026

- [x] Owner direct-resume waiver/current usage recorded, historical checkpoint preserved, same heartbeat updated; latest2ca8239actualCI all3jobs success.
- [x] staff-access-contract.md and4OpenAPI/page-action extensions frozen; security/design preflight reviewed. Staff-only branch-option lookup avoids broad resource-write grant; total27operations.
- [x] Backend scoped create/list/grants/suspension/active-membership ceiling/version/audit with RED/current-permission/race tests; frontend password-safe/paged assignment forms and branch-specific operational controls. core0004; no global identity disable or clinical authority.
- [x] Fresh review resolved two Important races and Minor response-cap mismatch;7consistency RED->GREEN plus mixed-branch API/UI RED->GREEN. Final actual PostgreSQL213passed/25subtests/check/drift; frontend49passed/typecheck/build. API/docs/root verification and publication tracked in ledger/handoff. MFA remains separate, Task02 incomplete; preview47b3618unchanged.


### Verified master branch/bed source checkpoint —23October2026

- [x] Scoped5operation OpenAPI/page-action contract frozen before code in resource-administration-contract.md; permission/failure/audit/version/occupancy design preflight reviewed with no blocker.
- [x] Backend scoped5operations,0003version/audit migration, traceable services/concurrency; frontend named/paged branch+bed forms. Actual PostgreSQL166passed/25subtests,frontend30passed/typecheck/build.
- [x] Fresh bounded review, actual FKdeadlock RED/no_key fixGREEN/full166suite, coordinator frontend30/build, API/docs checks and same-change living docs. PublicationSHA at handoff. No complete staff/MFA/resource-rate/clinical module or live update; preview47b3618.


### Active reception reliability slice —23October2026

- [x] Owner-resume instruction recorded; authenticated primary76%/weekly51%remaining, guard continue, old cooldown waived explicitly, same heartbeat updated.
- [x] API/page/action/permission/failure/acceptance design frozen in reception-reliability-contract.md; optional UUID Idempotency-Key and beds status filter added to OpenAPI before implementation.
- [x] Backend atomic retry ledger/scoped replay/global filtering; actual final PostgreSQL123tests/25subtests, including same-key/same-bed races. Frontend corrections/reschedule/paged choices/stable-key recovery20tests/build GREEN. Initial47b3618GitHubCI actually inspected, all3jobs successful.
- [x] Fresh review and RED->GREEN fixes for2Importantmalformed-input500cases; Minorname limits aligned; integrated tests/OpenAPI/docs/whitespace passed and living docs updated. PublicationSHA at handoff. Existing deployed preview47b3618 unchanged by source delivery.


### Historical initial Hostinger preview —23October2026

- [x] Dedicated deployment plan/threat review before runtime changes; owner cooldown override explicitly limited to deployment.
- [x] First100-bed selector RED->GREEN regression;25/page choices, clear stale selection, retry; frontend11passed and build on VPS.
- [x] Isolated /opt/hms, dedicated user/service/private PostgreSQL17.11, TLS, non-superuser app role, HTTPS/static build/Gunicorn, edge Basic gate and shared login limit.
- [x] Actual PostgreSQL48tests/25subtests passed without warnings, concurrent same-bed test included. Test DB cleaned and CREATEDB revoked.
- [x] HTTPS/session/cookies/CSRF/API branch denial/edge throttle/private origin checks; backup checksum and isolated restore smoke; existing Nginx files preserved and checked domains responding.
- [ ] Authenticated live browser/staff walkthrough (browser automation cannot handle outer Basic prompt); full independent product review, MFA/read audit/off-host recovery/load and remaining clinical/finance/MCP portals.
- Deployment does not close Task17 or other full-module tasks. See operations runbook for exact limits and rollback. General development resumes under saved usage guard after this deployment exception.


### Phase A checkpoint — cooldown triggered23October2026

- Backend agent:47tests passed,1PostgreSQL concurrency test skipped onSQLite,25subtests passed; Django5.2.18/DRF3.16.1; system check/migration drift checks passed. Initial settings/services in backend/hms and apps/core rather than final per-domain package layout; refactor future domains explicitly.
- Frontend agent:typecheck,8tests and build passed; source-only production dependency audit reported0vulnerabilities. Core API-backed local screens present; full92-page catalogue is not implemented.
- Coordinator: root scripts16tests passed (usage guard8 + documentation checker8); pureIP22tests/25subtests passed. Synthetic browser login/dashboard verified; API/map/local-link checker passed. Full checkpoint reruns recorded in ledger when complete.
- Platform: OpenAPI18operations, page-action mapping, Dockerfiles/Compose and CI prepared. Docker unavailable locally; no container runtime/remoteCI pass claimed.
- Independent fifth reviewer stopped on threshold; no Critical found in bounded inspected auth/CSRF/branch/allocation paths, but review incomplete. Important open finding: admission selector hard-caps first100beds. This must be fixed/tested before any release; do not mark Tasks07/17 fully complete.
- Task01/02/03/04/07 subsets implemented, not whole-task completion. MFA, production identity/edge, all clinical/finance/dataops/MCP and remaining portals stay planned. Generic creation idempotency/cross-branch identity/exclusivity are explicit remaining work.
- Threshold6%remaining at2026-10-23T05:02:15Z; preserve earliest resume2026-10-23T10:32:15Z. Manual Continue at08:34Z found55%recovered but did not silently waive cooldown. Next: >100-bed regression/fix, complete independent review, validate remotePostgreSQLCI, then next reviewed slice.
- Coordinator checkpoint reruns confirmed backend47passed/1PGskip/25subtests and frontend typecheck/8tests/build; source/API-map/link and targeted credential-pattern checks passed. No new implementation performed during cooldown.

Active execution evidence: docs/implementation/ledger.md. Five specialist roles assigned in batches: backend, frontend, security, platform/dataops/MCP and independent review. Root coordinates shared interfaces/docs/Git. Usage guard8/8 RED->GREEN; native heartbeat active. No application capacity/production assertion follows from those developer-tool tests.

| Check | Current evidence |
|---|---|
| Owner inputs | Original baseline, research and latest O-01–O-11 incorporated |
| UI skill | Two design queries reviewed; marketing output rejected; functional enterprise direction recorded; UX validation guidance consulted |
| GitHub | Specified repo metadata checked: empty/public, connected account has push permission |
| MCP/security references | Official authorisation/security and OWASP guidance consulted |
| Documentation coverage/links | Local-link/O-ID/92 unique page-ID/secret-pattern checks passed; unchanged baseline hash verified; staged diff checked at publication |
| Independent review | Completed read-only review; Important C-20 gap and two Minor references fixed; corrections verified with no remaining Important/Critical documentation findings |
| Product tests/build/deployment | Actual VPS PostgreSQL48passed/25subtests; frontend11passed/build; authenticated preview deployed, hospital cutover not approved |
| Initial commit/push | Published to main; local/remote initial SHA both `17df5ef52750cfb55ad9d146dbeba1d9d4820699`; follow-up SHA verified at handoff |

## 17. Change control and GitHub publication

Every planned or implemented change updates HMS.md and affected plan sections. Append a change record with exact behaviour/files/contracts/security/data/test impact. Proposed, implemented, verified and deployed are distinct statuses.

Each completed coherent change set: review -> checks -> documentation -> commit -> push to https://github.com/prarit0097/HMS-MANAGEMENT -> verify local/remote SHA. Do not push real data, secrets, backups, generated dependencies or broken unreviewed work. Do not force push or overwrite unrelated remote work. If remote head changed, inspect and integrate safely. Report failed push accurately and preserve recoverable local commits.

Create feature branches/PRs when repository protection or agreed workflow requires them; publication is not production deployment. Documentation must describe the resulting state, not claim the push's own future SHA. Final handoff supplies verified commit/URL.

## 18. Changelog

- 1.0.0 — 23 October 2026: initial comprehensive planning catalogue; O-01–O-11 mapping; shared page states, service contracts, security/IP/MCP, cloud/dataops, Tasks 00–17, verification and continuous-documentation workflow. Product implementation not started.
- 1.0.1 — 23 October 2026: record completed Task 00, independent review/corrections, documentation verification and verified initial GitHub publication. No product implementation, runtime tests or deployment.
- 1.1.0 — 23 October 2026: add O-12 simple professional UX and O-13 API-first architecture; OpenAPI/page-action mapping gate, contract/parity test suite and staff-task usability checks. No application code or runtime tests added.
- 1.2.0 — 23 October2026: owner authorised team execution; freeze Phase A contract, team ownership, preflight ledger and O-14 usage pause/resume rule. Tested local usage guard and Windows wrapper, native heartbeat active. Phase A runtime work in progress.
- 1.3.0 — 23 October2026: preserve runnable first slice and five-agent evidence at usage stop; record known Important100-bed-selector defect, incomplete review, runtime limitations and exact cooldown deadline. Feature branch checkpoint, not production release.

- 1.4.0 — 23October2026: owner-authorised dedicated Hostinger authenticated preview, deployment-specific cooldown override, >100-bed selector regression/fix, actual PostgreSQL verification, HTTPS/session/security/backup/isolation evidence; full hospital release still gated.

- 1.4.1 —23October2026: owner explicitly resumes general development, prior cooldown waived with authenticated minimum51%remaining; freeze reception retry/correction/reschedule/selection contracts before implementation; same heartbeat updated.

- Documentation correction23October2026: repair coordinator Windows encoding/newline mistake; actual47b3618GitHubCI verified all3jobs successful. Error response scalar-vs-array parity finding added to active backend RED-first scope.

- 1.5.0 —23October2026: reception reliability source delivered, optional atomic scoped create keys, global bed filtering, patient corrections/versioned rescheduling/paged choices, safe object/error validation; actual PostgreSQL123passed/25subtests,frontend20passed/build. New migration/source not deployed; full-module/release gates remain open.

- 1.5.1 —23October2026: actual reception03c5634CI success recorded; freeze master branch/bed configuration23-operation catalogue before implementation.

- 1.6.0 —23October2026: master resource source complete/verified166PostgreSQL/25subtests,30frontend/build, deterministic FKdeadlock RED->GREEN; new9%usage checkpoint09:49:16UTC, earliest15:19:16UTC. No live update or realpatient cutover.

- 1.6.1 —23October2026: owner resumes13:36:49UTC waiving oldcooldown; resourceCI verified; freeze staffaccess4operations/27total and scoped suspension/version/privacy tests beforecode; MFA researched separately.

- 1.7.0 —23October2026: verified scoped staff access, active branch permissions and revocation/snapshot consistency;213PG/49frontend, MFA next, preview separate.

- 1.7.1 —23October2026: staff actualCI verified, frozen9operation identity-security contract/API before code, dedicated encryption/replay/session/counter/privileged MFA design.

- 1.7.2 —23October2026: new9%usage checkpoint/330min cooldown; identitysourceWIP236PG/64frontend-agent, knownproofage/negative-racecoverage/review pending, existingpreviewunchanged.


Checkpoint coordinator repeat: frontend63passed/1failed (resource-administration stale-bed-edit test could not find Edit bed101 within timed wait); agent earlier64passed. Coordinator typecheck/build still passed. Affected test isolated rerun is recorded in ledger/handoff; this does not establish a repaired full suite. No source changes after stop. Investigate/repeat full suite after cooldown before marking identity delivered.

- 1.7.3 —23October2026: owner17:44:21resume/both100%waives only olddeadline; continue exact identity WIP regression/security coverage with no repeated deployment.

- 1.8.0 —23October2026: verified boundedidentity259PG/25subtests/64frontend, fivefreshnessREDfixes, independentbedlockprobe andloadingtestrepair; source/deployment/fullrelease separate.

- 1.8.1 —23October2026: identityactualCIgreen; freeze3GET scoped administration/selfsecurity journal design39catalogued beforecode, privacy review complete.

- 1.9.0 —23October2026: audit-history3GETs verified39total/301PG+25subtests/72frontend; strictredactions/datequery/indexes and boundedprivacyreview, sourceonly.

- 1.9.1 —23October2026: auditactualCIgreen301/72/19, network-access planningdraft; new10%usagecheckpoint18:21:54UTC/330min cooldown to23:51:54UTC, sourceverified/previewunchanged.

- 1.9.2 —24October2026: Owner scheduled resume override at 2026-10-23T22:04:30Z: resume 24 October 2026 at 04:30 AM IST (2026-10-23T23:00:00Z), replacing the former 23:51:54.627991Z deadline only. Authenticated usage at scheduling: primary2%remaining, weekly85%remaining; 100% recovery is owner expectation, not verified. No implementation before the new time; resume only all applicable windows available and>10%. Original18:21:54.627991Z stop/history preserved, no new low-reading deadline/reset credit. Same heartbeat now daily04:30 local wake; future fresh<=10% stops still require checkpoint+330minutes and updating this same heartbeat. First resume task: source/licence/security/feature comparison of ictinnovations/ICTHospital against plan.md, then pending network-access design freeze. No code copied or source implementation/deployment performed by this scheduling change. Scheduling is best effort; PC/Codex/repository/credentials must be available.

- 1.10.0 —24October2026: authenticated scheduled resume; source-pinned ICTHospital comparison, bounded reviews, future lab candidate/reporting/reminder design dispositions and no imported code or deployed changes.

- 1.10.1 —24October2026: freeze exact Task03 network contract and7planned OpenAPI/page actions after bounded pre-code review; B1 parser/schema-only foundation next, no runtime deployment or complete IP-management claim.

- 1.11.0 —24October2026: networkB1 pureparser/digests and5modelmigration verified351PG/168subtests with reversal corruptionregression/review; fullnetworkmanagement remains pending, no runtimeactivation.

- 1.11.1 —24October2026: Frozen B2a contract network-snapshot-contract.md defines exact NetworkSnapshot/NetworkStateUnavailable/load_network_snapshot internal interfaces, one joined read, strict candidate/fallback/reciprocal preview/bindings/revision/time validation, pending finish metadata null and fixed deadline fallback with independent policy dictionaries. No auth/environment lookup, API, mutation or middleware activation in this unit. Independent pre-code review found no Important blocker; three precisions incorporated before code. Pending preview is required; null preview belongs to terminal OOB history only. Backwards clock fails closed. B1ca8dd41actualCI40039667570all3jobs success verified. A trailing blank at parsertest EOF was flagged by prior whitespace check but the PowerShell batch continued to commit; removed now without behaviour/assertion changes. Future commits follow separately inspected checks. No new app tests claimed for this design/formatting change.

- 1.12.0 —24October2026: B2a internalreadselector verified432PG/168subtests andboundedreview; new9%usagecheckpoint23:34:44UTC/+330min to05:04:44UTC. All7networkAPIs/runtime/UI/edge pending, livepreviewunchanged.

- 1.12.1 —24October2026: Owner explicitly continued at2026-10-24T05:10:42UTC (10:40:42AM IST). Authenticated primary100%/weekly69%remaining; saved05:04:44UTC deadline already elapsed, so no cooldown waiver or reset credit was needed. Prior stop/scheduling history preserved; guardcontinue, same heartbeat updated. Exact a412637sourceCI40040673163success observed. Resume remaining networkB2 API/authority/transactions/OOB and StageC client under frozencontract; B1/B2a/ICTHospital/initialdeployment are completed and not repeated. No new runtime feature or live deployment delivered by this resume record.

- 1.14.0 —24October2026: freeze full remainingnetworkB2 API/authority/transactions/OOB/middleware plan with securityprecisions and observedREDs; backend andStageCclient inprogress, no liveguard/deployment.

### Documentation consolidation —2 November 2026

Current task/capability/evidence map reconciled by five-agent review; generic stale inventories corrected, historical source checkpoints preserved. No code/API/schema/runtime change or new live verification. Current documentation/link/contract checks and Git publication recorded separately in the ledger.
