# QA Patch 2 — Document Preview Window Controls

- Adds an **Open in new window** button to the shared generated-document preview toolbar. It opens a separate browser window containing the same preview document.
- Adds a **Close window** button. It requests closure of the preview window; if Safari blocks scripted closure, it displays a message directing the user to close the tab using Safari controls.
- Existing PDF/Save, Excel, Word and Print controls remain available.
- Preview toolbar controls are hidden during printing.
- Service-worker cache updated to `lirod-solarpro-v196` to refresh the app shell.
- No production GitHub Pages files were changed by this QA package. This is a separate QA candidate; Phase 6 deployment remains unauthorized.

### QA checks
- Validate both inline JavaScript blocks and service worker syntax.
- Static assertions verify both toolbar controls, both handlers, pop-up blocked handling, close fallback, and print-hidden toolbar behavior.
- ZIP integrity checked after packaging.
- Real iPhone Safari popup/close behavior still requires manual device confirmation. Browser settings may block pop-ups or scripted tab closure.
- Existing saved-document previews and generated-document records are unchanged; the controls are added centrally through the shared preview writer.

---

# Build 0.11.74 — Employee Performance, Skills, Training & Certification Tracking

- Adds performance review records linked to employee IDs from Employee & Workforce Management.
- Captures review period, reviewer, six 1–5 ratings (safety practices, technical skills, work quality, productivity, teamwork and customer communication), arithmetic average, review status, strengths, development actions, evidence reference and next review date.
- Adds technician skills / competency assessments with assessed level, target level, assessor, observation reference and follow-up date.
- Adds training, certification, license and safety orientation records with provider, date, hours, credential reference, expiry date, evidence and employer verification status.
- Calculates expiry indicators from the entered expiry date and current device date: expired, expires within 60 days, current, or no expiry entered.
- Provides development dashboard, tabular review/skills/credential registers, JSON export and printable report.
- Stored locally in `data.settings.employeeDevelopmentRecords`. Service-worker cache: `lirod-solarpro-v195` (QA patch).
- Important: ratings are not automated employment decisions or formal performance determinations. Skills assessments are not independent competency accreditation or authorization to perform safety-critical work. Credential status is not live verification with issuing bodies; expiry indicators rely on manually entered dates and device date. No automatic reminders, background checks, certification renewal or training delivery is performed. Protect employee personal information and limit access to authorized personnel.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted static assertions for employee directory linkage, review date and period validation, six 1–5 ratings and average, skill assessment capture, training/certification evidence, expiry indicators, dashboard, JSON export, printable report and explicit non-accreditation limitations.
- ZIP integrity validation. No browser end-to-end testing, live credential issuer verification, automated reminders, employment-law compliance review or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development only. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.73 — Payroll Preparation, Compensation & Payslip Register

- Adds a local payroll preparation record linked to the Employee & Workforce directory by employee ID and pay period.
- Captures basic pay, additional/overtime amount, allowances, reimbursements, manually entered SSS, PhilHealth, Pag-IBIG and withholding tax deductions, other deductions, preparer, approver, approval date, payment reference and status.
- Calculates arithmetic totals only: gross compensation = basic + additional + allowances + reimbursements; total deductions = entered deductions; net pay = gross less entered deductions. Negative values and deductions greater than gross are blocked. Duplicate employee/pay-period entries are blocked.
- Approved / Paid entries require approver and approval date; Paid entries also require a payment reference.
- Adds payroll summary, JSON export, printable payroll register and individual payslip generation.
- Stored locally in `data.settings.payrollPreparationWorkspace`. Service-worker cache: `lirod-solarpro-v193`.
- Important: no Philippine statutory contribution rates, withholding tax, minimum wage, overtime premiums, holiday pay, 13th-month pay, leave conversion, final pay or other legal entitlements are calculated. Amounts are entered manually and must be independently verified by the authorized payroll officer. No bank transfers, government filings, tax submissions, certified payslips or payroll compliance determinations are performed. Avoid storing bank credentials or unnecessary sensitive personal information.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted static assertions for employee directory linkage, non-negative amount validation, gross/deduction/net arithmetic, duplicate pay-period prevention, approval/payment evidence gates, JSON/print payslip reporting and explicit no-statutory-calculation boundary.
- ZIP integrity validation. No browser end-to-end, Philippine statutory payroll calculation validation, bank/payment integration, database execution or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development only. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.72 — Employee Management, Attendance, Leave & Workforce Scheduling

- Adds an employee/technician directory with staff ID, role, employment type/status, department, contact, start date, skills/certifications and emergency contact fields.
- Adds a daily attendance register with status, time-in/out, break minutes, project/site, recorder, evidence and remarks. Prevents duplicate attendance records for the same employee/date and validates basic time ordering.
- Adds leave request records with type, date range, requested workdays, decision, approver, decision date and evidence reference. Completed decisions require approver, date and evidence.
- Adds workforce scheduling with employee, date, shift, project, location, assignment type, status and supervisor. Prevents overlapping active shifts for the same employee/date.
- Adds dashboard counts for employees, active staff, today's recorded working attendance, pending leave requests and upcoming schedules, plus JSON export and printable report.
- Stored locally in `data.settings.employeeWorkforceManagement`. Service-worker cache: `lirod-solarpro-v192`.
- Manual local records only. No biometric attendance, GPS tracking, payroll, statutory leave entitlement or holiday calculation, overtime premium calculation, labor-law determination, external notifications or live dispatch. Verify HR policies, Philippine labor requirements and actual attendance independently.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted static assertions for unique employee IDs, attendance duplicate and time validation, leave approval evidence gate, shift-overlap guard, dashboard metrics, JSON/print reporting and explicit no-biometric/no-payroll boundary.
- ZIP integrity validation. No browser end-to-end, payroll integration, biometric device integration, database execution or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development only. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.71 — IT Access Management, User Accounts & Access Review

- Adds a local user/account register for employee identity, department, job function, employment status, externally reported account status, role label, access scope, sponsor, approval reference, access dates and business justification.
- Adds an access request/approval log for new access, role changes, temporary access, additional permissions and removals. Approved entries require an approver, decision date and evidence/ticket reference; recording approval does not provision access.
- Adds periodic access reviews with reviewer, outcome, evidence reference, next review date and findings. Completed outcomes require an evidence reference.
- Adds an offboarding checklist covering identity provider, email/collaboration, business applications, sessions/tokens, company assets and handover. Verified or not-applicable attestations require an evidence reference.
- Dashboard tracks account records, requests awaiting review, approved requests awaiting external action, overdue access reviews and unchecked offboarding items. Includes JSON export and printable report.
- Stored locally in `data.settings.itAccessGovernance`. Service-worker cache: `lirod-solarpro-v191`.
- This is a local administrative register only. It does not authenticate users, create accounts, enforce roles/permissions, provision/deprovision systems, revoke sessions or change external access. Role labels are not security boundaries. Staff-entered verification states are not independently authenticated. Never store passwords, MFA recovery codes, API keys, private keys or session tokens.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted static assertions for unique usernames, account date validation, approval evidence gate, review evidence gate, offboarding evidence gates, dashboard counters, JSON/print reporting and explicit no-authentication/no-provisioning boundary.
- ZIP integrity validation. No browser end-to-end, identity-provider integration, real access revocation, database execution or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development only. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.70 — IT Asset Inventory, Software License & Device Lifecycle

- Adds a local hardware inventory for asset name/type/tag/serial, custodian, department, location, purchase/warranty dates, lifecycle status, data sensitivity, backup relevance and notes.
- Adds a software license/subscription register for vendor, license type/reference, purchased and assigned seats, start/expiry dates, renewal owner, auto-renew setting, status and evidence reference. Validation prevents assigned seats exceeding purchased seats.
- Adds a device custody/lifecycle event log for assignment, transfer, repair, loss review, retirement, sanitization evidence and disposal. Sanitization and disposal completion entries require an evidence reference.
- Adds dashboard counts for inventory, expired licenses, renewals and warranties due within 60 days, retired devices and lifecycle events, plus JSON export and printable report.
- Stored locally in `data.settings.itAssetLicenseLifecycle`. Service-worker cache: `lirod-solarpro-v190`.
- This is a local administrative register. It does not discover devices, inspect installed software, validate license keys or entitlements, contact vendors, renew subscriptions, enforce seat limits, remotely lock/wipe devices, confirm secure erasure or verify disposal evidence. Do not enter passwords, license activation keys or authentication secrets.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted static assertions for asset/license/event persistence, unique asset tag guard, seat-count validation, required evidence gates, expiry dashboard, JSON/print reporting and explicit no-device-management boundary.
- ZIP integrity validation. No browser end-to-end, vendor integration, remote wipe, database execution or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development only. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.69 — Backup, Disaster Recovery & Business Continuity Readiness

