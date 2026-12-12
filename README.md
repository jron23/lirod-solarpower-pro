LiRod SolarPro Development Build 0.11.00

Build 0.11.00 hardens document exports. Export failures now surface the actual JavaScript error in the console and an actionable alert instead of failing silently. The internal ZIP writer now emits UTF-8 flagged entries, validates entry names and classic ZIP size limits, and checks final package size; Excel workbook package parts are emitted through this verified ZIP path. iPhone/iPad file exports use the native Share sheet when supported and explain the Share → Save to Files workflow when needed. Word export retains structured table rows, uses autofit table layout, repeats table headers and prevents row splitting across pages. PDF printing uses compact print margins and spacing, removes forced cover-page height, and supports intentional page-break classes. No IndexedDB schema migration. Service worker cache v120.

LiRod SolarPro Development Build 0.10.87

Build 0.10.87 adds the PV Preventive Maintenance Scheduler. Create project-linked maintenance visits, assign technicians, select a routine visual inspection / annual system service review / customer monitoring follow-up checklist, set a due date and repeat-frequency label, and track overdue or upcoming visits. The dashboard summarizes open, overdue, due-within-30-days and completed tasks. Customer reminder drafts can be generated for manual review and sending; no SMS, email, push or background notification is sent. Frequency is recorded as a planning label; the app does not automatically create future recurring tasks. Checklist prompts are administrative aids only and must be adapted to manufacturer requirements, site conditions, risk assessment and qualified-personnel procedures. Existing maintenance task store is reused; no IndexedDB schema migration. Service worker cache v106.

LiRod SolarPro Development Build 0.10.85

Build 0.10.85 adds the Project Final Handover Package Generator. Select a project to compile an administrative ZIP package containing a README, project/customer record summary, commissioning records, handover records, customer acceptance records, completion review, linked generated project report snapshots, a document manifest, and uploaded customer/project document attachments whose binary files are still available in local IndexedDB. External URLs and missing attachments are listed as not embedded; the app does not fetch external files. Package generation history is recorded locally in settings. The package is not a professional certificate, verified electronic signature, engineering approval or utility permission. No IndexedDB schema migration; service worker cache v104.

LiRod SolarPro Development Build 0.10.84

Build 0.10.84 adds a Project Completion & Handover Gate. The new module evaluates linked project records for commissioning verification (six recorded outcomes must be Pass or N/A), unresolved installation corrective actions, linked project document attachments, and customer handover acceptance with no outstanding items. It also provides a final manual review checklist for installation safety, document review, customer operating/safety orientation, warranty/maintenance guidance and site housekeeping. The reviewer and evidence notes are saved locally in existing app settings; no IndexedDB schema migration is required. The app reports Blocked, Pending Review or Ready for Completion. It never changes project status automatically: after a Ready for Completion review is saved, the user must separately confirm the project status change. A printable completion report is available. This is an internal administrative control only, not an electrical safety certificate, engineering approval, structural assessment, utility permission, legal acceptance or verified electronic signature. The gate relies on manually entered records and reviewer confirmation. Service worker cache v103.

LiRod SolarPro Development Build 0.10.69

Build 0.10.69 expands the Philippine Market Equipment Catalog with additional balance-of-system accessories and mounting/cable-management items. Added entries include DIN rail and end stops, saddle clamps, cable ties, crimp terminals, silicone sealant, PVC wire duct/couplers, rail grounding clips, grounding rods, additional rail splice/mid/end/L-foot references, cable trays, enclosures, flexible/liquid-tight hose, tile-roof hooks, standing-seam clamps and water-drain clips. Price fields are populated only where a public seller listing displayed a price; RFQ/no-price entries remain blank. Each imported item retains seller/source URL, price basis, availability and compatibility caveats. Catalog import remains duplicate-safe and initializes stock to zero; it does not reserve stock or imply engineering compatibility. No IndexedDB schema migration; service worker cache v88.

LiRod SolarPro Development Build 0.10.64

Build 0.10.64 adds an automatic Good / Better / Best package builder to the Solar Proposal Generator. It chooses inventory records within exact equipment categories by recorded unit cost, generates three preliminary equipment BOMs, shows brand/model, description, quantity, unit cost, line total, stock and source link, and fills the package comparison fields. Estimated package price includes the entered equipment markup, labor and transport allowances. Missing inventory categories and stock shortfalls are displayed. Price tiers are cost-ranked only, not quality certifications. BOM quantities are planning estimates and require site/design verification. No IndexedDB schema migration; service worker cache v82.

LiRod SolarPro Development Build 0.10.61

Build 0.10.61 adds the Step-by-Step PV Installation Guide & Installer Checklist. It includes nine field workflow stages: pre-installation planning, site survey/receiving, safety/isolation, mounting, PV module placement, DC/inverter/battery installation, AC/grid interface, inspection/testing/commissioning hold point, and customer handover. Checklists can be saved per project (or as general training progress) in existing local settings and printed/saved as PDF through the document preview. No IndexedDB schema migration; service worker cache updated to v79. This is a field-record aid, not an engineering design, safety certification, permit or energization authorization. Work and commissioning require qualified/authorized personnel, approved drawings, manufacturer instructions and applicable requirements.

LiRod SolarPro Development Build 0.10.43

Build 0.10.43 adds the Customer Relationship Dashboard, consolidating customer sales stage, quotations, recorded payments, projects, invoices, follow-ups, sales activity and customer document history. It uses existing local records and does not add a database store.

LiRod SolarPro Development Build 0.10.42

Build 0.10.42 adds a Sales Activity Log for customer interactions and follow-up history. Records are stored locally in app settings and included in normal app data backup.

# LiRod SolarPro – Development Build 0.10.11

Phase 4 development build containing Milestones 1–3. This is an incremental update of the existing HTML/CSS/JavaScript offline-first PWA.

## Included milestones

### Milestone 1 – Core business database
- IndexedDB database `LiRodSolarProDB` with customers, projects, quotations, equipment, suppliers, employees, settings and engineering design records.
- Customer-linked project records, supplier directory, employee/technician directory and equipment catalog.
- Local JSON backup export; localStorage fallback retained.
- Database schema upgraded to version 2 to add engineering design storage while preserving existing stores.

### Milestone 2 – Sales and quotation workflow
- Customer and optional project association.
- Multiple itemized lines: Equipment, Labor, Transportation, Service and Other.
- Editable equipment markup (default 20%) applied only to equipment lines.
- Discount, quotation date, validity, payment terms, scope and exclusions.
- Saved quotation history with generated reference numbers.
- Printable quotation preview; browser Print → Save as PDF.
- Tax is not calculated automatically.

### Milestone 3 – Engineering suite foundation
- PV string screen using module Voc/Vmp/Isc, series/parallel configuration, minimum design temperature, Voc temperature coefficient and inverter voltage/current limits.
- Cold-corrected Voc estimate using 25°C reference and supplied coefficient magnitude.
- Conceptual single-line block diagram showing PV strings, DC protection stage, inverter and AC distribution.
- Roof layout calculator with roof dimensions, setbacks, panel dimensions, spacing and portrait/landscape selection.
- 2D top-view panel grid and isometric-style visual preview.
- Roof design records saved locally in IndexedDB.

## Important engineering limitations
The PV checker is a preliminary screening tool only. It does not fully model module tolerance, bifacial gain, irradiance-dependent current, inverter-specific MPPT channel architecture, battery compatibility, cable ampacity, voltage-drop limits, short-circuit protection, breaker/fuse selection, SPD coordination, grounding/bonding, AC design or Philippine code compliance. The conceptual SLD is not a construction drawing. The roof tool is geometric only and is not a structural, wind-load, attachment or shading assessment. A qualified professional must review and approve all final designs.

## Existing build and data
Update the existing app by backing up records, extracting this folder, and replacing the previous app files on the same HTTPS host. The IndexedDB database name and existing object stores are retained; the schema version is upgraded to 2. Service-worker cache name is bumped to v4.

## Usage
1. Open `index.html` through your HTTPS-hosted PWA.
2. Add customer and project records before preparing a customer quotation.
3. Use Quotation Generator to save and print a preliminary quotation.
4. Use PV String & SLD Designer to screen string voltage/current values against the inverter data you enter.
5. Use Advanced Roof & Panel Designer for a geometric panel arrangement.
6. Export a JSON backup regularly. Records are local to the browser/device; cloud sync and multi-user access are not included.

## Authorization status
Phase 4 Milestones 1–3 development is included in this package. This package has **not** completed formal Phase 5 QA, and Phase 6 deployment is not performed or authorized.


## Build 0.5.0 — Engineering expansion (Milestone 3)
- Added preliminary battery autonomy / nominal capacity estimator.
- Added two-conductor DC cable voltage-drop screening with user-entered verified ampacity and project drop limit.
- Added protection-device datasheet/fault-current record review; it does not select devices.
- Expanded conceptual hybrid-system topology to show battery, DC protection, AC protection, grid input, distribution and grounding/bonding.
- These tools are preliminary screening aids only. They do not replace a complete design, code review, manufacturer instructions, or approval by a qualified electrical professional.
- No formal QA or deployment is included in this build.


## Build 0.6.0 – Phase 4 Milestone 4: Inventory & Procurement

Added an offline-first inventory and procurement module:
- Item catalogue with SKU/model, category, unit, supplier, purchase cost, opening stock, reorder threshold and storage location.
- Stock-in and stock-out movements, with optional project allocation and movement history.
- Purchase orders linked to suppliers and inventory items.
- Explicit receipt confirmation; stock is not increased until a purchase order is marked received.
- Low-stock threshold warnings.
- IndexedDB schema upgraded to version 3; existing database stores are retained and new stores are added.

Operational notes:
- Keep regular JSON backups.
- Verify physical stock and supplier documents before recording receipts.
- Serial/batch fields are notes only in this build; individual serialized asset tracking is not yet enforced.
- This is a development build and has not undergone formal Phase 5 QA.


## Build 0.7.0 – Phase 4 Milestone 5: Installation Operations

Added:
- Project-linked installation work orders with work order numbers, site address, schedule, scope and technician assignments.
- Installation safety checklist with ten pre-start / site safety confirmations.
- Progress updates with status, notes and up to five compressed site photos per update.
- Project status updates when work is marked in progress or completed.
- Commissioning records for inverter identification, PV readings, insulation resistance, grounding/bonding, battery/BMS, AC/protection and functional test notes.
- Customer handover acknowledgement field and outstanding defects / limitations.
- IndexedDB schema upgraded to version 4; new stores: workOrders, installationLogs and commissioningRecords.

Operational limitations:
- Photo attachments are compressed and stored locally; keep regular backups and avoid excessive photo uploads.
- Employee assignments are references to the existing employee directory; role/qualification verification is not automated.
- Customer acceptance is a typed acknowledgement field, not a legally verified electronic signature.
- Commissioning entries are manual records; no electrical test instrument integration or automatic code compliance is provided.
- This build has not undergone formal Phase 5 QA.


