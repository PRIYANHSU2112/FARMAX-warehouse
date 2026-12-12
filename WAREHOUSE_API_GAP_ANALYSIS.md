# FARMAX Warehouse — API gap analysis and implementation plan

Date: 2026-12-11 · Status: **for review — nothing has been implemented or changed**

Compared: the new Figma export (`Documents/FarmX Warehouse new`, 224 PNG, no PDF), the existing Warehouse UI
(`farmX-warehouse-main`), and the backend (`backend/services`: warehouse-service, quality-service,
vendor-service, plus the auth and notification routes the account screens use).

---

## 0. Summary

### 0.1 The four findings that matter most

1. **The Warehouse UI calls no real API today.** Its 235 pages get their data from mock files. The 36 endpoint constants in
   `src/constants/api.ts` are placeholders (`/wms/auth/login`, `/wms/dashboard/overview`, `/wms/ops/:key` …) and
   28 of them do not exist in the backend. The HTTP client sends cookies only: no Bearer token, no
   `{ data, meta }` envelope handling, no token refresh. So the first job is the UI data layer, not the backend.
2. **The backend already covers most of the new Figma.** Of 1,036 endpoints reviewed, **778 can be used as they
   are**, **88 need a request or response change**, **12 exist but have no warehouse-panel access**, and
   **34 new endpoints** are needed now (29 GET, 4 POST, 1 PUT). A further 17 new endpoints depend on decisions
   listed in 0.3.