- Adds a local recovery profile register for business services, service owners, staff-entered Recovery Time Objectives (RTO), Recovery Point Objectives (RPO), criticality, dependencies, manual workarounds and recovery notes.
- Adds a backup evidence log capturing scope, date, storage location, protection/encryption state, evidence reference, recorder and verification status. It records work performed outside the app; it does not create, copy, upload or verify backup files.
- Adds a restore-test and business-continuity exercise register with exercise type/date, facilitator, outcome, evidence reference, next exercise date, findings and corrective actions. A successful exercise status requires an evidence reference.
- Adds a local dashboard showing recovery profiles, backup evidence age, exercise outcomes and overdue exercise reviews, plus JSON export and printable report.
- Data is stored locally in `data.settings.businessContinuityWorkspace`. Service-worker cache: `lirod-solarpro-v189`.
- RTO/RPO are staff-entered objectives, not measured recovery performance. No backup creation, file integrity validation, restore, failover, background monitoring, alerting, cloud synchronization or business process activation is performed. Evidence references and entered statuses are not independently authenticated.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted static assertions for recovery profile persistence, non-negative RTO/RPO validation, backup evidence fields, successful exercise evidence gate, overdue exercise calculation, JSON/print reporting and explicit no-live-backup/restore boundary.
- ZIP integrity validation. No browser end-to-end, live backup/restore, disaster recovery test, database execution or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development only. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.67 — Privacy Incident & Personal Data Breach Response Register

- Adds a local incident intake register with incident reference, discovery date/time, reporter, detection source, category, initial severity, status, owner and known-facts description.
- Adds impact assessment fields for personal-data involvement, potentially affected individuals, sensitivity, confidentiality/integrity/availability, third-party involvement, assessment owner and uncertainty notes.
- Adds containment and response action tracking with owner, timestamp, action status and evidence reference.
- Adds escalation and notification-decision review records. The application does not determine reportability, identify the correct authority or calculate statutory notification deadlines.
- Adds closure review with a local gate requiring a completed response action with evidence reference and documented escalation/notification decision before selecting authorized closure.
- Adds JSON export and printable incident report. Data is stored locally in `data.settings.privacyIncidentResponseRegister`.
- This is not a live security monitoring, incident detection, containment, forensics, regulator notification or affected-individual notification service. Evidence references and staff-entered statuses are not independently verified.
- Service-worker cache: `lirod-solarpro-v187`.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted assertions for incident registration, impact assessment persistence, completed-action evidence requirement, closure gate, notification decision workflow and explicit no-live-reporting boundary.
- ZIP integrity validation. No browser end-to-end, legal review, forensic investigation, actual containment, external notification, database execution or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development only. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.66 — Privacy Case SLA, Escalation & Compliance Evidence Dashboard

- Adds configurable internal case targets (calendar days), escalation threshold, review cadence, policy owner and policy review date.
- Adds privacy request dashboard with case age, internal target state, verification requirement and case-status filtering.
- Adds escalation register with level, assigned recipient, date, state, reason and required next action.
- Adds compliance evidence reference index for verification, source searches, legal/privacy reviews, approvals, response packages and delivery receipts.
- Adds reviewer sign-off records and printable / JSON dashboard reports.
- Data is stored locally in `data.settings.customerPrivacySlaEvidence`; it builds on the prior privacy request case register.
- Internal SLA target values are not legal deadlines. The dashboard does not calculate statutory periods, business-day rules, extensions, exemptions or legal compliance.
- No notifications are sent; evidence references are not verified; sign-offs are not cryptographic signatures.
- Service-worker cache: `lirod-solarpro-v186`.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted assertions for calendar-day case age, internal target state, case status filters, escalation/evidence/sign-off persistence hooks, and explicit non-legal-deadline boundary.
- ZIP integrity validation. No browser end-to-end, legal review, external notification, evidence verification, database execution or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development only. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.65 — Customer Data Access, Correction, Export & Privacy Request Fulfillment

- Adds a local privacy request register for access, correction, portability/export inquiries, erasure, objection/restriction, consent withdrawal and other inquiries.
- Captures case reference, customer reference, request channel/date, assigned reviewer, verification state and case status. Identity and representative authority verification remain external prerequisites.
- Adds request-scope and fulfillment checklist with selectable record categories, search coverage, source/limitation notes, legal/privacy review state, due date and response method.
- Adds correction instruction ledger with verification gate before approval for an authorized source update; externally applied changes require an evidence reference. The app never edits authoritative customer records.
- Adds an access/export package manifest and manifest-only JSON download. It does not collect or export the subject's personal data.
- Adds request register JSON export and printable case report. Data is stored locally in `data.settings.customerDataRequestWorkspace`.
- No identity verification, legal entitlement determination, complete data-store search, record correction, data deletion, secure transmission, notification, or fulfillment is performed. A status entered by staff is not independently verified.
- Service-worker cache: `lirod-solarpro-v185`.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted assertions for duplicate case reference prevention, verification gate before correction approval, verification gate before export preparation, required evidence references, manifest-only export notice, and no-source-mutation boundary.
- ZIP integrity validation. No browser end-to-end, legal review, real data export, customer record modification, database execution or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development only. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.64 — Personal Data Lifecycle, Retention Schedule & Deletion Review

- Adds a local personal-data category and record-location inventory with reviewer-entered retention trigger, period, trigger date, review date, owner, status and rationale reference.
- Adds review-state indicators for scheduled, due-today and overdue retention reviews. A period is user-entered; no legal retention period is prescribed or validated by the app.
- Adds a preservation / legal-hold register and an administrative disposal eligibility review with explicit hold-check gating.
- A known active hold blocks a disposal proposal in this local workflow; records can be escalated for qualified review.
- Adds JSON export and printable retention, hold and disposal review reports. Data is stored locally in `data.settings.customerDataLifecycle`.
- No source records are inspected, deleted, corrected, anonymized, uploaded or erased. No browser storage is cleared. A local hold entry is not a technical preservation lock. Staff-entered external completion statuses are not independently verified.
- Service-worker cache: `lirod-solarpro-v184`.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted assertions for retention review state, due/overdue calculation, active-hold disposal block, export metadata, and explicit no-deletion controls.
- ZIP integrity validation. No browser end-to-end, legal review, production data deletion, database execution or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development only. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.59 — Private Document Storage & Signed Access Architecture

- Adds a local planning workspace for private customer/project document storage covering manuals, warranty documents, approved project documents and commissioning evidence.
- Defines the document lifecycle: authorized upload intent, server-generated random opaque object key (no tenant/project/customer identifiers in the key), short-lived constrained upload URL, object metadata/checksum verification, quarantine and malware/content inspection, publication, re-authorized download URL issuance, audit and controlled retention/deletion.
- Adds a provider-neutral TypeScript storage adapter template with authorization-before-signing, file type/size/checksum constraints, quarantine states, short-lived upload/download URLs and audit events. The template requires provider SDK, database and malware-scanning adapters plus independent code review before use.
- Adds an additive PostgreSQL document-object lifecycle/RLS reference SQL template. It assumes existing `project_documents(id, tenant_id, project_id)` and UUID tenant identifiers; verify exact schema types, foreign keys, grants, policy recursion and runtime role behavior in an isolated development database before any execution.
- Adds local reviewer/provider/version/date, URL TTL (bounded to 60–300 seconds), max file size, safeguards checklist and review notes, with JSON handoff and printable brief. Stored in `data.settings.customerPortalStoragePlan`.
- Emphasizes private buckets, no public listing/ACL, server-side membership and visibility checks before every URL, opaque object keys, URL redaction, cache/referrer controls, encryption, retention and audit. Signed URLs are bearer credentials and must not be logged or persisted in the PWA.
- No storage provider, bucket/container, credentials, signed URL, scanner, file upload/download, SQL migration or RLS policy was connected or executed. Existing static customer portal exports remain separate and are not protected by this design. Existing local data remains unchanged. Service-worker cache: `lirod-solarpro-v179`.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted static checks for URL TTL bounds, authorization-before-signing, opaque object-key generation, quarantine/scan lifecycle, visibility re-check, no public storage configuration, local persistence and export functions.
- ZIP integrity validation. No browser end-to-end, live storage provider, upload/download, malware scanner, database execution, penetration test or physical iPhone testing is claimed.

### Phase control

This is continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.58 — Tenant-Scoped Database Repository Layer & Secure API Route Integration

- Adds a local repository implementation handoff for profiles/accounts, projects, memberships, project documents, service requests and audit events.
- Defines mandatory tenant/project query boundaries, trusted server-derived context, active membership checks, resource visibility checks, transaction-local RLS context, restricted runtime database role, parameterized queries, atomic writes, redacted audit events and allow-listed DTO responses.
- Adds a downloadable TypeScript repository template using a PostgreSQL/node-postgres reference adapter, with explicit tenant predicates and exact active project membership checks.
- Adds a PostgreSQL RLS reference template for projects, memberships and project documents. It is explicitly illustrative: confirm column names/types, membership status values, policy recursion, grants and runtime role behavior before applying in an isolated development database.
- Adds local reviewer/version/date, schema assumptions and safeguards checklist, plus JSON handoff and printable brief. Stored in `data.settings.customerPortalRepositoryBlueprint`.
- No repository adapter, API route, database connection, SQL migration or RLS policy was executed. No production data was accessed or changed.
- Service-worker cache: `lirod-solarpro-v178`.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted static checks for required tenant predicates, transaction-local context, membership checks, RLS template boundaries, local persistence and export functions.
- ZIP integrity validation. No browser end-to-end, live database execution, API integration, security penetration or physical iPhone testing is claimed.