## Build 0.8.0 – Phase 4 Milestone 6: After-Sales & Monitoring

Added:
- Manual solar monitoring readings linked to projects: PV energy, total energy, SOC, grid import/export, load, inverter status and source.
- A summary of the latest saved PV energy readings; these are manual entries, not a live API feed.
- Equipment warranty register with project, serial/model, provider, start/end dates and terms.
- Preventive maintenance schedule with due date, assigned technician, frequency and completion notes.
- Customer service request register with category, priority, status, technician assignment and action history fields.
- IndexedDB schema upgraded to version 5; new stores: monitoringReadings, warranties, maintenanceTasks and serviceRequests.

Operational limitations:
- No manufacturer cloud API, inverter gateway, automatic telemetry or push notifications are connected.
- Monitoring readings must be entered from real inverter/meter sources; do not use estimates as actual readings.
- Warranty documents must be retained separately; this module stores descriptive records only.
- Maintenance scheduling is in-app only; no background reminder delivery is implemented.
- This build has not undergone formal Phase 5 QA.


## Build 0.9.0 – Phase 4 Milestone 7: Integration & Handover

Added a Project 360° integration view summarizing records already linked to a selected project:
- Customer, quotations and available quoted totals.
- Engineering design records, purchase orders and project-allocated stock movements.
- Installation work orders, commissioning, handover, monitoring, warranty, maintenance and service records.
- Recent activity timeline from linked records.

Added a customer handover register with project, date, customer / representative, documents delivered, operating and safety instruction notes, outstanding defects / limitations, and typed acknowledgement. Handover records are stored in a new `handovers` IndexedDB object store. Database schema upgraded to version 6 while retaining prior stores.

Limitations:
- Records are included only when their existing project ID matches; the dashboard does not guess or silently create links.
- Quotation amounts are not evidence of collected payments, supplier payments, actual project costs or profit. A cashbook / project cost ledger is not included.
- Engineering records without a project ID do not appear in a project's summary.
- Typed handover acknowledgement is not a verified electronic signature.
- Monitoring remains manual entry only; no manufacturer API, live telemetry, alarms or background notifications are included.
- This build has not undergone formal Phase 5 QA. Phase 6 deployment has not been performed or authorized.


## Build 0.9.1 – Inventory-linked quotation Bill of Materials

- Inventory records now support a brand / manufacturer field.
- Quotation generator includes a BOM selector populated from the inventory catalogue.
- Selecting a material adds it as an equipment quotation line with brand, name, model/SKU, unit, quantity and purchase cost.
- Quotation stores the linked inventory ID and a snapshot of brand, SKU, category, unit and stock at quotation time.
- Printable quotation includes a separate BOM schedule.
- Quantity greater than on-hand stock displays an insufficient-stock warning.
- Adding BOM lines does not reserve or deduct inventory; stock movements remain a separate, explicit action.
- BOM item costs are included in quotation totals and equipment markup.
- Existing inventory records without brand values remain supported.
- Phase 5 regression testing must be repeated for this scope change; Build 0.9.0 QA does not cover this feature.


## Build 0.9.2 – PV System BOM Templates

Added editable starting BOM templates for 3 kW, 5 kW, 6 kW, 8 kW and 10 kW nominal AC hybrid PV system sizes:
- PV module quantity is calculated from selected system size and editable module wattage (default 620 W): ceil(kW × 1,000 ÷ module W).
- Inventory selection for PV modules and hybrid inverter is required.
- Optional inventory-linked groups: battery, mounting, DC protection, AC protection, cable/wire, and electrical accessories / grounding.
- Default quantities for optional groups are editable planning placeholders; the user must confirm actual battery architecture, mounting bill, cable lengths, protection design and accessory quantities.
- Selected inventory items are added as BOM-linked equipment lines in the quotation and included in its saved BOM snapshot and printable BOM schedule.
- Brand, model/SKU, purchase cost, available stock and inventory ID remain linked/snapshotted through the existing BOM feature.
- Template generation does not deduct or reserve inventory.

Engineering limitation:
- Panel count is a rough starting estimate only. It is not a validated PV array design or string layout. Verify module Voc/Vmp/Isc/Imp, temperature-corrected string Voc, inverter MPPT voltage/current limits, DC/AC ratio, roof layout, battery/BMS requirements, protection, cable sizing, grounding and applicable Philippine requirements before issuing a final design or purchase order.
- Templates do not automatically determine battery capacity, conductor lengths, breaker/fuse ratings or mounting hardware quantities.
- This is a Phase 4 development enhancement; Phase 5 regression QA must cover this feature before deployment.


## Build 0.9.3 – Hybrid / Off-grid BOM templates and compatibility screening

Added 14 template combinations:
- Hybrid: 3, 5, 6, 8, 10, 12 and 16 kW.
- Off-grid: 3, 5, 6, 8, 10, 12 and 16 kW.

Template behavior:
- System type controls inverter inventory category: Hybrid Inverter vs Off-grid Inverter.
- Off-grid templates require an inventory-linked battery selection; hybrid battery remains optional.
- PV module count remains an editable initial estimate using ceil(nominal AC kW × 1,000 ÷ module wattage).
- All component selections and quantities are linked to inventory and inserted as quotation lines.
- Added Off-grid Inverter as an inventory category.

Added a preliminary quotation compatibility screening panel:
- Manual datasheet inputs for module Voc/Vmp/Isc/Imp and Voc temperature coefficient.
- Cold-corrected string Voc check against inverter maximum DC voltage.
- Estimated string Vmp check against entered MPPT window.
- Arithmetic parallel-string Imp and Isc checks against entered inverter limits.
- Optional battery nominal voltage and BMS / inverter discharge current fields, with warning when inverter discharge current exceeds entered BMS continuous discharge current.
- The screening result is saved with the quotation and printed as preliminary status / findings.

Limitations:
- These checks are limited screening, not a complete inverter, module or battery compatibility engine. Battery voltage range is not automatically parsed; compare exact operating voltage, charge/discharge current, BMS communication and inverter approved battery list manually.
- Multiple MPPTs, separate tracker allocations, bifacial current gain, temperature coefficients beyond Voc, DC/AC ratio, short-circuit current correction factors, protection coordination, conductor ampacity/voltage drop, grounding, roof structural suitability and Philippine code compliance require separate engineering review.
- Panel quantity is a starting estimate only; do not infer string count or series/parallel arrangement from it.
- Templates do not auto-size batteries, cables, breakers, fuses, SPDs or mounting parts.
- Phase 5 regression testing is required for this new feature set before deployment.


## Build 0.9.4 – Battery bank sizing and compatibility screening
- Added load- and backup-duration-based battery bank sizing to all 14 Hybrid / Off-grid quotation templates.
- Inputs include AC backup load, backup hours, usable DoD, inverter efficiency, reserve margin, battery module nominal voltage, Ah capacity and continuous BMS discharge rating.
- Calculates estimated nominal battery energy, required Ah, parallel module count, bank capacity and estimated usable AC energy.
- Checks entered battery nominal voltage against the inverter's entered supported voltage window and screens estimated load / inverter discharge current against combined BMS current.
- When a battery inventory item is selected in the system template, the suggested module count updates its editable quantity.
- Battery sizing result is saved with the quotation and included in the printable quotation.

Limitations: This is a preliminary estimate assuming identical battery modules in parallel at the same nominal voltage. It does not design series stacks, confirm battery model parallel limits, parse manufacturer protocols, validate charge current, dynamic voltage sag, temperature derating, cable/protection design or full inverter-battery communications. Verify exact datasheets and manufacturer-approved configurations; qualified engineering review remains required.


## Build 0.9.5 – Battery technical inventory records
- Added optional battery chemistry, nominal voltage, Ah capacity, continuous BMS discharge and charge current, manufacturer-approved parallel-module limit, and optional operating-voltage bounds to inventory items.
- Battery inventory list displays key technical fields when category is Battery.
- Selecting a battery in the quotation template populates battery sizing inputs from its inventory record.
- Battery sizing screens the calculated module count against the inventory-recorded maximum parallel count and displays the stored charge-current rating for installer verification.
- Existing inventory records remain readable; missing battery fields are treated as unspecified.

Limitations: Data is only as accurate as manually entered inventory specifications. Charge-current compatibility is displayed for manual comparison, not automatically approved. Confirm datasheets, firmware, BMS communications, operating voltage, temperature derating, parallel configuration, inverter settings and manufacturer limits. Do not assume compatibility from matching nominal voltage alone.


## Build 0.9.6 – Inverter battery-interface profiles
- Added inverter inventory fields for supported battery voltage minimum/maximum, maximum battery charge current, maximum battery discharge current and supported battery chemistry / BMS protocol reference text.
- Selecting an inverter in a quotation template populates battery sizing voltage and current limits, plus the existing PV compatibility reference fields where applicable.
- Battery sizing now screens the inverter maximum charge current against the selected battery bank's combined continuous BMS charge-current rating, in addition to existing discharge-current and voltage checks.
- Supported battery chemistry / BMS protocols are displayed as manufacturer-reference text for manual confirmation; no protocol handshake or automatic brand approval is claimed.

Limitations: These are manually entered profiles and preliminary arithmetic screens. They do not establish CAN/RS485 communications, firmware compatibility, approved battery lists, dynamic operating-voltage compatibility, charge-control behavior, or complete safety compliance. Confirm exact model/firmware manuals and settings before design or installation.


## Build 0.9.7 – Reusable equipment profile library
- Added a reusable manufacturer/model profile library within Inventory.
- Users can save battery profiles with chemistry, nominal voltage, capacity, BMS charge/discharge current, parallel limit and optional voltage bounds.
- Users can save inverter profiles with battery voltage range, charge/discharge current limits and BMS protocol reference text.
- Saved profiles can be loaded into the inventory item form; supplier, purchase cost and stock remain item-specific.
- Profiles are stored inside the existing settings record, avoiding a database schema migration and preserving compatibility with existing local records.

Limitations: No manufacturer specifications are preloaded or represented as verified. Profiles are manually entered and may become outdated when model revisions or firmware change. Confirm the exact datasheet/manual revision before reuse; no automated BMS communication or full system approval is provided.


## Build 0.9.8 – Profile-linked PV template selection
- Added saved equipment profile suggestions to the quotation template for the selected Hybrid / Off-grid inverter topology and battery type.
- A profile can locate and select its matching inventory item using manufacturer/brand plus exact model SKU or item name.
- Profiles without a corresponding inventory item prompt the user to load the profile into Inventory and save an item with stock/cost details before quotation use.
- Added preliminary cross-screening of the selected inverter and battery inventory records for nominal battery voltage range, single-module BMS charge/discharge current comparison, and protocol-manual verification reminder.
- Suggestions update when the template type or selected inverter/battery changes.