3. **Some Figma frames contradict each other or the business rules already built.** The biggest: frame 07.06
   lets the warehouse type invoice lines, prices and payment terms, while the backend issues invoices
   automatically, prepaid only, and never edits them (and the Figma module 09 says the same: "view automatically
   generated invoice"). These need your decision before any build (section 0.3).
4. **Three areas in the Figma have no backend at all and are Future work:** Planning & Reports (forecast,
   planning cycle, scheduled reports), staff attendance / productivity / incentives, and route optimisation
   with live vehicle telemetry. They are listed as Future, not as done.

### 0.2 Exact counts

Reviewed set: every admin route of warehouse-service (915), quality-service (44) and vendor-service (44), plus
the account routes of auth-service (21) and the user routes of notification-service (12) = **1,036 endpoints**.
789 of the first 1,003 are also registered a second time for the warehouse panel (`/v1/wms/*` 750,
`/v1/quality/*` 39), so 1,825 route registrations were read in total.

| Class | Count | Meaning |
|---|---|---|
| Reusable without change | **778** | 749 warehouse/quality + 29 account/notification. Route exists, the panel can reach it, no field gap found. |
| Needs request/response change | **88** | 84 warehouse/quality + 4 account/notification. By method: 66 GET, 13 POST, 5 PATCH, 4 PUT. Listed in section 4. |
| Exists, needs warehouse-panel read access | **12** | 11 vendor-settlement reads + the approval-rules read. Section 8. |
| Admin-only and should stay admin-only | **26** | Approve / reject decisions and master-data writes. The Figma agrees: "Super Admin approves". |
| Not shown on any new-Figma frame | **132** | Routing rules, ATP, valuation, cutover, admin metrics, settlement writes. Kept untouched. |
| **Total reviewed** | **1,036** | |
| New endpoints needed now | **34** | 29 GET, 4 POST, 1 PUT, 0 PATCH, 0 DELETE. Section 5.1. |
| New endpoints that depend on a decision | **17** | 4 GET, 13 POST. Section 5.2. |
| Future modules (not specified yet) | about 30 | An estimate only. Section 5.3. |

Separately, one change cuts across many lists: **117 list endpoints page by cursor; 44 of them also accept a
page number; 73 are cursor-only**, while the Figma tables show page numbers and "Showing 1–5 of 28". Only 5
lists accept a sort order. See decision D8.

How the classes were decided: response fields were compared with the Figma columns for the main list, detail
and KPI route of every screen (about 150 routes). The remaining routes (actions, PDFs, exports, lookups) were
classified from their path, parameters, body keys and summary. No service was started and no API was called,
so "reusable" means "the contract matches the Figma", not "tested live".

### 0.3 Decisions needed from you before build

| # | Question | Figma says | Backend today | Recommendation |
|---|---|---|---|---|
| D1 | Manual invoice wizard (frame 07.06) | Warehouse edits invoice lines, unit price, GST %, payment terms "7 days" | Invoice is issued automatically at gate-out, prepaid only, immutable | Do **not** build manual invoicing. Show the documents read-only with retry, print and e-way/LR entry (already built). |
| D2 | "Create PO", "Send for Approval", "Process Settlement" buttons (frames 180, 125) | Polished frames show them; study frames say "manager cannot place or approve PO", settlement is "View" | Manager submits a refill request; admin approves; PO is issued on approval; settlement is admin-only | Manager submits and tracks only. Hide the three buttons by permission. |
| D3 | GRN approval step with comments (frame 175) | GRN goes Pending Approval → Approve & Generate / Reject, with a comment thread | GRN is posted in one step once the checklist passes; no approver, no comments | Decide if a second person must approve a GRN. If yes: 5 new endpoints + 1 approval rule. |
| D4 | Label reprint approval (frame 050) | Reprint is a request with "Approval Required" | Reprint is direct, a reason is mandatory, every reprint is logged | Keep direct reprint with reason, unless you need a second approver. If yes: 4 new endpoints. |
| D5 | Supplier invoice and accounting verification (frames 071, 140) | Per-GRN invoice match, "Approve & Post", document ledger with Verified / Pending / Rejected | No supplier-invoice record exists. Accounting stock = posted GRNs | Decide who owns this (warehouse or finance) and where it lives. If built: 6 new endpoints + new tables. |
| D6 | Reconciliation session (frame 075) | Session with a team of 4, pause / complete, per-aisle progress | Cycle counts exist, one counter per count, no pause | Treat a session as a zone cycle count with several counters. 2 new endpoints + 2 changes. |
| D7 | Substitution during picking (frame 103) | "1 Substitution (approved)" | Only a batch change of the same SKU exists | Support same-SKU batch change only. A different SKU changes price and tax, so it needs an order amendment. |
| D8 | Page numbers on tables | Page numbers, totals, rows per page | 73 lists are cursor-only (next page only, no total) | Add `page` + `total` to the lists the Figma shows with page numbers; keep cursor for scans and logs. |
| D9 | Conflicting sidebar versions | Module 06 has a 4-item and a 10-item menu; 07 has four different menus; 09 has a 9-item and a 7-item menu; 03 has two | — | Tell me which menu is final. The APIs are the same either way; only the UI routes change. |
| D10 | Signup page in the UI | Not in the Figma | Staff are invite-only (`/auth/invitations/accept`) | Remove the signup page; add "accept invitation". |
| D11 | Bank account on Add Warehouse (frame 141) | Account holder, account number, IFSC, bank proof | Warehouse has GSTIN only, no bank fields | Do not store bank details on a warehouse unless there is a payout to it. If needed, store encrypted like vendor payees. |
| D12 | Generic "Assign Team Task" wizard (frames 001–003) | A free-form TASK- record; the frame itself says "front-end demonstration; no backend record" | Tasks are typed (pick, pack, put-away, count, replenish) | Keep typed tasks. Do not add a generic task record now. |
| D13 | "Create Batch", "Add Another Product" on a vendor shipment, manual "Create GRN" | Buttons exist on polished frames; study frames say the vendor owns the ASN | Batches are created at receiving; the GRN comes from a receiving | Hide "Create Batch" and "Add Another Product". Map "Create GRN" to the receiving flow (start → count → confirm → GRN). |
| D14 | When labels are generated | "Print only after GRN / QC release"; source is an approved GRN | Labels are generated per consignment line after receiving is confirmed, before the GRN | Keep the data model; add a setting that blocks printing until the GRN is posted. |

### 0.3a Decisions taken (2026-12-11)

| # | Your answer | What it means for the build |
|---|---|---|
| D1 | Read-only | No manual invoicing. Documents screen uses the existing routes. |
| D2 | Request only | Manager submits and tracks refill requests. PO and settlement buttons hidden. |
| D3 | Yes, approval + comments | Build N35–N39, approval-rule subject `GRN`, admin approval queue. |
| D4 | Needs approval | Build N40–N43, approval-rule subject `LABEL_REPRINT`. Direct reprint routes become request-only for the panel. |
| D5 | Build, finance approves | Build N44–N49 with new supplier-invoice tables. Warehouse captures; finance / admin verifies and posts. |
| D6 | Count + team + pause | Build N50–N51 and C30 (several counters per count). |
| D7 | Same product only | Batch change of the same SKU only. No SKU substitution. |
| D8 | Page numbers + total | X1: add `page` + `total` to the cursor-only lists that the Figma shows with page numbers. |
| D9 | Main menu frame | UI uses the 14-module menu with all submenus. No API effect. |
| D10 | Remove signup | UI removes signup, adds accept-invitation. No API effect. |
| D11 | Store, encrypted | New: encrypted warehouse bank account, masked read, admin-only full view (2 endpoints). |
| D12 | Add free-form task | New: generic team task (create, list, detail, update, cancel — 5 endpoints, 1 table). N02 includes them. |
| D13 | Build all three | New: create batch by hand, add a product line to a vendor shipment at the gate, one-form Create GRN (3 endpoints). |
| D14 | Setting, default on | `printAfterGrn` in label print settings (C19), default on. |
| Database | Neon as well | Migrations and `db:seed` go to the local test database first, then to Neon. |
| Scope | Now + decisions | 88 changes, 34 new, all decision items. Section 5.3 stays Future. |
| Execution target (2026-12-12) | Backend & Admin only (no Warehouse UI integration) | Keep every item in this plan intact (nothing removed); **do not integrate or wire `farmX-warehouse-main` UI yet**. Implement all planned API, DB/seed, and UI screen/queue work **only in `backend` and `admin-panel`**. |

With these answers the new-endpoint total is 34 + 17 + 10 (D11, D12, D13) = **61**.

### 0.4 Reading guide

- Paths are written without the `/v1/wms` prefix: `gate/asns` means `GET /v1/wms/gate/asns` for the warehouse
  panel and `/v1/admin/wms/gate/asns` for the admin panel. Quality routes are `/v1/quality/*`. Warehouse master
  routes exist only at `/v1/admin/warehouses/*` (see 8.2).
- `#147` is a Figma frame number. Appendix B maps every number to its file name.
- Status words used in the tables:
  **Ready** = existing API fits · **Change Cnn** = existing API needs the change listed in section 4 ·
  **New Nnn** = new endpoint in section 5 · **Decision Dn** = blocked on 0.3 · **Future** = no data source
  or not specified; not part of the immediate work.

---

## 1. Figma inventory

### 1.1 Files

224 PNG files, no PDF. Every file was opened. 5 sidebar files are byte-identical copies, 3 more show the same
sidebar, 1 frame is blank, 1 is an unused sidebar draft, 9 are flow labels (arrows between screens).
Two drawing styles are mixed: finished ("polished") screens, and "study frames" marked with W-codes and the
note "UX prototype / fictional sample data". Six files are wide strips holding 5–9 study frames each.

### 1.2 Sidebar: 14 modules

The menu frame lists 129 submenu entries; its footer text says "14 modules / 132 sidebar entries".

| # | Module | Submenus in the menu frame | Files | Notes |
|---|---|---|---|---|
| 01 | Dashboard | Warehouse Overview, Real-time Stock, Order Status, Alerts & Notifications, My Team Dashboard, Stock Ownership, SLA & Performance | 25 | Plus Action Center tabs and a 3-step "Assign Team Task" wizard |
| 02 | Inbound Operations | Inbound Overview, Inbound ASN, Gate Entry & Weighbridge, Dock Scheduling, Receiving QC, GRN & Consignments, QR Generation & Printing, Put-away & Storage | 73 | Largest module; 9 of the files are flow labels |
| 03 | Inventory Management | Stock Overview, All Stock, Product & Batch Details, Reserved Stock, Stock Depletion Alerts, Stock Ownership, Movement History, Storage Locations, Stock Status, Cycle Count | 19 | One file is a strip of 8 study frames. A second menu version: Physical Stock, Accounting Stock, Batch & Location, Reconciliation |
| 04 | Stock Refill & Procurement (new) | Low Stock Alerts, Monthly Restock List, Create Refill Request, Stock Planning Dashboard, Reorder Rules, Forecast & Demand, Replenishment Suggestions, My Refill Requests, Procurement Status / PO Tracking, Expected PO Deliveries | 13 | Frames exist for 8 submenus; none for Forecast & Demand and Replenishment Suggestions |
| 05 | Order Fulfilment | New Orders, Warehouse Allocation, Stock & FEFO Allocation, Assign Tasks, Processing Orders, Dispatched Orders, Delivered / Fulfilled, Order Exceptions, Split / Partial Orders, Order Holds, Compliance & Payments, Scheduled / Bulk Orders | 15 | |
| 06 | Picking & Packing | Picking Queue, Pick List, Scan & Pick, Picking Exceptions, Completed Picks, Packing Queue, Pack & Verify, Packing Completed, Wave / Zone Picking, Pick Path & Cartonisation | 13 | Polished frames use a 4-item menu (Overview, Picking Queue, Packing List, Packing Exceptions) |
| 07 | Dispatch & Delivery | Dispatch Dashboard, Ready for Dispatch, Assign Logistics Partner, Delivery Schedule, Dispatch Checklist, Scan-out & Handover, Live Tracking & POD, Failed Delivery, Courier / Outward Gate, Delivery Notifications, Trips & Fleet Overview | 14 | Three other menu versions, one with 14 steps "07.01–07.14" |
| 08 | Warehouse Transfers | Transfer Dashboard, Create Transfer, Transfer Approvals, Transfer Pick & Scan-out, In-transit Transfers, Destination Receiving, Completed Transfers, Transfer Documents, Replenishment Transfers, Transfer Variances | 11 | 1 polished + 10 study frames |
| 09 | Quality & Compliance | Sampling & COA, Cold Chain, Quarantine & Expiry, Batch Recall, Exceptions & Investigation, Compliance Dashboard, Invoices / E-way Bills, Licences & Prescriptions, Registers & Audit Export | 2 | 1 polished frame with a 7-item menu + 1 strip of 9 study frames |
| 10 | Returns & Reverse Logistics | Return Requests, RTO & Reverse Pickup, Return Receiving, Return QC, Return Disposition, Refund/Credit Note Status, Return to Vendor | 2 | 1 polished + 1 strip of 7 study frames |
| 11 | Vendor & Settlement | Vendor Stock, Ownership Rules - View, Vendor Payables - View, Settlement Status - View, Consignment Ageing, Deductions & Statements, Vendor Portal Overview | 2 | 1 polished + 1 strip of 7 study frames. Read-only for the warehouse manager |
| 12 | Planning & Reports | Inventory Planning, Reports Dashboard, Operational Reports, Inventory Reports, Logistics Reports, Vendor Reports, Finance Reports - View, Custom / Scheduled Reports | 2 | 1 polished + 1 strip of 8 study frames. Mostly generic chart placeholders |
| 13 | Team & Tasks | Warehouse Team, My Tasks / Staff Tasks, Task Priorities & SLA, Shifts & Attendance, Productivity, Incentives - If Enabled, Task Reassignment, Pending Approval Requests | 5 | No frame for Incentives or Task Reassignment |
| 14 | Warehouse Setup | All Warehouses, Storage / Dock Configuration, SKU & Vendor Master - View, Logistics / Bin Master, Reason Codes / Numbering, Labels / Printers / Devices, Users & Permissions - View, Approval Rules - View, Audit Log, Notifications & Language, System / Offline Status, Integration Status | 8 | Includes 1 strip of 9 study frames and the 5-step Add Warehouse wizard; no frame for SKU & Vendor Master |
| — | My Account | Profile, Security & Login, Notifications, Preferences, Account Activity | 9 | Not in the sidebar; opened from the user menu |
| — | Components | Sidebars, menu, sidebar draft, blank | 11 | No functional content |

The file counts add up to 224. A few files serve two modules and are counted under the first.

### 1.3 Things that appear on many screens

| Element | Where | Backend support today |
|---|---|---|
| Warehouse switcher + "All Warehouses" | Header of every screen | `me` returns the warehouses the user may see, `canSeeAll`, `defaultWarehouseId`. Ready. |
| Global search (batch / bin / order / vehicle) | Header | `search?q=`. Ready. |
| Scan box (QR / barcode) | Most operational screens | `scan?code=` and `labels/resolve`. Ready. |
| Bell with unread count | Header | `/v1/notifications/unread-count`, `/v1/notifications`, live stream. Ready. |
| Date range, "Today", "Last 7 days" | Most dashboards | Most KPI routes accept `from`, `to` or `date`. Check per screen in section 2. |
| "+4.2% vs yesterday" on KPI cards | About 40 KPI rows | Only `dashboard/kpis` and `fulfilment/dashboard/kpis` return deltas. Everything else needs a daily snapshot. |
| Page numbers, rows per page, total | About 45 tables | See D8. |
| Export CSV / PDF / Print | Most tables | Many `export.csv` and PDF routes exist; `exports` handles large async exports. |

---

## 2. Screen-by-screen mapping

One table per module. "Existing UI" names the page folder under `src/app/(panel)`. Every existing page is
mock-only, so that column tells you which page gets re-wired, not that it works.

### 2.1 Module 01 — Dashboard

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Warehouse Overview (#005–007) | KPIs physical / accounting / variance / orders, new / picking / packing / dispatch | `dashboard/kpis`, `fulfilment/dashboard/status-strip` | Ready | `dashboard` |
| — Stock reconciliation card | Physical, accounting, difference, end-of-day status | `stock/accounting/reconciliation` | Ready | `dashboard/reconciliation` |
| — Capacity & load | Used / total **pallet positions** | `dashboard/ops-cards` gives occupied bins and %, not pallets | Ready in bins; pallets are Future | `dashboard` |
| — Stock by category / brand | Bars with toggle | `stock/landing/by-category` | Ready | `dashboard` |
| — Ops cards | Inbound & gate, put-away, pick & pack, dock, storage & expiry | `dashboard/ops-cards` | Ready | `dashboard` |
| — Inbound manifest snapshot | Vehicle, vendor, material, units, stage, ETA, dock | `gate/shipments` | Ready | `dashboard/shipments` |
| — Live alerts | Text, reference, age | `alerts`, `alerts/counts`, `alerts/:id/acknowledge` | Ready | `alerts` |
| Connected journey (#004) | Stepper with counts per inbound stage | `receiving/overview`, `gate/summary`, `labels/queue/kpis`, `putaway/tasks/summary` | Ready (4 calls) | `dashboard/smart` |
| Real-time Stock (#008–010) | KPIs, 7-day in/out chart | `stock/accounting/kpis`, `dashboard/movement-trend` | Ready | `dashboard/stock` |
| — By category, **subcategory**, brand | Share bars | `stock/landing/by-category` (root category or brand only) | Change C03 | `dashboard/stock` |
| — Live inventory list | Physical, **accounting**, **days**, **movement status** per SKU; filters status, category; export | `stock/products`, `stock/products/export.csv` | Change C01 | `dashboard/stock` |
| Order Status (#011–013) | KPIs, journey, orders with **priority tag** | `fulfilment/orders/kpis`, `fulfilment/orders`, `fulfilment/ops/orders` | Change C04 | `dashboard/order-status` |
| Alerts & Notifications (#014) | Action list by severity, recent notifications | `alerts`, `/v1/notifications` | Ready | `alerts` |
| My Team Dashboard (#015–016) | Team on shift, active tasks, pending, completed today | none | New N01 | `dashboard/team` |
| — Team workload table | Employee, role, assigned, **completed**, pending | `fulfilment/operators` | Change C05 | `dashboard/team` |
| Action Center · Alerts tab (#017) | Type, detail, warehouse, severity, raised | `alerts` | Ready | `alerts` |
| — Notifications tab (#018) | List | `/v1/notifications` | Ready | `alerts` |
| — My Task tab (#019) | Task id, title, priority, due, status | `floor/my-tasks`, `floor/my-stats` | Ready | `dashboard/role` |
| — Staff Task tab (#020) | Staff, role, assignment, due / SLA, status; reassign | no single list across task types | New N02 (read); reassign uses the existing per-type PATCH | `team/tasks` |
| — Approvals tab (#021–023) | Refill request, product, qty, submitted to, status; create refill drawer | `stock/restock-requests` (+ create, submit) | Ready | `in-stock/restock/requests` |
| SLA & Performance (#024) | On-time %, order accuracy, dock-to-stock, C&F efficiency; trend; comparison by location | `dashboard/sla`, `dashboard/sla/breaches`, `fulfilment/dashboard/warehouse-performance` | Ready for on-time and dock-to-stock. Order accuracy, pick accuracy and cold-chain pass % are returned as `future` | `dashboard/sla` |
| — SKU forecast & movement | Counts of low / fast / moderate / slow / dead SKUs | `dashboard/velocity` | Ready for counts; forecast is Future | `dashboard/sla` |
| Stock Ownership (#025) | SOR / purchase KPIs, split donut, by-SKU table | `stock/ownership`, `stock/ownership/kpis`, `stock/ownership/ageing` | Ready (movement-class column needs C01/C02) | `dashboard/ownership` |
| Assign Team Task wizard (#001–003) | Generic task with items and documents | none | Decision D12 | — |

### 2.2 Module 02 — Inbound Operations

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Inbound Overview (#178, #026) | 6 KPIs incl. QR pending; shipments tabs; active consignment card | `receiving/overview`, `gate/shipments`, `gate/shipments/counts`, `gate/asns` | Change C13 (KPIs), Ready (lists) | `inbound/dashboard`, `inbound/expected` |
| ASN Submitted (#028) | KPIs received / matched / unmatched / verified; ASN table; detail panel | `gate/asns`, `gate/asns/summary`, `gate/asns/:id` | Change C06 (document state, hold, "Verified" label) | `gate/asn` |
| Vendor ASN Details (#029, #212) | Transport, declared items with ownership and consignment no., documents | `gate/asns/:id`, `gate/asns/:id/documents` | Ready | `inbound/asn-review` |
| Shipment Items & Documents (#030, #033) | Manifest; mandatory document checklist with preview | `gate/shipments/:id`, `gate/shipments/:id/lines`, `gate/documents/:docId/preview` | Ready | `inbound/shipments/[id]` |
| Verify ASN / Match PO (#031, #032) | Link PO, confirm | `gate/asns/:id/match`, `gate/purchase-orders`, `gate/asns/:id/convert` | Ready | `gate/asn` |
| Request Missing Documents (#034) | Missing document, message | `gate/asns/:id/request-document` | Ready | `inbound/asn-review` |
| Send ASN Reminder (#035) | Channel (vendor portal / email), message | none | New N30 | — |
| Place Shipment on Hold (#036) | Hold reason, notes (before arrival) | hold exists only after gate entry | New N31, N32 | — |
| Consignment Timeline (#037) | Events before arrival (submitted, matched, LR requested) | timeline exists only per gate entry | New N04 | — |
| Request correction (#212) | Ask the vendor to fix the ASN | none | New N33 | — |
| Gate Queue (#039) | KPIs with delta; status donut; activity; queue tabs Cleared / Expected / On Hold / At Gate / Weighbridge / Dock Schedule | `gate/summary`, `gate/status-mix`, `gate/activity`, `gate/entries/live`, `gate/shipments`, `gate/appointments` | Change C09, C11 | `gate` |
| Vehicle Arrival & Check-in (#207, #042) | ASN, vehicle, driver, vendor, appointment, arrival, **transporter**, **seal number**, documents | `gate/arrivals`, `gate/entries` (POST), `gate/shipments/:id/documents` | Change C07 | `gate/entry` |
| Gate Document Verification (#171) | 5 documents with numbers, validity, file; decision | `gate/entries/:id/documents`, `gate/documents/:docId/verify` | Ready | `gate/documents` |
| Weighbridge Measurement (#217) | Gross, tare, net, operator, photo; variance banner | `gate/entries/:id/weighments` (GET, POST), `gate/weighbridge/lookup`, `gate/scales` | Ready | `gate/weighment` |
| — Measurement history | Weighing no., vehicle, weights, variance, operator — across vehicles | per-entry history only | New N05 | `gate/weighbridge` |
| Gate Variance (#172) | Expected vs actual, tolerance, **variance type**, reason, remarks | `gate/entries/:id/reconciliation`, `gate/entries/:id/hold` | Change C08 | `gate/variance` |
| Gate Approval / Decision (#170) | Documents, weighbridge result, **seal condition + photo**, checklist; approve / hold / assign dock | `gate/entries/:id`, `…/approve`, `…/block`, `…/hold`, `…/hold/resolve` | Change C07 | `gate/approval` |
| Inward Gate Pass (#040) | Pass with QR; print, PDF | `gate/entries/:id/passes`, `gate/passes/:passNo/pdf`, `…/handover` | Ready | `gate/pass` |
| Gate Entry Details (#041, #197) | Driver, PO, origin, load, checklist, manifest, milestones, live route | `gate/entries/:id`, `gate/entries/:id/timeline` | Ready. "Processed via OCR" is Future | `gate/shipments/[id]` |
| Security log (#028 tab) | Visitors, checks, outward material | `gate/visitors`, `gate/security-checks`, `gate/outward-materials`, `gate/security/summary` | Ready | `gate/security` |
| Dock Scheduling (#043, #149) | Dock tiles, KPIs, **month calendar**, vehicle card with **unloading minutes, storage need, priority** | `gate/appointments` (+ `bays`, `slots`, `summary`), book / reschedule / cancel | Change C10 | `gate/dock` |
| Receiving Queue (#027, #044) | KPIs yet-to-receive / in progress / pending QC / QC passed / QC hold; filters date, vendor, **category** | `receiving`, `receiving/counts` | Change C12 | `receiving` |
| Receiving Workspace (#194) | Shipment card, progress, lines with received / damaged qty, scan, **temperature**, evidence, notes | `receiving/:id`, `receiving/:id/lines` (PUT), `receiving/:id/challan`, `receiving/:id/staging` | Change C14, C16 | `receiving/workspace` |
| Receiving Item Verification (#193) | Lines with batch, expiry, **scan status**, discrepancy; save draft; submit for QC | `receiving/:id/lines`, `receiving/:id/confirm`, `receiving/:id/blind/*` | Change C14 | `receiving/items` |
| QC Inspection (#192, #063) | Checkpoints with **specification**, result, remarks; **inspector**; **evidence**; approve / reject | `receiving/:id/inspection` (GET, PUT), `…/inspection/decide`, `/v1/quality/specs/:variantId` | Change C15 | `receiving/inspection` |
| QC Discrepancy Review (#191, #051) | Damaged / short / excess totals; reason code, comments, evidence | `receiving/variances` (list, detail, edit, submit, resolve, vendor-response) | Ready. Approve / reject stay admin-only | `receiving/variances` |
| GRN & Consignments Overview (#174) | 5 KPIs with delta, receiving trend (qty and consignments per day), supplier donut, tabs, exception alerts | `receiving/overview`, `receiving/counts`, `receiving/vendor-scorecard` | Change C13 | `inbound/grn` |
| GRN Queue / List (#176, #173) | Tabs Ready / Pending Approval / Blocked / Generated; **GRN status, QC status** columns; side panel | `receiving`, `receiving/:id/verification`, `receiving/:id/summary` | Change C12. "Pending Approval" tab is Decision D3 | `inbound/grn-queue` |
| GRN Detail & Approval (#175) | Totals, items with QC result, print; approval workflow; comments | `receiving/:id`, `receiving/:id/grn`, `receiving/:id/grn.pdf` | Ready for detail and print. Workflow timeline New N06. Approve / reject / comments Decision D3 | `inbound/grn/[id]` |
| Create GRN (#147) | One form: supplier, PO, consignment, vehicle, items, attachments | multi-step: `receiving` (POST) → `challan` → `lines` → `confirm` → `grn` | Ready as a flow (Decision D13) | `inbound/grn/create` |
| Consignment Details (#146) | Tabs overview, items, QC, GRN, documents, activity log | `stock/receipts/:id`, `receiving/:id`, `gate/entries/:id/receipts` | Change C16 (documents). Activity log New N06 | `inbound/consignments/[id]` |
| Vendor Debit Notes & Scorecard (#064) | Vendor, on-time %, quality pass %, short / damage cases — one row per vendor | `receiving/debit-notes/*`, `receiving/vendor-scorecard` (one vendor per call) | Ready (debit notes). New N07 (scorecard list) | `receiving/debit-note`, `receiving/scorecard` |
| QR Generation main (#177, #065) | 6 KPIs; label queue; selected batch panel | `labels/queue`, `labels/queue/kpis`, `labels/consignments/:receiptId` | Change C17 | `qr-label/queue` |
| Generate QR Labels (#045, #144) | Source GRN, SKUs and label counts, format, **content options**, printer | `labels/jobs/preview`, `labels/jobs`, `labels/consignments/:receiptId/hierarchy`, `labels/print-settings` | Change C19. Timing rule is Decision D14 | `qr-label/generate`, `qr-label/hierarchy` |
| Label Preview (#179) | Preview, size, copies, printer; PDF; send to queue | `labels/print-jobs` (POST), `labels/print-jobs/:id/file` | Ready | `qr-label/print` |
| Print Queue (#047) | KPIs queued / printing / completed / failed / printers online; jobs with progress; filters status, printer | `labels/print-log`, `labels/print-log/kpis`, `labels/print-jobs/:id` (+ retry) | Change C18. Printer online status is Future | `qr-label/printed` |
| QR Traceability (#046) | Label, product, batch, refs, print / validation status, reprint count | `labels/:code`, `labels/:code/history`, `stock/batches/:batchId/traceability` | Ready | `qr-label/labels` |
| QR Scan Validation (#048) | Scan result with checks | `labels/scan`, `labels/resolve` | Ready | `qr-label/complete` |
| QR Batch History (#049) | KPIs; batches with generated / printed / validated; timeline | job detail exists; no list of jobs | New N08 | `qr-label` |
| Reprint Request (#050) | Reason, copies, requested by; "Approval Required" | `labels/reprint`, `labels/:code/reprint` | Change C20 (copies). Approval is Decision D4 | `qr-label/relabel` |
| Relabel / repack (#159) | New labels for damaged ones | `labels/:code/relabel` | Ready | `qr-label/relabel` |
| Put-away Queue (#052) | 6 KPIs with delta; filters search, GRN no., status; assign | `putaway/tasks`, `putaway/tasks/summary` | Change C21. "Pallet No." is Future (no pallet entity) | `put-away` |
| Suggested Storage Locations (#053) | Ranked bins with capacity, compatibility; map; selected bin | `putaway/tasks/:id/suggest`, `putaway/tasks/:id/bins`, `storage/grid` | Ready. "Distance from receiving" is Future | `put-away` |
| Assign Put-away Task (#054) | Assignee, priority, **expected completion**, **notes** | `putaway/tasks/:id` (PATCH), `fulfilment/operators` | Change C21 | `put-away` |
| Scan Pallet & Bin (#055), Confirm (#056) | Scan, checklist, deviation, confirm | `putaway/tasks/:id/scan`, `…/verify-bin`, `…/approvals`, `…/confirm`, `…/preview` | Ready | `put-away` |
| Rack / Bin Overview (#057) | Bin tiles with status, capacity, occupancy; bin panel | `storage/grid`, `storage/bins/:binId`, `storage/bins/:binId/capacity` | Ready | `storage` |
| Cold Room Rack (#058) | Temperature, **humidity**, capacity, occupancy, alarm; rack map; history | `coldchain/rooms/:zoneId`, `coldchain/dashboard`, `coldchain/excursions` | Change C22 (humidity is stored but not returned) | `quality/cold-chain` |
| Storage Location Details (#059) | Linked inventory with **GRN / ASN**, recent activity | `storage/bins/:binId`, `storage/bins/:binId/history` | Change C23 | `storage/bin/[code]` |
| Movement History (#060) | Movements of a pallet / batch with detail | `stock/movements`, `stock/movements/:id`, `stock/movements/export.csv` | Ready | `in-stock/movements` |
| Put-away Completion (#061) | Summary; recent exceptions | `putaway/tasks/:id`, `fulfilment/exceptions?type=BIN_*` | Ready | `put-away` |

### 2.3 Module 03 — Inventory Management

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Stock Overview (#068, strip 067) | KPIs with delta, **traceability %**; ownership; location heat grid; category mix; in / out chart; ageing; health gauge | `stock/overview/kpis`, `stock/landing/*`, `stock/ownership/kpis`, `storage/grid`, `dashboard/movement-trend`, `stock/ageing`, `stock/products/kpis` | Change C24 | `in-stock/overview` |
| — Top-5 lists and register tabs | Low / fast / moderate / slow / dead SKUs | `stock/alerts`, `dashboard/top-movers`, `stock/slow-moving` | Change C01 (one list filtered by movement class) | `in-stock/stock-status` |
| — Product inventory table | Product, SKU, batch / expiry, location, stock, ownership, status; sortable | `stock/records`, `stock/filter-options`, `stock/records/export.csv` | Ready | `in-stock/all` |
| All Stock (#069) | Register with export | `stock/records` | Change C02 (movement class) | `in-stock/all` |
| Physical Stock Dashboard (#186) | KPIs; by warehouse; trend; item table with **QC status, last counted** | `stock/overview/kpis`, `stock/overview/warehouses`, `stock/overview/status-mix`, `stock/records` | Change C02, C24 | `in-stock/physical` |
| Physical Stock Detail (#070) | Per SKU: totals, breakdown, location, QC info, batches | `stock/products/:variantId` (+ `kpis`, `availability`, `batches`, `warehouses`), `stock/thresholds/:warehouseId/:variantId`, `stock/batches/:batchId/quality` | Ready | `in-stock/physical/[sku]` |
| — Count history of the SKU | Date, type, counted, variance, by | none | New N14 | `in-stock/physical/[sku]` |
| Accounting Stock Dashboard (#140) | Value, units, pending GRN, **pending invoice**; **document status donut**; value trend; **document ledger** | `stock/accounting/kpis`, `stock/accounting/unposted`, `stock/accounting/reconciliation` | Ready for pending GRN and reconciliation. Ledger, donut, pending invoice are Decision D5 | `in-stock/accounting` |
| Accounting Stock Detail (#071) | Per GRN: invoice no., documents, qty and value, verification timeline, invoice-vs-GRN discrepancy; Approve & Post | none | Decision D5 | `in-stock/accounting/[grn]` |
| Batch & Location Details (#145) | KPIs; batch list with filters manufacturer, expiry, COA status, location | per-SKU batches only | New N09, N10 | `in-stock/batch` |
| Batch Traceability (#072) | **Manufacturer**, journey incl. **vendor ASN**, movement audit, **documents**, status | `stock/batches/:batchId` (+ `traceability`, `movements`, `quality`, `units`, `kpis`) | Change C28 | `in-stock/batch/[id]` |
| Reserved Stock (strip 067) | Reservations with order, batch, bin, status; timeline | `stock/reservations`, `stock/reservations/kpis`, `stock/reservations/:allocationId` | Ready | `in-stock/reserved` |
| Stock Depletion Alerts (strip 067) | Low / out-of-stock list; create refill | `stock/alerts`, `stock/alerts/kpis`, `stock/alerts/count` | Ready | `in-stock/low-stock` |
| Stock Movement (#206) | Filters incl. **source, destination, zone**; **KPIs** total / in / out / net; ledger with reference link | `stock/movements` | Change C25, New N11 | `in-stock/movements` |
| Storage Locations (#073) | Rack map, selected bin, bin & pallet inventory | `storage/grid`, `storage/bins/:binId`, `storage/bins/:binId/exceptions` | Ready | `in-stock/locations` |
| Bin Transfer & Location Move (#081) | 4 steps; **several batches in one transfer**; remarks; **recent transfer log** | `bin-transfers` (create, scan source, scan destination, confirm, cancel), `stock/moves` | Change C26, New N12 | `in-stock/transfer`, `storage/transfer` |
| Reconciliation Dashboard (#074) | KPIs; **variance by category**; **mismatch SKU list** with status | `stock/accounting/kpis`, `stock/accounting/reconciliation` | Ready (KPIs), New N13 | `in-stock/reconciliation` |
| Reconciliation Session (#075) | Team, pause / complete, per-aisle progress, tasks, discrepancy feed | `counts`, `counts/:id`, `counts/:id/lines`, `counts/:id/variance`, `counts/:id/recount` | Decision D6 (then Change C30 + New N50, N51) | `in-stock/reconciliation/session` |
| Variance Investigation (#076) | Batch and location breakdown, movement timeline, reasons, evidence | `counts/:id/variance`, `stock/records`, `stock/movements`, `fulfilment/exceptions` (type `STOCK_DRIFT`) + `…/investigation` | Ready (composed from 4 calls) | `in-stock/reconciliation/variance` |
| Stock Adjustment Request (#077) | Difference, **reason + category**, **evidence**, approval chain | `stock/adjustments` (POST, GET), `stock/adjustments/approval-preview` | Change C27. Approve / reject stay admin-only | `in-stock/adjustment` |
| Cycle Count Planner (#078) | KPIs **due / overdue / total units / ABC focus**; week schedule; scheduled counts with **category, items to count** | `counts/kpis`, `counts/schedules` (GET, POST, PUT), `counts` | Change C29. Count teams and daily capacity are Future | `in-stock/cycle-count` |
| Cycle Count Scanner (#079) | Bin progress, lines with system and counted qty | `counts/:id/lines`, `counts/:id/progress`, `counts/:id/submit`, `counts/:id/freeze` | Ready | `in-stock/cycle-count/scan` |
| Count Result Review (#080) | Matched / variance / pending / recount; results table; approve / recount / adjustment | `counts/:id/variance`, `counts/:id/recount`, `stock/adjustments` | Ready. Cross-count variance trend is Future | `in-stock/cycle-count/review` |

### 2.4 Module 04 — Stock Refill & Procurement

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Low Stock Alerts (#218) | KPIs refill required / **under review / approved / expected deliveries**; recommendations | `stock/alerts`, `stock/alerts/kpis` | Ready (list), New N16 (request KPIs) | `in-stock/restock` |
| Monthly Restock List (#219) | Product, on hand, minimum, suggested, preferred vendor | `stock/restock-plan`, `stock/restock-plan/item` | Ready | `in-stock/restock/monthly` |
| Create Refill Request (#148, #224) | Product, current stock, reorder point, suggested qty, vendor, receiving location, **priority**, note | `stock/restock-requests/prefill`, `stock/restock-requests` (POST), `…/:id/submit`, `vendors` | Change C32 | `in-stock/restock/request` |
| Stock Planning Dashboard (#220) | **Demand trend by SKU**; lists by movement class | `dashboard/movement-trend` (no SKU filter) | Change C31, C01. A real forecast is Future | `in-stock/restock/planning` |
| Reorder Rules (#221, #190) | SKU, min level, supplier lead time, recommended qty, status — as a list | one SKU per call today | New N15 | `in-stock/restock/rules` |
| My Refill Requests (#222) | Request, product, qty, **submitted by**, approval, next step | `stock/restock-requests`, `stock/restock-requests/:id` | Change C32 | `in-stock/restock/requests` |
| Procurement Status / PO Tracking (#189) | PO, vendor, linked request, status, expected; timeline | `stock/restock-requests`, `stock/restock-requests/:id/po.pdf`, `gate/purchase-orders` | Ready | `in-stock/restock/po` |
| Expected PO Deliveries (#223) | ASN / PO, vendor, qty, arrival, dock, status | `gate/shipments?tab=expected`, `gate/asns` | Ready | `in-stock/restock/expected` |
| Refill & Procurement overview (#180) | 6 KPIs; recommendations with approval status; **procurement spend**; **supplier comparison**; PO status donut | `stock/restock-plan`, `stock/restock-requests` | New N16 (KPIs, PO donut). Spend and supplier comparison are Future. Buttons: Decision D2 | `in-stock/restock` |
| Forecast & Demand, Replenishment Suggestions | In the menu, no frame | `stock/replenishment/suggestions` exists for transfers | Future (forecast); Ready (transfer suggestions) | — |

### 2.5 Module 05 — Order Fulfilment

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Fulfilment Operations dashboard (#084) | **Channel filter**; 7 KPIs with delta; funnel; status donut; timeline; SLA trend; priority orders; recent orders; customer card | `fulfilment/dashboard/*` (8 routes), `fulfilment/control/summary`, `fulfilment/ops/orders`, `fulfilment/orders/:orderId/customer` | Change C42 (channel). Hourly SLA ageing trend is Future | `fulfilment`, `orders` |
| New Orders (#085) | KPIs; journey; table with priority tag, PIN, payment, warehouse, stage | `fulfilment/orders`, `fulfilment/orders/kpis`, `fulfilment/orders/filter-options` | Change C04 | `fulfilment/new` |
| Warehouse Allocation (#086) | PIN, primary node, available qty, cold eligible, fallbacks | `fulfilment/orders/:orderId/allocation`, `…/allocation-candidates`, `…/allocation-map`, `…/allocate` | Ready. Vendor-fulfilment fallback returns NOT_AVAILABLE (Future) | `fulfilment/allocation` |
| Stock & FEFO Allocation (#087) | Batch, expiry, pallet, location, reason | `fulfilment/shipments/:id/allocations`, `…/lines/:lineNo/lots`, `…/pick-plan`, `…/assign` | Ready. Pallet id is Future | `fulfilment/fefo` |
| Assign Tasks (#088), Processing (#089) | Order, item + photo, batch, pallet, **staff name**, status | `fulfilment/shipments/:id/tasks`, `fulfilment/tasks`, `fulfilment/processing` (+ `counts`, `kpis`, `bulk`) | Change C33, C34 | `fulfilment/tasks`, `fulfilment/processing` |
| Dispatched (#090) | Register + tracking | `fulfilment/dispatched`, `fulfilment/shipments/:shipmentId/tracking` (+ `dispatch-info`, `dispatch-summary`, `vehicle`) | Ready | `fulfilment/dispatched` |
| Delivered / Fulfilled (#091) | Register + POD | `fulfilment/delivered` (+ `kpis`), `fulfilment/fulfilled` (+ `kpis`), `fulfilment/shipments/:id/pod` | Ready | `fulfilment/delivered` |
| Order Exceptions (#092, #082–083) | Order, exception, risk, **assigned reviewer**, next step; raise exception | `fulfilment/exceptions` (list, detail, create, assign, investigate, resolve, escalate), `fulfilment/exceptions/kpis` | Change C35 | `fulfilment/exceptions` |
| Split / Partial (#093) | Split preview by node | `fulfilment/orders/:orderId/split-*`, `…/split`, `…/partial` | Ready | `fulfilment/split` |
| Order Holds (#094) | Held orders with reason and reviewer | `fulfilment/orders/:orderId/hold` (GET, POST, PATCH), `…/release-hold`; list needs a held filter | Change C04 | `fulfilment/holds` |
| Compliance & Payments (#095) | Payment realised, prescription, invoice, batch, dispatch documents | `compliance/cases` (+ detail, checks), `compliance/queue`, `compliance/kpis`, `payments-view/*`, `fulfilment/shipments/:id/documents` | Ready | `fulfilment/compliance` |
| Scheduled / Bulk Orders (#096) | Register | `bulk/orders`, `bulk/kpis`, `bulk/bays`, `bulk/corridors` | Ready for bulk. Scheduled and repeat orders are not built (Future) | `fulfilment/bulk` |

### 2.6 Module 06 — Picking & Packing

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Overview (#097) | KPIs with delta; **packing accuracy**; **task distribution**; **productivity hourly / daily**; active pick lists | `fulfilment/pnp/summary`, `fulfilment/tasks`, `fulfilment/scans/recent` | Change C36 | `pick-pack` |
| Picking Queue (#098) | Filters status, **priority, picker, date**; task, **products & lines**, location, priority Urgent / High / Standard; start selected | `fulfilment/tasks`, `fulfilment/tasks/batch`, `fulfilment/operators` | Change C33 | `pick-pack/queue` |
| Pick task detail (#099) | Lines with photo, bin, FEFO batch, picked / required | `fulfilment/tasks/:taskId`, `fulfilment/tasks/:taskId/pick-lines` | Ready | `pick-pack/queue` |
| Bin locator (#100) | Rack grid, selected bin | `storage/grid`, `fulfilment/shipments/:id/pick-path` | Ready | `pick-pack/location` |
| Scan Product & Pallet (#101) | Expected vs scanned; verify | `fulfilment/shipments/:id/pick/scan`, `fulfilment/shipments/:id/pick` | Ready | `pick-pack/scan` |
| Pick Quantity Verification + carton selection (#102) | Required vs scanned; carton type; **packaging rules**; **handling flags**; material checklist | `fulfilment/shipments/:id/pack/scan`, `…/cartonisation`, `…/cartonisation/apply`, `fulfilment/pack-materials` | Change C38 | `pick-pack/verify` |
| Picking Review (#103) | Lines exact / shortfall / **substituted**; picker and duration; **notes**; send to packing | `fulfilment/tasks/:taskId/pick-lines`, `fulfilment/short-picks`, `fulfilment/shipments/:id/pick/complete` | Change C41. Substitution is Decision D7 | `pick-pack/review` |
| Picking Exceptions (#104) | Short quantity / wrong SKU-batch / damaged; evidence; escalation steps | `fulfilment/shipments/:id/short-picks`, `fulfilment/short-picks` (+ reallocate, escalate, cancel) | Ready | `pick-pack/exceptions` |
| Packing List (#105) | Priority bands with SLA; totes / cartons; destination; **packer**; **readiness**; station availability | `fulfilment/processing?stage=picked`, `fulfilment/pack-stations` | Change C34, C37. Band SLA hours (≤2h / ≤4h / ≤8h) need a setting | `pick-pack/packing` |
| Packing Station Workspace (#106) | Order summary, item checklist, carton recommendation, tools | `fulfilment/shipments/:id/packing`, `…/packages` (PUT), `…/pack`, `…/pack/complete` | Ready | `pick-pack/station` |
| Weight & Dimension Check (#107) | Measured weight and L×W×H, **acceptable ranges**, volumetric and **chargeable weight** | `fulfilment/shipments/:id/packages/:packageId/verify` (stores gross kg, L/W/H, dimensional weight) | Change C39. Live scale reading is Future | `pick-pack/weight` |
| Packing QC & Seal (#185) | Checklist, seal number, image proof, notes, pass / fail | `…/packages/:packageId/verify` (seal, checks, photos, issue note), `fulfilment/shipments/:id/qc` | Ready | `pick-pack/qc` |
| Packed Order Handover (#184) | Staging area, **assigned dispatcher**, **handover checklist**, documents | `fulfilment/shipments/:id/stage`, `…/manifest.pdf`, `…/invoice.pdf` | Change C40 | `pick-pack/dispatch` |
| Wave / Zone Picking, Pick Path & Cartonisation (menu only) | No frame | `fulfilment/waves/*`, `fulfilment/pick-containers/*`, `…/pick-path` | Ready | — |

### 2.7 Module 07 — Dispatch & Delivery

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Dispatch Dashboard (#108) | KPIs with delta; planning summary; route map; readiness queue; performance trend; **status donut; POD donut**; alerts; orders | `dispatch/board/kpis`, `dispatch/board`, `dispatch/fleet/summary`, `dispatch/activity`, `dispatch/trips` | Change C43, C45. Multi-route live map is Future | `dispatch` |
| Ready for Dispatch (#208) | KPIs; **channel mix**; **by zone**; list with items, zone, priority, **vehicle need** | `dispatch/board?tab=ready` | Change C43 | `dispatch/ready` |
| Assign Delivery Partner (#209) + order modal | Delivery type, partner, driver, vehicle, pickup date; capacity check; eligible resources | `dispatch/carriers`, `dispatch/drivers`, `dispatch/vehicles`, `dispatch/trips/fit-check`, `dispatch/trips` (POST), `dispatch/shipments/:id/readiness` | Ready | `dispatch/assign` |
| Batch review (#210) | Batch, vehicle, driver, packages, weight, seal, scan status | `dispatch/trips/:id`, `dispatch/trips/:id/scan-out` | Ready | `dispatch/assign` |
| 07.06 Invoice, Challan & E-way Bill (#151) | Editable invoice wizard | `fulfilment/shipments/:id/documents` (GET, POST), `…/invoice` (issue / retry), `…/invoice.pdf`, `…/manifest.pdf`, `compliance/eway-bills/*` | Decision D1. Read-only version is Ready | `dispatch/invoice` |
| 07.08 Logistics Partner Assignment (#152) | Partners with **rate per MT, SLA score, on-time %, rating, capacity, coverage** | `dispatch/carriers`, `dispatch/routes` | Change C44. Coverage map is Future | `dispatch/logistics` |
| 07.09 Vehicle, Driver & Dock Scheduling (#153) | Truck type, dock timeline, loading window, capacity match, readiness | `dispatch/trips` (dock door, dock booking, planned departure), `dispatch/fleet/board`, dock bookings (8.2), `dispatch/trips/:id/checklist` | Ready; driver licence and vehicle papers Change C44 | `dispatch/schedule` |
| 07.10 Route Optimization (#195) | Optimised route, cost, tolls, traffic, clusters | `dispatch/trips/:id/route` (GET; PATCH reorders stops by hand) | Future (needs a maps provider). Manual reorder is Ready | `dispatch/route` |
| 07.12 Scan-out & Vehicle Handover (#154) | Load verification, package scan, seal, checklist | `dispatch/trips/:id/scan-out` (GET, POST), `…/checklist` (+ confirm), `…/load-plan`, `…/acknowledge`, `…/loading` | Ready | `dispatch/scan-out` |
| 07.13 Outward Gate Pass (#155) | Pass with vehicle, driver, items, seal, documents, gate verification | `dispatch/trips/:id/gate-entry`, `gate/entries/:id/outward-pass`, `gate/passes/:passNo/pdf`, `dispatch/trips/:id/depart` | Ready. Masked driver ID proof needs Change C44 | `dispatch/gate-pass` |
| 07.14 Live Delivery Tracking (#156) | ETA monitor, current stop, timeline, POD progress, speed trend, **temperature spike** | `dispatch/trips/:id/tracking`, `dispatch/trips/:id/route`, `fulfilment/shipments/:id/tracking-link`, `…/notify` | Ready. In-transit temperature is Future (no telematics) | `dispatch/tracking` |
| Documents & Compliance Dashboard (#157) | KPIs; **compliance score**; generation status per document type; **templates**; checklist; **recent documents register** | `dispatch/board/kpis` (documents block), `compliance/eway-bills` | Ready for document counts. Register New N21. Templates and score are Future | `dispatch/documents` |
| Proof of Delivery (#158) | OTP, e-signature, photos, delivered items, payment, issue, **return crates**, **customer rating** | `fulfilment/shipments/:id/deliver`, `…/pod`, `…/otp/resend`, `fulfilment/delivered/kpis`, `dispatch/trips/:id/asset-returns/confirm` | Change C46. Customer delivery rating is Future | `dispatch/pod` |
| Failed Delivery (#211) | Attempt, reason, next slot; history; reschedule / return to origin | `fulfilment/shipments/:id/delivery-attempts`, `…/delivery-failed`, `…/return-to-warehouse` | Ready | `dispatch/failed` |
| Courier / Outward Gate, Delivery Notifications, Trips & Fleet (menu) | No separate frame | `dispatch/courier-consignments/*`, `fulfilment/shipments/:id/notifications`, `dispatch/trips/*`, `dispatch/fleet/*`, `dispatch/maintenance/*` | Ready | — |

### 2.8 Module 08 — Warehouse Transfers

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Transfers dashboard (#109, #110) | KPIs with delta; flow; **trend in / out; by type; top products; by warehouse**; recent requests | `stock/transfers/kpis`, `stock/transfers` | Change C47, New N17 | `transfer` |
| Create Transfer (#111) | Nodes, items & stock, review | `stock/transfers/preview`, `stock/restock-requests` (type TRANSFER) + submit | Ready | `transfer/create` |
| Transfer Approvals (#112) | Transfer, from → to, qty, reason, status | `stock/restock-requests?type=TRANSFER` | Ready. Approve / reject stay admin-only | `transfer/approvals` |
| Pick & Scan-out (#113) | Scanner + lines | `stock/transfers/:id`, `…/scan/out`, `…/scan-out`, `…/packages`, `stock/restock-requests/:id/dispatch` | Ready | `transfer/pick` |
| In-transit (#114), Completed (#116) | History with status and dates | `stock/transfers`, `stock/transfers/:id/timeline` | Ready | `transfer/in-transit`, `transfer/completed` |
| Destination Receiving (#115) | Scanner + lines | `stock/transfers/:id/scan/in`, `…/receive`, `…/complete` | Ready | `transfer/receiving` |
| Transfer Documents (#117) | Challan, e-way bill, POD | `stock/transfers/:id/documents` (+ issue, e-way, PDF, cancel) | Ready | `transfer/documents` |
| Replenishment Transfers (#118) | SKU, from, to, qty, purpose | `stock/replenishment/suggestions` (+ approve, dismiss, flag) | Ready | `transfer/replenishment` |
| Transfer Variances (#119) | Shortage / damage claims | `stock/transfer-claims` (list, detail, create, submit, cancel) | Ready. Approve / reject stay admin-only | `transfer/variances` |

### 2.9 Module 09 — Quality & Compliance

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Sampling & COA (strip 120) | KPIs; batches with product, **manufacturer**, COA, status | `/v1/quality/samples` (+ `summary`, detail, collect, send), `/v1/quality/coas` | Change C50 | `quality` |
| Cold Chain (strip 120) | Room temperature and chart; pair a logger | `coldchain/dashboard`, `coldchain/rooms/:zoneId`, `coldchain/devices/*`, `coldchain/excursions/*`, `coldchain/reports` | Ready (+ C22). Bluetooth pairing is Future | `quality/cold-chain` |
| Quarantine & Expiry (strip 120) | Held and near-expiry batches | `quarantine/holds`, `quarantine/expiry`, `quarantine/kpis`, `quarantine/dispositions` | Change C49 (product and batch names on the hold list) | `quality/quarantine` |
| Batch Recall (strip 120) | Recalled batches | `/v1/quality/recalls` (+ detail, trace, notices), `/v1/quality/batches/:batchId/decisions` | Ready. Approve / reject stay admin-only | `quality/recall` |
| Exceptions & Investigation (strip 120) | Case, SKU, issue, evidence, review | `quarantine/investigations/*`, `coldchain/excursions/:id/investigate`, `fulfilment/exceptions` | Ready | `quality/exceptions` |
| Compliance Dashboard (strip 120) | **Coverage %**: COA verified, licences valid, Rx documented | `compliance/kpis` | Change C48 | `quality/compliance` |
| Invoices / E-way Bills (strip 120) | Register of invoices and e-way bills, read-only | `compliance/eway-bills` (+ detail). Invoice register is not exposed to the panel | Ready (e-way), New N21 (invoice + challan register) | `quality/invoices` |
| Licences & Prescriptions (strip 120) | **Prescription register**: farm, doctor, Rx ref, validity, SKU | `compliance/buyer-licences`, `compliance/cases/:id/restricted-ledger` | Ready (licences), New N22 (Rx register) | `quality/licences` |
| Registers & Audit Export (strip 120) | Audit trail on screen: time, entity, operation, actor, result | `compliance/audit/export.csv` (file only), `/v1/quality/audit` | New N20. Statutory registers are Future | `quality/registers` |
| Quality dashboard (#121) | KPIs with delta; **QC trend approved / rejected / re-test**; result donut; **QC by category**; temperature compliance; recent batches | `/v1/quality/samples/summary`, `/v1/quality/coas/stats`, `coldchain/reports` | New N23. FSSAI / GMP certificate checks are Future | `quality` |

### 2.10 Module 10 — Returns & Reverse Logistics

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Return Requests (strip 122) | KPIs; RMA, order, **product, reason**, status | `returns` | Change C51, New N18 | `returns` |
| RTO & Reverse Pickup | Timeline; schedule pickup | `returns/:id`, `returns/:id/pickup`, `…/picked-up`, `…/pickup-failed` | Ready | `returns/pickup` |
| Return Receiving | Scan returned units into quarantine | `returns/:id/receive` | Ready | `returns/receiving` |
| Return QC | Checklist, grading | `returns/:id/inspect` | Ready | `returns/qc` |
| Return Disposition | Recommendation only | `returns/:id/disposition` | Ready | `returns/disposition` |
| Refund / Credit Note Status | Return, credit note no., amount, status | lives in order-service (admin only) | Change C51 (read-only `refund` block) | `returns/refund` |
| Return to Vendor | Candidates and RTV documents | `quarantine/vendor-returns` (+ detail, dispatch, close, PDF), `vendors/sor-returns-due` | Ready. Approval stays admin-only | `returns/vendor` |
| Returns overview (#123) | KPIs with delta; **trend; reasons donut; insights; flow counts; disposition summary**; recent returns with **value** | `returns` | New N18, N19; Change C51 | `returns` |

### 2.11 Module 11 — Vendor & Settlement (read-only)

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Vendor Stock (strip 124) | Vendor stock position | `stock/ownership`, `stock/ownership/vendors`, `vendors` | Ready | `vendors/stock` |
| Ownership Rules - View | Split donut, rules, by-SKU table | `vendors/ownership-rules` (read), `stock/ownership/kpis` | Ready | `vendors/ownership` |
| Vendor Payables - View | Vendor, consignment, value, trigger, status | `/v1/admin/settlements/payables` — admin only | Panel read needed (8.3) | `vendors/payables` |
| Settlement Status - View | Same register by run | `/v1/admin/settlements/runs` — admin only | Panel read needed (8.3) | `vendors/settlement` |
| Consignment Ageing | 90 → 60 → 30 → expiry ladder | `stock/ownership/ageing`, `vendors/sor-returns-due`, `quarantine/expiry` | Ready | `vendors/ageing` |
| Deductions & Statements | Vendor, reason, reference, amount, status | `/v1/admin/settlements/deductions`, `…/statements` — admin only | Panel read needed (8.3) | `vendors/deductions` |
| Vendor Portal Overview | Ageing %, delivery performance, COA completeness | `receiving/vendor-scorecard`, `stock/ownership/ageing`, `/v1/quality/coas/stats` | Ready (3 calls) | `vendors/portal` |
| Vendor & Settlement overview (#125) | KPIs; supply trend; performance; **settlement donut**; **procurement by category**; top vendors; recent transactions | `stock/ownership/kpis`, `receiving/top-vendors`, `receiving/vendor-scorecard`, settlement KPIs (admin only) | Panel read needed (8.3). Procurement by category is Future. Buttons: Decision D2 | `vendors` |

### 2.12 Module 12 — Planning & Reports

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Inventory Planning (strip 126) | Forecast by SKU; movement classes | none for forecast | Future (movement classes via C01) | `in-stock/restock/planning` |
| Reports Dashboard | Throughput, fill rate, ETA accuracy | `dashboard/movement-trend`; fill rate and OTIF are in `metrics/fulfilment` (admin only) | Future (needs panel access + scope) | `reports/dashboard` |
| Operational / Inventory / Logistics / Vendor reports | Charts + table + Export CSV | existing `export.csv` routes and `exports` | Ready for the exports that exist; report pages are Future | `reports/*` |
| Finance Reports - View | Frame shows a report schedule form | none | Future | `reports/finance` |
| Custom / Scheduled Reports | Schedule: type, frequency, warehouse, recipient role | none | Future | `reports/custom` |
| Planning dashboard (#127) | Forecast demand, planned purchase, safety stock, coverage days, plan vs actual, planning cycle | none | Future | `reports` |

### 2.13 Module 13 — Team & Tasks

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Team & Tasks Dashboard (#128) | Total team, active in shift, open tasks, completed, SLA at risk; by role; task status by area; shift status; pending tasks | none as one call | New N01, N02 | `team` |
| Warehouse Team | Members, roles, work areas, documents | `/v1/admin/warehouses/:id/team` (+ add, edit, remove, documents, resend invite), `…/team/roles` | Ready (see 8.2) | `team/members` |
| My Tasks / Staff Tasks (#129) | Kanban Assigned / In Progress / Needs Review / Completed | `floor/my-tasks`; no cross-staff list | New N02 | `team/tasks` |
| — Pending approval requests | Request, from, type, owner, status | `gate/approvals`, `putaway/approvals`, `stock/restock-requests`, `stock/adjustments` (separate lists) | New N03 (one inbox) | `team/approvals` |
| Task Priorities & SLA (#131) | Employee, role, shift, assigned, completed, queue | `fulfilment/operators` | Change C05 | `team/priorities` |
| Shifts & Attendance (#132) | Shift list; **attendance roster with check-in** | `/v1/admin/warehouses/:id/calendar`, shifts add / edit / delete | Ready (shifts). Attendance is Future | `team/shifts` |
| Productivity (#132) | Weekly bars, picker accuracy, receiving throughput | `floor/my-stats` (own stats only; accuracy is `future`) | Future | `team/productivity` |
| Incentives - If Enabled | No frame | none | Future | `team/incentives` |
| Task Reassignment | No frame | `fulfilment/tasks/:taskId` (PATCH), `putaway/tasks/:id` (PATCH), `counts/:id/assign` | Ready | `team/reassign` |

### 2.14 Module 14 — Warehouse Setup

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Warehouses Setup dashboard (#130) | Counts of warehouses, docks, equipment, users, roles; utilisation; configuration status | `/v1/admin/warehouses/summary`, `/v1/admin/warehouses/:id` (setup steps), `/v1/admin/warehouses/:id/dock-yard` | Ready | `setup` |
| All Warehouses (#135, #215) | List with type, PINs, capacity, status; export | `/v1/admin/warehouses`, `…/export.csv` | Ready | `setup` |
| Add Warehouse · Basic Details (#141) | Name, code, type, manager, capacity, temperature, GST, **bank account**, **firm documents**, address | `/v1/admin/warehouses` (POST), `…/code-availability`, `…/lookups` | Change C52 (documents). Bank fields: Decision D11 | `setup/add` |
| — Service Area (#142) | District, PIN ranges, priority | `…/:id/service-areas/*`, `…/lookups/districts`, `…/coverage/:pinCode` | Ready | `setup/add` |
| — Storage area (#216) | Zones, racks, bins | `…/:id/zones`, `…/racks`, `…/bins`, `…/storage/layout` | Ready | `setup/storage` |
| — Team (#214) | Employees, role permissions by module | `…/:id/team/*`, `…/team/roles` | Ready | `setup/users` |
| — Activate (#215) | Review + activate | `…/:id`, `…/:id/activate` | Ready | `setup/add` |
| Storage / Dock Configuration | Docks, staging, yard, storage rules | `…/:id/dock-doors`, `…/staging-areas`, `…/yard-slots`, `…/storage-rules`, `…/putaway-strategy` | Ready | `setup/storage` |
| SKU & Vendor Master - View | No frame | `stock/products`, `vendors`, `vendors/:id` | Ready | `setup/sku` |
| Logistics / Bin Master (strip 134) | Code, name, class, status | `dispatch/carriers`, `dispatch/routes`, `dispatch/vehicles`, `…/:id/bins` | Ready | `setup/logistics` |
| Reason Codes / Numbering | Reason codes; number series | `stock/lookups`, `gate/lookups` | Ready (reasons), New N29 (numbering) | `setup/reasons` |
| Labels / Printers / Devices | Device, type, location, **live status** | `labels/print-settings`, `coldchain/devices`, `gate/scales` | Ready for the lists. Live connection status is Future | `setup/labels` |
| Users & Permissions - View | Access matrix | `…/team/roles` | Ready | `setup/users` |
| Approval Rules - View | Who approves what | `approval-rules` — admin only | Panel read needed (8.3) | `setup/approvals` |
| Audit Log | Time, actor, event, reference | only per order (`fulfilment/orders/:orderId/audit`) and admin-wide | New N25 | `setup/audit` |
| Notifications & Language | Toggles per alert type, language | `/v1/notifications/preferences` | Change C55; language via New N28, N34 | `setup/notifications` |
| System / Offline Status | Sync state | `sync-status`, `ops/maintenance` | Ready. Offline scan queue is Future | `setup/system` |
| Integration Status | ERP, payment gateway, e-way API, IoT, printer: connected / pending | scattered `modules` flags | New N24 | `setup/integrations` |

### 2.15 My Account

| Figma screen (frame) | What it shows | Backend API | Status | Existing UI |
|---|---|---|---|---|
| Login | Email + password, 2FA | `/v1/auth/auth/admin/session` (+ `mfa`, `refresh`, DELETE), `/v1/auth/auth/password/forgot`, `…/reset` | Ready | `(auth)/login` |
| Signup | Not in the Figma | none (invite-only) | Decision D10 | `(auth)/signup` |
| Profile (#181), Edit Profile (#150) | Name, **DOB, gender**, contact; **designation, department, reporting to, joining date**; warehouse; **addresses**; photo | `/v1/auth/me` (GET, PATCH: name, email, photo), `/v1/auth/me/phone/otp` + `verify`, `me` | Change C53, C54 | `account/profile` |
| Security & Login (#196) | Change password, 2FA (TOTP), active sessions, **login history** | `/v1/auth/auth/password/change`, `/v1/auth/me/mfa/totp/*`, `/v1/auth/me/sessions` (GET, DELETE), `/v1/auth/auth/logout-all` | Ready. Login history New N26 | `account/security` |
| Notifications (#183) | Toggles by category; channels in-app / email / push / SMS; **frequency** | `/v1/notifications/preferences` (GET, PUT), `/v1/notifications/devices` | Change C55. Frequency is Future; SMS is not live | `account/notifications` |
| Preferences (#139) | Default warehouse, language, timezone, date format; theme, accent, display toggles | none | New N28, N34 (server keeps only default warehouse, language, timezone, date format; theme and display stay in the browser) | `account/preferences` |
| Account Activity (#138) | Activity list, export | none for the user's own history | New N26, N27 | `account/activity` |

---

## 3. Existing APIs reusable without changes (778)

The full route-by-route list is in the companion file
[WAREHOUSE_API_ROUTE_CLASSIFICATION.md](WAREHOUSE_API_ROUTE_CLASSIFICATION.md) (every one of the 1,036 routes
with its class). The table below gives the ready families per Figma module.

| Figma module | Ready route families (warehouse panel) | Ready |
|---|---|---|
| 01 Dashboard | `dashboard/*` (KPIs, ops cards, SLA, velocity, top movers, today activity, category movement), `alerts/*`, `me`, `search`, `scan`, `floor/my-tasks`, `floor/my-stats` | 16 of 19 |
| 02 Inbound — gate | `gate/shipments/*`, `gate/asns/*` (list, detail, match, convert, link, documents, request-document), `gate/entries/*` (approve, block, hold, handover, exit, passes, reconciliation, timeline, weighments), `gate/appointments/*`, `gate/visitors/*`, `gate/security-checks/*`, `gate/outward-materials/*`, `gate/passes/*`, lookups | 84 of 92 |
| 02 Inbound — receiving | `receiving/*` (blind count, challan, confirm, GRN, GRN PDF, verification, variances, debit notes, disposals, scorecard, export) | 33 of 49 |
| 02 Inbound — labels | `labels/*` (jobs, preview, print jobs, print file, relabel, scan, resolve, barcode maps, hierarchy, completion) | 26 of 34 |
| 02 Inbound — put-away | `putaway/tasks/*` (allocate, suggest, bins, scan, verify-bin, approvals request, confirm, preview), `replenishment/tasks/*`, `bin-transfers/*`, `storage/grid`, `storage/bins/*` | 38 of 44 |
| 03 Inventory | `stock/records`, `stock/products/*`, `stock/batches/*`, `stock/movements/*`, `stock/reservations/*`, `stock/alerts/*`, `stock/ownership/*`, `stock/ageing`, `stock/accounting/*`, `stock/landing/*`, `stock/overview/*`, `stock/thresholds/*`, `stock/quality/*`, `stock/receipts/*`, `counts/*` | 71 of 114 (stock + counts) |
| 04 Refill | `stock/restock-plan`, `stock/restock-requests/*` (create, edit, submit, cancel, prefill, PO PDF), `gate/purchase-orders` | 9 of 17 |
| 05 Fulfilment | `fulfilment/orders/*` (detail, items, customer, activity, audit, allocation, split, hold, amendments, partial, reroute), `fulfilment/processing/*`, `fulfilment/exceptions/*`, `fulfilment/delivered`, `fulfilment/fulfilled`, `compliance/*`, `payments-view/*`, `bulk/*` | part of 147 of 186 |
| 06 Picking & Packing | `fulfilment/tasks/*`, `fulfilment/shipments/:id/pick*`, `…/pack*`, `…/packages`, `…/packing`, `…/qc`, `…/short-picks`, `fulfilment/short-picks/*`, `fulfilment/waves/*`, `fulfilment/pick-containers/*`, `fulfilment/pack-materials/*` | part of 147 of 186 |
| 07 Dispatch | `dispatch/trips/*` (plan, checklist, load plan, scan-out, route, tracking, weighbridge, closure, costs, depart, complete), `dispatch/courier-consignments/*`, `dispatch/fleet/*`, `dispatch/maintenance/*`, `dispatch/routes`, `fulfilment/shipments/:id/deliver`, `…/pod`, `…/documents`, `…/invoice`, `…/notify`, `…/tracking-link`, `assets/*` | 67 of 73 (+ 6 assets) |
| 08 Transfers | `stock/transfers/*`, `stock/transfer-claims/*`, `stock/transfer-lanes/*`, `stock/replenishment/*` | 26 of 29 |
| 09 Quality & Compliance | `/v1/quality/*` (samples, COAs, specs, labs, release decisions, recalls), `coldchain/*`, `quarantine/*`, `compliance/*` | 38 of 44 quality · 41 of 43 cold chain · 26 of 31 quarantine · 22 of 32 compliance |
| 10 Returns | `returns/*` (pickup, picked-up, pickup-failed, receive, inspect, disposition, cancel), `quarantine/vendor-returns/*` | 7 of 9 |
| 11 Vendor & Settlement | `stock/ownership/*`, `vendors` (read), `vendors/ownership-rules` (read), `vendors/sor-returns-due`, `vendors/title-events/*` | 10 of 12 (settlement: 0 of 44, admin only) |
| 12 Planning & Reports | Only the existing `export.csv` routes and `exports/*` | no report API |
| 13 Team & Tasks | `/v1/admin/warehouses/:id/team/*`, `…/team/roles`, `…/calendar`, shifts, `fulfilment/operators`, `fulfilment/tasks/:taskId` | 17 of 17 (team + calendar) |
| 14 Warehouse Setup | `/v1/admin/warehouses/*` (warehouses, zones, racks, bins, docks, staging, yard, service areas, storage rules, stats) | 86 of 88 |
| Account | `/v1/auth/auth/admin/session*`, password, MFA, `/v1/auth/me/sessions`, `/v1/notifications/*` | 29 of 33 |

"x of y" = ready routes out of all routes in that backend feature; the rest are in the change, admin-only or
not-on-Figma classes (Appendix A has the exact split per feature).

---

## 4. Existing APIs that need a request or response change (88 routes, 55 items)

All changes are additive: new optional query keys and new response fields. No field is renamed or removed, so
the admin panel and other callers keep working. Field names are proposals to confirm at build time.

### 4.1 Dashboard and stock (12 routes)

| ID | Route | Add to request | Add to response | Needed by |
|---|---|---|---|---|
| C01 | GET `stock/products` | `velocityClass` (FAST, MODERATE, SLOW, DEAD), `ownerType` | `accounting`, `daysOfCover`, `velocityClass` | #008–010, #068, #069, #220 |
| C02 | GET `stock/records` | `velocityClass`, `zoneId` | `velocityClass`, `lastCountedAt`, `qcStatus`, `grnNo` | #069, #186 |
| C03 | GET `stock/landing/by-category` | `level=sub` | `parentCategoryId` on each item | #008 |
| C24 | GET `stock/overview/kpis`, GET `stock/accounting/kpis` | — | `delta` per value, `traceabilityPct` | #068, #140, #186 |
| C25 | GET `stock/movements` | `zoneId`, `actorId`, `direction` (in, out) | `source{label}`, `destination{label}`, `refLink` | #206 |
| C26 | POST `bin-transfers` | `lines[]` (several batches), `remarks` | same shape with `lines[]` | #081 |
| C27 | POST + GET `stock/adjustments` | reason codes `SPOILAGE`, `EXPIRED`; `reasonCategory`; `mediaIds` | `requestedBy{id,name}`, `before`, `after` per line | #077 |
| C28 | GET `stock/batches/:batchId`, GET `…/traceability` | — | `manufacturer`, `monthsLeft`, `documents[]`; `ASN` step in `chain[]` | #072 |
| C31 | GET `dashboard/movement-trend` | `variantId` | — | #220 |

### 4.2 Inbound (29 routes)

| ID | Route | Add to request | Add to response | Needed by |
|---|---|---|---|---|
| C06 | GET `gate/asns` | `tab` | `documentState`, `hold{active,reason,at}`; label "Verified" for `MATCHED` | #028, #032, #178 |
| C07 | POST `gate/entries`, GET + PATCH `gate/entries/:id` | `sealNo`, `transporterName`, `appointmentId`; on PATCH `seal{condition,photoKey}` | `seal{no,condition,photoKey,verifiedBy,verifiedAt}`, `transporterName` | #170, #207 |
| C08 | POST `gate/entries/:id/hold` | `varianceType` (OVERWEIGHT, UNDERWEIGHT, EXCESS_LOAD), `reasonCode` list | `hold.varianceType` | #172 |
| C09 | GET `gate/entries/live` | tabs `CLEARED`, `ON_HOLD`; `q`; `page`, `limit` | `counts` for the new tabs | #039 |
| C10 | GET `gate/appointments` | `from`, `to` (month view) | `vehicleRegNo`, `unloadMinutes`, `storageClass`, `priority`, `skuCount`, `units` | #149 |
| C11 | GET `gate/summary` | — | `delta` per card, `throughputPct`, `avgWaitMins` (check the current card fields first) | #039 |
| C12 | GET `receiving`, GET `receiving/counts` | `stage` (IN_PROGRESS, PENDING_QC, QC_PASSED, QC_HOLD), `grnStatus` (READY, BLOCKED, GENERATED), `categoryId`, `scheduledDate` | `grnNo`, `grnStatus`, `qcStatus`, `dockCode`, `receivedQty`; counts per stage | #027, #173, #176, #191 |
| C13 | GET `receiving/overview` | `from`, `to` | `qrPending`, `qcHolds`, `discrepancies`, `trend[]{day,receivedQty,consignments}`, `delta` | #174, #178 |
| C14 | PUT `receiving/:id/lines` | `tempC` per line | `scanStatus`, `tempC` per line | #193, #194 |
| C15 | GET + PUT `receiving/:id/inspection` | `mediaIds` | `mediaIds`, `inspectedBy{id,name}`, `inspectedAt`, `checks[].spec` | #192 |
| C16 | GET `receiving/:id` | — | `documents[]`, `grn{no,status,postedBy,postedAt}`, `dock`, `driver{name,phoneMasked}` | #146, #175, #194 |
| C17 | GET `labels/queue`, GET `labels/queue/kpis` | `grnNo`, `level` | `grnNo`; KPIs `readyToPrint`, `printedToday`, `reprintRequests`, `scanValidatedPct` | #177 |
| C18 | GET `labels/print-log`, GET `…/kpis` | `status`, `printerId`, `q` | `grnNo`, `progressPct`; KPIs `queued`, `printing`, `completedToday` | #047 |
| C19 | GET + PUT `labels/print-settings` | `content{batchExpiry,coldTag,vendorGrnRef}`, `templates` per level, `printAfterGrn` | same | #045 |
| C20 | POST `labels/reprint`, POST `labels/:code/reprint` | `copies` | `copies` | #050 |
| C21 | GET `putaway/tasks`, PATCH `putaway/tasks/:id`, GET `putaway/tasks/summary` | `q`, `grnNo`; on PATCH `dueAt`, `note` | `grnNo`, `dueAt`, `note`; summary `completed`, `exceptions`, `delta` | #052, #054 |
| C22 | GET `coldchain/rooms/:zoneId`, GET `coldchain/dashboard` | — | `humidityPct` (already stored on readings), `capacity{units}`, `occupancy{units,pct}` | #058 |
| C23 | GET `storage/bins/:binId` | — | `stock[].grnNo`, `stock[].asnNo` | #059 |

### 4.3 Refill, counts (7 routes)

| ID | Route | Add to request | Add to response | Needed by |
|---|---|---|---|---|
| C29 | GET `counts`, GET `counts/kpis` | `zoneId`, `categoryId` | `itemsToCount`, `category`; KPIs `dueThisWeek`, `overdue`, `totalUnits`, `abcFocusPct`, `delta` | #078 |
| C30 | POST `counts`, POST `counts/:id/assign` | `counterIds[]` (several counters) | `counters[]` | #075 (with D6) |
| C32 | POST + PATCH + GET `stock/restock-requests` | `priority`; on GET `mine`, `q` | `priority`, `requestedBy{id,name}`, `expectedAt` | #148, #222 |

### 4.4 Fulfilment, picking, packing (19 routes)

| ID | Route | Add to request | Add to response | Needed by |
|---|---|---|---|---|
| C04 | GET `fulfilment/orders` | `channel`, `held` | `channel`, `priorityTag` (PRIORITY, HIGH_VALUE, REGULAR), `slaDueAt` | #011, #085, #094 |
| C05 | GET `fulfilment/operators` | `onShift` | `completedToday`, `onShift`, `shift{id,name}` | #015, #131 |
| C33 | GET `fulfilment/tasks` | `priority`, `q`, `date`, `type` | `assignee{id,name}`, `orderNo`, `linesSummary`, `firstBin`; priority values URGENT, HIGH, STANDARD | #088, #098 |
| C34 | GET `fulfilment/processing` | `packerId` | `packer{id,name}`, `priorityBand`, `packReadiness` | #105 |
| C35 | GET `fulfilment/exceptions` | `assigneeId` | `assignedTo{id,name,role}` | #092 |
| C36 | GET `fulfilment/pnp/summary` | `from`, `to` | `packingAccuracyPct`, `reworks`, `taskDistribution[]`, `productivity[]{bucket,picked,packed}`, `delta` | #097 |
| C37 | GET `fulfilment/pack-stations` | — | `currentPacker{id,name}`, `state` (ACTIVE, IDLE) | #105 |
| C38 | GET `fulfilment/shipments/:id/cartonisation` | — | `handlingFlags[]`, `ruleChecks[]{key,ok}` | #102 |
| C39 | POST `…/packages/:packageId/verify` | — | `expectedGrossKg`, `toleranceKg`, `chargeableKg`, `rangeChecks[]` | #107 |
| C40 | POST `fulfilment/shipments/:id/stage` | `dispatcherId`, `handoverChecks[]` | `dispatcher{id,name}`, `stagingArea{id,code}` | #184 |
| C41 | POST `fulfilment/shipments/:id/pick/complete` | `notes` | `notes` | #103 |
| C42 | GET `fulfilment/dashboard/*` (8 routes) | `channel` | `pct` on each step of `status-strip` | #084 |

### 4.5 Dispatch (7 routes)

| ID | Route | Add to request | Add to response | Needed by |
|---|---|---|---|---|
| C43 | GET `dispatch/board`, GET `dispatch/board/kpis` | `channel`, `priority`, `zone` | `channel`, `priority`, `packages`, `pallets`, `zone`; KPIs `dispatchedToday`, `delivered`, `delta`, `statusMix[]`, `podMix[]`, `planCoveragePct` | #108, #208 |
| C44 | GET `dispatch/carriers`, `dispatch/drivers`, `dispatch/vehicles` | `minOnTimePct`, `vehicleClass` | carriers: `ratePerTonnePaise`, `onTimePct`, `rating`, `capacityKg`; drivers: `licenceValidUntil`, `idProofMasked`; vehicles: `documents{rc,insurance,fitness}` validity | #152, #153, #155 |
| C45 | GET `dispatch/trips` | — | `position{lat,lng}`, `stopsTotal`, `stopsDone`, `packages` | #108 |
| C46 | GET `fulfilment/shipments/:id/pod` | — | `returnedAssets[]`, `rejectedLines[]`, `payment{orderValue,paid,balance,status}` | #158 |

### 4.6 Transfers, quality, returns (7 routes)

| ID | Route | Add to request | Add to response | Needed by |
|---|---|---|---|---|
| C47 | GET `stock/transfers`, GET `stock/transfers/kpis` | `type` | `type`, `itemsCount`, `firstProduct`; KPIs `total`, `completed`, `exceptions`, `delta` | #109 |
| C48 | GET `compliance/kpis` | — | `coverage{coaVerifiedPct,licencesValidPct,rxDocumentedPct}` | strip 120 |
| C49 | GET `quarantine/holds` | — | `product{sku,name}`, `batchNo`, `expiryDate` | strip 120 |
| C50 | GET `/v1/quality/coas` | — | `product{sku,name}`, `manufacturer` | strip 120 |
| C51 | GET `returns`, GET `returns/:id` | `from`, `to`, `reason` | `reason`, `productSummary`, `valuePaise`, `refund{creditNoteNo,amountPaise,status}` | strip 122, #123 |

### 4.7 Setup and account (7 routes)

| ID | Route | Add to request | Add to response | Needed by |
|---|---|---|---|---|
| C52 | POST `/v1/admin/warehouses`, PATCH `/v1/admin/warehouses/:id` | `documents[]{docType,receipt}` (GST, address proof, agreement); bank fields only if D11 = yes | `documents[]{docType,uploadedAt}` | #141 |
| C53 | GET `me` | — | `employeeCode`, `jobTitle`, `shift`, `preferences` | #181 |
| C54 | GET + PATCH `/v1/auth/me` | `dateOfBirth`, `gender`, `addresses{current,permanent}` | same, plus read-only work fields `department`, `reportingTo`, `joinedAt`, `employmentType` | #150, #181 |
| C55 | GET + PUT `/v1/notifications/preferences` | warehouse categories (stock, transfer, receiving, dispatch, adjustment, system) | same | #183, strip 134 |

### 4.8 Changes that cut across many routes

| ID | Change | Scope | Depends on |
|---|---|---|---|
| X1 | `page` + `meta.total` on list routes shown with page numbers | up to 73 cursor-only lists: gate 7, cold chain 7, fulfilment 10, stock 6, vendor settlement 6, receiving 5, quarantine 5, labels 4, dispatch 3, put-away 3, transfers 3, quality 6, others 8 | D8 |
| X2 | `sort` on tables with sortable headers | today only `stock/products`, `stock/records`, `atp/items`, product search, FEFO lots | Tell me which columns must sort |
| X3 | `delta` (change vs previous period) on KPI routes | about 20 KPI routes (already named in C11, C13, C21, C24, C29, C36, C43, C47 and in the new KPI routes) | A daily snapshot. The warehouse README lists this as Future: "product-KPI deltas (no daily SKU snapshot)" |
| X4 | Movement class per SKU and warehouse (FAST, MODERATE, SLOW, DEAD) | C01, C02 | Today only counts (`dashboard/velocity`) and one slow list exist |

---

## 5. Missing APIs

New warehouse routes follow the existing pattern: one handler, registered for the warehouse panel (`/v1/wms`,
warehouse-scoped) and the admin panel (`/v1/admin/wms`, all warehouses).

### 5.1 Needed now — 34 endpoints (29 GET, 4 POST, 1 PUT, 0 PATCH, 0 DELETE)

| ID | Method and path | Purpose | Permission (proposed) | Needed by |
|---|---|---|---|---|
| N01 | GET `team/summary` | Team KPIs: total, on shift, open tasks, completed today, SLA at risk, by role, task status by area | `warehouse.view` | #015, #128 |
| N02 | GET `team/tasks` | One list across pick, pack, put-away, count and replenish tasks, for the staff table and kanban | `fulfilment.supervise` | #020, #129 |
| N03 | GET `approvals/inbox` | The caller's submitted requests and their status across adjustments, variances, refills, overrides | `warehouse.view` | #129, #133 |
| N04 | GET `gate/asns/:id/timeline` | Events of an ASN before arrival | `gate.view` | #037 |
| N05 | GET `gate/weighments` | Weighment history across vehicles | `gate.view` | #217 |
| N06 | GET `receiving/:id/timeline` | Who did what on a receiving (gate, count, QC, GRN) | `inventory.view` | #146, #175 |
| N07 | GET `receiving/vendor-scorecards` | Scorecard row per vendor | `inventory.view` | #064 |
| N08 | GET `labels/jobs` | Label batches with generated / printed / validated counts and KPIs | `inventory.view` | #049 |
| N09 | GET `stock/batches` | Batch list with filters manufacturer, expiry, COA status, location | `inventory.view` | #145 |
| N10 | GET `stock/batches/kpis` | Total batches, quantity, near expiry, COA compliant % | `inventory.view` | #145 |
| N11 | GET `stock/movements/kpis` | Total, in, out, net for the same filters as the ledger | `inventory.view` | #206 |
| N12 | GET `bin-transfers` | Recent bin transfers | `inventory.view` | #081 |
| N13 | GET `stock/accounting/mismatches` | SKUs where physical ≠ accounting, with status; variance by category | `inventory.view` | #074 |
| N14 | GET `stock/products/:variantId/counts` | Count history of one SKU | `inventory.view` | #070 |
| N15 | GET `stock/thresholds` | Reorder rules as a list, with vendor lead time | `inventory.view` | #190, #221 |
| N16 | GET `stock/restock-requests/kpis` | Requests by status, POs by status, pending value | `inventory.view` | #180, #218 |
| N17 | GET `stock/transfers/analytics` | Trend in / out, by type, top products, by warehouse | `inventory.view` | #109 |
| N18 | GET `returns/kpis` | Totals by status, refund / credit value | `inventory.view` | strip 122, #123 |
| N19 | GET `returns/analytics` | Trend, reasons, cycle time, return rate, damage ratio, flow counts, disposition summary | `inventory.view` | #123 |
| N20 | GET `compliance/audit` | Compliance audit trail on screen (the CSV export exists) | `quality.view` | strip 120 |
| N21 | GET `compliance/documents` | Read-only register of invoices, challans, e-way bills, LR copies | `fulfilment.view` | strip 120, #157 |
| N22 | GET `compliance/prescriptions` | Prescription register (farm, doctor, Rx ref, validity, SKU) | `quality.view` | strip 120 |
| N23 | GET `/v1/quality/dashboard` | QC trend, result mix, QC by category, workflow counts | `quality.view` | #121 |
| N24 | GET `integrations/status` | Status of ERP, payment gateway, e-way API, IoT, printers | `warehouse.view` | strip 134 |
| N25 | GET `audit` | Warehouse audit log: time, actor, event, reference | `warehouse.view` | strip 134 |
| N26 | GET `/v1/auth/me/activity` | The caller's own logins and account changes | signed-in user | #138, #196 |
| N27 | GET `/v1/auth/me/activity/export.csv` | Export of the same | signed-in user | #138 |
| N28 | GET `/v1/auth/me/preferences` | Default warehouse, language, timezone, date format | signed-in user | #139 |
| N29 | GET `settings/numbering` | Number series in use (GRN, CN, TR, GP …), read-only | `warehouse.view` | strip 134 |
| N30 | POST `gate/asns/:id/remind` | Send a reminder to the vendor (portal / email) | `gate.operate` | #035 |
| N31 | POST `gate/asns/:id/hold` | Hold an ASN before arrival, with reason | `gate.approve` | #036 |
| N32 | POST `gate/asns/:id/release-hold` | Release that hold | `gate.approve` | #036 |
| N33 | POST `gate/asns/:id/request-correction` | Ask the vendor to correct the ASN | `gate.operate` | #212 |
| N34 | PUT `/v1/auth/me/preferences` | Save the preferences of N28 | signed-in user | #139 |

N30 and N33 only record the request and notify by e-mail today. Vendor-portal delivery needs the vendor
backend, which is not built (README: "vendor-side ASN and document requests").

### 5.2 Depends on a decision — 17 endpoints (4 GET, 13 POST)

| ID | Method and path | Decision |
|---|---|---|
| N35–N37 | POST `receiving/:id/grn/submit`, POST `…/grn/approve` (admin), POST `…/grn/reject` (admin) | D3 |
| N38–N39 | GET + POST `receiving/:id/comments` | D3 |
| N40–N43 | GET + POST `labels/reprint-requests`, POST `…/:id/approve` (admin), POST `…/:id/reject` (admin) | D4 |
| N44–N45 | GET `stock/accounting/documents`, GET `stock/accounting/documents/:id` | D5 |
| N46–N49 | POST `receiving/:id/supplier-invoice`, POST `stock/accounting/documents/:id/verify`, POST `…/approve`, POST `…/reject` | D5 |
| N50–N51 | POST `counts/:id/pause`, POST `counts/:id/resume` | D6 |

### 5.3 Future — not specified yet (about 30 endpoints, an estimate)

| Area | Figma frames | Why it waits |
|---|---|---|
| Demand forecast, planning cycle, planned purchase, safety stock, coverage days | #127, #220, strip 126 | No forecast engine and no planning data |
| Report pages, custom and scheduled reports | strip 126 | No report definition or schedule store; admin metrics need warehouse scope first |
| Attendance, check-in, productivity, incentives | #128, #132 | No attendance or incentive data |
| Count teams and daily counting capacity | #078 | No team entity |
| Generic team tasks | #001–003, #129 | Decision D12 |
| Route optimisation, tolls, traffic, stop clusters | #195 | Needs a maps provider |
| In-transit temperature, speed alerts | #156 | Needs vehicle telematics |
| Partner coverage map; customer delivery rating | #152, #158 | No data source |
| Document templates, compliance score | #157 | Not specified |
| Printer / scanner / logger live status, Bluetooth pairing, live scale, OCR | #047, strip 134, strip 120, #197 | Hardware integrations not built |
| Procurement spend, supplier price comparison, procurement by category | #180, #125 | Purchase prices are kept only as the last PO price |
| Scheduled and repeat orders, credit orders | #096 | Not built (prepaid only) |
| Pallet as an entity (pallet no., pallet positions) | #052, #005 | Stock is tracked by batch and bin; labels carry the pallet level |
| FSSAI / GMP certificate checks, statutory registers | #121, strip 120 | Not specified |
| Vendor-fulfilment fallback in allocation | #086 | Returns NOT_AVAILABLE today |

---

## 6. Required response structures

Field shapes only; no sample values. `?` marks an optional field. Money is integer paise. Times are ISO-8601
UTC. Every response keeps the standard envelope `{ success, data, meta? }`; list `meta` is
`{ limit, nextCursor, page?, total?, totalIsEstimate? }`.

### 6.1 New endpoints

```jsonc
// N01 GET team/summary?warehouseId
{ "asOf": "datetime",
  "team": { "total": "int", "onShift": "int", "byRole": [{ "roleKey": "string", "roleName": "string", "count": "int" }] },
  "tasks": { "open": "int", "inProgress": "int", "completedToday": "int", "slaAtRisk": "int",
             "byArea": [{ "area": "RECEIVING|PUTAWAY|PICK_PACK|DISPATCH|COUNT", "open": "int", "done": "int", "donePct": "number" }] },
  "shifts": [{ "shiftId": "uuid", "name": "string", "start": "HH:mm", "end": "HH:mm", "planned": "int", "present": "int|null" }] }
// "present" stays null until attendance exists (Future).

// N02 GET team/tasks?warehouseId&status&type&assigneeId&priority&q&page&limit
[{ "taskId": "uuid", "taskNo": "string", "type": "PICK|PACK|PUTAWAY|REPLENISH|BIN_TRANSFER|COUNT",
   "title": "string", "refNo": "string", "assignee": { "id": "uuid", "name": "string", "roleName": "string" } ,
   "priority": "URGENT|HIGH|STANDARD", "status": "OPEN|IN_PROGRESS|NEEDS_REVIEW|DONE|CANCELLED",
   "dueAt": "datetime|null", "slaState": "ON_TRACK|DUE_SOON|OVERDUE", "deepLink": "string", "version": "int" }]

// N03 GET approvals/inbox?warehouseId&status&subject&page&limit
[{ "subject": "STOCK_ADJUSTMENT|RECEIVING_VARIANCE|DEBIT_NOTE|RESTOCK|WRITE_OFF|TRANSFER_CLAIM|PUTAWAY_OVERRIDE|GATE_OVERRIDE",
   "id": "uuid", "refNo": "string", "title": "string", "requestedBy": { "id": "uuid", "name": "string" },
   "requestedAt": "datetime", "approverRole": "string", "status": "PENDING|APPROVED|REJECTED", "decidedAt": "datetime|null", "deepLink": "string" }]

// N04 GET gate/asns/:id/timeline   ·   N06 GET receiving/:id/timeline
{ "items": [{ "id": "uuid", "type": "string", "label": "string", "at": "datetime", "by": { "id": "uuid", "name": "string" }, "note": "string|null" }], "next": { "label": "string", "deepLink": "string" } }

// N05 GET gate/weighments?warehouseId&from&to&vehicleRegNo&page&limit
[{ "id": "uuid", "slipNo": "string", "entryId": "uuid", "entryNo": "string", "vehicleDisplay": "string",
   "grossKg": "number", "tareKg": "number|null", "netKg": "number|null", "varianceKg": "number|null", "variancePct": "number|null",
   "status": "string", "method": "string", "capturedAt": "datetime", "capturedBy": { "id": "uuid", "name": "string" } }]

// N07 GET receiving/vendor-scorecards?warehouseId&from&to&page&limit
[{ "vendor": { "id": "uuid", "code": "string", "name": "string" }, "receivings": "int", "otifPct": "number",
   "acceptancePct": "number", "receiptVariancePct": "number", "rejectionPct": "number", "openClaims": "int", "rating": { "score": "number", "band": "string" } }]

// N08 GET labels/jobs?warehouseId&status&variantId&from&to&q&page&limit
{ "kpis": { "batches": "int", "labelsGenerated": "int", "validated": "int", "reprints": "int" },
  "items": [{ "id": "uuid", "jobNo": "string", "receiptId": "uuid", "cnNo": "string", "grnNo": "string|null",
              "product": { "variantId": "uuid", "sku": "string", "name": "string" }, "batchNo": "string",
              "labels": "int", "printed": "int", "verified": "int", "status": "string", "generatedAt": "datetime" }] }

// N09 GET stock/batches?warehouseId&q&manufacturer&expiry&coaStatus&zoneId&page&limit
[{ "batchId": "uuid", "batchNo": "string", "product": { "variantId": "uuid", "sku": "string", "name": "string" },
   "manufacturer": "string|null", "onHand": "int", "uom": "string", "primaryBin": { "id": "uuid", "code": "string" }, "binCount": "int",
   "mfgDate": "date|null", "expiryDate": "date|null", "daysToExpiry": "int|null", "coa": { "status": "VALID|PENDING|EXPIRED|NONE", "coaId": "uuid|null" },
   "ownerType": "SOR|FARMX|JIT" }]
// N10 GET stock/batches/kpis?warehouseId
{ "batches": "int", "units": "int", "nearExpiry30d": "int", "coaCompliantPct": "number", "traceablePct": "number", "asOf": "datetime" }

// N11 GET stock/movements/kpis  (same filters as stock/movements; from and to mandatory)
{ "movements": "int", "inCount": "int", "inUnits": "int", "outCount": "int", "outUnits": "int", "netUnits": "int", "documents": "int" }

// N12 GET bin-transfers?warehouseId&status&from&to&page&limit
[{ "id": "uuid", "taskNo": "string", "product": { "sku": "string", "name": "string" }, "batchNo": "string",
   "sourceBin": { "id": "uuid", "code": "string" }, "destBin": { "id": "uuid", "code": "string" }, "qty": "int",
   "status": "string", "createdAt": "datetime", "completedAt": "datetime|null" }]

// N13 GET stock/accounting/mismatches?warehouseId&date&status&categoryId&page&limit
{ "summary": { "physical": "int", "accounting": "int", "variance": "int", "variancePct": "number",
               "pendingSkus": "int", "reconciledSkus": "int", "totalSkus": "int", "varianceValuePaise": "int|null" },
  "byCategory": [{ "rootCategoryId": "uuid", "name": "string", "varianceUnits": "int", "variancePct": "number" }],
  "items": [{ "variantId": "uuid", "sku": "string", "name": "string", "category": "string", "physical": "int", "accounting": "int",
              "difference": "int", "variancePct": "number", "status": "PENDING|RECOUNT_REQUESTED|RESOLVED", "countId": "uuid|null" }] }

// N14 GET stock/products/:variantId/counts?warehouseId&limit
[{ "countId": "uuid", "countNo": "string", "countType": "string", "countedAt": "datetime", "systemQty": "int", "countedQty": "int", "variance": "int", "countedBy": { "id": "uuid", "name": "string" } }]

// N15 GET stock/thresholds?warehouseId&state&q&page&limit
[{ "variantId": "uuid", "sku": "string", "name": "string", "uom": "string", "reorderLevel": "int", "safetyStock": "int", "targetStock": "int",
   "available": "int", "leadTimeDays": "int|null", "preferredVendor": { "id": "uuid", "name": "string" }, "recommendedQty": "int", "state": "REFILL_NEEDED|WITHIN_LIMITS" }]

// N16 GET stock/restock-requests/kpis?warehouseId&month
{ "month": "YYYY-MM", "requests": { "total": "int", "draft": "int", "underReview": "int", "approved": "int", "rejected": "int" },
  "pos": { "created": "int", "inTransit": "int", "received": "int", "cancelled": "int" }, "expectedNext7d": "int", "pendingValuePaise": "int", "delta": { "requestsPct": "number|null" } }

// N17 GET stock/transfers/analytics?warehouseId&from&to
{ "trend": [{ "month": "YYYY-MM", "inUnits": "int", "outUnits": "int" }], "byType": [{ "type": "string", "count": "int", "pct": "number" }],
  "topProducts": [{ "variantId": "uuid", "sku": "string", "name": "string", "units": "int", "pct": "number" }],
  "byWarehouse": [{ "warehouse": { "id": "uuid", "code": "string", "name": "string" }, "inUnits": "int", "outUnits": "int" }] }

// N18 GET returns/kpis?warehouseId&from&to
{ "total": "int", "inProcess": "int", "closed": "int", "rejected": "int", "inTransit": "int", "refundCreditPaise": "int|null", "delta": { "totalPct": "number|null" } }
// N19 GET returns/analytics?warehouseId&from&to
{ "trend": [{ "day": "date", "count": "int" }], "reasons": [{ "reason": "string", "count": "int", "pct": "number" }],
  "insights": { "avgCycleDays": "number", "returnRatePct": "number", "damageRatioPct": "number", "valueAtRiskPaise": "int|null" },
  "flow": [{ "stage": "REQUESTED|PICKUP_SCHEDULED|RECEIVED|IN_QC|DISPOSITION|CLOSED", "count": "int" }],
  "dispositions": [{ "type": "RESTOCK|RETURN_TO_VENDOR|SCRAP|PENDING", "count": "int", "pct": "number" }] }

// N20 GET compliance/audit   ·   N25 GET audit      ?warehouseId&from&to&entityType&actorId&page&limit
[{ "id": "uuid", "at": "datetime", "actor": { "id": "uuid", "name": "string", "role": "string" }, "event": "string", "entityType": "string", "entityRef": "string", "result": "string" }]

// N21 GET compliance/documents?warehouseId&docType&status&from&to&q&page&limit
[{ "id": "uuid", "docType": "INVOICE|DELIVERY_NOTE|EWAY_BILL|LR_COPY|TRANSFER_CHALLAN", "docNo": "string",
   "subject": { "type": "SHIPMENT|TRANSFER|RTV", "id": "uuid", "refNo": "string" }, "createdAt": "datetime",
   "status": "GENERATED|PENDING|FAILED|CANCELLED|ENTERED", "validUntil": "datetime|null", "pdfPath": "string|null" }]

// N22 GET compliance/prescriptions?warehouseId&q&validOn&page&limit
[{ "id": "uuid", "rxRef": "string", "farm": { "id": "uuid", "code": "string", "name": "string" }, "doctorName": "string",
   "validFrom": "date", "validUntil": "date", "variant": { "sku": "string", "name": "string" }, "orderNo": "string|null", "status": "VALID|EXPIRED|PENDING" }]

// N23 GET /v1/quality/dashboard?warehouseId&from&to
{ "kpis": { "underQc": "int", "approved": "int", "quarantineUnits": "int", "docsCompletePct": "number", "openIncidents": "int", "recallsYtd": "int" },
  "trend": [{ "day": "date", "approved": "int", "rejected": "int" }], "resultMix": [{ "verdict": "PASS|FAIL|PENDING", "count": "int", "pct": "number" }],
  "workflow": { "received": "int", "sampling": "int", "testing": "int", "review": "int" }, "byCategory": [{ "rootCategoryId": "uuid", "name": "string", "passPct": "number" }] }
// "Re-test" is not a backend verdict today; it is left out until defined.

// N24 GET integrations/status
[{ "key": "ERP|PAYMENT_GATEWAY|EWAY_API|EINVOICE_API|IOT_GATEWAY|LABEL_PRINTER|SMS|WHATSAPP", "label": "string", "purpose": "string",
   "state": "CONNECTED|NOT_CONFIGURED|DEGRADED", "lastOkAt": "datetime|null" }]

// N26 GET /v1/auth/me/activity?from&to&type&cursor&limit
[{ "id": "uuid", "at": "datetime", "type": "LOGIN_OK|LOGIN_FAILED|PASSWORD_CHANGED|PROFILE_UPDATED|MFA_ENABLED|MFA_DISABLED|SESSION_REVOKED|PREFERENCES_UPDATED",
   "device": "string|null", "browser": "string|null", "city": "string|null", "ipMasked": "string|null" }]

// N28 GET · N34 PUT /v1/auth/me/preferences
{ "defaultWarehouseId": "uuid|null", "language": "en", "timezone": "string", "dateFormat": "DD/MM/YYYY|MM/DD/YYYY|YYYY-MM-DD", "version": "int" }
// Language: English only for now. Theme, accent and display toggles stay in the browser.

// N29 GET settings/numbering
[{ "key": "string", "label": "string", "prefix": "string", "example": "string", "resetsEvery": "NEVER|YEAR|MONTH|DAY" }]

// N30 POST gate/asns/:id/remind        body { "channel": "EMAIL|VENDOR_PORTAL", "message": "string?" }
// N31 POST gate/asns/:id/hold          body { "reasonCode": "string", "note": "string?", "expectedVersion": "int" }
// N32 POST gate/asns/:id/release-hold  body { "note": "string?", "expectedVersion": "int" }
// N33 POST gate/asns/:id/request-correction  body { "fields": ["string"], "message": "string" }
// All four return the ASN object of gate/asns/:id plus "hold" and "lastReminderAt".
```

### 6.2 Changed endpoints — added fields

The exact added fields are in section 4. Three shapes are used by several routes:

```jsonc
// delta block on KPI values (X3)
{ "value": "number", "delta": { "previous": "number|null", "changePct": "number|null", "basis": "YESTERDAY|PREVIOUS_PERIOD" } }

// velocity class on stock rows (C01, C02)
{ "velocityClass": "FAST|MODERATE|SLOW|DEAD|null", "daysOfCover": "number|null" }

// seal block on a gate entry (C07)
{ "seal": { "no": "string|null", "condition": "INTACT|BROKEN|MISSING|null", "photoKey": "string|null", "verifiedBy": { "id": "uuid", "name": "string" }, "verifiedAt": "datetime|null" } }
```

Where a value cannot be computed yet (for example a delta before the first snapshot day), the field is
returned as `null`, never as a made-up number.

---

## 7. Database, validation and business-logic changes

Nothing below has been applied. Table names follow the existing `Wms…` models; confirm each against the
Prisma schema at build time.

### 7.1 Columns on existing tables (needed now)

| Area | Table | Add | For |
|---|---|---|---|
| Gate | gate entry | `sealNo`, `sealCondition`, `sealPhotoKey`, `sealVerifiedBy`, `sealVerifiedAt`, `transporterName`, `holdVarianceType` | C07, C08 |
| Gate | ASN | `holdReason`, `holdNote`, `holdAt`, `holdBy`, `lastReminderAt` | N30–N33, C06 |
| Gate | dock appointment | `unloadMinutes`, `storageClass`, `priority` | C10 |
| Receiving | receiving line | `tempC` | C14 |
| Receiving | inspection | `mediaIds`, `inspectedBy` | C15 |
| Put-away | floor task | `dueAt`, `note` | C21 |
| Labels | print settings (JSON) | content flags, per-level templates, `printAfterGrn` | C19, D14 |
| Labels | print job | `copies` | C20 |
| Stock | adjustment | `reasonCategory`, `mediaIds`; new reason codes | C27 |
| Counts | cycle count | several counters (link table) | C30, D6 |
| Refill | restock request | `priority` | C32 |
| Fulfilment | task | priority values URGENT, HIGH (today STANDARD, PRIORITY) | C33 |
| Fulfilment | shipment | `dispatcherId`, `handoverChecks`, `pickNotes` | C40, C41 |
| Fulfilment | settings (JSON) | pack weight tolerance, priority-band SLA hours | C39, #105 |
| Setup | warehouse document | new table or reuse of the staff-document pattern for GST, address proof, agreement | C52 |
| Account | user | `dateOfBirth`, `gender`, addresses; preferences (default warehouse, language, date format — timezone already exists) | C54, N28, N34 |

No migration is needed for: humidity (already stored on cold-chain readings), order channel (already on the
order), `employeeCode` (already on the user).

### 7.2 New tables (needed now)

| Table | Purpose | For |
|---|---|---|
| Daily stock snapshot per warehouse (and per SKU for the movement class) | Source for KPI deltas and FAST / MODERATE / SLOW / DEAD. Check first whether the D-76 metrics rollups already hold these numbers | X3, X4, C01, C02, C24 |
| ASN event log (or reuse of the gate event table) | ASN timeline before arrival | N04 |

All other new GET endpoints (N01–N29) read data that already exists.

### 7.3 New tables only if the decision is "yes"

| Decision | Tables |
|---|---|
| D3 | GRN approval state on the receiving, receiving comments, approval-rule subject `GRN` |
| D4 | Reprint requests, approval-rule subject `LABEL_REPRINT` |
| D5 | Supplier invoice + lines, verification status and history |
| D6 | Count pause / resume timestamps |
| D11 | Encrypted warehouse bank account (same pattern as vendor payees) |

### 7.4 Rules that must hold

- **Scope:** every new panel route filters by the caller's warehouses. The settlement reads (8.3) must return
  only rows of the caller's warehouse.
- **Maker and checker stay separate:** the person who raises an adjustment, variance, GRN (D3) or reprint
  (D4) cannot approve it.
- **Writes:** `Idempotency-Key` on every new POST; `expectedVersion` on every update; one transaction per
  state change.
- **Money and documents:** prepaid only; invoices stay automatic and immutable (D1); money in paise.
- **Lists:** `limit` ≤ 100; analytics routes need a `from` and `to` range.
- **Personal data:** driver phone, ID proof and bank account are returned masked; only media keys are stored
  for files.
- **Indexes:** one `CREATE INDEX CONCURRENTLY` migration file per index.
- **Language:** English only; no regional-language fields.
- **Compatibility:** additive changes only, so the admin panel contract check (`check:api`) stays green.

---

## 8. Admin APIs, access and permissions

### 8.1 How access works today

- Staff sign in through `/v1/auth/auth/admin/session` (password, then TOTP if enabled). The access token goes
  in `Authorization: Bearer`; refresh is `/v1/auth/auth/admin/session/refresh`.
- `GET me` returns the user's warehouses with the permission keys held in each one, the default warehouse
  and module flags. The sidebar and every button should be driven by this response.
- `/v1/admin/wms/*` (827 routes) needs the permission across all warehouses. `/v1/wms/*` (750 routes) runs
  the same handlers limited to the caller's warehouses. Quality has the same pair (44 admin, 39 panel).
- 82 routes have no panel twin (77 warehouse + 5 quality). 26 of them are approve / reject decisions and master-data writes, 1 is the
  approval-rules read (8.3), and 55 are admin configuration (routing rules, settings, metrics, cutover, jobs).

### 8.2 Warehouse master routes

All 88 `/v1/admin/warehouses/*` routes (warehouses, zones, racks, bins, docks, staging, yard, calendar,
shifts, service areas, team, storage rules, stats) have no `/v1/wms` twin. They are warehouse-scoped by
permission, so a warehouse role that holds `warehouse.view`, `warehouse.configure` or `warehouse.team_manage`
can call them at the `/v1/admin/warehouses` path for its own warehouse. No new route is needed; the role
grants decide who sees Setup and Team. This was read from the route contract, not tested with a live
warehouse-manager login.

### 8.3 Reads the panel needs but cannot reach (12)

| Route (admin today) | For | Change |
|---|---|---|
| GET `/v1/admin/wms/approval-rules` | #134 Approval Rules - View | Register the read for the panel with `warehouse.view` |
| GET `/v1/admin/settlements/payables`, `…/payables/:id` | Vendor Payables - View | New panel path (for example `/v1/wms/settlements/*`) limited to the caller's warehouses |
| GET `/v1/admin/settlements/runs`, `…/runs/:id` | Settlement Status - View | same |
| GET `/v1/admin/settlements/deductions`, `…/deductions/:id` | Deductions | same |
| GET `/v1/admin/settlements/statements`, `…/statements/:id`, `…/statements/:id/pdf`, `…/statements/:id/export.csv` | Statements | same |
| GET `/v1/admin/settlements/kpis` | #125 pending settlement, settlement donut | same |

Runs and statements are per vendor, not per warehouse. Decide whether a warehouse manager sees the whole
vendor run or only the lines of their warehouse; bank details (`runs/:id/payee`) must stay admin-only.

### 8.4 Stay admin-only (26 + 55)

Approve / reject for receiving variances, debit notes, disposals, restock requests, transfer claims, write-offs,
vendor returns, ownership rules, recalls and COA review; all routing, ATP, valuation, settings, metrics, jobs
and cutover routes. The Figma says the same ("Super Admin approves", "manager cannot place or approve PO").

### 8.5 Permission keys

| Key | State | Used by |
|---|---|---|
| `warehouse.view`, `inventory.view`, `fulfilment.view`, `gate.view`, `quality.view`, `cold_chain.view` | exist | all reads, incl. N01, N03–N25, N29 |
| `gate.operate`, `gate.approve`, `inventory.receive`, `labels.manage`, `floor.move`, `counts.manage`, `inventory.restock_request`, `inventory.transfer`, `fulfilment.manage`, `fulfilment.supervise`, `logistics.dispatch_assign`, `warehouse.configure`, `warehouse.team_manage` | exist | existing writes, N02, N30–N33 |
| `settlement.view` limited to own warehouses | **new scope** (today all-warehouses only) | 8.3 |
| `receiving.grn_approve` | **new, only if D3** | N36, N37 |
| `labels.reprint_approve` | **new, only if D4** | N42, N43 |
| `accounting.verify`, `accounting.post` | **new, only if D5** | N47–N49 |

New keys need `db:seed` and a role-template update. The permission keys added by the earlier rounds
(D-74, D-75, D-77) are not seeded on the shared database yet; that has to happen before any panel screen can
be tested against it.

### 8.6 Admin panel impact

- Each new warehouse route also appears under `/v1/admin/wms`, so the admin contract must be regenerated and
  `check:api` re-run.
- Each "yes" to D3, D4 or D5 adds an approval queue screen to the admin panel.
- Menu items to hide by permission in the warehouse panel: Create PO, Process Settlement, Create Batch,
  Add Template, Add Another Product (on vendor shipments), Approve & Post.

---

## 9. Module status and remaining work

"Backend" = state of the server code. "UI" = state of `farmX-warehouse-main`. No module is finished end to
end, because no page calls a real API yet.

| Module | Backend | Ready screens | Change | New | Future | UI |
|---|---|---|---|---|---|---|
| 01 Dashboard | Built | Overview, Real-time Stock, Order Status, Alerts, Ownership, SLA (3 metrics are `future`) | C01, C03, C04, C05 | N01, N02 | SKU forecast, pallet capacity, generic task (D12) | Mock |
| 02 Inbound | Built | ASN review, gate, weighbridge, gate pass, receiving, QC, variances, debit notes, labels, put-away, bin and cold-room views | C06–C23 (29 routes) | N04–N08, N30–N33 | OCR, live scale, printer status, pallets; GRN approval (D3), reprint approval (D4) | Mock |
| 03 Inventory | Built | All stock, product detail, reserved, alerts, ownership, movements, locations, counts, adjustments | C02, C24–C30 | N09–N14 | Count teams; accounting documents (D5); session (D6) | Mock |
| 04 Refill & Procurement | Partly built | Alerts, monthly list, create and track requests, PO tracking, expected deliveries | C31, C32 | N15, N16 | Forecast, spend, supplier comparison | Mock |
| 05 Order Fulfilment | Built | New orders, allocation, FEFO, tasks, processing, dispatched, delivered, exceptions, split, holds, compliance, bulk | C04, C33–C35, C42 | — | Scheduled / repeat orders, vendor fallback, hourly SLA trend | Mock |
| 06 Picking & Packing | Built | Queue, task, scan, verification, exceptions, packing, weight, QC, staging, waves | C33–C41 | — | Live scale; SKU substitution (D7) | Mock |
| 07 Dispatch & Delivery | Built | Board, assignment, scheduling, scan-out, gate pass, tracking, POD, failed delivery, courier, fleet | C43–C46 | N21 | Route optimisation, telematics, templates, score, rating; manual invoice (D1) | Mock |
| 08 Transfers | Built | All 10 submenus | C47 | N17 | — | Mock |
| 09 Quality & Compliance | Built | Sampling, COA, cold chain, quarantine, recall, investigations, e-way register, licences | C22, C48–C50 | N20–N23 | FSSAI / GMP checks, statutory registers, logger pairing | Mock |
| 10 Returns | Built (warehouse side) | Pickup, receiving, QC, disposition, return to vendor | C51 | N18, N19 | Customer return request from the app | Mock |
| 11 Vendor & Settlement | Built for admin only | Vendor stock, ownership rules, ageing, scorecard | — | 11 panel reads (8.3) | Procurement by category | Mock |
| 12 Planning & Reports | Not built | CSV exports only | — | — | Whole module | Mock |
| 13 Team & Tasks | Partly built | Team, roles, shifts, typed tasks, reassignment | C05 | N01–N03 | Attendance, productivity, incentives | Mock |
| 14 Warehouse Setup | Built | Warehouses, wizard, storage, docks, service areas, team, masters, sync status | C52, C55 | N24, N25, N29, approval-rules read | Device live status, offline queue | Mock |
| My Account | Built in auth + notification services | Login, password, 2FA, sessions, notification channels | C53–C55 | N26–N28, N34 | Notification frequency, SMS | Mock (has a signup page to remove, D10) |

Existing UI data layer (applies to every module): 235 pages, 36 repositories, 32 mock files (31 in `src/mocks` plus `constants/mockData.ts`); mock mode is on
whenever `NEXT_PUBLIC_API_BASE_URL` is empty; `ops.repository.ts` reads and writes whole JSON blobs at
`/wms/ops/:key`, which the backend does not have and will not get — each of those screens must move to the
real routes in section 2.

---

## 10. Counts

| | GET | POST | PUT | PATCH | DELETE | Total |
|---|---|---|---|---|---|---|
| Reviewed: warehouse-service admin | 454 | 363 | 31 | 46 | 21 | 915 |
| Reviewed: quality-service admin | 22 | 18 | 4 | 0 | 0 | 44 |
| Reviewed: vendor-service admin | 20 | 22 | 1 | 1 | 0 | 44 |
| Reviewed: auth account routes | 3 | 14 | 0 | 1 | 3 | 21 |
| Reviewed: notification user routes | 6 | 4 | 1 | 0 | 1 | 12 |
| **Reviewed in total** | **505** | **421** | **37** | **48** | **25** | **1,036** |
| Needs change | 66 | 13 | 4 | 5 | 0 | 88 |
| Needs panel read access | 12 | 0 | 0 | 0 | 0 | 12 |
| New, needed now | 29 | 4 | 1 | 0 | 0 | 34 |
| New, decision-dependent | 4 | 13 | 0 | 0 | 0 | 17 |

| Class | Warehouse + quality + vendor | Account + notification | Total |
|---|---|---|---|
| Reusable without change | 749 | 29 | 778 |
| Needs request / response change | 84 | 4 | 88 |
| Needs panel read access | 12 | 0 | 12 |
| Admin-only, stays | 26 | 0 | 26 |
| Not on any new-Figma frame | 132 | 0 | 132 |
| **Total** | **1,003** | **33** | **1,036** |

Panel registrations read in addition: 750 (`/v1/wms`) + 39 (`/v1/quality`) = 789.
Lists: 117 accept a cursor, 44 of those also accept a page number, 73 are cursor-only, 5 accept a sort.

Per-feature split: Appendix A. Per-route class: the companion file.

---

## 11. Implementation roadmap

Order follows dependencies: the UI cannot show real data before Phase 0, list and KPI changes in Phase 1 are
shared by every later module, and decision-dependent work waits in Phase 7. Each backend phase ends with the
same checks: unit tests, database tests, a concurrency test for every new write, Swagger entries, admin
contract regenerated with `check:api` green, and p95 under 200 ms (reads near 50 ms) on the test database.
One heavy process at a time on the dev machine.

| Phase | Work | Depends on | Size |
|---|---|---|---|
| **Review stop 1** | You answer D1–D14 and approve this plan | — | — |
| 0 · Foundation | Shared database: apply the pending D-74, D-75, D-77 migrations and `db:seed` (needs your OK). UI: real sign-in with 2FA, access token in memory, refresh with a cross-tab lock, envelope and error handling, `me`-driven warehouse switcher and permission-driven menu, cursor / page list adapter, remove signup (D10), remove `/wms/ops/:key`. Allow the panel's origin on the server | Review stop 1 | UI only; no backend code |
| 1 · Shared backend changes | X1 page + total on the agreed lists; X2 sort; daily snapshot and deltas (X3); movement class (X4, C01, C02); `channel` (C04, C42, C43) | D8 | 2 new tables; C01–C04 plus the lists and KPI routes agreed in D8 |
| 2 · Inbound | C06–C23; N04–N08, N30–N33; label timing setting (D14) | Phase 1 | 29 changed, 9 new |
| 3 · Inventory and Refill | C24–C32; N09–N16 | Phase 1 | 16 changed, 8 new |
| **Review stop 2** | Demo of modules 01–04 on real data; confirm before the outbound half | Phases 0–3 | — |
| 4 · Fulfilment, Picking & Packing, Dispatch | C33–C46; N21; read-only documents screen for 07.06 (D1) | Phase 1 | 24 changed, 1 new |
| 5 · Transfers, Quality, Returns, Vendor & Settlement | C47–C51; N17–N20, N22, N23; settlement panel reads (8.3) with warehouse scope | Phase 1 | 7 changed, 6 new, 12 panel reads |
| 6 · Team, Setup, Account | C05, C52–C55; N01–N03, N24–N29, N34 | Phase 0 | 8 changed, 10 new |
| 7 · Decision-dependent | D3 GRN approval, D4 reprint approval, D5 supplier invoice, D6 count session — only the ones you approve; plus their admin-panel screens | Decisions; phases 2–3 | up to 17 new |
| 8 · Future modules | Planning & Reports, attendance / productivity / incentives, route optimisation, telematics, hardware status — each needs its own specification first | Separate approval | not sized |

UI wiring happens module by module right after its backend phase: replace the module's repository with real
calls, delete its mock file, check every screen of section 2 against live data. A module counts as complete
only when no page of it reads a mock file.

> **Execution addendum (2026-12-12):** Nothing in this plan is removed, **but `farmX-warehouse-main` (Warehouse UI) integration is on hold / NOT to be wired right now**. All implementation work should be done **only in `backend` and `admin-panel`** (backend routes, schemas, migrations, `db:seed`, plus `admin-panel` contract regeneration, screens, and approval queues).

### Testing per phase

| Check | What |
|---|---|
| Contract | Every changed route keeps all old fields (snapshot of the old response shape compared with the new one) |
| Scope | Each new panel route called with a user of warehouse A must not return rows of warehouse B |
| Separation of duties | The requester cannot approve their own request on every new approval path |
| Concurrency | Two simultaneous calls on each new POST: one succeeds, the other gets a conflict; repeating the same `Idempotency-Key` returns the first result |
| Paging | `page` + `total` and cursor return the same rows in the same order |
| Performance | p95 per new or changed route on a seeded database; list routes with realistic row counts |
| UI | For each wired screen: loading, empty, error, no-permission and stale-version states |

---

## Appendix A — Route split per backend feature

Columns: "Ready" = reusable as is · "Needs change" = section 4 · "Needs panel read" = 8.3 ·
"Admin-only (stays)" = 8.4 · "Not on new Figma" = no frame uses it; kept untouched.

| Service / feature | Routes | GET | POST | PUT | PATCH | DELETE | Panel twin | No twin | Ready | Needs change | Needs panel read | Admin-only (stays) | Not on new Figma |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| quality/audit | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 0 |
| quality/coas | 9 | 4 | 3 | 2 | 0 | 0 | 7 | 2 | 6 | 1 | 0 | 1 | 1 |
| quality/labs | 5 | 2 | 2 | 1 | 0 | 0 | 5 | 0 | 5 | 0 | 0 | 0 | 0 |
| quality/release | 16 | 9 | 7 | 0 | 0 | 0 | 13 | 3 | 13 | 0 | 0 | 3 | 0 |
| quality/samples | 9 | 3 | 6 | 0 | 0 | 0 | 9 | 0 | 9 | 0 | 0 | 0 | 0 |
| quality/specs | 4 | 3 | 0 | 1 | 0 | 0 | 4 | 0 | 4 | 0 | 0 | 0 | 0 |
| vendor/settlement | 44 | 20 | 22 | 1 | 1 | 0 | 0 | 44 | 0 | 0 | 11 | 0 | 33 |
| warehouse/approvals | 2 | 1 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 1 | 1 | 0 |
| warehouse/assets | 6 | 2 | 4 | 0 | 0 | 0 | 6 | 0 | 6 | 0 | 0 | 0 | 0 |
| warehouse/atp | 8 | 6 | 1 | 1 | 0 | 0 | 7 | 1 | 0 | 0 | 0 | 0 | 8 |
| warehouse/calendar | 9 | 1 | 2 | 2 | 2 | 2 | 0 | 9 | 9 | 0 | 0 | 0 | 0 |
| warehouse/coldchain | 43 | 21 | 19 | 0 | 3 | 0 | 43 | 0 | 41 | 2 | 0 | 0 | 0 |
| warehouse/compliance | 32 | 15 | 14 | 2 | 1 | 0 | 25 | 7 | 22 | 1 | 0 | 1 | 8 |
| warehouse/consignment | 12 | 5 | 6 | 0 | 1 | 0 | 10 | 2 | 10 | 0 | 0 | 2 | 0 |
| warehouse/counts | 20 | 8 | 9 | 3 | 0 | 0 | 20 | 0 | 16 | 4 | 0 | 0 | 0 |
| warehouse/dashboard | 16 | 14 | 1 | 1 | 0 | 0 | 16 | 0 | 14 | 1 | 0 | 0 | 1 |
| warehouse/dispatch | 73 | 36 | 31 | 0 | 5 | 1 | 73 | 0 | 67 | 6 | 0 | 0 | 0 |
| warehouse/docks | 20 | 5 | 9 | 0 | 3 | 3 | 0 | 20 | 20 | 0 | 0 | 0 | 0 |
| warehouse/floor | 44 | 19 | 22 | 1 | 2 | 0 | 41 | 3 | 38 | 5 | 0 | 0 | 1 |
| warehouse/fulfilment | 186 | 98 | 70 | 5 | 10 | 3 | 175 | 11 | 147 | 20 | 0 | 0 | 19 |
| warehouse/gate | 92 | 43 | 42 | 1 | 4 | 2 | 86 | 6 | 84 | 8 | 0 | 0 | 0 |
| warehouse/labels | 34 | 17 | 14 | 2 | 1 | 0 | 34 | 0 | 26 | 8 | 0 | 0 | 0 |
| warehouse/orders | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 0 |
| warehouse/payments-view | 5 | 5 | 0 | 0 | 0 | 0 | 5 | 0 | 4 | 0 | 0 | 0 | 1 |
| warehouse/portal | 3 | 3 | 0 | 0 | 0 | 0 | 3 | 0 | 2 | 1 | 0 | 0 | 0 |
| warehouse/quarantine | 31 | 11 | 19 | 0 | 1 | 0 | 27 | 4 | 26 | 1 | 0 | 4 | 0 |
| warehouse/receiving | 49 | 22 | 21 | 4 | 2 | 0 | 40 | 9 | 33 | 7 | 0 | 6 | 3 |
| warehouse/restock | 17 | 7 | 9 | 0 | 1 | 0 | 13 | 4 | 9 | 4 | 0 | 3 | 1 |
| warehouse/returns | 9 | 2 | 7 | 0 | 0 | 0 | 9 | 0 | 7 | 2 | 0 | 0 | 0 |
| warehouse/routing | 22 | 10 | 7 | 3 | 1 | 1 | 12 | 10 | 0 | 0 | 0 | 0 | 22 |
| warehouse/service-areas | 10 | 5 | 2 | 0 | 1 | 2 | 0 | 10 | 10 | 0 | 0 | 0 | 0 |
| warehouse/stats | 2 | 2 | 0 | 0 | 0 | 0 | 0 | 2 | 2 | 0 | 0 | 0 | 0 |
| warehouse/stock | 94 | 68 | 21 | 4 | 1 | 0 | 73 | 21 | 55 | 10 | 0 | 3 | 26 |
| warehouse/storage | 13 | 4 | 3 | 0 | 3 | 3 | 0 | 13 | 13 | 0 | 0 | 0 | 0 |
| warehouse/storage-rules | 5 | 2 | 1 | 0 | 1 | 1 | 0 | 5 | 5 | 0 | 0 | 0 | 0 |
| warehouse/team | 8 | 3 | 2 | 1 | 1 | 1 | 0 | 8 | 8 | 0 | 0 | 0 | 0 |
| warehouse/transfers | 29 | 9 | 18 | 0 | 1 | 1 | 27 | 2 | 26 | 1 | 0 | 2 | 0 |
| warehouse/valuation | 8 | 4 | 4 | 0 | 0 | 0 | 5 | 3 | 0 | 0 | 0 | 0 | 8 |
| warehouse/warehouses | 12 | 5 | 5 | 0 | 1 | 1 | 0 | 12 | 10 | 2 | 0 | 0 | 0 |
| **Total** | **1003** | 496 | 403 | 36 | 47 | 21 | 789 | 214 | **749** | **84** | **12** | **26** | **132** |

## Appendix B — Figma frame index

Frame numbers used in this report, in file-name order of `Documents/FarmX Warehouse new`.

| # | File | # | File |
|---|---|---|---|
| 001 | 01 · Assign Team Task · Basic Details.png | 113 | 08.04 · Transfer Pick & Scan-out.png |
| 002 | 01 · Assign Team Task · Items & Documents.png | 114 | 08.05 · In-transit Transfers.png |
| 003 | 01 · Assign Team Task · Review & Confirm.png | 115 | 08.06 · Destination Receiving.png |
| 004 | 01 · Connected warehouse journey.png | 116 | 08.07 · Completed Transfers.png |
| 005 | 01 Warehouse Dashboard.png | 117 | 08.08 · Transfer Documents.png |
| 006 | 01.01 · Warehouse Overview.png | 118 | 08.09 · Replenishment Transfers.png |
| 007 | 01.01 · Warehouse Overview-1.png | 119 | 08.10 · Transfer Variances.png |
| 008 | 01.02 · Real-time Stock.png | 120 | [8 tiles] 09 Quality & Compliance · Sampling & COA → Quality Verification → Cold Chain → Quarantine\09 · undefined · 1280px.png |
| 009 | 01.02 · Real-time Stock-1.png | 121 | 09 Quality & Compliance · Sampling & COA → Quality Verification → Cold Chain → Quarantine\09 Quality & Compliance Dashboard.png |
| 010 | 01.02 · Real-time Stock-low stock.png | 122 | [7 tiles] 10 Returns & Reverse Logistics · Return Request → Reverse Pickup → Return Receiving → QC → Disposition → Refund\10 · undefined · 1280px.png |
| 011 | 01.03 · Order Status.png | 123 | 10 Returns & Reverse Logistics · Return Request → Reverse Pickup → Return Receiving → QC → Disposition → Refund\10 Returns & Reverse Logistics.png |
| 012 | 01.03 · Order Status-1.png | 124 | [6 tiles] 11 Vendor & Settlement · Vendor Stock → SOR\11 · undefined · 1280px.png |
| 013 | 01.03 · Order Status-2.png | 125 | 11 Vendor & Settlement · Vendor Stock → SOR\11 Vendor & Settlement.png |
| 014 | 01.04 · Alerts & Notifications.png | 126 | [8 tiles] 12 · undefined · 1280px.png |
| 015 | 01.05 · My Team Dashboard.png | 127 | 12 Planning & Reports.png |
| 016 | 01.05 · My Team Dashboard-1.png | 128 | 13 Team & Tasks Dashboard.png |
| 017 | 01.07 · Alerts & My Tasks.png | 129 | 13.02 · my tasks  & Task Reassignment.png |
| 018 | 01.07 · Alerts & My Tasks-1.png | 130 | 13.02 · my tasks  & Task Reassignment-1.png |
| 019 | 01.07 · Alerts & My Tasks-2.png | 131 | 13.03 · Task Priorities & SLA.png |
| 020 | 01.07 · Alerts & My Tasks-3.png | 132 | 13.04 · Shifts & Attendance,Productivity.png |
| 021 | 01.07 · Alerts & My Tasks-4.png | 133 | 13.08 · Pending Approval Requests.png |
| 022 | 01.07 · Alerts & My Tasks-5.png | 134 | [7 tiles] 14 · undefined · 1280px.png |
| 023 | 01.07 · Alerts & My Tasks-6.png | 135 | 14.01 · All Warehouses.png |
| 024 | 01.07 · SLA & Performance.png | 136 | AC.06 Profile Saved Success Popup.png |
| 025 | 01.08 · Ownership (SOR\Purchase).png | 137 | AC.08 Password Changed Success Popup.png |
| 026 | 02.01 · Expected Shipments.png | 138 | Account Activity.png |
| 027 | 02.01.02 · Ordered\Yet to Receive.png | 139 | Account Preferences - FarmX Warehouse.png |
| 028 | 02.01.03 · ASN Submitted.png | 140 | Accounting Stock Dashboard.png |
| 029 | 02.01.04 · Vendor ASN Details.png | 141 | Add Warehouse Form.png |
| 030 | 02.01.05 · Shipment Items & Documents.png | 142 | Add Warehouse Form-1.png |
| 031 | 02.01.07 · Verify ASN\Match PO.png | 143 | Aligned row.png |
| 032 | 02.01.08 · ASN Verified.png | 144 | Aside - Right 4 cols Detail Panel.png |
| 033 | 02.01.E01 · Vendor Documents.png | 145 | Batch & Location Details.png |
| 034 | 02.01.E02 · Request Missing Documents.png | 146 | Consignment Details.png |
| 035 | 02.01.E03 · Send ASN Reminder.png | 147 | Create GRN.png |
| 036 | 02.01.E04 · Place Shipment on Hold.png | 148 | Create Refill Request.png |
| 037 | 02.01.E05 · Consignment Timeline.png | 149 | Dock Scheduling Board.png |
| 038 | 02.02 · Create Shipment.png | 150 | Edit Profile.png |
| 039 | 02.02.01 · Gate Queue.png | 151 | FarmX - 07.06 Invoice, Challan & E-way Bill.png |
| 040 | 02.02.08 · Inward Gate Pass.png | 152 | FarmX - 07.08 Logistics Partner Assignment.png |
| 041 | 02.02.E01 · Gate Entry Details.png | 153 | FarmX - 07.09 Vehicle, Driver & Dock Scheduling.png |
| 042 | 02.03 · Gate Entry & Weighbridge.png | 154 | FarmX - 07.12 Scan-out & Vehicle Handover.png |
| 043 | 02.04 · Dock Scheduling.png | 155 | FarmX - 07.13 Outward Gate Pass.png |
| 044 | 02.05 · Receiving Queue.png | 156 | FarmX - 07.14  Delivery Tracking.png |
| 045 | 02.05.02 Generate QR Labels.png | 157 | FarmX - Documents & Compliance Dashboard.png |
| 046 | 02.05.03 QR Traceability Details.png | 158 | FarmX - Proof of Delivery.png |
| 047 | 02.05.05 Print Queue.png | 159 | FLOW\119762.png |
| 048 | 02.05.06 QR Scan Validation.png | 160 | FLOW\135580.png |
| 049 | 02.05.07 QR Batch History.png | 161 | FLOW\94651.png |
| 050 | 02.05.08 Reprint Request.png | 162 | FLOW\95004.png |
| 051 | 02.06 · Damage & Variance.png | 163 | FLOW\newASNHold.png |
| 052 | 02.06.01 Put-away Queue.png | 164 | FLOW\newDocs.png |
| 053 | 02.06.02 Suggested Storage Locations.png | 165 | FLOW\newMissing.png |
| 054 | 02.06.03 Assign Put-away Task.png | 166 | FLOW\newReminder.png |
| 055 | 02.06.04 Scan Pallet & Bin.png | 167 | FLOW\newTimeline.png |
| 056 | 02.06.05 Confirm Put-away.png | 168 | Frame 2147225786.png |
| 057 | 02.06.06 Rack\Bin Overview.png | 169 | Frame 2147225795.png |
| 058 | 02.06.07 Cold Room Rack.png | 170 | Gate Approval\Decision.png |
| 059 | 02.06.08 Storage Location Details.png | 171 | Gate Document Verification.png |
| 060 | 02.06.09 Movement History.png | 172 | Gate Variance.png |
| 061 | 02.06.10 Put-away Completion.png | 173 | GRN & Consignments List.png |
| 062 | 02.07 · GRN & Consignments.png | 174 | GRN & Consignments Overview.png |
| 063 | 02.08 · Inbound QC.png | 175 | GRN Detail & Approval.png |
| 064 | 02.09 · Vendor Debit Notes & Scorecard.png | 176 | GRN Queue.png |
| 065 | 02.10 · QR Generation & Printing.png | 177 | Html → Body.png |
| 066 | 02.11 · Put-away & Storage.png | 178 | Inbound Overview.png |
| 067 | [9 tiles] 03 · undefined · 1280px.png | 179 | Label Preview.png |
| 068 | 03 Stock & Inventory.png | 180 | MainContentWrapper.png |
| 069 | 03.02 · All Stock.png | 181 | My account.png |
| 070 | 03.03 Physical Stock Detail.png | 182 | My account-1.png |
| 071 | 03.05 Accounting Stock Detail.png | 183 | Notifications - FarmX Warehouse.png |
| 072 | 03.07 Batch Traceability Details.png | 184 | Packed Order Handover\Ready for Dispatch.png |
| 073 | 03.08 · Storage Locations.png | 185 | Packing QC & Seal Verification.png |
| 074 | 03.11 Reconciliation Dashboard.png | 186 | Physical Stock Dashboard.png |
| 075 | 03.12 Reconciliation Session.png | 187 | Procurement Status\Sidebar.png |
| 076 | 03.13 Variance Investigation.png | 188 | Procurement Status\Sidebar-1.png |
| 077 | 03.14 Stock Adjustment Request.png | 189 | Procurement Status\Workspace.png |
| 078 | 03.15 Cycle Count Planner.png | 190 | Procurement Status\Workspace-1.png |
| 079 | 03.16 Cycle Count Scanner.png | 191 | QC Discrepancy Review.png |
| 080 | 03.17 Count Result Review.png | 192 | QC Inspection.png |
| 081 | 03.8 Bin Transfer & Location Move.png | 193 | Receiving Item Verification.png |
| 082 | 05 · Order Exception · Basic Details.png | 194 | Receiving Workspace.png |
| 083 | 05 · Order Exception · Review & Confirm.png | 195 | Route Details & Delivery Stops.png |
| 084 | 05 Fulfilment Operations.png | 196 | Security & Login - FarmX Warehouse.png |
| 085 | 05.01 · New Orders.png | 197 | shipment details.png |
| 086 | 05.02 · Warehouse Allocation.png | 198 | Sidebar.png |
| 087 | 05.03 · Stock & FEFO Allocation.png | 199 | Sidebar-1.png |
| 088 | 05.04 · Assign Tasks.png | 200 | Sidebar-2.png |
| 089 | 05.05 · Processing Orders.png | 201 | Sidebar-3.png |
| 090 | 05.06 · Dispatched Orders.png | 202 | Sidebar-4.png |
| 091 | 05.07 · Delivered\Fulfilled.png | 203 | Sidebar-5.png |
| 092 | 05.08 · Order Exceptions.png | 204 | Sidebar-6.png |
| 093 | 05.09 · Split\Partial Orders.png | 205 | Sidebar-7.png |
| 094 | 05.10 · Order Holds.png | 206 | Stock Movement.png |
| 095 | 05.11 · Compliance & Payments.png | 207 | Vehicle Arrival & Check-in.png |
| 096 | 05.12 · Scheduled\Bulk Orders.png | 208 | W 07.02 Ready for Dispatch – Orders List.png |
| 097 | 06.01 · Picking Queue.png | 209 | W11.03 — Assign Delivery Partner.png |
| 098 | 06.02 · Pick List.png | 210 | W11.03 — Assign Delivery Partner-1.png |
| 099 | 06.03 Picking Task Details.png | 211 | W11.10 — Failed Delivery.png |
| 100 | 06.04 Assigned Pallet & Bin Location (Glassmorphism).png | 212 | W5.02 · Shipment Detail View.png |
| 101 | 06.05 Scan Product & Pallet (Glassmorphism).png | 213 | Warehouse Manager\Menu.png |
| 102 | 06.06 Pick Quantity Verification.png | 214 | Warehouse Storage Setup Dashboard.png |
| 103 | 06.06 Picking Review.png | 215 | Warehouse Storage Setup Dashboard-1.png |
| 104 | 06.07 Picking Exceptions.png | 216 | Warehouse Storage Setup Dashboard-2.png |
| 105 | 06.09 Packing Queue.png | 217 | Weighbridge Measurement.png |
| 106 | 06.09 Packing Queue-1.png | 218 | Workspace.png |
| 107 | 06.12 Weight & Dimension Check.png | 219 | Workspace-1.png |
| 108 | 07 Dispatch & Delivery Dashboard.png | 220 | Workspace-2.png |
| 109 | 08 Warehouse Transfers.png | 221 | Workspace-3.png |
| 110 | 08.01 · Transfer Dashboard.png | 222 | Workspace-4.png |
| 111 | 08.02 · Create Transfer.png | 223 | Workspace-5.png |
| 112 | 08.03 · Transfer Approvals.png | 224 | Workspace-6.png |