### Phase control

This is continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.55 — Backend API Implementation Foundation & Migration Script Generator

- Adds a route-by-route API implementation handoff covering readiness, authenticated account context, tenant-scoped project reads, customer portal payloads, private document delivery, service requests, admin invitations/memberships and audit-event access.
- Defines server-side implementation requirements for OIDC/session validation, trusted tenant resolution, explicit project membership, role checks, input validation, parameterized database access, transaction boundaries, audit redaction and security-negative testing.
- Adds a local implementation readiness checklist, reviewer/runtime/version metadata and JSON handoff export. Records are stored in `data.settings.customerPortalApiImplementationFoundation`.
- Adds a downloadable non-operational Node.js/Express-style scaffold. All application routes return 501 or are guarded by TODO middleware until real identity, tenant, role, membership, database, CSRF and operational controls are implemented. It is not deployable as a working customer API.
- Adds an additive PostgreSQL migration generator for scoped service requests and API idempotency records, with tenant/project constraints, indexes and RLS enabled. It intentionally creates no client policies and no automatic destructive rollback. Review referenced column compatibility and provider-specific functions in a disposable development database before any execution.
- No API server, identity provider, database connection, schema migration, customer data transfer, credentials, secrets or deployment was created. Existing local data remains unchanged. Service-worker cache: `lirod-solarpro-v175`.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted static smoke checks for route catalog completeness, readiness checklist, scaffold TODO guards, 501 behavior, additive SQL table/index/RLS declarations and export function presence.
- ZIP integrity validation. No browser end-to-end, live database execution, API integration, security penetration or physical iPhone testing is claimed.

### Phase control

This is continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

# Build 0.11.54 — Hosted Backend Migration Execution Plan & Cutover Control

- Adds a local planning workspace for a future controlled migration from the existing local PWA to the hosted customer portal. It maps eight data domains: customers, projects, quotations, serialized assets/warranties, work/commissioning, customer documents, finance and staff/access records.
- Adds a ten-step migration sequence covering source freeze, encrypted backup and restore rehearsal, field mapping, non-production dry run, deterministic transformation, dependency-ordered load, reconciliation, authorization/security checks, separately authorized cutover and post-cutover observation.
- Adds eight production cutover gates covering provider/region approval, reviewed schema and migrations, backup/restore, staging rehearsal, independent tenant-isolation/access tests, rollback readiness, privacy review and separate CEO authorization.
- Captures migration owner/reviewer, target schema version, environment, planned date, manual domain notes, rollback decision owner, measurable rollback trigger/procedure, reconciliation evidence and open risks. Provides JSON export and printable migration brief.
- Stores planning records locally in `data.settings.customerPortalMigrationPlan`. The panel does not inspect local browser records, upload data, transform records, apply schema changes or execute a migration. Checklist marks are self-reported planning records, not verified evidence.
- The UI blocks the `Approved for execution` status from being saved as an authorization. Production migration and cutover require separate explicit CEO authorization and a controlled, reviewed backend migration process. Keep the current local PWA as source of truth until formal acceptance; do not delete browser data.
- No database migration or local data migration was performed. Service-worker cache: `lirod-solarpro-v174`.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted smoke tests for migration domain/step/gate catalogs, planning persistence, execution-status guard, and JSON export flags.
- ZIP integrity validation. No browser end-to-end, hosted backend, migration dry run, penetration test or physical iPhone testing is claimed.

### Phase control

This is continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.

---

## Build 0.11.50 — Backend-for-Frontend Gateway Architecture & Secure API Proxy Contract

- Adds a provider-neutral BFF gateway contract for the future hosted customer portal. The browser-facing design uses same-origin `/bff` routes and keeps identity-provider tokens, upstream API credentials and database secrets on the trusted server.
- Defines browser-facing session, OIDC login/callback/logout, authorized project listing, customer portal data, document listing and service-request routes.
- Documents an opaque server-side session cookie pattern using `__Host-lirod_session` with Secure, HttpOnly, SameSite=Lax, Path=/ and no Domain attribute; session-bound CSRF tokens and strict Origin validation are required for state-changing requests.
- Defines fixed upstream destination allow-listing, untrusted-header stripping, server-attached identity/request IDs, default-deny authorization, tenant/project/field-level checks, rate limits, request-size limits and safe error/correlation-ID behavior.
- Adds local BFF planning fields for deployment pattern, public HTTPS origin, fixed upstream HTTPS origin, allowed browser origins, idle/absolute session targets, rate-limit target, request body cap and implementation notes. Values save to `data.settings.customerPortalBffBlueprint`.
- Adds an in-app route catalog, downloadable JSON contract and printable gateway brief. No credentials are included.
- **Security boundary:** architecture/contract only. No BFF server, reverse proxy, cookies, login/callback/logout handler, CSRF enforcement, upstream API connection, rate limiter, secret store or deployment is implemented. Public/upstream origins remain unconfigured. Do not configure arbitrary proxy destinations from client input.
- No database migration. Service worker cache: `lirod-solarpro-v170`.

### Technical checks
- Inline JavaScript and service-worker syntax checks, targeted BFF route/configuration smoke tests, and ZIP integrity validation performed. No browser end-to-end, hosted gateway, penetration test or physical iPhone testing is claimed.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.

## Build 0.11.49 — Hosted Authentication Provider Integration Blueprint & Secure Session Lifecycle

- Added a provider-neutral OIDC Authorization Code + PKCE authentication blueprint to the hosted customer portal architecture workspace. Provider remains unselected; no vendor integration or credentials are configured.
- Added local planning fields for provider status, issuer, public client ID, API audience, exact HTTPS redirect/logout URIs, token/session lifetime targets, staff MFA policy and BFF/session strategy. Values save to `data.settings.customerPortalAuthBlueprint`.
- Added downloadable JSON and printable authentication/session blueprint. The JSON includes required token validation, session protection, refresh rotation/reuse detection, revocation, CSRF and production release gates.
- Documented the login lifecycle: state/nonce/PKCE creation, callback validation, issuer/audience/signature/time validation, active profile/tenant resolution, short-lived session issuance, idle/absolute expiry, refresh rotation and logout revocation.
- Recommended Backend-for-Frontend (BFF) with Secure, HttpOnly, SameSite cookies; no refresh tokens in localStorage; server-side authorization on every API request.
- **Security boundary:** planning only. No identity provider, login flow, callback handler, token storage, session cookie, refresh endpoint, MFA, logout/revocation service or hosted backend was implemented. No client secret or credential is stored.
- HTTPS is required by local validation for any entered issuer/redirect/logout URL. This is input hygiene, not proof of provider ownership or configuration.
- No database migration. Service worker cache: `lirod-solarpro-v169`.

## Build 0.11.46 — Customer Account & Role-Based Access Management Foundation

- Added a local customer/staff/technician account directory data model with display name, email, planned role, explicit project IDs, record status and timestamps. No passwords or authentication secrets are stored.
- Added a default least-privilege role-permission matrix for LiRod owner/admin, authorized staff, technician and customer viewer. Customer and technician records require explicit project assignments; customer defaults deny access to quotations, finance, HR/payroll, supplier/procurement, internal engineering and app settings.
- Added local invitation lifecycle records with account linkage, copied project scope, expiry date, notes and manual status tracking (draft, pending, accepted, expired or revoked). No invitation email, sign-in link or verification is sent or created.
- Added local account status controls and a periodic account-register review log. These are administrative records only and do not revoke any hosted session.
- Added a printable account/role policy brief with account, invitation and access-review registers.
- Data is stored in `data.settings.customerPortalAccounts`, `customerPortalInvitations`, `customerPortalRolePolicies` (policy version metadata) and `customerPortalAccountAccessReviews`. Existing portal export-sharing reviews remain separate and unchanged.
- **Security boundary:** client-side roles and project assignments are not security enforcement. A production backend must authenticate users and enforce role permissions plus tenant/project ownership on every API request. Static customer HTML exports remain unprotected.
- No hosted identity provider, API, database, email delivery, authentication, session management or server-side authorization was provisioned. Local records remain device/browser-specific.
- No database migration required. Service worker cache: `lirod-solarpro-v166`.

## Build 0.11.40 — Commissioning Test Review, Defect Closure & Energization Readiness Gate

- Added a commissioning evidence review panel linked to each saved commissioning record.
- Reviews the six existing technical verification outcomes and structured electrical test outcomes; missing, failed or unrecorded results remain on hold.
- Captures supervisor/reviewer identity and manual confirmation of approved drawing revision, required external permits/utility approvals, critical-defect disposition, test instrument status, and manufacturer procedures/settings.
- Saves an internal review status: `Ready for independent authorization` or `Hold — evidence incomplete`, with reviewer notes and timestamp.
- Added a printable readiness review record and included the latest review summary in the commissioning report.
- The review is an evidence-completeness aid only. It is not permission to energize, utility approval, statutory inspection, electrical safety certification, or proof of actual site conditions. Separate authorization by the responsible qualified/authorized authority remains mandatory.
- Local-only storage; no database migration.
- Service worker cache: `lirod-solarpro-v160`.