Limitations: The profile library is a reusable manual reference, not a live manufacturer catalogue. Matching uses exact brand and SKU or exact name. Current checks do not certify parallel-bank behavior, CAN/RS485 communication, firmware, operating voltage under load, or full electrical compatibility. Confirm manufacturer documentation and qualified engineering review.


## Build 0.9.9 – Combined preliminary engineering validation report
- Added a quotation-level report generator combining system template, selected inverter and battery, PV compatibility screening, battery sizing/BMS current screening, inverter-battery profile checks and BOM stock availability.
- Report identifies missing screening steps and incomplete equipment data rather than treating them as passed.
- Report status distinguishes REVIEW REQUIRED, INCOMPLETE – MORE DATA REQUIRED and PRELIMINARY SCREEN ONLY.
- Report is stored with the quotation when saved and appears in the printable quotation/PDF.
- Includes explicit limitations and engineering verification checklist.

Limitations: This is a preliminary decision-support report, not a certified design, electrical permit, commissioning certificate or guarantee of compatibility. It cannot assess roof structure, shading, full MPPT allocation, short-circuit protection coordination, cable ampacity, grounding, grid interconnection, BMS communications, firmware, or all local code requirements. Qualified engineering review and manufacturer documentation remain mandatory.


## Build 0.10.0 – Standalone customer-facing engineering report
- Added a separate “Print standalone engineering report / Save as PDF” action after generating the integrated report.
- Standalone report includes LiRod Solar Power branding, report ID and timestamp, customer/project details, system template and topology, selected inverter/battery, screening checks, PV/battery calculation snapshots, BOM stock snapshot, findings and limitations.
- The report uses the same generated report snapshot that is stored with the quotation; it is separate from the quotation printout.
- Report wording distinguishes preliminary screening from professional approval and includes reviewer sign-off space.

Limitations: PDF output uses the browser's Print / Save as PDF function. The app does not digitally sign, certify, stamp or independently verify the report. Customer/project information and engineering inputs must be checked before issuing it.


## Build 0.10.1 – Automatic PV string configuration designer
- Added an automatic uniform-string series/parallel arrangement recommender to the quotation PV compatibility section.
- Inputs reuse entered module/inverter datasheet values and add planned module quantity and MPPT count.
- Screens minimum series length from entered MPPT minimum voltage, maximum series length from cold-corrected Voc with 2% headroom below entered inverter maximum DC voltage, and approximate STC Vmp against MPPT maximum voltage.
- Screens per-MPPT parallel string count against entered operating-current and permitted PV Isc limits; distributes strings as evenly as possible across MPPTs.
- Identifies unused modules where a uniform string arrangement cannot use the full planned array; does not recommend mixing unequal string lengths.
- Stores the arrangement snapshot in the generated engineering report and includes it in the standalone PDF report.

Limitations: Preliminary arithmetic only. MPPT maximum-voltage screening uses STC Vmp because Vmp temperature coefficient is not collected. It does not model independent tracker limits, per-MPPT short-circuit current ratings, bifacial gain, cable/protection sizing, DC/AC ratio, or all manufacturer rules. Confirm hot/cold operating voltages and all datasheet limits before installation.


## Build 0.10.2 – Multi-MPPT independent current screening
- Expanded the automatic PV string designer to evaluate each MPPT independently.
- Added optional comma-separated operating-current and PV Isc limits for each tracker; blank fields reuse the shared limits for every MPPT.
- The designer distributes uniform-length strings across MPPTs and checks each tracker's calculated Imp and Isc against its own entered limits.
- Results show string count, calculated current, entered tracker limit and status for every MPPT.
- Multi-MPPT tracker-by-tracker results are preserved in the engineering report snapshot and standalone PDF.

Limitations: This remains a simplified uniform-string allocation tool. It does not model independent MPPT voltage windows, reverse-current or connector limits, different module orientations, shading, bifacial gain, string fuse sizing, DC cable design, inverter internal topology, or all manufacturer restrictions. Confirm whether each datasheet current rating is per tracker or shared across tracker groups before entering limits.


## Build 0.10.3 – PV module and inverter datasheet library
- Expanded inventory records with PV module electrical datasheet fields: STC Voc, Vmp, Isc, Imp, Voc temperature coefficient, Vmp temperature coefficient and maximum series fuse rating.
- Added inverter PV input fields: maximum DC voltage, MPPT voltage window, tracker count, per-MPPT operating-current and short-circuit-current limits, plus optional total PV current.
- Selecting a PV module in a quotation loads its stored electrical values into the string designer.
- Selecting an inverter loads its stored DC/MPPT limits and tracker count into the designer, including initial per-tracker current-limit entries.
- Inventory list displays a short PV datasheet summary for modules and inverters.
- Existing records remain valid; newly added fields are optional and user-entered.

Limitations: This is a user-maintained datasheet library, not a pre-populated or independently verified manufacturer database. Verify model suffix, regional variant, datasheet revision, current ratings per tracker versus shared limits, bifacial current gain, temperature conditions and all manufacturer requirements before design use.


## Build 0.10.4 – Equipment datasheet library import/export
- Added an offline JSON export for PV module, hybrid/off-grid inverter and battery datasheet records plus reusable battery/inverter profiles.
- Export intentionally excludes inventory stock, supplier, purchase cost, customer, project and quotation information.
- Added JSON import with file format/version validation, record limits, category validation and duplicate detection by category, manufacturer and SKU/model/name.
- Duplicate and invalid records are skipped rather than overwriting existing equipment.
- Imported equipment records are created with zero stock and ₱0 cost, with no supplier assignment; users must enter actual procurement information separately.
- Imported values are user-provided and must be checked against current manufacturer datasheets before use.

Limitations: This feature transfers technical data only. It does not verify manufacturer authenticity, model revision, regional variant, datasheet URLs or correctness of imported values. Keep a separate full business backup for customers, projects, quotations and stock data.


## Build 0.10.5 – Equipment datasheet completeness checks
- Added an on-demand datasheet validation action for PV modules, hybrid/off-grid inverters and batteries.
- Checks required-field completeness, selected electrical relationships and suspicious values; stores a dated validation snapshot on the inventory item.
- Inventory shows validation status and an expandable findings report.
- Status is explicitly a local completeness/plausibility check, not manufacturer verification or engineering approval.
- Checks use user-entered specifications; confirm exact model, regional variant, units and current manufacturer datasheet before design use.


## Build 0.10.6 – Safer datasheet imports and PV module profiles
- Added reusable PV module profiles alongside existing battery and inverter profiles.
- PV module profiles capture Voc, Vmp, Isc, Imp, temperature coefficients and maximum series fuse rating.
- Profile loading now supports PV module fields in the inventory form.
- Hardened JSON import with per-category field allowlists, plain-object checks, bounded text lengths, numeric bounds, profile type/category validation and URL filtering.
- Imported records continue to start with zero stock and zero purchase cost; supplier and commercial details are excluded.
- Imported values remain user-provided and require exact-model manufacturer datasheet verification.

## Build 0.10.7 – Equipment datasheet comparison
- Added an offline comparison panel in Inventory for two saved PV modules, batteries or inverters of the same category.
- Displays available stored technical specifications side by side and flags missing or different entered values.
- Comparison is informational only; it does not score equipment, verify manufacturer data or certify system compatibility.
- Updated the service worker cache version.

## Build 0.10.8 – Preliminary PV equipment compatibility matrix
- Added offline cross-check for a selected PV module, hybrid/off-grid inverter and optional battery.
- User enters modules per string, parallel strings per MPPT and minimum design temperature.
- Screens cold-corrected string Voc, STC string Vmp against entered MPPT window, per-MPPT Imp/Isc and battery nominal voltage/current against entered inverter and BMS limits.
- Report is explicitly preliminary and incomplete where data is missing. It does not perform full string allocation, multi-MPPT topology, battery-bank sizing, BMS protocol validation, protection/cable design or code compliance.

## Build 0.10.9 – Quotation-linked equipment compatibility screen
- Added a quotation action to check the selected PV module, inverter and optional battery directly from the system BOM template inventory selections.
- Uses entered string series/parallel and minimum design temperature values from the existing quotation electrical screening fields.
- Screens selected module/inverter DC voltage, MPPT window, per-MPPT current and optional battery voltage/current fields.
- Saves the inventory-linked screening snapshot with the quotation and includes a concise summary in the printable quotation.
- Results remain preliminary; no full MPPT allocation, battery bank parallel design, communications validation, protection/cable calculations or code compliance are performed.

## Build 0.10.10 – Standalone equipment compatibility report
- Added a separate printable equipment compatibility report from the current quotation after running the inventory-linked matrix.
- Saved quotations with a compatibility snapshot now show a dedicated Compatibility PDF action in quotation history.
- Report includes customer/project and quotation references, selected equipment, entered string assumptions, check results, findings, limitations and professional review sign-off space.
- Output uses browser Print / Save as PDF; no digital signature or engineering certification is applied.
- Saved report is a snapshot and does not change when inventory records are later edited.


## Build 0.10.11 – Quotation revision history
- New quotations begin at Revision 1 and retain an initial snapshot.
- Existing quotations can be loaded into the quotation editor using **Revise**.
- Saving a revision appends a dated snapshot with a revision number and revision notes; prior snapshots are retained.
- Revision history is visible in Saved Quotation History, and printed quotations show the current revision and notes.
- Revision editing preserves the quotation reference number and does not reserve or deduct inventory.
- Engineering and compatibility reports are retained as snapshots with the quotation. If equipment or inventory data changes later, previously saved reports remain historical snapshots.
- Legacy quotations without stored revision snapshots are identified as legacy; their pre-update versions cannot be reconstructed automatically.
- Offline/local storage only. No cloud synchronization, multi-user revision locking, or deployment authorization is included.


## Build 0.10.12 – Customer payment tracking
- Added a dedicated Customer Payments module with payment entries linked to saved quotations, customers and projects.
- Supports cash, bank transfer, GCash, Maya, cheque and other payment methods, payment dates, transaction references and notes.
- Tracks deposits and partial payments; prevents a payment entry from exceeding the currently outstanding quotation balance.
- Shows total recorded collections, outstanding quotation balances, unpaid quotation count, and payment history.
- Provides a printable payment receipt with the payment reference and current quotation balance.
- Payment records are stored locally in IndexedDB with localStorage fallback. Database schema upgraded to version 7; existing data stores are retained.
- Project 360° now includes recorded project payments.
- Payment entries represent amounts actually received as entered by the user. The module is not a bank/e-wallet integration, tax ledger, invoice system, or audited accounting system. Reconcile entries against actual cash/bank/e-wallet records.
- When a quotation is revised, historical payments remain linked to its quotation ID; the displayed outstanding balance is recalculated against the current quotation total. Review any credit/overpayment indication after a revision.
- Offline/local operation only; no cloud sync, automatic reminders, or payment gateway.


## Build 0.10.13 – Business financial dashboard
- Added a dashboard for current saved quotation value, recorded customer collections, outstanding balances, recorded actual costs, unallocated overhead and an indicative quotation-value-less-costs figure.
- Added manual expense entries with date, category, optional project, payee, description, amount, reference and notes.
- Added project-level financial summaries and expense history with deletion control.
- Project 360° now includes recorded project expense totals.
- Expenses are stored locally in a new IndexedDB object store; database schema upgraded to version 8. Existing records are retained.
- The dashboard uses current quotation revision totals and recorded payments. It does not generate invoices, recognize revenue under accounting rules, calculate taxes, track supplier accounts payable, or include costs that have not been entered.
- The “quoted value less recorded costs” metric is indicative only, not audited gross/net profit. Reconcile all entries with source receipts, invoices and bank/e-wallet statements.
- Offline/local operation only; no cloud sync or accounting-system integration.


## Build 0.10.14 – Supplier accounts payable
- Added a Supplier Payables module.
- Marking a purchase order as physically received still updates stock and now creates one linked supplier bill from the received quantity and PO unit cost.
- Supplier bills can be verified/adjusted against the actual supplier invoice: invoice reference, bill date, due date and verified total.
- Supports supplier payments by cash, bank transfer, GCash, Maya, cheque or other method, with payment date, transaction reference and notes.
- Tracks partial payments, paid bills and outstanding balances; prevents recording payments above the current bill balance.
- Business Financial Dashboard now includes supplier payables and amounts paid to suppliers.
- Added supplierBills and supplierPayments local data stores; IndexedDB schema upgraded to version 9. Existing data stores and records are retained.
- Purchase order commitments are not treated as payable bills until the order is marked received. Receiving stock is a manual confirmation.
- Generated bill amount initially uses PO quantity × unit cost; verify and update it against the supplier's actual invoice, including any applicable freight, taxes, discounts or adjustments.
- This is a local accounts-payable register, not an accounting/tax ledger or supplier payment integration. Reconcile every entry against actual invoices and payment records.


## Build 0.10.15 – Payroll and labor-cost tracking
- Added employee/technician payroll and labor-cost records linked to existing employee and project records.
- Records work period, labor cost amount, paid/unpaid status, payment date/method and notes/reference details.
- Supports marking entries paid or unpaid and deleting an erroneous entry.
- Business Financial Dashboard now includes payroll labor costs in recorded costs and project cost summaries, and displays unpaid payroll.
- Added payrollEntries local data store; IndexedDB schema upgraded to version 10. Existing records are retained.
- This is a manual labor-cost register, not a payroll processor. It does not calculate work hours, overtime, minimum wage compliance, withholding tax, SSS, PhilHealth, Pag-IBIG, 13th-month pay or other statutory benefits/contributions. Confirm payroll amounts and obligations against applicable Philippine requirements and professional payroll/accounting advice.
- Entries are local/offline only; no bank disbursement, automatic payslips, cloud sync or employee self-service.


## Build 0.10.16 – Attendance and daily time records
- Added daily attendance records linked to existing employees/technicians and optional projects.
- Records work date, time-in, time-out, break minutes and work notes; calculates elapsed hours, including overnight shifts.
- Added optional hourly labor rate to employee records; attendance preview estimates labor cost from calculated hours × employee hourly rate.
- Each attendance record can create one linked unpaid payroll estimate. The payroll record retains source attendance ID, hours and hourly rate; user must review and approve before payment.
- Attendance records linked to payroll cannot be deleted until the related payroll entry is corrected or removed.
- Added attendanceRecords local data store; IndexedDB schema upgraded to version 11. Existing data stores are retained.
- Attendance and payroll estimates are manual records, not a time clock or payroll processor. No GPS, geofencing, biometric verification, overtime/holiday rules, statutory deductions, or automatic payroll disbursement.
- Use accurate approved timesheets and applicable Philippine employment/payroll rules. Hourly rates are editable reference inputs, not legal wage determinations.


## Build 0.10.17 – Customer invoice register
- Added invoice creation from saved quotations, with auto-generated or editable invoice number, invoice date, due date, payment terms and notes.
- Added printable invoice document with a saved quotation-line snapshot, invoice total and indicative balance based on payments recorded against the linked quotation. Later quotation revisions do not alter the invoice line snapshot.
- Added invoice register summary, print action and void status.
- Added invoices IndexedDB store; database schema upgraded to version 12. Existing stores are retained.
- Customer Payments and printable payment receipts remain the source for actual collections; invoice issuance does not record or imply payment.
- Invoice register supports operational document tracking only. Verify business registration, tax/VAT treatment, required invoice particulars and applicable BIR-compliant invoicing requirements before official use. It does not generate BIR-authorized e-invoices or certify tax compliance.


## Build 0.10.18 – Sales pipeline and customer invoices
- Added customer sales stages: Lead, Contacted, Site Survey, Quotation Sent, Negotiation, Won and Lost.
- Added editable opportunity value and next follow-up date to customer records.
- Added Sales Pipeline dashboard with active opportunity value, won value, stage breakdown, due/overdue and upcoming follow-ups.
- Added Customer Invoices module: create invoice from a saved quotation, custom or auto-generated invoice number, invoice/due dates, payment terms and notes.
- Each invoice retains a snapshot of quotation line items and total so later quote edits do not rewrite the invoice contents.
- Added printable invoice document and invoice register with void status.
- Added invoices IndexedDB store; database schema upgraded to version 12. Existing data stores retained.
- Payments are still recorded separately in Customer Payments. Invoice balances are indicative and linked to quotation-level payment history; reconcile against actual receipts.
- Operational invoice document only; confirm current BIR requirements, registration, VAT/tax treatment and mandatory particulars with an accountant or the BIR before official tax use. No BIR certification/e-invoicing integration.
- Sales opportunity values and follow-up dates are manual business tracking fields, not forecasts or automated notifications.


## Build 0.10.19 – Reminder center and quotation expiration
- Added Reminder Center for overdue/due customer follow-ups, upcoming follow-ups within seven days, expired quotations and quotations expiring within seven days.
- Quotation expiry is calculated from quotation date plus its validity-days field; saved quotation history now displays expiry date and current state.
- Added optional browser notification permission. When permission is granted, the app can show due/expired reminders when the user opens/checks the Reminder Center while the app is active.
- Notification display is best-effort and does not schedule background tasks or guarantee delivery, especially on iOS when the app is closed. In-app reminders remain available.
- No new data store; existing IndexedDB schema version 12 is retained.


## Build 0.10.20 – Installation schedule calendar
- Added an installation schedule calendar/list to the Installation Operations module, sorted by scheduled start date.
- Each work order can update scheduled start/completion dates, status and assigned technicians from the calendar.
- Added date-range overlap screening for technicians assigned to multiple work orders; conflicts are flagged for manual review and users may choose to proceed.
- Completed and cancelled work orders are excluded from conflict warnings.
- Uses existing workOrders records; no IndexedDB schema change.
- Calendar is an in-app schedule view, not a calendar-service integration or background reminder system. Date conflicts are simple date-range checks and do not account for shift hours, travel time, leave or technician skill qualifications.


## Build 0.10.21 – Installation milestones and task progress
- Added an eight-step default installation milestone checklist to each work order.
- Milestones cover site survey, roof inspection, materials staging, mounting, modules, inverter/battery, wiring/protection and commissioning/handover.
- Managers/technicians can mark tasks complete and save milestone progress per work order.
- Added per-work-order completion percentage and overall average milestone completion summary.
- Existing work orders without milestones receive the default checklist when viewed; no IndexedDB schema change.
- Milestone completion is a manual project-tracking indicator, not independent verification of installation quality, safety or electrical compliance. Commissioning and acceptance still require actual documented checks.


## Build 0.10.22 – Project Budget vs Actual Cost Control
- Added a per-project cost control panel to the Business Financial Dashboard.
- Compares current saved quotation value with project-linked expense and payroll entries.
- Breaks recorded costs into equipment, transportation, labor expense entries, payroll labor and other expenses.
- Shows recorded actual cost, remaining budget or overrun, quote utilization percentage and entry count.
- No new IndexedDB store or schema migration; uses existing projects, quotes, expenses and payrollEntries records.
- Cost control is only as complete as manually entered records. Supplier bills and stock allocations are not automatically added to actual project costs to avoid silently double-counting. Do not enter the same labor cost both as an expense and payroll.


## Build 0.10.23 – Project Profitability Reports
- Added project-level profitability calculation using current saved quotation value less project-linked expenses and payroll.
- Shows recorded customer collections, outstanding collection against quotation, cost category breakdown, estimated gross profit and indicative gross margin.
- Added printable project profitability report with expense and payroll detail; browser print dialog can save as PDF.
- Added aggregate totals for project quote value, recorded project costs, estimated gross profit and customer collections.
- Uses existing IndexedDB records; no schema migration.
- Estimates exclude unallocated overhead, supplier bills and inventory allocations unless separately recorded as project expenses. Avoid double-counting labor. This is not audited accounting, recognized revenue or tax reporting.


## Build 0.10.24 – Monthly Income & Expense Reports
- Added month selector and monthly financial summary.
- Summarizes customer collections by payment date, dated expense records, paid payroll and unpaid payroll due in the selected month.
- Shows separately recorded supplier payments with an explicit warning; they are excluded from the net movement calculation because they may duplicate equipment expenses already entered.
- Added a rolling 12-month trend comparison of customer collections against recorded expenses plus paid payroll.
- Uses existing payments, expenses, payrollEntries and supplierPayments records; no schema migration.
- This is an operational cash-movement report, not formal accounting or tax reporting. Results depend on accurate entry dates and may omit unrecorded transactions.


## Build 0.10.25 – Downloadable document formats
- Added offline document export controls to generated printable engineering reports, equipment compatibility reports, project profitability reports, customer quotations, customer invoices and payment receipts.
- Each document can be downloaded as PDF, Microsoft Excel-compatible XLSX and Microsoft Word-compatible DOCX, or printed.
- Exports are generated locally in the browser; no cloud upload or internet library dependency is required.
- PDF export is a text-based document rendition; Excel and Word exports preserve document text and tabular row content in editable formats. Complex original page styling/layout may not be identical in exported Office files.
- No IndexedDB schema change. Existing business records and app modules retained.


## Build 0.10.26 – Central Document Manager
- Added a Document Manager module with local searchable document archive.
- Printable quotations, invoices, payment receipts, engineering reports, equipment compatibility reports and project profitability reports are saved as document snapshots when opened for printing/preview.
- Saved documents can be previewed and downloaded again as PDF, XLSX and DOCX from the document toolbar.
- Supports filtering by document type and deleting one or all document snapshots without deleting the underlying business records.
- Stores snapshots in the existing settings record; no IndexedDB schema migration.
- Document archive is device-local and included in app data backups. Keep regular backups; this does not automatically sync across devices.
- Retains the 100 most recently generated document snapshots to limit local storage use.