## Build 0.11.39 — Electrical Installation Test Records & Commissioning Evidence Management

- Extends the existing project-linked commissioning record with repeatable structured electrical test-result rows.
- Each row captures test / measurement name, actual measured value and unit, test method or approved reference, instrument identifier, manually selected outcome, test date, tester and notes / evidence reference.
- Includes rows in the printable commissioning verification report.
- Existing commissioning checklist, measurements, project linkage, customer acknowledgement, instrument calibration references and defect notes remain available.
- No electrical limits, acceptance thresholds, compliance decisions or pass/fail outcomes are calculated by the application.
- Only qualified and authorized personnel should perform tests using approved procedures and suitable instruments. The record is not a safety certificate, code-compliance certificate, professional approval or permission to energize.
- Records remain local to this device/browser; no cloud synchronization is added.

## Build 0.11.38 — SLD Field Verification & As-Built Discrepancy Register

- Record site verification against a specific saved SLD revision, retaining project, drawing number, revision and drawing issue-status references.
- Includes a manual field checklist for equipment make/model, equipment locations, cable routes and labels, protection-device labels, grounding/bonding points and photo evidence.
- Record drawing requirement, actual site observation, discrepancy status, corrective action/disposition, inspector and reviewer.
- Print an A4 landscape field verification and discrepancy register for project records.
- Records are stored locally on the device/browser and capped at the latest 300 entries.
- Checklist completion and discrepancy status are manual statements only. The feature does not inspect photos, verify physical installation, perform electrical tests, certify as-built accuracy, approve deviations or authorize energization.


## Build 0.11.37 — Project-Linked SLD Drawing Register & Issue Control

- Link an SLD record to an existing customer project; project name, customer and site address can be populated from saved project/customer data.
- Record a manual drawing issue status: Draft, For Review, Approved for Construction, As-Built or Superseded.
- Saved SLD revisions retain project linkage, customer/site metadata, revision, issue status, drawing identifiers and the generated SVG snapshot.
- Print a consolidated A4 landscape SLD drawing register for project document control.
- Existing SLD generation, schedules, A3/A4 drawing print and local revision history are retained.
- Issue status is a manual label only. The application does not verify signatures, professional licensure, approval, permit status, construction authorization or as-built field accuracy.
- Records remain in local browser/device storage; this build does not add cloud synchronization or multi-user document control.

# LiRod SolarPro — Build 0.11.28

## Customer Access Pack & After-Sales Service Management

Phase 4 development build. This release extends the existing Project 360° handover and acceptance workflow.

### Structured customer handover
- Existing project handover form now captures warranty certificates / document references and additional customer document references.
- Automatically snapshots serialized equipment assets linked to the selected project, including equipment name, brand/model, serial number, installation date and linked warranty provider / dates.
- Displays the project's registered serialized assets before saving the handover record.
- Printable handover report includes the captured equipment schedule and warranty/document handover references.

### Customer acceptance and signature capture
- Existing acceptance decision workflow remains: Pending customer review, Accepted with no outstanding items, Accepted with outstanding items, or Not accepted.
- Drawn customer signature pad supports touch / pointer input and stores an optional signature image with the acceptance history record.
- Printable acceptance / sign-off report includes the captured signature image when supplied.
- Punch-list, customer conditions, customer/representative name, LiRod representative and decision date remain recorded.
- Acceptance history indicates whether a drawn signature image was captured.

### Data migration and storage
- IndexedDB schema advances from version 13 to version 14 to add a dedicated `assets` object store. Existing localStorage serialized-asset records are migrated into the new store when the store is empty.
- Handover records remain in the existing `handovers` collection; acceptance history remains in `data.settings.handoverAcceptanceRecords`.
- No cloud synchronization is added. Records and signature images remain local to the browser/device and should be included in a verified encrypted backup.

### Important limitations
- A drawn signature image is not a verified electronic signature. The app does not verify identity, authority, consent, signing time independently, or legal enforceability.
- The equipment schedule includes only assets already registered and linked to the selected project. Verify serial numbers against physical nameplates and original supplier documents.
- Warranty-document delivery is recorded as manually entered filenames / references; the app does not prove the customer received or opened the underlying files.
- Customer acceptance does not certify electrical safety, code compliance, structural adequacy, utility approval or commissioning quality. Keep signed contracts, test results, permits and original manufacturer documents separately.
- Punch-list closure still requires actual corrective work and competent verification; saving an acceptance record does not close defects automatically.

### Technical checks
- Service worker cache: `lirod-solarpro-v146`.
- JavaScript syntax and ZIP integrity checks are performed for this archive. These checks are not browser end-to-end or physical-device testing.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.


### Customer access pack and after-sales intake
- Project-level standalone customer access pack includes customer-safe project overview, recorded milestone progress, registered serialized equipment, linked warranty dates, maintenance tasks, commissioning / handover status and customer document titles.
- Customer access pack deliberately excludes quotation values, invoices, payments, supplier costs, employee/private notes and internal service actions.
- Staff can record project-linked customer service requests with category, priority, customer-reported concern and contact / availability notes. Requests enter the existing service request register as Open.
- Staff can record customer feedback and an optional 1–5 rating in local project settings.
- Customer access pack is a standalone HTML / printable snapshot, manually reviewed and shared by staff. It is not a hosted, password-protected, authenticated customer portal; there is no customer login, online form submission, live synchronization or customer-side data access.
- Service requests and feedback are manually captured by staff inside the app; no external customer submission endpoint, email/SMS sending or automatic notification is included.

### Technical checks
- Service worker cache: `lirod-solarpro-v147`.
- No IndexedDB schema change is required; existing `serviceRequests` and settings storage are reused.
- JavaScript syntax and ZIP integrity checks are performed for this release.
- Browser end-to-end and physical-device testing are not claimed.


## Build 0.11.28 — Customer Communication & Service SLA Management

### Service response targets
- New service requests receive a response target based on priority: Urgent 2 hours, High 8 hours, Normal 24 hours.
- A planning resolution target is also recorded: Urgent 8 hours, High 24 hours, Normal 72 hours.
- Service register displays response deadline, whether a first response has been recorded, and whether the response target is overdue.
- First response time is captured when the first communication is logged. SLA performance is calculated against the manually recorded communication timestamp.
- These are configurable-by-code internal planning defaults, not contractual guarantees or an automatic service promise. Device clock accuracy matters; there are no background alerts or automatic pause calendars.

### Customer communication history
- Log actual Phone call, SMS, Email, In person or Other communications against a selected service request.
- Record contact date/time and a written summary.
- The first communication timestamp is saved as first response if no prior response exists.
- Service request status changes now preserve a local status history note.

### Technician service visit scheduling
- Schedule a date/time, technician and visit plan against a service request.
- Open service requests move to Scheduled when a visit is saved.
- Visit scheduling is an internal record only; staff must separately confirm the appointment with the customer.

### Printable service report
- Generate a customer service and SLA report with request details, response target, first response timestamp, resolution timestamp, communication history and scheduled visits.
- Review all information before sharing.

### Data compatibility and limitations
- No IndexedDB schema migration required. New fields are added to existing service request objects: responseTargetHours, resolutionTargetHours, responseDueAt, resolutionDueAt, firstResponseAt, resolvedAt, communications, visits and statusHistory.
- Existing service requests remain valid; their SLA deadlines are not retroactively generated.
- All records remain local to the browser/device. No email/SMS sending, automatic reminders, background notifications, calendar sync, GPS, or cloud synchronization is provided.
- SLA values are internal operational targets, not guaranteed response or repair times. Customer communication records must reflect actual contact. Electrical diagnosis and repair must be performed by appropriately qualified personnel using safe procedures.

### Technical checks
- Service worker cache: `lirod-solarpro-v148`.
- Inline JavaScript and service worker syntax checks plus ZIP integrity validation performed. Browser end-to-end and physical iPhone testing not performed.

## Build 0.11.29 — Customer Retention, Warranty Renewal & Preventive Maintenance Follow-up

### Warranty and maintenance review dashboard
- Adds an after-sales retention dashboard that reviews saved warranty end dates, showing expired dates and dates within the next 90 days.
- Highlights preventive maintenance tasks that are overdue or due within 30 days, and counts open service requests.
- Provides a printable retention and renewal review report based on local records.
- Warranty expiry is a date-based review prompt only; it does not establish coverage, claim eligibility, renewal availability or provider commitment.

### Customer follow-up tracker
- Adds project-linked follow-up records for warranty renewal inquiries, preventive maintenance reminders, post-service satisfaction checks, customer retention check-ins, warranty expiry notifications and other follow-ups.
- Optional link to an existing warranty record; records due date, assigned staff, contact method and context notes.
- Staff can record the actual follow-up outcome, mark the task completed and print an individual follow-up record.
- When a warranty follow-up is started from the dashboard, the form suggests a date 60 days before the recorded warranty end date. Staff must review and confirm the date.