## Build 0.10.27 – Document governance
- Unique sequential document numbers: DOC-YYYYMM-0001.
- Categories and editable statuses: Draft, Issued, Final, Archived, Void.
- Revision numbering for repeated snapshots with matching title/category; prior snapshots retained.
- Number counters and metadata are device-local and included in app data backups.
- Revision grouping is title/category based, not a legally controlled signature or audit system.

## Build 0.10.28 – Document-to-record linking
- Saved quotation, invoice, payment receipt, equipment compatibility and project profitability snapshots retain source record IDs.
- Where available, snapshots also retain customer and project names for clear archive display.
- Document Manager displays linked customer/project context and offers an Open linked record action.
- Older snapshots and standalone engineering reports without a source ID remain unlinked; regenerate from a saved source record to create a linked snapshot.
- Linked-record action opens the appropriate business module; users locate the specific record in that module's list.

## Build 0.10.29 – Customer document history
- Each customer profile now has a Document History panel.
- Shows saved quotation, invoice, payment receipt, engineering/compatibility and project report snapshots associated with that customer.
- Uses explicit customer IDs first, then related quotation IDs, with normalized customer-name matching as a fallback.
- Shows document number, category, revision, status and saved date; snapshots can be previewed/downloaded from the customer profile.
- Existing documents without reliable customer/source metadata may not appear. Regenerate from the customer's saved business record to create a linked snapshot.
- Uses existing customer and generated-document records; no IndexedDB schema change.

## Build 0.10.30 – Project document history
- Project 360° now includes a Project Document History panel for the selected project.
- Lists linked quotations, invoices, receipts, engineering/compatibility reports and project profitability snapshots.
- Uses project ID and related quotation/invoice/payment IDs to identify relevant snapshots.
- Displays document number, category, revision, status and creation date with preview/download action.
- Existing snapshots without reliable project or source links may not appear. Regenerate from a linked business record to associate a new snapshot.
- Uses existing project and generated-document records; no IndexedDB schema change.

## Build 0.10.31 – Project activity timeline
- Project 360° includes a consolidated chronological activity timeline.
- Aggregates linked sales, payments, expenses, payroll, supplier bills/payments, procurement, stock movements, engineering, work orders, installation updates, commissioning, handovers, monitoring, warranty, maintenance, service requests and saved project documents.
- Includes category filtering and event descriptions/status where available.
- Events without a usable date or reliable project ID are omitted; the timeline is operational history, not an immutable audit log.
- Uses existing data records; no IndexedDB schema change.

## Build 0.10.32 – Project Reports Center
- Project 360° includes a Project Reports Center for the selected project.
- Generates printable Project Summary, Financial Summary, Installation & Commissioning, and Document Register reports.
- Generated reports are saved in the existing Document Manager and Project Document History with project/customer linkage.
- Financial reports use project-linked records currently available in the app; supplier bills, unallocated overhead and inventory allocations may be excluded unless recorded as project costs.
- Reports are operational summaries, not audited accounting, tax documents, engineering certification or safety sign-off.
- No IndexedDB schema migration; service worker cache v51.

## Build 0.10.33 – Customer Progress Update
- Project 360° includes a customer-facing progress update generator.
- User can choose whether to include site address, installation milestones, planned work-order dates, commissioning/handover status, and customer document titles.
- Excludes internal financials, supplier details, employee/staff notes, internal expenses and private service records.
- Opens a printable preview with PDF, Excel, Word and print export options; saves a project/customer-linked snapshot to Document Manager.
- This is an offline document workflow, not a hosted customer portal, live link, or authenticated customer login.
- No IndexedDB schema migration; service worker cache v52.

## Build 0.10.34 – Official LiRod SolarPro branding
- Adopted the user-provided LiRod SolarPro PV Installation Services logo as the official business and app brand.
- Updated the app dashboard header to display the full logo.
- Replaced PWA home-screen icons (192px and 512px) with branded icon artwork.
- Added the logo asset to the service worker offline cache.
- All documents opened through the central printable-document workflow now receive the branded logo header before preview/export and before their saved snapshot is recorded. This covers quotations, invoices, receipts, engineering and compatibility reports, project reports, and customer updates.
- Logo is embedded in each printable document as a data URI so it remains visible in a standalone preview/print window.
- No IndexedDB schema migration; service worker cache v53.

## Build 0.10.35 – Appliance & Load Profile Builder / Bill-Based PV Sizing
- Added an Appliance & Load Profile Builder module.
- Enter customer monthly bill amount, customizable electricity cost in PHP/kWh, billing days, and optional actual monthly kWh from the utility bill.
- When actual kWh is entered it is used; otherwise estimated monthly kWh is calculated as bill amount divided by entered PHP/kWh.
- Add appliance rows with name, quantity, rated watts, hours/day and days/month; calculates scheduled appliance kWh/month and diversified peak load estimate.
- Preliminary PV sizing uses monthly energy, billing days, peak sun hours, performance ratio and target energy offset; estimates required kWp, panel count, rounded array size and monthly generation.
- Optional backup autonomy gives an illustrative battery energy screen, not a battery selection.
- Save/load/delete up to 100 customer load profiles in existing local settings; profiles are included in existing app data backup/export.
- Generates a printable customer load and PV sizing report through the branded document workflow.
- Important: energy-only tariff approximation. Does not model tiered utility tariffs, fixed charges, taxes, net-metering/export credit, demand charges or time-of-use rates. Preliminary sizing only; professional electrical and site validation required.
- No IndexedDB schema migration; service worker cache v54.

## Build 0.10.36 – Customer Load Profile and Quotation Integration
- Appliance/load profiles can now be linked to an existing customer record when created.
- Customer Management adds an Appliance / Load Profiles action that opens the Load Profile Builder filtered to that customer.
- Quotation Generator can import a saved load profile.
- Importing a profile selects its linked customer, calculates preliminary PV capacity from stored bill/consumption and assumptions, selects the next supported system template size, applies the profile's PV module wattage and calculated module count, and adds a zero-priced sizing-basis note line to the quote.
- User must review actual inventory selection, equipment compatibility, BOM quantities, final design and all pricing before issuing/saving a customer quotation.
- No database schema migration; profiles remain in existing settings data and are included in existing app backup/export. Service worker cache v55.

## Build 0.10.37 – 12-Month Energy Consumption Analysis
- Load Profile Builder supports up to 12 billing records, each with billing month, bill amount, editable PHP/kWh tariff and optional actual kWh.
- Per-month actual kWh takes priority; otherwise monthly consumption is estimated as bill amount divided by the entered tariff.
- Calculates recorded-month average, minimum and maximum monthly consumption and shows the month-by-month history.
- When at least one valid monthly record exists, the average historical monthly kWh is used as the sizing basis in preference to the single current bill entry.
- Compares indicative monthly generation and energy-to-consumption ratio for 3, 5, 6, 8, 10, 12 and 16 kWp array sizes using entered peak sun hours and performance ratio.
- Saves/restores monthly bill history as part of each local appliance/load profile; printable customer report includes history and PV size comparison.
- Seasonal analysis is limited to observed month-to-month min/max and history; no weather or future seasonal forecast is inferred. Tariff estimate remains energy-only and does not model tiered rates, fixed charges, taxes, demand charges, time-of-use or export credits.
- No IndexedDB schema migration; service worker cache v56.

## Build 0.10.38 – Solar Savings & ROI Analysis
- Extended the customer load profile calculator with installed system price, PV self-consumption percentage, optional export credit, annual tariff escalation, annual PV degradation and annual maintenance allowance.
- Estimates monthly direct bill savings, monthly export value, annual gross savings, annual savings after maintenance, remaining energy-only bill and simple payback.
- Adds cumulative 5-, 10- and 15-year savings projections and net savings after installed system price.
- Saves/restores ROI assumptions with customer load profiles and includes ROI results in the branded printable customer sizing report.
- Model assumptions: monthly generation is based on PV array × peak sun hours × performance ratio × billing days; direct self-consumption is limited by monthly usage; remaining generation is treated as export at the entered export credit.
- Does not model financing, interest, taxes, fixed charges, demand charges, time-of-use/tiered tariffs, battery replacement, inverter replacement, changing customer load, seasonal irradiance or actual utility net-metering approval. Export value defaults to ₱0 unless explicitly entered. Estimates are not guaranteed savings or investment returns.
- No IndexedDB schema migration; service worker cache v57.

## Build 0.10.39 – Professional Solar Proposal Generator
- Added a dedicated Solar Proposal Generator module.
- Generates a branded customer proposal from a saved quotation, including quotation reference/revision, customer, quote line items, subtotal/discount/total, validity, scope, exclusions and payment terms.
- Optional matching customer appliance/load profile can add bill consumption, entered tariff and preliminary PV sizing basis to the proposal.
- Proposal documents are saved through the central document workflow and linked to the source quotation, customer and project where available.
- Proposal includes a preliminary-design and non-guaranteed-savings disclaimer. Users must confirm customer details, quotation values, scope, validity and terms before sharing.
- Does not automatically certify engineering, guarantee savings, confirm net-metering/export credit, or replace site survey and qualified engineering review.
- No IndexedDB schema migration; service worker cache v58.

## Build 0.10.39 – Professional Solar Proposal Generator
- Added a dedicated Solar Proposal Generator module.
- Generates a branded customer proposal from a saved quotation, including quotation reference/revision, customer, quote line items, subtotal/discount/total, validity, scope, exclusions and payment terms.
- Optional matching customer appliance/load profile can add bill consumption, entered tariff and preliminary PV sizing basis to the proposal.
- Proposal documents are saved through the central document workflow and linked to the source quotation, customer and project where available.
- Proposal includes preliminary-design and non-guaranteed-savings disclaimers; confirm all customer details, quote values and terms before sharing.
- No IndexedDB schema migration; service worker cache v58.


## Build 0.10.44 — Customer Communication Templates
- Editable drafts for quotation follow-ups, payment reminders, installation updates, site survey scheduling, and thank-you/after-sales check-ins.
- Drafts can be copied to the clipboard or saved to the existing customer sales activity history.
- Messages are not sent automatically; review customer, quotation, amounts and details before sending.
- Uses existing local sales activity settings; no IndexedDB schema migration. Service worker cache: v63.


## Build 0.10.45 — Customer Service Case Management
- Added local service case register linked to customers and optional projects.
- Records case number, category, priority, initial report, assigned technician, status, progress notes and resolution history.
- Statuses: Open, In Progress, Waiting for Customer, Resolved, Closed.
- Uses existing settings storage; no IndexedDB schema migration. Service worker cache: v64.
- Case assignment and status are manual; no automated dispatch, SLA monitoring, messaging or warranty adjudication.


## Build 0.10.46 — Warranty Claim & Repair History Integration
- Added a warranty claim and repair register linked to existing warranty records.
- Optional links to existing service requests and customer service cases.
- Records claim reference, submission date, status, provider response, repair/replacement details and completion date.
- Maintains dated status/repair history in existing settings storage; no IndexedDB schema migration. Service worker cache: v65.
- Does not decide warranty eligibility or submit claims to manufacturers/suppliers. Repair records must reflect actual work by qualified personnel.


## Build 0.10.47 — Preventive Maintenance Service Reports
- Completing a scheduled maintenance task now creates a dated service report with customer/project context, assigned technician, task, due date, frequency and completion findings.
- Added Maintenance Service Reports & History panel and printable report through Document Manager.
- Completion history is retained with the maintenance task; reports are stored in existing settings and linked to project/customer when available.
- No IndexedDB schema migration. Service worker cache: v66.
- Reports are manually entered records, not electrical safety certificates or warranty approvals.


## Build 0.10.48 — Customer Service History Dashboard
- Expanded Customer Relationship Dashboard with a consolidated service history section.
- Shows linked service cases, service requests/repair notes, warranty records, warranty claims and repair outcomes, completed maintenance reports and scheduled maintenance.
- Matches records by customer ID and linked project IDs where available; legacy records without reliable links may not appear.
- Read-only dashboard; source records remain managed in their existing modules. No IndexedDB schema migration. Service worker cache: v67.


## Build 0.10.49 — Customer Handover & Sign-off Improvements
- Expanded handover record with commissioning/functional test summary, customer checklist, acceptance status, comments/outstanding actions and handover representative.
- Saved handover records now have a printable branded report through the central document workflow, linked to customer/project where available.
- Existing records remain readable; older records display fields as not recorded. No IndexedDB schema migration. Service worker cache: v68.
- Typed acknowledgement is not identity-verified electronic signature or legal certification. Test results must reflect actual performed tests.


## Build 0.10.50 — Commissioning Test Records & Technical Verification Reports
- Expanded commissioning records with structured recorded outcomes for PV string polarity/Voc, insulation resistance, grounding/bonding, AC/protection, battery/BMS and inverter functional checks.
- Added test instrument/calibration references and approved procedure/design references.
- Saved commissioning records can generate a branded printable technical verification report through the central document workflow, linked to customer/project where available.
- Existing commissioning records remain readable; new fields display as not recorded. No IndexedDB schema migration. Service worker cache: v69.
- Checklist selections are user-entered declarations only; no engineering limits or compliance are automatically validated.


## Build 0.10.51 — Installation Defect & Corrective Action Tracking
- Added project-linked defect/punch-list register with optional work order and commissioning record links.
- Captures category, severity, observation, corrective action, assigned technician, target date and status/history.
- Supports status updates, verification notes and printable branded corrective-action report saved in Document Manager.
- Uses existing settings storage; no IndexedDB schema migration. Service worker cache: v70.
- Closure is a manual record and does not independently verify safety or authorize energization.


## Build 0.10.52 — Installation QA Inspection Checklists
- Added a ten-point installation quality inspection checklist per work order, with Pass / Fail / N/A / Not inspected outcomes and evidence notes.
- Records inspection date, inspector, summary counts and outstanding notes.
- Printable QA inspection report is saved through the Document Manager and linked to the project where available.
- Uses existing settings storage; no IndexedDB schema migration. Service worker cache: v71.
- Recorded checklist results are not independent engineering certification or authorization to energize.


## Build 0.10.53 — Customer Installation Acceptance & Final Sign-off
- Added separate customer acceptance decisions linked to saved handover records.
- Captures customer/representative, LiRod representative, decision date, acceptance status, outstanding punch-list actions and comments.
- Retains dated acceptance history and produces printable sign-off reports through Document Manager.
- Updates the linked handover's current acceptance and outstanding-items fields while preserving separate dated decision records.
- Uses existing settings storage; no IndexedDB schema migration. Service worker cache: v72.
- Typed acknowledgements are not verified electronic signatures or legal contracts.


## Build 0.10.54 — Installation Photo Evidence Gallery
- Added a project-filterable gallery for photos already attached to saved installation progress updates.
- Search by photo filename, work order and progress notes; view photo details in a separate window.
- Project 360° now summarizes the count of linked installation photos.
- Reuses existing installation log photo storage; no new attachments workflow, IndexedDB store or schema migration.
- Photos remain device-local and may consume device storage; include app data in regular backups.
- Service worker cache: v73.


## Build 0.10.55 — Net-Metering Manager
- Added net-metering customer/project profiles, distribution utility and application-stage tracking.
- Added configurable application-readiness checklist for DU/LGU documents, technical evaluation, permits, inspection, agreement, metering and commissioning.
- Added monthly grid import/export kWh ledger with manually entered import rate and DU-approved export-credit rate; estimates exported-energy credit separately from actual utility bill credits.
- Records actual credit applied and actual carried-forward balance from utility bills, plus bill/meter reference.
- Added customer/project-linked printable net-metering reports through Document Manager.
- Data stored in existing settings backup; no IndexedDB schema migration. Service worker cache: v74.
- Philippine policy context: ERC Resolution No. 15, Series of 2025 amended net-metering rules and permits banking/rollover of credits subject to the rules; utility-specific forms, rates, technical evaluation and approvals must be confirmed with the serving DU. Estimates never establish approval to parallel or export.


## Build 0.10.56 — Net-Metering Savings & Self-Consumption Analysis
- Extended monthly net-metering ledger with PV generation and customer consumption inputs.
- Estimates self-consumed PV energy as the lesser of (PV generation minus grid export) and customer load; direct savings use the manually entered import energy rate.
- Separates direct self-consumption savings from estimated export credits and actual utility credits.
- Adds installed system price and annual maintenance assumptions to profile; summarizes recorded-period value, indicative annualized value and simple payback when sufficient data exists.
- Reports disclose incomplete data and annualization assumptions; no guaranteed bill savings or utility approval is implied.
- Uses existing settings storage; no IndexedDB schema migration. Service worker cache: v75.


## Build 0.10.57 — Net-Metering Application Document Tracker
- Added a per-profile checklist for common application documents and milestones, with statuses, document references/filenames and notes.
- Added readiness summary and printable customer submission checklist pack through Document Manager.
- Includes utility forms, bill/account proof, identity/authorization, design/SLD, equipment datasheets, inverter compliance, permits/inspection, utility agreement and metering/authorization records.
- Requirements are illustrative tracking prompts only; exact current DU/LGU forms and acceptance criteria must be confirmed locally. No utility submission or document upload is performed.
- Uses existing net-metering profile settings; no IndexedDB schema migration. Service worker cache: v76.


## Build 0.10.58 — Philippine Market Equipment Starter Catalog
- Added a one-click Philippine-market starter catalog import in Equipment Database.
- Seeds 20 named PV modules, hybrid/off-grid inverters, LiFePO4 batteries, DC/AC protection items, MC4 connectors and mounting accessories into Equipment Database and Inventory.
- Captures public Philippine seller/listing price references in PHP, source name, source URL and checked date (2026-12-12); all imported stock quantities start at zero.
- Avoids duplicate imports by brand + SKU. Existing stock, supplier assignments and user-entered records are not overwritten.
- Exact electrical datasheet values are intentionally not invented where the public listing does not publish them. Battery nominal voltage/capacity are populated only where the seller listing identifies them; calculated nominal kWh is documented in notes.
- Market prices are indicative public listing snapshots, not verified wholesale cost, binding quotes, or guaranteed Lemery/Taal availability. Confirm exact variant, datasheet, warranty, seller stock, delivery and VAT before quoting or purchasing.
- No IndexedDB schema migration; uses existing equipment/inventory records. Service worker cache: v77.


## Build 0.10.59 — PV System Types and Net-Metering Quotation Option

- Expanded the quotation generator PV system type selector to: Grid-tied (no battery), Off-grid (standalone), Hybrid (grid-interactive with backup), Grid-tied + AC-coupled battery, and Zero-export grid-tied.
- The selected PV system type is saved with the quotation and displayed in the customer-facing quotation, including when no BOM template has yet been added.
- BOM inverter inventory matching now uses Grid-tied Inverter, Off-grid Inverter, or Hybrid Inverter category according to the selected topology.
- Added an optional net-metering application assistance checkbox, service fee, and scope/notes field to the quotation. The fee is included in the quotation subtotal only when the option is selected.
- Net-metering option is blocked for off-grid and zero-export system selections. Grid-connected systems still require utility eligibility, technical approval and written authorization; selecting the option does not guarantee approval or permission to export.
- Quotation revisions restore the selected system type and net-metering option details.
- No IndexedDB schema migration; fields are saved within existing quotation records. Service worker cache: v77.
- Preliminary commercial quotation support only. Verify actual inverter topology, export controls, utility requirements and system design before issuing.

## Build 0.10.60 – Quick-add common appliances
- Added a quick-add selector to the Appliance & Load Profile Builder for common Philippine household and small-business loads: refrigerator, inverter refrigerator, LED bulbs, electric fans, televisions, Wi-Fi router/modem, laptop, desktop computer, rice cooker, electric kettle, water dispenser, washing machine, 0.5–2.0 HP air conditioners, microwave oven, 0.5 HP water pump, CCTV channel and phone charger.
- Selecting an appliance adds an editable row with an illustrative default wattage, hours/day and days/month. Users can change quantity and all values before calculating.
- Existing custom appliance entry, saved load profiles, quotations and sizing calculations are preserved.
- Defaults are planning estimates only; verify actual nameplate/manufacturer data or measured energy use. Motor/air-conditioner surge and inverter compatibility require separate checks.
- No IndexedDB schema migration; service worker cache updated to v78.


## Build 0.10.62 – Expanded PV System Build Library and Inventory-linked BOM
- Expanded quotation system BOM builder to 26 component groups, including PV modules, topology-specific inverter, AC-coupled battery inverter, batteries, mounting rails/feet/clamps/splices, DC combiner (when needed), PV DC isolators, string fuses, DC SPD, AC breakers/isolators/SPD, distribution board, battery disconnect, PV/battery/AC cables, grounding/bonding, PV connectors, cable management, export CT/meter, transfer switch (if required), and warning labels.
- Added 20 kW, 30 kW and 50 kW nominal size options alongside 3, 5, 6, 8, 10, 12 and 16 kW.
- Added inventory categories for grid-tied and AC-coupled battery inverters and balance-of-system components.
- Each selected inventory item displays brand, model/SKU, saved product description, supplier, current local inventory cost, stock, market price source and source URL. Selected BOM lines carry this provenance into saved quotations and printable inventory-linked BOM tables.
- Topology rules: off-grid and AC-coupled battery systems require a battery; AC-coupled systems also require an AC-coupled battery inverter; zero-export systems require an export meter/CT/controller inventory item.
- Main PV module and inverter are required. The template also requires common balance-of-system components; string fuses/combiner and transfer switch remain conditional based on final design.
- BOM quantities other than the preliminary PV module count are editable allowances, not engineering-derived quantities. User must calculate actual roof hardware, cable lengths, protection ratings, grounding and equipment quantities from approved drawings and site survey.
- No database schema migration; existing inventory and quotation records retained. Service worker cache updated to v80.
- Prices are drawn from saved inventory costs and source links; the builder does not invent missing brands/prices. Add verified products in Inventory first.
- JavaScript syntax and ZIP integrity checks passed. This is a preliminary quotation/BOM aid, not a construction design or engineering certification.