### Compatibility and limitations
- No IndexedDB schema migration required; follow-up records are stored in `data.settings.customerFollowups`.
- Existing maintenance plans, warranty records, service requests, feedback and communications remain in place.
- No automatic recurring maintenance generation, background alerts, SMS/email/push sending, customer portal notification or cloud synchronization is included. Staff must review the dashboard and manually contact customers.
- Warranty dates and renewal terms must be confirmed with the manufacturer, supplier or warranty provider. Do not promise extension or coverage based on the dashboard.
- This build does not perform technical inspection, maintenance diagnosis or electrical work.

### Technical checks
- Service worker cache: `lirod-solarpro-v149`.
- Inline JavaScript and service worker syntax checks plus ZIP integrity validation performed. Browser end-to-end and physical iPhone testing not performed.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.30 — Customer Relationship Management & Loyalty Program

### Customer lifetime collections and segmentation
- Adds a customer-level view of recorded lifetime collections, project count, completed projects, quotation count, open after-sales requests, referrals and points balance.
- Recorded collections are calculated from saved payment entries matched by customer ID, quotation ID or project ID. This is not profit, recognized accounting revenue, bank reconciliation or forecast. Older records without reliable customer/quote/project links may be excluded.
- Customer segments are derived from the editable high-value collections threshold and linked project count: High-value, Repeat customer, Installed customer, or Lead / prospect. The high-value threshold defaults to PHP 100,000 and can be changed by the user.
- Adds customer search, segment filtering and a printable customer loyalty report.

### Referral tracking
- Records referring customer, referred person/company, optional linked customer record, referral date, channel/source, status and notes.
- Referral progress can be updated through Received, Contacted, Qualified, Converted, Not converted or Closed.
- A referral record does not prove a sale, customer eligibility or reward entitlement. Staff must verify conversion against actual customer, project and payment records.

### Manual loyalty points ledger
- Adds manually recorded Earn, Redeem and Adjustment transactions with date and reason / approval reference.
- Redemption is blocked when the recorded points balance is insufficient. Each transaction stores its resulting balance.
- No automatic points accrual, cash conversion, expiry, reward catalogue, tax handling or automatic referral payout is implemented. Adopt and communicate a written loyalty policy before issuing points.

### Compatibility and limitations
- No IndexedDB schema migration required; new referral and points records are stored in `data.settings.customerLoyalty`.
- Existing CRM, customer 360, sales pipeline, quotations, payments, project history and after-sales records remain in place.
- Data remains local to the browser/device. No customer-facing portal, multi-device sync, automated messaging or cloud CRM is included.

### Technical checks
- Service worker cache: `lirod-solarpro-v150`.
- Inline JavaScript and service worker syntax checks plus ZIP integrity validation performed. Browser end-to-end and physical iPhone testing not performed.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.31 — Online Philippine Catalog & PV Build Feed Updates

This build adds user-configured online JSON feed checks in the Equipment Database and PV Build Reference Library. The app can automatically check a saved feed URL when the corresponding module is opened, or the user can check manually. Results are previewed before import.

### Feed setup

1. Host a JSON file at a public HTTPS URL (for example, a raw JSON file in a Git repository or a web server).
2. The host must allow browser cross-origin requests (CORS) from the app's origin. A web page URL or ordinary supplier product page is not a JSON feed and will not work.
3. Paste the feed URL in the relevant module and save settings. Automatic checks are enabled by default; disable them if preferred.
4. Check online, review the preview, then choose Import / update. No catalog data is changed before import.

### Philippine equipment catalog JSON format

The endpoint may return an array, or an object with an `items`, `catalog`, or `products` array. Each item may contain: `name` (required), `brand`, `sku` or `model`, `category`, `price` / `cost` / `unitPrice`, `unit`, `source`, `url` / `sourceUrl`, `priceDate` / `updatedAt`, `availability`, `note` / `notes`, and `spec` / `specification`.

### PV build reference JSON format

The endpoint may return an array, or an object with a `builds` or `items` array. Each build needs `name` and a non-empty `items` array. Optional fields: `id` or `slug`, `size` / `systemSizeKw`, `array` / `pvArray`, `type` / `topology`, `priceRange`, `priceDate` / `updatedAt`, `source` / `publisher`, `url` / `sourceUrl`, and `scope` / `notes`. Each BOM line may be an array `[category, product, quantity, unit, unitPrice, notes]` or an object with `category`, `product` / `name` / `description`, `quantity` / `qty`, `unit`, `unitPrice` / `price`, and `notes` / `note`.

### Data safety and limitations

- Feed checks require internet access, a reachable HTTPS/HTTP endpoint, valid JSON and CORS permission. The app does not scrape arbitrary supplier webpages; most retail sites block browser cross-origin access or do not publish machine-readable feeds.
- A successful feed response is not proof that a supplier price, stock status, product authenticity, warranty or technical specification is correct. Check the original seller source and exact manufacturer datasheet.
- Equipment feed imports update market-reference metadata. Existing inventory on-hand quantities and manually recorded inventory costs are preserved. New inventory reference rows start with zero stock and zero recorded cost; the feed price is stored separately as a market reference.
- PV build imports add/update local reference records only. They do not alter stock, issue purchase orders, validate engineering compliance or approve a design.
- Feed content is treated as untrusted data. Review it before importing and do not use feed values as final procurement or engineering authority.
- Saved feed URLs and imported reference data are stored locally on this device. They are included in app data backups as part of settings.


## Build 0.11.32 — Supplier API Integration & Live Equipment Price Monitoring

- Supplier-specific JSON feed profiles with per-supplier on-demand checks and optional automatic checks when Equipment Database opens.
- Imported supplier observations are recorded in a local price history ledger.
- Configurable price movement alerts compare imported prices against the previous recorded observation.
- Availability changes and model/datasheet URL or revision changes create review alerts.
- Price history dashboard summarizes recorded observations over selectable 30/90/180/365-day windows.
- Existing inventory quantities and manually recorded inventory cost remain protected during market-reference imports.
- Feeds require reachable HTTP(S) JSON endpoints and browser CORS permission. A successful check only previews records; import is required to update local catalog/history.
- Supplier feed data is not independently verified; confirm exact model, datasheet, stock, VAT, freight, warranty and quotation validity before purchasing.
- Cache version: lirod-solarpro-v152.


## Build 0.11.33 — Equipment Datasheet Verification & Technical Compatibility Database

- Manufacturer datasheet reference library for PV modules, inverters, batteries and other equipment.
- Stores exact model, brand, datasheet URL, revision/date, manually transcribed ratings, verification status and notes.
- Tracks changes to model/datasheet revision and verification status in a revision history.
- Preliminary PV module-to-inverter screening: cold-corrected string Voc, STC string Vmp vs MPPT window, operating current, short-circuit current and selected MPPT count.
- Preliminary battery-to-inverter screening: nominal voltage, operating voltage range and required charge/discharge current against entered equipment limits.
- Compatibility results are screening aids, not engineering approvals. Hot-condition MPPT checks, BMS communications, complete topology, protective devices, cable sizing, environmental derating and code compliance require separate verification.
- No automatic PDF datasheet extraction or manufacturer authentication. Users must transcribe exact values and verify exact regional model/revision against the original manufacturer document.
- Cache version: lirod-solarpro-v153.


## Build 0.11.34 — Advanced PV String Design & Electrical Engineering Validation

- PV string arrangement screening for series modules, parallel strings per MPPT and number of MPPTs used.
- Cold-corrected string Voc, STC Vmp, optional hot/cold Vmp temperature-coefficient checks, input operating current, short-circuit current, MPPT count and series/parallel limits.
- DC cable voltage-drop calculator using copper/aluminium conductor resistivity, operating temperature, one-way cable length, current and cross-section; includes a calculated candidate conductor size for a selected voltage-drop target.
- PV DC protection sizing assistance with cold-corrected voltage, short-circuit current design reference and datasheet maximum series fuse rating.
- PV array, inverter and battery-bank preliminary sizing using module power, inverter AC rating, daily energy, autonomy, DoD, efficiency and battery capacity.
- Engineering check records are saved locally for later review.
- Results are preliminary engineering screens only. They do not establish code compliance or certify equipment/device selections; verify ampacity, protection coordination, environmental derating, full site conditions, manufacturer limits and applicable Philippine electrical requirements.
- Cache version: lirod-solarpro-v154.


## Build 0.11.35 — Automatic Electrical Single-Line Diagram Generator

- Project-specific conceptual SLD generator for hybrid, grid-tied, off-grid and hybrid/zero-export topologies.
- Generates PV array/string, DC combiner/protection, DC isolator, inverter, AC main protection, distribution board and load paths.
- Adds battery protection and battery bank branch for battery-based topologies.
- Adds utility meter and grid connection branch when grid connection is selected.
- Adds a conceptual CT / zero-export control signal for zero-export topology.
- Includes project/equipment labels, grounding/bonding bus and design limitation notes.
- Print / Save as PDF through the browser print dialog.
- Diagram is generated from user-entered labels and topology. It does not select device ratings, cable sizes, protection coordination, earthing conductor sizes, RCD type or grid settings.
- Conceptual SLD only; not a construction drawing or authorization to energize. Requires completion and review by the responsible qualified electrical professional.
- Cache version: lirod-solarpro-v155.


## Build 0.11.36 — Professional Electrical Drawing Export & SLD Revision Management
- Adds drawing title-block fields: project number, drawing number, revision, drawing date, designer, checker and approver.
- Adds manually entered equipment, circuit/cable and protection-device schedules.
- Adds A3/A4 landscape print-size selection for browser PDF export.
- Saves local SLD revision snapshots with revision description and supports reopening/printing a saved revision.
- Revision history is stored locally in this browser/device; it does not synchronize across devices.
- Schedule values are user-entered and are not independently validated. This remains a conceptual drawing/document-control aid, not a construction-ready or code-certified electrical design. Ratings, conductor sizing, protection coordination, earthing, utility requirements and professional sign-off must be completed and approved by the responsible qualified electrical professional.
- Service-worker cache: `lirod-solarpro-v156`. No database migration required.


## Build 0.11.41 — Customer Document Delivery & Receipt Register

- Adds a project-linked customer document delivery register, separate from the existing handover report, customer acceptance record and final handover ZIP generator.
- Records delivery date, delivery method, receiving customer/representative, relationship or authority stated, LiRod representative, and a transmission / courier reference.
- Provides a checklist of common PV handover document categories: approved/as-built SLD, equipment manuals and datasheets, warranty references, commissioning/test report, operating and safety instructions, maintenance guide, monitoring setup instructions, utility/net-metering documents and commercial project documents.
- Supports exact filenames, revisions and other document details, plus customer acknowledgement status/evidence reference and outstanding follow-up actions.
- Saves local receipt history and prints an A4-friendly customer delivery receipt with optional signature lines. Printing the draft does not save a record; use Save delivery receipt to retain it.
- Data is stored in `data.settings.customerDocumentDeliveries`; no IndexedDB schema migration is required. Records remain local to the browser/device and are not synchronized.
- The register does not send files, verify email/message/courier delivery, authenticate recipients or create a legally verified electronic signature. Preserve original signed receipts and transmission evidence separately. Tick only documents actually delivered.
- Service-worker cache: `lirod-solarpro-v161`.

### Technical checks
- Inline JavaScript syntax and service-worker syntax checks plus ZIP integrity validation are performed for this release. Browser end-to-end and physical iPhone testing are not claimed.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.42 — Customer Solar PV Information Portal Export

- Adds a project-linked customer information portal export that generates a standalone, read-only HTML file for offline browser viewing and optional printing / Save as PDF.
- Combines selected customer-facing project overview, saved owner manual, equipment warranty summary, maintenance schedule, closed service case titles/dates and owner-manual support contact.
- Excludes pricing, internal staff notes, technician assignment details, open service case descriptions and private customer contact fields by design.
- User chooses which sections to include; the generator uses only records already saved locally and linked to the selected project.
- Saves a local export history with project, filename, timestamp and included sections.
- This is a static file export, not a hosted/authenticated online portal, live monitoring dashboard, messaging system or multi-device customer account. Anyone receiving the HTML file can view its contents; review before sharing and do not include credentials or sensitive information.
- Warranty dates and service records are administrative references; verify active coverage and service commitments with the relevant provider. Owner instructions must be reviewed against actual installed equipment and approved site procedures.
- Service-worker cache: `lirod-solarpro-v162`. No database schema migration required.

### Technical checks
- Inline JavaScript syntax and service-worker syntax checks plus ZIP integrity validation are performed for this release. Browser end-to-end and physical iPhone testing are not claimed.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.43 — Customer Portal Version Control & Notice Generator

- Customer portal HTML exports now receive sequential per-project revision numbers and retain the preceding revision reference in the local export register.
- Portal export history can be filtered to the selected project and shows revision, generated timestamp, filename and included sections.
- Added a project-linked customer notice draft tool with notice type, issue date, title, message and preparer.
- Saved notices remain local drafts; a print/Save PDF preview is available for review and manual delivery.
- Existing static customer portal export, project content selection and privacy warnings are retained.
- Service worker cache: `lirod-solarpro-v163`.
- Limitation: revision records do not modify previously delivered HTML files, remotely notify customers, authenticate recipients or prove delivery. Notice drafts are not sent automatically.


## Build 0.11.44 — Customer Portal Privacy Review, Sharing Register & Export Controls

- Adds a mandatory pre-export review gate requiring an intended recipient, sharing purpose, reviewing staff member, authority/basis reference, and two explicit confirmations: selected sections have been reviewed for data minimization and the intended recipient/basis has been checked.
- Adds a project-filtered local sharing review register recording recipient, purpose, reviewer, authority/basis reference, export filename, revision, included sections and review timestamp.
- New portal exports automatically mark earlier local revisions for the same project as superseded and mark the newly generated revision as current. The revision history now displays the current/superseded state.
- Privacy notice explicitly explains that exported HTML files are not password protected, authenticated, encrypted or remotely revocable. Anyone holding a copy may view or forward it.
- These are procedural checks and a local audit trail only. They do not technically authenticate a recipient, establish legal compliance, encrypt a file, control onward sharing, prove delivery or revoke copies already downloaded. Revoke access to a shared copy through the actual delivery channel where possible, and contact recipients when a revision is superseded.
- Data is stored locally in `data.settings.customerPortalAccessReviews`; no IndexedDB schema migration is required. Records do not synchronize across devices.
- Service-worker cache: `lirod-solarpro-v164`.

### Technical checks
- Both inline JavaScript blocks and `sw.js` pass `node --check`.
- Smoke test verifies export is blocked until required review fields and confirmations are complete, then verifies export logging and automatic superseding of the prior revision.
- ZIP integrity check performed after packaging. Browser end-to-end and physical iPhone testing are not claimed.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.45 — Hosted Customer Portal Architecture & Secure Account Planning

- Adds a local architecture planning workspace for the future hosted customer portal. Captures backend direction, identity approach, customer account model, data storage direction, planned user roles and security requirements.
- Defines a provider-neutral target pattern: PWA client, authenticated backend API, managed OIDC/OAuth 2.0 identity, server-side role/project authorization, tenant isolation, short-lived sessions, staff MFA, audit logs, encrypted transport/storage, rate limiting and tested backups.
- Adds a printable architecture brief with roles, security checklist, implementation sequence and open decisions.
- Architecture plan is saved locally in `data.settings.customerPortalArchitecture`; no schema migration required.
- **Not a hosted portal implementation:** no customer accounts, login, API, backend database, encryption, authorization enforcement, remote revocation or deployment is created. Existing standalone HTML exports remain static and unprotected. Do not place credentials, API secrets or inverter login information in the client.
- Recommended next engineering step after architecture approval: select hosting/identity/database providers, implement backend and threat model, then independently test authorization and tenant isolation before customer launch.
- Service-worker cache: `lirod-solarpro-v165`.

### Technical checks
- Inline JavaScript and service-worker syntax checks plus ZIP integrity validation are required for this release. Browser end-to-end, hosted security testing and physical iPhone testing are not claimed.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.47 — Hosted Backend API Contract & Customer Project Data Access Layer

- Adds a provider-neutral OpenAPI 3.1 contract for the future customer portal, including identity context, authorized project listing, project portal data, customer-visible document listing/download, owner/admin account management, invitations, project memberships and audit-event queries.
- Defines core account, invitation, membership, project, document and audit data shapes; OIDC/OAuth 2.0 bearer-token validation; default-deny authorization; tenant scoping; explicit project membership checks; and customer/technician restrictions.
- Adds an in-app API route catalog, server-side authorization sequence, printable contract and downloadable OpenAPI JSON specification.
- API base URL remains unset. The PWA makes no API requests and stores no tokens or backend secrets. No backend, identity provider, database, invitation delivery, document storage or live authorization is deployed.
- The OpenAPI contract is a starting interface specification and must be reviewed and adapted to the selected provider, database schema, privacy obligations and threat model before implementation.
- Service-worker cache: `lirod-solarpro-v167`.

### Technical checks
- Inline JavaScript and service-worker syntax checks, targeted OpenAPI structure and route smoke tests, and ZIP integrity validation performed. No browser end-to-end, hosted API, security penetration or physical iPhone testing is claimed.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.48 — Hosted Database Schema, Tenant Isolation & Row-Level Security Design

- Adds a provider-adaptable PostgreSQL reference schema for `tenants`, `profiles`, `projects`, `project_memberships`, `project_documents` and `audit_events`, including tenant/project foreign keys and lookup indexes.
- Adds reference row-level security policies for self-profile visibility, tenant-scoped project reads, explicit active project membership, customer-visible document reads and tenant self-read. Customer/technician clients are not granted direct audit access or privileged mutations.
- Adds SQL download and printable database design actions in the customer portal architecture workspace.
- The SQL uses a managed-auth `auth.uid()` adapter pattern and must be adapted to the selected provider. It is a design artifact only: it has not been applied, migrated, integration-tested or independently security-reviewed. Validate grants, RLS bypass behavior, function ownership/search paths, auth mapping, storage access, audit immutability, backup/restore and negative authorization tests before production.
- No live database, hosted API, identity provider, data migration or production security control is provisioned. Existing local app data is unchanged.
- Service-worker cache: `lirod-solarpro-v168`.