## Build 0.10.63 – Automatic equipment and materials quantity calculator

The quotation PV system BOM template now includes a preliminary quantity calculator. Inputs include modules per row, panel length, rail stock length, support spacing, confirmed PV string count, measured one-way PV/AC/battery cable routes, AC conductor count, grounding route allowance and desired nominal battery capacity/module capacity. It estimates module count, mounting rail length, roof support count, combined mid/end clamps, rail splice allowance, PV conductor meters, AC conductor-meters, grounding allowance, MC4 pairs, conduit allowance and battery module count. The result fills editable BOM quantity fields and remains linked to selected inventory items and quotation line pricing. These are planning allowances only; final takeoffs and all electrical/mechanical selections require site measurements, manufacturer instructions and qualified design review.

## Build 0.10.68 — Calculated PV BOM Generator (8–50 kW)
- Added a separate LiRod Calculated PV BOM Generator for 8, 10, 12, 16, 20, 30 and 50 kW systems.
- Supports grid-tied, off-grid, hybrid, AC-coupled battery and zero-export topology selections.
- Takes user-entered module wattage, row layout, panel length, rail stock length, support spacing, designed string count, measured PV/AC/ground/battery cable routes, battery target and conductor count.
- Generates preliminary module, mounting rail, roof support, clamp, splice, protection, battery, cable, grounding, connector, conduit, metering and labeling quantities.
- Matches each line to existing inventory categories, displaying brand/model, description, unit cost, line total, stock, shortage and supplier/source link when available. Unmatched categories remain explicit rather than being assigned invented products.
- Selects the lowest recorded inventory unit cost within each category; this is not a quality ranking or compatibility approval.
- Saves generated BOM snapshots in local settings (latest 100) and produces a printable branded internal BOM report through Document Manager.
- Internet reference BOMs remain separate and retain their source attribution.
- Quantities are preliminary. Cable sizes, protection ratings, MPPT/string design, structural loading, grounding, battery/BMS compatibility and utility requirements require project-specific engineering verification.
- No IndexedDB schema migration; service worker cache v86.


## Build 0.10.69 — Expanded Philippine PV Materials & Equipment Market Catalog
- Expanded the optional Philippine market catalog with additional Jinko, Trina, Seraphim, AE Solar and TCL Solar PV modules; SolaX, SRNE and Solis inverter listing references; and additional LVtopsun and Sunnix battery listing references.
- Added mounting rails, L-feet, mid/end clamps, rail splices, grounding lugs, PV cables, battery cables, THHN wire, DC MCB/MCCB, DC/AC SPDs, AC MCB/MCCB, AC isolator, conduits, conduit adapters, MC4 pairs, distribution boxes, battery lugs, split-bolt connectors and cable glands.
- Preserves source, source URL, price date, seller price basis, availability note and technical verification caveats per item. JFL Solar prices are marked VAT-exclusive; Solar Mall spreadsheet prices retain the seller-stated 21 June 2026 pricelist date.
- Items are imported with zero opening stock. Duplicate brand/SKU records are skipped; existing user inventory is not overwritten.
- Some seller listings have incomplete model codes, unclear price units or unavailable/pre-order status. Such entries are explicitly flagged and must not be treated as confirmed stock or engineering-compatible selections.
- No database schema migration; source and price provenance are stored on inventory/equipment records. Service worker cache updated to v87.
- JavaScript syntax and ZIP integrity checks passed. Market prices are reference snapshots, not guaranteed quotes; verify current price, VAT, freight, stock, warranty and datasheets with the seller.


## Build 0.10.70 — Searchable equipment catalog
- Added local search across equipment name, model, SKU, brand, category and market source.
- Added category, price-status and market/manual source filters, with live result counts.
- Unpriced items display as “Price not recorded / request quote” rather than a misleading zero price.
- Filtering is local/offline and does not alter inventory quantities or supplier records.
- Service worker cache: v89.

## Build 0.10.71 — Supplier price comparison register
- Added a local supplier price record form for exact product/model, brand, supplier, unit price, unit, date, source URL and price-basis notes.
- Added grouped comparison tables, sorted by recorded unit price for matching product/brand/unit entries.
- Price records are stored in `data.settings.supplierPriceRecords` (latest 1,000) and remain separate from inventory costs and stock.
- No supplier price, availability, VAT basis or compatibility is inferred. Users must verify exact specifications, quote validity, freight, MOQ and stock before purchase.
- Service worker cache: v90.


## Build 0.10.73 — Supplier Directory Expansion
- Expanded supplier records with website, product categories, delivery coverage, payment terms, delivery notes, status and internal verification/performance notes.
- Added local search across supplier name, contact details, categories, address and delivery coverage, plus status filtering and active/total counts.
- Existing supplier records remain compatible; missing new fields display as not recorded.
- Supplier records remain user-entered and are not independently verified. Do not treat directory presence as endorsement, confirmed stock or warranty assurance.
- Service worker cache: v92.


## Build 0.10.74 — Supplier Performance Scorecards
- Added per-supplier metrics derived from recorded purchase orders, receipts, supplier bills and payments: PO count, received/open orders, recorded received spend, on-time receipt ratio where dates exist, and outstanding bill balance.
- No subjective or externally asserted supplier ratings are generated. Missing expected/received dates are reported as unavailable, not assumed on-time.
- Scorecards are filtered with the supplier directory and update from local records.
- No automatic supplier status changes or purchasing decisions.
- Service worker cache: v93.


## Build 0.10.75 — Supplier Document Register
- Added supplier-linked document metadata register for business permits, BIR registration, product datasheets, warranty terms, conformity/test certificates, distributor authorization and accreditation records.
- Tracks issue/expiry dates, review status, optional HTTPS document reference, reviewer notes and reminders for expired or expiring-within-30-days records.
- Records are stored in existing local settings; no IndexedDB schema migration.
- This is a metadata/link register, not file upload or secure document storage. Verify originals and retain them in approved secure storage.
- No supplier is automatically verified based on document presence.
- Service worker cache: v94.


## Build 0.10.76 — Supplier Document Attachments
- Added local attachment upload for supplier document records (PDF, JPG, PNG, WEBP; maximum 10 MB per file).
- Attachments stored as Blobs in a dedicated IndexedDB object store; metadata remains linked to supplier document records.
- Added in-browser preview and download actions, plus attachment deletion with record removal.
- IndexedDB database upgraded from version 12 to 13; existing stores are retained and a new supplierDocumentFiles store is created.
- Attachments are device/browser-local and are not included in JSON/localStorage backups or cloud sync. Users must separately download important attachments and keep secure backups. Clearing browser data may delete attachments.
- Service worker cache: v95.


## Build 0.10.77 — Full JSON Backup Restore
- Settings now supports exporting a versioned LiRod SolarPro JSON backup and restoring a selected JSON backup.
- Restore validates the file structure and collection types, previews the record count, and requires confirmation before replacing local records.
- Supplier document register metadata is included through the settings data. This backup does not embed external originals or separately stored binary attachments.
- Restore writes records through the existing local persistence layer; export a current backup before restoring.
- Service worker cache: v96.

## Build 0.10.78 — Encrypted backups and local backup history
- Added passphrase-protected full-data backups using Web Crypto AES-256-GCM with PBKDF2-SHA256 (250,000 iterations), random 16-byte salt and 12-byte IV.
- Added encrypted `.lspbackup` restore with authentication/decryption, format and record-collection validation before confirmation and replacement.
- Added a local last-20 backup event history with timestamp, event type, filename and record count. The history stores metadata only; it does not retain backup files.
- Legacy JSON export/restore remains available. Encrypted backups do not include binary supplier attachments or external files.
- Passphrases are not stored. Loss of the passphrase means the encrypted backup cannot be recovered. Use HTTPS and store the file and passphrase separately.


## Build 0.10.79 — Backup health and in-app reminders
- Added a Settings dashboard showing the most recent recorded backup export, backup age, configured reminder interval, next reminder date and count of recorded exports.
- Added configurable in-app reminder intervals of 7, 14 or 30 days.
- Reminder status is derived from local backup history metadata; it does not verify file existence, integrity, off-device storage or recoverability.
- No background scheduling or push notifications are claimed. User must open Settings to view reminder status.
- No database schema migration; reminder preference is stored in existing settings.
- Service worker cache: v98.


## Build 0.10.80 — Supplier document attachments and encrypted backup inclusion
- Added optional PDF/JPG/PNG/WEBP supplier document attachments, maximum 10 MB each.
- Attachment binary data is stored in a dedicated IndexedDB object store (`supplierDocFiles`), separate from ordinary JSON business records.
- Added preview and download actions; deleting a supplier document register entry also deletes its linked attachment.
- Encrypted backup now includes locally stored supplier document attachment bytes in the encrypted payload.
- Encrypted restore validates attachment entries and restores the attachment store alongside business records. Legacy unencrypted JSON backups remain metadata-only for attachments.
- IndexedDB upgraded from version 12 to 13; existing stores are retained and a new attachment store is added.
- Attachments remain device-local until exported; browser data clearing can remove them. Encrypted backup may become large.
- Service worker cache: v99.


## Build 0.10.81 — Unified Document Center
- Added a central document index for generated business snapshots and supplier document records.
- Added folder filtering for customer, project, supplier, installation, and unlinked/general documents.
- Expanded search across document title, filename, customer, project, supplier, document type, and document number.
- Added a unified view of supplier attachment preview/download actions while retaining the original supplier document store.
- Added related revision-record visibility for generated snapshots; existing revision records are preserved and no new file versions are fabricated.
- No database schema migration. Existing generated document and supplier attachment stores remain unchanged.
- Service worker cache: v100.
- Important: customer/project folders are based on existing linkage fields; supplier documents are linked through supplier IDs. Installation folder uses the saved Installation category.


## Build 0.10.82 — Customer and project document uploads
- Added Document Center upload form for customer-linked, project-linked and general/unlinked files.
- Supports PDF/JPG/PNG/WEBP attachments up to 10 MB each, with preview, download and delete actions.
- Uses the existing IndexedDB attachment store; metadata is saved under `data.settings.generalDocuments`. No database schema migration.
- Encrypted backup now includes both supplier and customer/project/general document attachments; restore writes all attachments to the existing attachment store.
- Uploads are device-local and require IndexedDB. Legacy JSON backups remain metadata-only for binary files.
- Service worker cache: v101.
- This feature stores files; it does not verify signatures, permit validity, engineering adequacy or document authenticity.