### Technical checks
- Inline JavaScript and service-worker syntax checks, targeted SQL/schema and UI smoke checks, and ZIP integrity validation performed. No hosted database integration, penetration test, browser end-to-end or physical iPhone test is claimed.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.49 — Authentication Provider Integration Blueprint & Secure Session Lifecycle

- Adds provider-neutral OIDC Authorization Code + PKCE configuration planning, including issuer, public client ID, audience, HTTPS redirect/logout URIs, staff MFA policy and session lifetime targets.
- Documents state/nonce/PKCE validation, server-side token claim validation, short-lived application sessions, refresh-token rotation/reuse detection, session expiry and revocation.
- Recommends a BFF with Secure, HttpOnly, SameSite cookies and no refresh tokens in browser localStorage.
- No identity provider is selected or connected; no login, MFA, token issuance, session cookie, refresh rotation or revocation is implemented.
- Service-worker cache: `lirod-solarpro-v169`.

## Build 0.11.50 — BFF Gateway Architecture & Secure API Proxy Contract

- Adds a same-origin Backend-for-Frontend reference contract with browser-facing routes for session bootstrap, OIDC login/callback/logout, authorized project and portal reads, document listing and scoped service requests.
- Defines host-only `__Host-lirod_session` cookie attributes, session-bound CSRF protection, strict Origin validation, fixed upstream destinations, untrusted-header stripping, tenant/project authorization, rate limits and request-size controls.
- Adds local BFF deployment planning, route catalog, downloadable JSON contract and printable gateway brief.
- No BFF server, proxy, cookie, authentication flow, CSRF enforcement, rate limiting or upstream API is deployed.
- Service-worker cache: `lirod-solarpro-v170`.

## Build 0.11.51 — Backend Deployment Blueprint, Environment Configuration & Secrets Management

- Adds provider-neutral hosting/runtime/environment planning for the future customer portal backend and BFF.
- Adds an environment-variable catalog distinguishing public configuration from secrets, including database, OIDC client, session signing, token encryption, audit integrity and private storage credentials.
- Adds a secret inventory checklist that stores only secret names and local planning status. The app never requests or stores secret values.
- Adds deployment ownership, region, secret-manager choice, rotation target, backup/recovery ownership, deployment sequence, downloadable JSON plan and printable deployment brief.
- Explicitly warns that checklist status is not provider verification. No hosting resources, credentials, secrets, database, identity provider or deployment are created.
- Existing local app data remains unchanged; no database schema migration required.
- Service-worker cache: `lirod-solarpro-v171`.

### Technical checks
- JavaScript syntax validation for all inline scripts and service worker.
- Targeted smoke tests for deployment plan defaults, local persistence, secret-name inventory, secret-value exclusion and export/print contract content.
- ZIP integrity validation after packaging. No hosted deployment, provider-side secret verification, browser end-to-end, security penetration or physical iPhone testing is claimed.

## Phase control
This is continued Phase 4 development. Phase 5 testing/QA and Phase 6 deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.52 — Hosting Provider Decision Matrix & Infrastructure Provisioning Runbook

- Adds an evidence-based weighted comparison matrix for five provider patterns: Supabase managed platform, AWS managed services, Microsoft Azure managed services, Firebase/Google Cloud, and managed application platform plus managed PostgreSQL.
- Criteria include security/identity, tenant isolation/RLS, relational data, backup/restore, region suitability, total cost, operations, integration, portability and support/skills. Scores are blank until manually assessed; no provider receives an invented score or automatic endorsement.
- Adds local provider selection, reviewer/date, due-diligence checklist, evidence notes, weighted score summary, JSON export and printable decision matrix.
- Adds an ordered infrastructure provisioning runbook covering environment isolation, region/legal review, database/identity/storage/runtime, network/TLS, least-privilege database roles, secret vault, backup/restore, monitoring and independent pre-launch security checks.
- Provider availability, current pricing, SLA, certifications, data residency and legal terms are not verified by this comparison. No provider has been selected, contracted or provisioned.
- No database migration; existing local data retained. Service-worker cache: `lirod-solarpro-v172`.

### Technical checks
- JavaScript syntax validation for all inline scripts and service worker.
- Targeted smoke tests for provider matrix rendering, weighted scoring, local persistence, checklist state and JSON/print content.
- ZIP integrity validation. No hosted provisioning, browser end-to-end, security penetration or physical iPhone testing is claimed.

## Phase control
This is continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.53 — Provider Selection Approval Workflow & Infrastructure Cost Estimator

- Adds an explicit provider decision lifecycle: Draft, Under Review, Recommended, Approved by CEO, Rejected and Superseded. Saving never auto-approves. The Approved by CEO state is blocked unless a provider, approver name/role, approval date and all provider due-diligence checklist items are recorded.
- Records selected provider pattern and services, region, reviewer/date, approval identity/date, evidence references, risks/mitigations and rationale. These are local planning records; credentials and secret values are not requested.
- Adds a manual monthly cost estimator for compute, database, storage, bandwidth/egress, authentication, backups, logs/monitoring, support, domain/DNS and other recurring fees/taxes. Uses user-entered quote amounts, currency, quote-validity date and contingency; calculates monthly subtotal, contingency, estimated monthly total and annualized total.
- Flags missing quote categories and provides JSON export and printable approval/cost briefs. No live vendor pricing or automatic provider ranking is used. One-time setup fees, tax treatment and usage assumptions require separate review.
- Saves locally in `data.settings.customerPortalProviderApproval` and `data.settings.customerPortalInfrastructureCostEstimate`; no database migration.
- No provider account, cloud resource, database, identity provider, credential, secret, deployment or infrastructure was created.
- Service-worker cache: `lirod-solarpro-v173`.

### Technical checks

- JavaScript syntax validation for inline scripts and service worker.
- Targeted smoke tests for monthly/annual arithmetic, contingency, missing quote flags, explicit approval gating, and export payloads.
- ZIP integrity validation. No browser end-to-end, hosted security, provider-side provisioning or physical iPhone testing is claimed.

## Phase control

This is continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.56 — Backend API Data Validation, Error Handling & Mock Integration Fixtures

- Adds a local deterministic fixture workbench for service requests, invitations, project memberships, bounded pagination and tenant-authority rejection. Fixture payloads are synthetic; no customer data is loaded.
- Adds bounded field validation examples: required text, maximum lengths, allowed request types/roles, UUID-shaped profile identifiers, email shape and pagination ranges. Rejects unexpected fields including caller-supplied tenant and role authority.
- Adds a safe API error response contract for validation, unauthenticated, forbidden, not found, conflict, oversized payload, rate limit and internal error cases. Client messages are generic and use an opaque request ID; sensitive server diagnostics must remain redacted and server-side.
- Adds local fixture execution, pass/fail summary, saved mock report and downloadable JSON fixture/report packs. The workbench makes no network requests and does not connect to a backend.
- These are contract examples and deterministic local checks only. They do not prove server-side enforcement, OIDC validation, RLS behavior, database correctness, tenant isolation or production security.
- No API server, database, identity provider, customer data migration, credentials, secrets or deployment was created. Existing local data remains unchanged. Service-worker cache: `lirod-solarpro-v176`.

### Technical checks

- JavaScript syntax validation for inline scripts and service worker.
- Targeted smoke tests for fixture pass/fail expectations, rejection of client tenant/role authority, bounded pagination, safe error mappings and export presence.
- ZIP integrity validation. No browser end-to-end, live API/database integration, security penetration or physical iPhone testing is claimed.

### Phase control

This is continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.57 — Backend Authentication Middleware & Server-Side Authorization Blueprint

- Adds a server-side authentication and authorization pipeline blueprint: verified session/OIDC adapter, trusted profile/tenant resolution, default-deny permission check, exact project membership, technician assignment, resource visibility, transaction-scoped writes and redacted audit events.
- Documents illustrative role boundaries for customer, technician, staff, owner and admin. Customer access is limited to assigned project portal data, customer-visible documents and service requests; technicians require assignment for work-order access; staff are restricted from finance and tenant administration; privileged roles remain tenant-scoped.
- Adds 12 synthetic local authorization fixtures covering anonymous requests, customer own/cross-project access, admin escalation, technician assignment, staff finance denial, tenant mismatch, inactive membership and document visibility. Results are saved locally and exportable as JSON.
- Adds a downloadable TypeScript/Express middleware template that fails closed unless a real OIDC/session verifier and database-backed identity/membership adapters are supplied. It deliberately does not decode or trust unverified JWT claims.
- Simulation and middleware template are implementation guidance only. No identity provider, session, backend server, database authorization, RLS policy, customer account or deployment was created. Client-side roles are not security controls.
- Existing local PWA records remain unchanged. Service-worker cache: `lirod-solarpro-v177`.

### Technical checks

- JavaScript syntax validation for both inline scripts and service worker.
- Targeted smoke tests for all 12 policy fixtures, cross-tenant denial, inactive membership denial, technician assignment and restricted-role denial.
- Downloadable middleware template presence and ZIP integrity validation. No browser end-to-end, live identity/database integration, penetration test or physical iPhone testing is claimed.

### Phase control

This is continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.61 — Customer Document Approval, Digital Acknowledgement & Access Audit Dashboard

- Adds an internal review register for exact document/project/version references, reviewer name and role, date, decision (Pending, Approved, Changes Requested, Rejected), reference and notes.
- Review records require the exact version to exist in the document version register. The latest decision for that exact version controls acknowledgement eligibility.
- Adds customer receipt acknowledgement requiring the latest review decision to be Approved for the exact version, the version to remain current, customer profile reference, display name, method, date, statement and explicit confirmation.
- Acknowledgements link to the approval record and exact version, and are explicitly marked `legalSignature: false`. Receipt evidence only; not a cryptographic signature, proof of identity, acceptance of contract terms or legally verified e-signature.
- Adds combined local audit dashboard with event filters, summary counts, JSON export and printable audit brief.
- Stores data in `data.settings.customerPortalDocumentApprovalAudit`. Existing local data preserved.
- No email, customer notification, document delivery, e-signature provider, identity provider, hosted audit service, storage provider or remote permission change. Local logs are not tamper-evident.
- Production requires authenticated actors, server-side role/project enforcement, immutable server-side audit events, exact document content hashes and a legally appropriate e-signature workflow where needed.
- Service-worker cache: `lirod-solarpro-v181`.

### Technical checks
- Inline JavaScript and service-worker syntax validation.
- Targeted checks for registered-version requirement, latest-approval gate, current-version gate, explicit acknowledgement confirmation, audit filters and export structure.
- ZIP integrity validation. No browser end-to-end, live e-signature, customer notification, hosted access enforcement, database execution, legal review or physical iPhone testing is claimed.

### Phase control
Continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.62 — Customer Portal Notification Center, Document Delivery Tracking & Automated Reminder Rules

- Adds a local notification center for quotation follow-up, installation schedule, document availability, warranty expiry, maintenance due, service case updates and customer acknowledgement reminders. Includes editable message templates and recipient/project references.
- Adds document delivery tracking against recipient profile, project, exact document/version, channel, planned time, status, provider reference and delivery evidence. Statuses distinguish Draft, Planned — local queue only, Delivered — externally confirmed, Failed and Cancelled.
- Delivered status can only be recorded with an external confirmation reference and explicit user confirmation. The app does not independently verify provider delivery.
- Adds configurable reminder rules with due date, lead days, repeat interval, maximum attempts, recipient, channel and Asia/Manila quiet hours. Due reminders are generated only by a manual user action while the app is open; the generator respects quiet hours, retry intervals and attempt limits.
- Adds filters, local summary, JSON export and printable delivery/reminder report. Stores data in `data.settings.customerPortalNotificationCenter`; existing project/customer records remain unchanged.
- No email, SMS, WhatsApp, push notification, provider integration, background scheduler, automatic retry, hosted service, customer account, identity verification or cloud delivery was implemented. Planned records are not sent messages.
- Local records are editable and not tamper-evident. Message content should avoid sensitive personal or financial information. Production requires authenticated recipients, server-side authorization, consent/preferences and opt-out handling, provider webhook verification, rate limits, delivery audit and applicable privacy/legal review.
- Service-worker cache: `lirod-solarpro-v182`.

### Technical checks

- JavaScript syntax validation for both inline script blocks and service worker.
- Targeted checks for status semantics, external confirmation reference, reminder trigger/lead-time logic, Asia/Manila quiet-hour guard, retry interval, max attempts, export payload and UI integration.
- ZIP integrity validation. No browser end-to-end, live provider delivery, background scheduling, hosted security, database execution or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.63 — Customer Consent, Communication Preferences, Opt-Out Management & Privacy Request Register

- Adds a local communication preference register by customer profile, channel and purpose/category. Records explicit opt-in, opt-out/withdrawal or unknown/no preference, recorded date, source/method and a minimal evidence reference. Unknown or missing records are never treated as consent.
- Adds opt-out suppression: the latest matching opt-out/withdrawal blocks creation of matching local notification records and suppresses reminder generation for matching profile/channel/purpose. This is a client-side workflow guard only, not a provider-side suppression list or hosted authorization control.
- Adds a privacy-related request register for access, correction, deletion review, restriction, objection, consent withdrawal and other inquiries, with staff-entered status, owner, reference and minimal notes. Status changes do not perform or verify fulfilment.
- Adds summary dashboard, JSON export and printable report. Stores records in `data.settings.customerPortalPrivacyPreferences`; existing customer and project records are not modified.
- No legal-basis determination, identity verification, external preference synchronization, messaging, data access export, correction, deletion, restriction, regulatory filing or request fulfilment is implemented. Do not treat this register as proof of compliance or as a substitute for a documented privacy program.
- Minimize recorded personal data. Do not store identity documents, passwords, sensitive personal information or detailed attachments in this local register. Local records remain editable and are not tamper-evident.
- Service-worker cache: `lirod-solarpro-v183`.

### Technical checks

- JavaScript syntax validation for both inline script blocks and service worker.
- Targeted checks for preference persistence, latest-record precedence, channel/purpose matching, opt-out suppression on notification creation and reminder generation, unknown-preference handling, request status allow-list and JSON/print exports.
- ZIP integrity validation. No browser end-to-end, legal review, hosted preference enforcement, identity verification or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.


## Build 0.11.68 — Cybersecurity Risk Register, Security Controls & Vulnerability Management

- Adds a local cybersecurity risk register with asset, threat, weakness, likelihood, impact, inherent score, mitigation owner, target date, residual score and treatment status.
- Risk formula: likelihood × impact (1–5 each); bands are 1–4 Low, 5–9 Moderate, 10–16 High and 17–25 Critical. Scores are internal prioritization aids only.
- Adds a security control applicability/review library covering access control, MFA, least privilege, backups, encryption, patching, endpoint protection, secure development, incident response, supplier access, physical security and logging. Implemented status requires an evidence reference; the app does not inspect evidence.
- Adds a vulnerability register with affected asset, finding reference, optional CVE, severity, discovery source/date, remediation owner, due date, status and verification evidence reference. Remediated — verified requires an evidence reference. No scan or CVE lookup is performed.
- Adds risk exception/acceptance records with approver, rationale, decision date and expiry/review date; dashboard counts overdue treatment, unverified controls, open/overdue vulnerabilities and expired temporary exceptions.
- Adds JSON export and printable report. Data is stored in `data.settings.cybersecurityRiskControls`; previous records are preserved.
- No technical controls are configured or enforced. No vulnerability scanning, penetration testing, patching, monitoring, alerting, external advisory feed, compliance certification or cloud sync is implemented. Local records are editable and not tamper-evident.
- Service-worker cache: `lirod-solarpro-v188`.

### Technical checks

- JavaScript syntax validation for both inline script blocks and service worker.
- Targeted static assertions for risk formula and bands, due/overdue logic, control evidence requirement, vulnerability verification evidence requirement, exception expiry, separate settings key and JSON/print export.
- ZIP integrity validation. No browser end-to-end, live security scan, penetration test, hosted security verification or physical iPhone testing is claimed.

### Phase control

Continued Phase 4 development. Phase 5 Testing/QA and Phase 6 Deployment remain unauthorized unless the CEO explicitly approves them.


## Phase 5 — Testing & Quality Assurance (QA Patch 1)

### QA results completed
- JavaScript syntax checks: both inline scripts and service worker passed Node.js syntax validation.
- Static HTML parse: passed; no duplicate statically declared element IDs found.
- PWA manifest: valid JSON; standalone display configured; both referenced icon assets exist.
- Targeted employee-development tests: 13 checks passed, including employee-directory linkage, performance review creation and score averaging, invalid review-period rejection, skills assessment creation, training record creation, invalid calendar-date rejection, credential expiry categories, JSON export invocation and printable report generation.
- Local-record logic tests passed in an isolated JavaScript test harness.
- Defect found and corrected: the original date validator relied on `Date.parse`, which can normalize impossible dates (for example, 31 February) instead of rejecting them. QA Patch 1 now validates the year/month/day components against a UTC calendar date.
- Cache version incremented to `lirod-solarpro-v195` so the updated app shell can be distinguished from the previous cache.

### QA limitations / outstanding tests
- Full browser end-to-end test execution was blocked in the test environment by browser execution restrictions; no successful real-browser session is claimed.
- No physical iPhone Safari / Add to Home Screen test has been completed.
- No multi-device offline/online transition, IndexedDB recovery, backup/restore, long-session, accessibility or production security penetration test is claimed.
- No formal electrical engineering certification, Philippine labor/payroll legal review, or third-party credential verification is included.

### Phase gate
Phase 5 has begun under CEO authorization. This QA candidate is not a production release. Resolve outstanding device/browser tests and any resulting defects before considering Phase 5 complete. Phase 6 deployment remains unauthorized and must not begin without separate explicit CEO approval.