## Build 0.10.83 — Document revision and review workflow
- Added revision uploads for customer/project/general Document Center uploads. Previous binary attachments are retained in IndexedDB and remain previewable/downloadable.
- Added revision history, change notes, revision numbering, and review status (Not reviewed, Pending approval, Approved, Rejected, Superseded, Archived).
- Reviewer name and review timestamp are stored as local workflow metadata. A new revision resets status to Not reviewed.
- Encrypted backups now include current and historical revisions for general documents.
- No database schema migration. Service worker cache v102.
- Review status and typed reviewer names are not verified e-signatures, identity checks, professional certifications, or technical approvals.


## Build 0.10.86 — Solar PV Owner’s Manual Generator
- Added project-linked owner manual drafts with local save/edit and print / Save as PDF.
- Includes system identification, normal operation, installer-confirmed shutdown/restart procedures, maintenance, warnings, support contacts and manufacturer references.
- Project quote details may prefill selected fields; all details require verification against the as-built system.
- Generic safety text does not provide a switching sequence; responsible installer must verify site-specific procedures.
- Drafts are saved in local settings and included in existing settings backup.
- Service worker cache: v105.


## Build 0.10.88 — Technician Mobile Field Service
- Added a mobile-friendly field service module linked to existing installation work orders and technician records.
- Records actual visit date, arrival/departure times, technician, work performed, outcome, follow-up date, checklist sign-off and optional customer acknowledgement.
- Supports up to three JPG/PNG/WEBP site photos per visit (1.5 MB each), stored in the local field visit record.
- Includes searchable/filterable visit history and printable field service reports with photo evidence.
- Data remains device-local; customer acknowledgement is a typed internal record, not a verified e-signature. Checklist entries do not constitute engineering or safety certification.
- Service worker cache: v107.


LiRod SolarPro Development Build 0.10.89

Build 0.10.89 adds the Technician Dispatch & Scheduling Dashboard. Create dispatch assignments linked to existing work orders and employee/technician records; record dispatch date, time window, priority, status and site/access notes; review daily workload by technician; search and filter dispatch history; update assignment status; and print a daily dispatch sheet. The app detects overlapping time windows for the same technician on the same date and asks for confirmation before saving a conflicting assignment. Completed and cancelled assignments are excluded from active conflict checks. This is a local planning aid only: it does not verify technician availability, travel time, customer access, qualifications, site readiness or safe work conditions, and it does not send dispatch notifications. Dispatch records are stored in existing local settings; no IndexedDB schema migration. Service worker cache v108.


## Build 0.10.90 — Technician Route Planner
- Added a daily route-planning module linked to existing technician dispatch assignments.
- Dispatchers select date and technician, review active stops, edit/confirm site addresses, enter optional manual travel-minute estimates to the next stop, and reorder stops.
- Opens the ordered stops in Google Maps Directions (or a single-location search) and prints a route plan.
- Address lookup uses work-order/project address fields when present; dispatcher confirmation is required. No live ETA, traffic, road-safety or route optimization is claimed.
- Route address, stop order and manual travel estimate are stored on the dispatch record in existing local settings. No database migration.
- Service worker cache: v109.


## Build 0.10.90 — Technician Route Planner
- Added a daily route-planning module linked to existing technician dispatch assignments.
- Dispatchers select date and technician, review active stops, edit/confirm site addresses, enter optional manual travel-minute estimates to the next stop, and reorder stops.
- Opens the ordered stops in Google Maps Directions (or a single-location search) and prints a route plan.
- Address lookup uses work-order/project address fields when present; dispatcher confirmation is required. No live ETA, traffic, road-safety or route optimization is claimed.
- Route address, stop order and manual travel estimate are stored on the dispatch record in existing local settings. No database migration.
- Service worker cache: v109.


## Build 0.10.90 — Technician Route Planner
- Added a daily route-planning module linked to existing technician dispatch assignments.
- Dispatchers select date and technician, review active stops, edit/confirm site addresses, enter optional manual travel-minute estimates to the next stop, and reorder stops.
- Opens the ordered stops in Google Maps Directions (or a single-location search) and prints a route plan.
- Address lookup uses work-order/project address fields when present; dispatcher confirmation is required. No live ETA, traffic, road-safety or route optimization is claimed.
- Route address, stop order and manual travel estimate are stored on the dispatch record in existing local settings. No database migration.
- Service worker cache: v109.


## Build 0.10.91 — Technician Performance & Productivity
- Added a technician dashboard filtered by date range and individual technician.
- Summarizes saved dispatch assignments, Completed dispatch status, open assignments, field-service visits, customer acknowledgement records, checklist item counts, attendance shifts and attendance hours.
- Includes a printable report and labels each metric by its source record type.
- Attendance hours are calculated from attendance records only; dispatch duration and field-visit arrival/departure are not added, preventing double counting.
- No new database schema or migration; uses existing dispatch, field visit, employee and attendance records.
- Service worker cache: v110.

## Build 0.10.92 — PV Sample Build Library & ATS Inclusion
- Expanded the PV build library UI to cover planning templates for 3, 5, 6, 8, 10, 12, 16, 20, 30 and 50 kW.
- Added configurable preliminary BOM generation by topology, module wattage and phase, with mounting hardware, electrical protection, cabling allowances, grounding, conduit, connectors, labels, monitoring and accessories.
- Added an ATS line to every public reference build where it was not already present, explicitly marked as a LiRod planning allowance (not source-listed or source-priced).
- Added ATS allowance to every calculated BOM generated by the scalable BOM generator.
- Added save, quotation-draft copy and print/PDF workflows for planning sample builds; prices remain blank until sourced.
- Important: ATS inclusion is a BOM planning requirement from the user, not a declaration that an external ATS is required in every topology. Standard grid-tied systems may not require an ATS; hybrid/off-grid inverters may have integrated transfer/bypass functions. Verify the exact source topology, ratings, pole/neutral switching, interlocking and manufacturer instructions before procurement or installation.
- Public source BOMs remain distinct from LiRod planning templates. No unsupported market prices or seller quantities were fabricated for missing system sizes.


## Build 0.10.93 — Philippines PV Market Price Index
- Added a searchable, category-filtered public price index for PV modules, inverters, batteries, mounting, PV cable, DC/AC protection, metering, switching, SPDs, RCCBs and ATS.
- Added published hybrid installed-package benchmarks for 5–18 kW where seller pages disclose configurations and starting prices.
- Each market row retains seller, source URL, price basis and model caveats; exported CSV is dated 2026-12-13.
- Public price references are not inventory cost updates, quotations, verified stock or engineering approvals.
- Existing sample BOM library and ATS conditional-inclusion policy retained.
- Service worker cache: v112.


## Build 0.10.94 — Supplier-Specific PV Build Comparison
- Added two source-transcribed, itemized Beyond Power Asia hybrid BOMs: 12 kW and 16 kW, including published line quantities, line amounts, package totals and ATS lines.
- Added GetSolar Philippines package configuration/price benchmarks from 5 kW through 16 kW.
- Added Northlight Energy Solutions hybrid package benchmarks through 31.5 kW using the supplier's stated 5 Dec 2026 pricing basis.
- Supplier package scopes are retained; VAT, delivery, installation and other exclusions are not normalized or silently reconciled.
- ATS is only called supplier-included when the source explicitly discloses it. Other supplier records say not individually disclosed.
- No unsupported 30 kW or 50 kW supplier BOMs were invented.
- No inventory or quotation prices are automatically updated.
- Service worker cache: v113.

\n\n## Build 0.10.95 — Interactive Supplier Comparison Calculator
- Added an interactive A/B calculator for the two source-itemized Beyond Power Asia hybrid packages already documented in Build 0.10.94.
- Compares package prices, PV array, inverter, battery, ATS disclosure, source line quantities and amounts, and source item labels.
- Exact labels are compared as exact labels only; no technical equivalence is inferred for differently named items.
- Separates equipment-like line amounts from explicitly named installation/labor and shipping lines. Applies the editable default 20% LiRod markup only to the equipment-like subtotal, not to labor, shipping or complete package totals.
- VAT adjustment is optional and unchecked by default; it is offered only for the source records marked VAT exclusive. Manual delivery/provincial travel adjustments default to zero and must be entered by the user.
- Displays missing/disclosed source line items, original supplier links, and the package price difference after optional user-entered adjustments.
- No inventory, quotations, customer records or supplier records are changed. No database migration.
- Comparison remains preliminary: confirm current seller pricing, VAT, delivery, item models/ratings/quantities, technical equivalence and installation scope directly with suppliers. The equipment-like subtotal is not a supplier-issued equipment-only quotation.
- Service worker cache: v114.

\n\n## Build 0.10.96 — Supplier Comparison Report Export
- Added CSV export of the active A/B comparison, including package prices, optional VAT and delivery adjustments, source-line amounts and quantities, missing-line status, equipment-like subtotal, labor, shipping and editable LiRod markup calculation.
- Added a print-ready comparison report with a browser Print / Save as PDF action.
- Report uses current calculator selections and user-entered assumptions; no database or quotation records are changed.
- Print opens a separate browser tab/window; if blocked, allow pop-ups for the app and retry.
- Technical equivalence is not inferred from exact matching labels. Confirm item model/rating/specification and seller scope.
- No database migration. Service worker cache: v115.


## Build 0.10.97 — Phase 5 QA Correction
- Corrected the service-worker cache identifier to `lirod-solarpro-v116`. QA inspection found the Build 0.10.96 package still contained `v113` despite the README noting `v115`; the old cache identifier could prevent the expected cache refresh.
- No database schema or business records changed.
- Phase 5 remains in progress pending runtime testing on actual iPhone Safari, offline behavior, data persistence, backup/restore, PDF/CSV exports and security review.


## Build 0.10.98 — Document export QA update
- PDF now uses the browser's native print-to-PDF renderer so proposal HTML/CSS branding, tables, colors and layout are retained.
- Print stylesheet adds A4 page sizing, print-color preservation, table header repetition and page-break safeguards.
- Word (.docx) and Excel (.xlsx) download options remain available from the document toolbar.
- Service-worker cache bumped to v117 to ensure clients fetch the updated export code.
- QA status: candidate build; physical iPhone PDF/Word/Excel export verification still required before release.


## Build 0.10.98 — All document formats QA update
- PDF uses the browser print pipeline with A4 print styling to preserve the document layout.
- DOCX export now generates structured Word paragraphs, heading styles, and formatted tables.
- XLSX export now generates a styled workbook with title, readable column widths, frozen panes, and table data.
- Service-worker cache updated to v118.


## Build 0.10.99 — Document export QA revision

- PDF continues to use the browser print dialog to preserve the branded HTML/CSS layout.
- Word (.docx) and Excel (.xlsx) export scripts now include all required helper functions in the generated document window.
- DOCX/XLSX downloads use the iOS share sheet when supported, allowing Save to Files; standard browser download remains the fallback.
- Service-worker cache advanced to v119.
- QA candidate only: test PDF pagination, DOCX layout, XLSX opening and values on iPhone before release.
