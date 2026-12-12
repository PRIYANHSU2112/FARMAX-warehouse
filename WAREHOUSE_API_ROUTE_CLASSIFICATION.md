# FARMAX Warehouse — route classification

Companion to [WAREHOUSE_API_GAP_ANALYSIS.md](WAREHOUSE_API_GAP_ANALYSIS.md). Generated on 2026-12-11 from the backend route contract; no route was called.

- **Panel**: `yes` = the same handler is also registered for the warehouse panel (`/v1/wms/…` or `/v1/quality/…`); `scoped` = warehouse-scoped route under `/v1/admin/warehouses`; `no` = admin only.
- **Class**: Ready · Needs change (see the C-number in section 4 of the report) · Needs panel read (section 8.3) · Admin-only (stays) · Not on new Figma (kept untouched).

## quality / audit (1)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/quality/audit` | yes | Ready |  | Audit trail (who entered results, who approved, who released) |

## quality / coas (9)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/quality/coas` | yes | Needs change | C50 | Certificates |
| POST | `/v1/admin/quality/coas` | yes | Ready |  | Upload manufacturer COA (auto-link) |
| GET | `/v1/admin/quality/coas/:id` | yes | Ready |  | COA review / certificate details |
| POST | `/v1/admin/quality/coas/:id/confirm-mapping` | yes | Ready |  | Confirm COA mapping |
| PUT | `/v1/admin/quality/coas/:id/results` | yes | Ready |  | Enter manufacturer COA results |
| POST | `/v1/admin/quality/coas/:id/review` | yes | Ready |  | Review certificate (approve / reject) |
| GET | `/v1/admin/quality/coas/sla` | no | Not on new Figma |  | Approvals SLA: certificates to review |
| GET | `/v1/admin/quality/coas/stats` | no | Admin-only (stays) |  | Certificate counts for a date range |
| PUT | `/v1/admin/quality/samples/:id/results` | yes | Ready |  | Enter independent lab results of a sample |

## quality / labs (5)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/quality/labs` | yes | Ready |  | Laboratories |
| POST | `/v1/admin/quality/labs` | yes | Ready |  | Add a laboratory |
| GET | `/v1/admin/quality/labs/:id` | yes | Ready |  | One laboratory |
| PUT | `/v1/admin/quality/labs/:id` | yes | Ready |  | Edit a laboratory (optimistic lock) |
| POST | `/v1/admin/quality/labs/:id/test-connection` | yes | Ready |  | Test lab connection |

## quality / release (16)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/quality/batches/:batchId/decisions` | yes | Ready |  | Decision history of a batch |
| POST | `/v1/admin/quality/batches/:batchId/decisions` | yes | Ready |  | Submit release decision / Quarantine batch / Recall |
| GET | `/v1/admin/quality/batches/:batchId/release-check` | yes | Ready |  | Release checklist |
| GET | `/v1/admin/quality/decisions` | no | Admin-only (stays) |  | All decisions |
| GET | `/v1/admin/quality/decisions/:id` | yes | Ready |  | Decision progress (per warehouse) |
| POST | `/v1/admin/quality/decisions/:id/retry` | yes | Ready |  | Retry failed warehouses |
| GET | `/v1/admin/quality/recalls` | yes | Ready |  | Recall cases |
| POST | `/v1/admin/quality/recalls` | yes | Ready |  | Initiate batch recall |
| GET | `/v1/admin/quality/recalls/:id` | yes | Ready |  | Recall case |
| POST | `/v1/admin/quality/recalls/:id/approve` | no | Admin-only (stays) |  | Approve recall |
| POST | `/v1/admin/quality/recalls/:id/close` | yes | Ready |  | Close recall |
| GET | `/v1/admin/quality/recalls/:id/notices` | yes | Ready |  | Recall notices |
| POST | `/v1/admin/quality/recalls/:id/notices/resend` | yes | Ready |  | Re-send unacknowledged notices |
| POST | `/v1/admin/quality/recalls/:id/reject` | no | Admin-only (stays) |  | Reject recall |
| GET | `/v1/admin/quality/recalls/:id/report.csv` | yes | Ready |  | Recall completeness report (CSV) |
| GET | `/v1/admin/quality/recalls/:id/trace` | yes | Ready |  | Where the batch is |

## quality / samples (9)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/quality/samples` | yes | Ready |  | Samples |
| POST | `/v1/admin/quality/samples` | yes | Ready |  | Create sample request |
| GET | `/v1/admin/quality/samples/:id` | yes | Ready |  | Sample details + lab test status |
| POST | `/v1/admin/quality/samples/:id/cancel` | yes | Ready |  | Cancel sample |
| POST | `/v1/admin/quality/samples/:id/collect` | yes | Ready |  | Mark sample collected |
| POST | `/v1/admin/quality/samples/:id/flag` | yes | Ready |  | Flag issue |
| POST | `/v1/admin/quality/samples/:id/lab-status` | yes | Ready |  | Lab progress (manual) |
| POST | `/v1/admin/quality/samples/:id/send` | yes | Ready |  | Send for testing |
| GET | `/v1/admin/quality/samples/summary` | yes | Ready |  | Sampling dashboard cards |

## quality / specs (4)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/quality/specs` | yes | Ready |  | SKU specifications |
| GET | `/v1/admin/quality/specs/:variantId` | yes | Ready |  | Specification of one SKU |
| PUT | `/v1/admin/quality/specs/:variantId` | yes | Ready |  | Save specification (Save specification) |
| GET | `/v1/admin/quality/specs/:variantId/history` | yes | Ready |  | Saved versions of a SKU specification |

## vendor / settlement (44)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/settlements/deductions` | no | Needs panel read |  | Deductions |
| POST | `/v1/admin/settlements/deductions` | no | Not on new Figma |  | Raise a deduction |
| GET | `/v1/admin/settlements/deductions/:id` | no | Needs panel read |  | Deduction |
| POST | `/v1/admin/settlements/deductions/:id/approve` | no | Not on new Figma |  | Approve a deduction |
| POST | `/v1/admin/settlements/deductions/:id/cancel` | no | Not on new Figma |  | Withdraw a deduction |
| POST | `/v1/admin/settlements/deductions/:id/reject` | no | Not on new Figma |  | Reject a deduction |
| POST | `/v1/admin/settlements/deductions/:id/submit` | no | Not on new Figma |  | Send a deduction for approval |
| GET | `/v1/admin/settlements/history/:id` | no | Not on new Figma |  | History of a settlement record |
| GET | `/v1/admin/settlements/kpis` | no | Needs panel read |  | Settlement KPIs |
| GET | `/v1/admin/settlements/metrics` | no | Not on new Figma |  | Settlement metrics (D-76) |
| GET | `/v1/admin/settlements/metrics/reversals` | no | Not on new Figma |  | Reversal metrics (D-76 #51) |
| GET | `/v1/admin/settlements/payables` | no | Needs panel read |  | Payable ledger |
| GET | `/v1/admin/settlements/payables/:id` | no | Needs panel read |  | Payable |
| POST | `/v1/admin/settlements/payables/:id/hold` | no | Not on new Figma |  | Hold a payable |
| POST | `/v1/admin/settlements/payables/:id/release` | no | Not on new Figma |  | Release a payable |
| GET | `/v1/admin/settlements/payees/:vendorId` | no | Not on new Figma |  | Vendor payee (masked) |
| PUT | `/v1/admin/settlements/payees/:vendorId` | no | Not on new Figma |  | Set the vendor payee |
| GET | `/v1/admin/settlements/reversals` | no | Not on new Figma |  | Reversals |
| POST | `/v1/admin/settlements/reversals` | no | Not on new Figma |  | Raise a reversal |
| GET | `/v1/admin/settlements/reversals/:id` | no | Not on new Figma |  | Reversal |
| POST | `/v1/admin/settlements/reversals/:id/approve` | no | Not on new Figma |  | Approve a reversal |
| POST | `/v1/admin/settlements/reversals/:id/reject` | no | Not on new Figma |  | Reject a reversal |
| GET | `/v1/admin/settlements/runs` | no | Needs panel read |  | Settlement runs |
| GET | `/v1/admin/settlements/runs/:id` | no | Needs panel read |  | Settlement run |
| POST | `/v1/admin/settlements/runs/:id/approve` | no | Not on new Figma |  | Approve a run |
| POST | `/v1/admin/settlements/runs/:id/hold` | no | Not on new Figma |  | Hold a run |
| POST | `/v1/admin/settlements/runs/:id/mark-paid` | no | Not on new Figma |  | Record the payment of a run |
| GET | `/v1/admin/settlements/runs/:id/payee` | no | Not on new Figma |  | Bank account to pay a run |
| POST | `/v1/admin/settlements/runs/:id/reject` | no | Not on new Figma |  | Reject a run |
| POST | `/v1/admin/settlements/runs/:id/release` | no | Not on new Figma |  | Release a run |
| POST | `/v1/admin/settlements/runs/:id/submit` | no | Not on new Figma |  | Submit a run |
| POST | `/v1/admin/settlements/runs/generate` | no | Not on new Figma |  | Generate settlement runs |
| GET | `/v1/admin/settlements/statements` | no | Needs panel read |  | Vendor statements |
| POST | `/v1/admin/settlements/statements` | no | Not on new Figma |  | Create a vendor statement |
| GET | `/v1/admin/settlements/statements/:id` | no | Needs panel read |  | Vendor statement |
| GET | `/v1/admin/settlements/statements/:id/export.csv` | no | Needs panel read |  | Statement CSV |
| GET | `/v1/admin/settlements/statements/:id/pdf` | no | Needs panel read |  | Statement PDF |
| GET | `/v1/admin/settlements/terms` | no | Not on new Figma |  | Vendor terms |
| POST | `/v1/admin/settlements/terms` | no | Not on new Figma |  | Draft a vendor term |
| GET | `/v1/admin/settlements/terms/:id` | no | Not on new Figma |  | Vendor term |
| PATCH | `/v1/admin/settlements/terms/:id` | no | Not on new Figma |  | Edit a draft term |
| POST | `/v1/admin/settlements/terms/:id/approve` | no | Not on new Figma |  | Approve a vendor term |
| POST | `/v1/admin/settlements/terms/:id/reject` | no | Not on new Figma |  | Reject a vendor term |
| POST | `/v1/admin/settlements/terms/:id/submit` | no | Not on new Figma |  | Send a term for approval |

## warehouse / approvals (2)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/approval-rules` | no | Needs panel read |  | Approval matrix by subject |
| PUT | `/v1/admin/wms/approval-rules/:subject` | no | Admin-only (stays) |  | Replace the tiers of one subject |

## warehouse / assets (6)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/assets` | yes | Ready |  | Assets |
| POST | `/v1/admin/wms/assets` | yes | Ready |  | Register assets |
| GET | `/v1/admin/wms/assets/:id` | yes | Ready |  | Asset detail |
| POST | `/v1/admin/wms/assets/:id/calibrations` | yes | Ready |  | Add a logger calibration |
| POST | `/v1/admin/wms/assets/move` | yes | Ready |  | Send empty assets to another warehouse |
| POST | `/v1/admin/wms/assets/transition` | yes | Ready |  | Move assets |

## warehouse / atp (8)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/atp/categories` | yes | Not on new Figma |  | Category tabs with SKU counts |
| GET | `/v1/admin/wms/atp/items` | yes | Not on new Figma |  | ATP table |
| GET | `/v1/admin/wms/atp/items/export.csv` | yes | Not on new Figma |  | Export ATP (CSV) |
| GET | `/v1/admin/wms/atp/kpis` | yes | Not on new Figma |  | 6 KPI cards (+ availability rate) |
| GET | `/v1/admin/wms/atp/node-distribution` | yes | Not on new Figma |  | Node distribution + transfer pipeline |
| GET | `/v1/admin/wms/atp/settings` | yes | Not on new Figma |  | Formula, health bands, buffer floor, cart-hold lease |
| PUT | `/v1/admin/wms/atp/settings` | no | Not on new Figma |  | Save ATP settings |
| POST | `/v1/admin/wms/atp/sync` | yes | Not on new Figma |  | Sync Now (re-send storefront availability) |

## warehouse / calendar (9)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/warehouses/:id/calendar` | scoped | Ready |  | Operating calendar & shifts (W2.09) |
| PUT | `/v1/admin/warehouses/:id/cutoffs` | scoped | Ready |  | Edit order cut-off times |
| POST | `/v1/admin/warehouses/:id/holidays` | scoped | Ready |  | Add holiday |
| DELETE | `/v1/admin/warehouses/:id/holidays/:holidayId` | scoped | Ready |  | Delete holiday |
| PATCH | `/v1/admin/warehouses/:id/holidays/:holidayId` | scoped | Ready |  | Edit holiday |
| PUT | `/v1/admin/warehouses/:id/operating-hours` | scoped | Ready |  | Edit weekly working hours |
| POST | `/v1/admin/warehouses/:id/shifts` | scoped | Ready |  | Add shift |
| DELETE | `/v1/admin/warehouses/:id/shifts/:shiftId` | scoped | Ready |  | Delete shift |
| PATCH | `/v1/admin/warehouses/:id/shifts/:shiftId` | scoped | Ready |  | Edit shift |

## warehouse / coldchain (43)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/coldchain/alarm-policies` | yes | Ready |  | W10.09 Alarm policies |
| POST | `/v1/admin/wms/coldchain/alarm-policies` | yes | Ready |  | W10.09 Draft an alarm policy |
| GET | `/v1/admin/wms/coldchain/alarm-policies/:id` | yes | Ready |  | W10.09 Alarm policy |
| PATCH | `/v1/admin/wms/coldchain/alarm-policies/:id` | yes | Ready |  | W10.09 Edit a draft alarm policy |
| POST | `/v1/admin/wms/coldchain/alarm-policies/:id/activate` | yes | Ready |  | W10.09 Activate an alarm policy |
| POST | `/v1/admin/wms/coldchain/alarm-policies/:id/retire` | yes | Ready |  | W10.09 Retire an alarm policy |
| POST | `/v1/admin/wms/coldchain/assets/condition` | yes | Ready |  | W10.11 Mark coolant packs conditioned |
| GET | `/v1/admin/wms/coldchain/assets/kpis` | yes | Ready |  | W10.11 Shipper, coolant and logger inventory KPIs |
| GET | `/v1/admin/wms/coldchain/batches/:batchId/exposure` | yes | Ready |  | W10.12 Batch exposure |
| GET | `/v1/admin/wms/coldchain/calendar` | yes | Ready |  | W10.10 Qualification and calibration calendar |
| GET | `/v1/admin/wms/coldchain/calibrations` | yes | Ready |  | W10.10 Sensor calibrations |
| POST | `/v1/admin/wms/coldchain/calibrations` | yes | Ready |  | W10.10 Record a sensor calibration |
| GET | `/v1/admin/wms/coldchain/calibrations/register.csv` | yes | Ready |  | W10.10 Calibration register (CSV) |
| GET | `/v1/admin/wms/coldchain/dashboard` | yes | Needs change | C22 | W10.01 Cold-chain dashboard |
| GET | `/v1/admin/wms/coldchain/devices` | yes | Ready |  | W10.08 Sensors and gateways |
| POST | `/v1/admin/wms/coldchain/devices` | yes | Ready |  | W10.08 Register a device |
| GET | `/v1/admin/wms/coldchain/devices/:id` | yes | Ready |  | W10.08 Device detail |
| PATCH | `/v1/admin/wms/coldchain/devices/:id` | yes | Ready |  | W10.08 Update a device |
| POST | `/v1/admin/wms/coldchain/devices/:id/keys` | yes | Ready |  | W10.08 Issue a gateway key |
| POST | `/v1/admin/wms/coldchain/devices/:id/readings` | yes | Ready |  | W10.08 Record a reading by hand |
| POST | `/v1/admin/wms/coldchain/devices/:id/retire` | yes | Ready |  | W10.08 Retire a device |
| GET | `/v1/admin/wms/coldchain/excursions` | yes | Ready |  | W10.05 Excursions |
| POST | `/v1/admin/wms/coldchain/excursions` | yes | Ready |  | W10.02 Raise an excursion by hand |
| GET | `/v1/admin/wms/coldchain/excursions/:id` | yes | Ready |  | W10.05 Excursion detail |
| POST | `/v1/admin/wms/coldchain/excursions/:id/acknowledge` | yes | Ready |  | Acknowledge an excursion |
| POST | `/v1/admin/wms/coldchain/excursions/:id/close` | yes | Ready |  | Close an excursion |
| POST | `/v1/admin/wms/coldchain/excursions/:id/dismiss` | yes | Ready |  | Dismiss (sensor fault) |
| POST | `/v1/admin/wms/coldchain/excursions/:id/investigate` | yes | Ready |  | W10.07 Investigate an excursion |
| GET | `/v1/admin/wms/coldchain/excursions/:id/report.csv` | yes | Ready |  | W10.05 Excursion report (CSV) |
| POST | `/v1/admin/wms/coldchain/keys/:kid/revoke` | yes | Ready |  | W10.08 Revoke a gateway key |
| GET | `/v1/admin/wms/coldchain/packing/:shipmentId/spec` | yes | Ready |  | W10.03 Cold packing spec |
| GET | `/v1/admin/wms/coldchain/qualifications` | yes | Ready |  | W10.10 Room qualifications |
| POST | `/v1/admin/wms/coldchain/qualifications` | yes | Ready |  | W10.10 Record a qualification |
| GET | `/v1/admin/wms/coldchain/readings` | yes | Ready |  | W10.02 Raw readings |
| GET | `/v1/admin/wms/coldchain/reports` | yes | Ready |  | W10.06 Cold-chain report |
| GET | `/v1/admin/wms/coldchain/reports/export.csv` | yes | Ready |  | W10.06 Readings export (CSV) |
| GET | `/v1/admin/wms/coldchain/rooms/:zoneId` | yes | Needs change | C22 | W10.02 Cold room detail |
| GET | `/v1/admin/wms/coldchain/stability-policies` | yes | Ready |  | W10.12 Stability policies |
| POST | `/v1/admin/wms/coldchain/stability-policies` | yes | Ready |  | W10.12 Draft a stability policy |
| GET | `/v1/admin/wms/coldchain/stability-policies/:id` | yes | Ready |  | W10.12 Stability policy |
| PATCH | `/v1/admin/wms/coldchain/stability-policies/:id` | yes | Ready |  | W10.12 Edit a draft stability policy |
| POST | `/v1/admin/wms/coldchain/stability-policies/:id/activate` | yes | Ready |  | W10.12 Activate a stability policy |
| POST | `/v1/admin/wms/coldchain/stability-policies/:id/retire` | yes | Ready |  | W10.12 Retire a stability policy |

## warehouse / compliance (32)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/compliance/audit/export.csv` | yes | Ready |  | Export compliance audit log (CSV) |
| GET | `/v1/admin/wms/compliance/buyer-licences` | yes | Ready |  | Buyer licence register |
| GET | `/v1/admin/wms/compliance/cases` | yes | Ready |  | Compliance cases |
| GET | `/v1/admin/wms/compliance/cases/:id` | yes | Ready |  | Case detail (checklist, inspector, notes, documents) |
| POST | `/v1/admin/wms/compliance/cases/:id/checks/:checkId/decision` | yes | Ready |  | Verify / reject one check |
| POST | `/v1/admin/wms/compliance/cases/:id/checks/:checkId/request` | yes | Ready |  | Request a document from the customer |
| POST | `/v1/admin/wms/compliance/cases/:id/decision` | yes | Ready |  | Approve & release / Hold / Reject |
| POST | `/v1/admin/wms/compliance/cases/:id/documents` | yes | Ready |  | Attach a document to a check |
| GET | `/v1/admin/wms/compliance/cases/:id/evidence` | yes | Ready |  | Case evidence |
| POST | `/v1/admin/wms/compliance/cases/:id/evidence` | yes | Ready |  | Add extra evidence (scan slip, declaration) |
| PUT | `/v1/admin/wms/compliance/cases/:id/inspector` | yes | Ready |  | Assign inspector |
| POST | `/v1/admin/wms/compliance/cases/:id/notes` | yes | Ready |  | Add a note |
| GET | `/v1/admin/wms/compliance/cases/:id/restricted-ledger` | yes | Ready |  | Restricted drug ledger |
| POST | `/v1/admin/wms/compliance/cases/:id/waiver` | yes | Ready |  | Waive checks (Form 19) |
| GET | `/v1/admin/wms/compliance/cases/sla` | no | Not on new Figma |  | Approvals SLA: compliance cases |
| GET | `/v1/admin/wms/compliance/eway-bills` | yes | Ready |  | E-way bill register |
| GET | `/v1/admin/wms/compliance/eway-bills/:id` | yes | Ready |  | E-way bill with history |
| POST | `/v1/admin/wms/compliance/eway-bills/:id/extend` | yes | Ready |  | Extend validity |
| POST | `/v1/admin/wms/compliance/eway-bills/:id/part-b` | yes | Ready |  | Update Part-B (vehicle) |
| GET | `/v1/admin/wms/compliance/inspectors` | yes | Ready |  | Inspectors |
| PUT | `/v1/admin/wms/compliance/inspectors/:userId` | no | Admin-only (stays) |  | Save an inspector |
| GET | `/v1/admin/wms/compliance/kpis` | yes | Needs change | C48 | Compliance tab counts + KPI chips |
| GET | `/v1/admin/wms/compliance/queue` | yes | Ready |  | Compliance queue |
| GET | `/v1/admin/wms/compliance/registry` | yes | Ready |  | Regulatory registry (rules in force now) |
| POST | `/v1/admin/wms/compliance/reviews` | yes | Ready |  | Mark a queue item reviewed |
| GET | `/v1/admin/wms/compliance/rules` | yes | Not on new Figma |  | Licence / Rx rule versions |
| POST | `/v1/admin/wms/compliance/rules` | no | Not on new Figma |  | Draft a rule version |
| GET | `/v1/admin/wms/compliance/rules/:id` | yes | Not on new Figma |  | Rule version |
| PATCH | `/v1/admin/wms/compliance/rules/:id` | no | Not on new Figma |  | Edit a draft rule version |
| POST | `/v1/admin/wms/compliance/rules/:id/approve` | no | Not on new Figma |  | Approve a rule version |
| POST | `/v1/admin/wms/compliance/rules/:id/reject` | no | Not on new Figma |  | Reject a rule version |
| POST | `/v1/admin/wms/compliance/rules/:id/submit` | no | Not on new Figma |  | Send a rule version for approval |

## warehouse / consignment (12)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| POST | `/v1/admin/wms/stock/ownership/reviews` | yes | Ready |  | Attest the ownership view |
| GET | `/v1/admin/wms/vendors/ownership-rules` | yes | Ready |  | Ownership rules (versions) |
| POST | `/v1/admin/wms/vendors/ownership-rules` | yes | Ready |  | Draft an ownership rule |
| GET | `/v1/admin/wms/vendors/ownership-rules/:id` | yes | Ready |  | Ownership rule with history |
| PATCH | `/v1/admin/wms/vendors/ownership-rules/:id` | yes | Ready |  | Edit a draft rule |
| POST | `/v1/admin/wms/vendors/ownership-rules/:id/approve` | no | Admin-only (stays) |  | Approve (activate) a rule |
| POST | `/v1/admin/wms/vendors/ownership-rules/:id/reject` | no | Admin-only (stays) |  | Reject a rule |
| POST | `/v1/admin/wms/vendors/ownership-rules/:id/submit` | yes | Ready |  | Send a rule for approval |
| GET | `/v1/admin/wms/vendors/sor-returns-due` | yes | Ready |  | SOR returns due |
| GET | `/v1/admin/wms/vendors/title-events` | yes | Ready |  | Title events |
| POST | `/v1/admin/wms/vendors/title-events/:id/review` | yes | Ready |  | Mark a title event reviewed |
| GET | `/v1/admin/wms/vendors/title-events/timeline` | yes | Ready |  | Title timeline of a shipment or batch |

## warehouse / counts (20)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/counts` | yes | Needs change | C29 | Cycle counts (03.12) |
| POST | `/v1/admin/wms/counts` | yes | Needs change | C30 | Create a count (03.40 / 03.41) |
| GET | `/v1/admin/wms/counts/:id` | yes | Ready |  | Count detail |
| POST | `/v1/admin/wms/counts/:id/assign` | yes | Needs change | C30 | Assign a counter (03.42) |
| POST | `/v1/admin/wms/counts/:id/cancel` | yes | Ready |  | Cancel a count |
| POST | `/v1/admin/wms/counts/:id/freeze` | yes | Ready |  | Freeze the bins and snapshot (03.35) |
| GET | `/v1/admin/wms/counts/:id/lines` | yes | Ready |  | Count lines (03.36 / 03.43) |
| PUT | `/v1/admin/wms/counts/:id/progress` | yes | Ready |  | Save counted quantities (draft) |
| POST | `/v1/admin/wms/counts/:id/recount` | yes | Ready |  | Request a recount (03.46) |
| POST | `/v1/admin/wms/counts/:id/recounts/:rcId/submit` | yes | Ready |  | Submit a recount (03.47 / 03.48) |
| POST | `/v1/admin/wms/counts/:id/submit` | yes | Ready |  | Submit the count (03.37 / 03.44) |
| POST | `/v1/admin/wms/counts/:id/unfreeze` | yes | Ready |  | Unfreeze the bins (manual) |
| GET | `/v1/admin/wms/counts/:id/variance` | yes | Ready |  | Variance review (03.45) |
| GET | `/v1/admin/wms/counts/freeze-preview` | yes | Ready |  | Freeze preview (03.34) |
| GET | `/v1/admin/wms/counts/kpis` | yes | Needs change | C29 | Cycle count KPIs (03.12) |
| GET | `/v1/admin/wms/counts/schedules` | yes | Ready |  | Count schedules (03.32) |
| POST | `/v1/admin/wms/counts/schedules` | yes | Ready |  | Create a schedule (03.33) |
| PUT | `/v1/admin/wms/counts/schedules/:id` | yes | Ready |  | Edit a schedule |
| GET | `/v1/admin/wms/counts/settings` | yes | Ready |  | Count settings |
| PUT | `/v1/admin/wms/counts/settings` | yes | Ready |  | Update count settings |

## warehouse / dashboard (16)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/alerts` | yes | Ready |  | Alerts (01.09) |
| POST | `/v1/admin/wms/alerts/:id/acknowledge` | yes | Ready |  | Acknowledge an alert |
| GET | `/v1/admin/wms/alerts/counts` | yes | Ready |  | Alert tab badges |
| GET | `/v1/admin/wms/alerts/export.csv` | yes | Ready |  | Export alerts (CSV) |
| GET | `/v1/admin/wms/dashboard/actions` | yes | Ready |  | Action counts (01.01) |
| GET | `/v1/admin/wms/dashboard/category-movement` | yes | Ready |  | Stock movement by category (01.01) |
| GET | `/v1/admin/wms/dashboard/kpis` | yes | Ready |  | Dashboard KPI row (01.01 / 01.07 / 01.12 / 01.14 / 03.50) |
| GET | `/v1/admin/wms/dashboard/movement-trend` | yes | Needs change | C31 | Inbound vs outbound + on hand per day (01.02 / 01.07 / 01.13 / 03.50) |
| GET | `/v1/admin/wms/dashboard/ops-cards` | yes | Ready |  | Ops cards (01.07 / 01.14) |
| GET | `/v1/admin/wms/dashboard/sla` | yes | Not on new Figma |  | SLA metrics (01.08) |
| GET | `/v1/admin/wms/dashboard/sla/breaches` | yes | Ready |  | SLA breaches (01.08) |
| GET | `/v1/admin/wms/dashboard/sla/targets` | yes | Ready |  | SLA targets |
| PUT | `/v1/admin/wms/dashboard/sla/targets` | yes | Ready |  | Update SLA targets |
| GET | `/v1/admin/wms/dashboard/today-activity` | yes | Ready |  | Today's activity (01.14) |
| GET | `/v1/admin/wms/dashboard/top-movers` | yes | Ready |  | Top movers (01.12 / 01.13) |
| GET | `/v1/admin/wms/dashboard/velocity` | yes | Ready |  | Stock velocity + ABC (01.01) |

## warehouse / dispatch (73)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/bulk/bays` | yes | Ready |  | Heavy bay utilisation |
| GET | `/v1/admin/wms/bulk/corridors` | yes | Ready |  | Corridor map |
| GET | `/v1/admin/wms/bulk/kpis` | yes | Ready |  | Bulk KPIs + tabs |
| GET | `/v1/admin/wms/bulk/orders` | yes | Ready |  | Bulk / direct-to-farm consignments |
| GET | `/v1/admin/wms/bulk/orders/export.csv` | yes | Ready |  | Export bulk manifest (CSV) |
| GET | `/v1/admin/wms/dispatch/activity` | yes | Ready |  | Dispatch activity feed |
| GET | `/v1/admin/wms/dispatch/board` | yes | Needs change | C43 | Dispatch board (W11.01) |
| GET | `/v1/admin/wms/dispatch/board/kpis` | yes | Needs change | C43 | Dispatch KPIs (07 overview / W11.01) |
| GET | `/v1/admin/wms/dispatch/carriers` | yes | Needs change | C44 | Carriers |
| POST | `/v1/admin/wms/dispatch/carriers` | yes | Ready |  | Create carrier |
| PATCH | `/v1/admin/wms/dispatch/carriers/:id` | yes | Ready |  | Update carrier |
| GET | `/v1/admin/wms/dispatch/courier-consignments` | yes | Ready |  | Courier consignments (W11.11) |
| POST | `/v1/admin/wms/dispatch/courier-consignments` | yes | Ready |  | Book a courier (AWB) |
| GET | `/v1/admin/wms/dispatch/courier-consignments/:id` | yes | Ready |  | Courier consignment |
| POST | `/v1/admin/wms/dispatch/courier-consignments/:id/cancel` | yes | Ready |  | Cancel a courier booking |
| POST | `/v1/admin/wms/dispatch/courier-consignments/:id/handover` | yes | Ready |  | Hand over to the courier |
| GET | `/v1/admin/wms/dispatch/drivers` | yes | Needs change | C44 | Drivers |
| POST | `/v1/admin/wms/dispatch/drivers` | yes | Ready |  | Create driver |
| PATCH | `/v1/admin/wms/dispatch/drivers/:id` | yes | Ready |  | Update driver |
| POST | `/v1/admin/wms/dispatch/drivers/:id/app-access` | yes | Ready |  | Give app access (driver app login) |
| GET | `/v1/admin/wms/dispatch/fleet/board` | yes | Ready |  | Fleet board (W18.01) |
| GET | `/v1/admin/wms/dispatch/fleet/running-cost` | yes | Ready |  | Fleet running cost |
| GET | `/v1/admin/wms/dispatch/fleet/summary` | yes | Ready |  | Fleet dashboard KPIs (W18.01) |
| GET | `/v1/admin/wms/dispatch/maintenance` | yes | Ready |  | Vehicle services (W18.11) |
| POST | `/v1/admin/wms/dispatch/maintenance/:id/cancel` | yes | Ready |  | Cancel a service |
| POST | `/v1/admin/wms/dispatch/maintenance/:id/complete` | yes | Ready |  | Complete a service |
| POST | `/v1/admin/wms/dispatch/maintenance/:id/start` | yes | Ready |  | Start a service |
| GET | `/v1/admin/wms/dispatch/routes` | yes | Ready |  | Route master |
| POST | `/v1/admin/wms/dispatch/routes` | yes | Ready |  | Create route |
| PATCH | `/v1/admin/wms/dispatch/routes/:id` | yes | Ready |  | Update route |
| GET | `/v1/admin/wms/dispatch/shipments/:id/readiness` | yes | Ready |  | Order dispatch details (W11.02) |
| POST | `/v1/admin/wms/dispatch/transfer-trips` | yes | Ready |  | Plan a transfer truck |
| GET | `/v1/admin/wms/dispatch/trips` | yes | Needs change | C45 | Trips |
| POST | `/v1/admin/wms/dispatch/trips` | yes | Ready |  | Plan a trip |
| GET | `/v1/admin/wms/dispatch/trips/:id` | yes | Ready |  | Trip detail |
| POST | `/v1/admin/wms/dispatch/trips/:id/acknowledge` | yes | Ready |  | Driver signs for the load |
| POST | `/v1/admin/wms/dispatch/trips/:id/asset-returns/confirm` | yes | Ready |  | Confirm the asset returns of a trip |
| POST | `/v1/admin/wms/dispatch/trips/:id/cancel` | yes | Ready |  | Cancel trip (before departure) |
| GET | `/v1/admin/wms/dispatch/trips/:id/checklist` | yes | Ready |  | Dispatch checklist (W11.05) |
| POST | `/v1/admin/wms/dispatch/trips/:id/checklist/confirm` | yes | Ready |  | Confirm the checklist |
| GET | `/v1/admin/wms/dispatch/trips/:id/closure` | yes | Ready |  | Trip closure & reconciliation (W18.09) |
| POST | `/v1/admin/wms/dispatch/trips/:id/complete` | yes | Ready |  | Complete trip (W18.09 close) |
| GET | `/v1/admin/wms/dispatch/trips/:id/costs` | yes | Ready |  | Trip running cost (W18.10) |
| POST | `/v1/admin/wms/dispatch/trips/:id/costs` | yes | Ready |  | Save running costs |
| POST | `/v1/admin/wms/dispatch/trips/:id/costs/:costId/void` | yes | Ready |  | Void a running cost line |
| POST | `/v1/admin/wms/dispatch/trips/:id/depart` | yes | Ready |  | Depart (gate-out) |
| POST | `/v1/admin/wms/dispatch/trips/:id/gate-entry` | yes | Ready |  | Link the truck gate entry (W11.12) |
| GET | `/v1/admin/wms/dispatch/trips/:id/load-plan` | yes | Ready |  | Load plan (W18.04) |
| POST | `/v1/admin/wms/dispatch/trips/:id/load-plan/confirm` | yes | Ready |  | Confirm the load plan |
| POST | `/v1/admin/wms/dispatch/trips/:id/loading` | yes | Ready |  | Gate-in / loading progress |
| POST | `/v1/admin/wms/dispatch/trips/:id/pings` | yes | Ready |  | Update tracking (ping) |
| POST | `/v1/admin/wms/dispatch/trips/:id/reassign` | yes | Ready |  | Reassign vehicle / driver |
| GET | `/v1/admin/wms/dispatch/trips/:id/route` | yes | Ready |  | Trip route (stops + breadcrumb) |
| PATCH | `/v1/admin/wms/dispatch/trips/:id/route` | yes | Ready |  | Reorder stops / set the ETA (W18.05) |
| GET | `/v1/admin/wms/dispatch/trips/:id/scan-out` | yes | Ready |  | Scan-out state (W11.06) |
| POST | `/v1/admin/wms/dispatch/trips/:id/scan-out` | yes | Ready |  | Scan a box onto the truck |
| POST | `/v1/admin/wms/dispatch/trips/:id/shipments` | yes | Ready |  | Add shipments to a trip |
| DELETE | `/v1/admin/wms/dispatch/trips/:id/shipments/:shipmentId` | yes | Ready |  | Remove a shipment from a trip |
| GET | `/v1/admin/wms/dispatch/trips/:id/tracking` | yes | Ready |  | Trip live tracking |
| GET | `/v1/admin/wms/dispatch/trips/:id/weighbridge` | yes | Ready |  | Weighbridge slip |
| POST | `/v1/admin/wms/dispatch/trips/:id/weighbridge` | yes | Ready |  | Record weighbridge (manual) |
| POST | `/v1/admin/wms/dispatch/trips/fit-check` | yes | Ready |  | Fit check (W11.03, read only) |
| GET | `/v1/admin/wms/dispatch/vehicles` | yes | Needs change | C44 | Vehicles |
| POST | `/v1/admin/wms/dispatch/vehicles` | yes | Ready |  | Create vehicle |
| PATCH | `/v1/admin/wms/dispatch/vehicles/:id` | yes | Ready |  | Update vehicle |
| GET | `/v1/admin/wms/dispatch/vehicles/:id/maintenance` | yes | Ready |  | Vehicle maintenance (W18.11) |
| POST | `/v1/admin/wms/dispatch/vehicles/:id/maintenance` | yes | Ready |  | Schedule a service |
| GET | `/v1/admin/wms/dispatch/weighbridge/recent` | yes | Ready |  | Weighbridge recent |
| GET | `/v1/admin/wms/fulfilment/dispatched` | yes | Ready |  | Dispatched orders (W3.08 list) |
| GET | `/v1/admin/wms/fulfilment/shipments/:shipmentId/dispatch-info` | yes | Ready |  | Dispatched order: dispatch info + route path |
| GET | `/v1/admin/wms/fulfilment/shipments/:shipmentId/dispatch-summary` | yes | Ready |  | Dispatched order: top strip |
| GET | `/v1/admin/wms/fulfilment/shipments/:shipmentId/tracking` | yes | Ready |  | Dispatched order: live tracking |
| GET | `/v1/admin/wms/fulfilment/shipments/:shipmentId/vehicle` | yes | Ready |  | Dispatched order: partner & vehicle |

## warehouse / docks (20)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/warehouses/:id/dock-bookings` | scoped | Ready |  | Dock bookings of a day |
| POST | `/v1/admin/warehouses/:id/dock-bookings/:bookingId/cancel` | scoped | Ready |  | Cancel a booking |
| POST | `/v1/admin/warehouses/:id/dock-bookings/:bookingId/complete` | scoped | Ready |  | Complete a booking (door free) |
| POST | `/v1/admin/warehouses/:id/dock-bookings/:bookingId/start` | scoped | Ready |  | Start a booking (door busy) |
| GET | `/v1/admin/warehouses/:id/dock-doors` | scoped | Ready |  | Dock doors |
| POST | `/v1/admin/warehouses/:id/dock-doors` | scoped | Ready |  | Add dock door |
| DELETE | `/v1/admin/warehouses/:id/dock-doors/:doorId` | scoped | Ready |  | Delete dock door |
| PATCH | `/v1/admin/warehouses/:id/dock-doors/:doorId` | scoped | Ready |  | Edit dock door |
| POST | `/v1/admin/warehouses/:id/dock-doors/:doorId/bookings` | scoped | Ready |  | Book a dock door (mark busy) |
| GET | `/v1/admin/warehouses/:id/dock-yard` | scoped | Ready |  | Dock & yard KPIs (W2.07) |
| GET | `/v1/admin/warehouses/:id/staging-areas` | scoped | Ready |  | Staging areas |
| POST | `/v1/admin/warehouses/:id/staging-areas` | scoped | Ready |  | Add staging area |
| DELETE | `/v1/admin/warehouses/:id/staging-areas/:stagingId` | scoped | Ready |  | Delete staging area |
| PATCH | `/v1/admin/warehouses/:id/staging-areas/:stagingId` | scoped | Ready |  | Edit staging area |
| GET | `/v1/admin/warehouses/:id/yard-slots` | scoped | Ready |  | Yard slots |
| POST | `/v1/admin/warehouses/:id/yard-slots` | scoped | Ready |  | Add yard slot |
| DELETE | `/v1/admin/warehouses/:id/yard-slots/:slotId` | scoped | Ready |  | Delete yard slot |
| PATCH | `/v1/admin/warehouses/:id/yard-slots/:slotId` | scoped | Ready |  | Edit yard slot |
| POST | `/v1/admin/warehouses/:id/yard-slots/:slotId/occupy` | scoped | Ready |  | Occupy a yard slot |
| POST | `/v1/admin/warehouses/:id/yard-slots/:slotId/release` | scoped | Ready |  | Release a yard slot |

## warehouse / floor (44)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/warehouses/:id/putaway-strategy` | scoped | Ready |  | Put-away strategy |
| PUT | `/v1/admin/warehouses/:id/putaway-strategy` | scoped | Ready |  | Save the put-away strategy |
| POST | `/v1/admin/wms/bin-transfers` | yes | Needs change | C26 | Create a bin transfer (02.112) |
| GET | `/v1/admin/wms/bin-transfers/:id` | yes | Ready |  | Bin transfer (02.113) |
| POST | `/v1/admin/wms/bin-transfers/:id/cancel` | yes | Ready |  | Cancel a bin transfer |
| POST | `/v1/admin/wms/bin-transfers/:id/confirm` | yes | Ready |  | Confirm a bin transfer (02.108 / 02.109) |
| POST | `/v1/admin/wms/bin-transfers/:id/scan-destination` | yes | Ready |  | Bin transfer: scan destination (02.111) |
| POST | `/v1/admin/wms/bin-transfers/:id/scan-source` | yes | Ready |  | Bin transfer: scan source (02.110) |
| GET | `/v1/admin/wms/floor/my-stats` | yes | Ready |  | My shift stats (01.04) |
| GET | `/v1/admin/wms/floor/my-tasks` | yes | Ready |  | My tasks today (01.04) |
| GET | `/v1/admin/wms/putaway/approvals` | yes | Ready |  | Override approvals (02.75) |
| GET | `/v1/admin/wms/putaway/approvals/:id` | yes | Ready |  | Override approval |
| POST | `/v1/admin/wms/putaway/approvals/:id/approve` | yes | Ready |  | Approve an override |
| POST | `/v1/admin/wms/putaway/approvals/:id/reject` | yes | Ready |  | Reject an override |
| GET | `/v1/admin/wms/putaway/approvals/sla` | no | Not on new Figma |  | Approvals SLA: put-away overrides |
| GET | `/v1/admin/wms/putaway/strategy` | yes | Ready |  | Put-away strategy (read) |
| GET | `/v1/admin/wms/putaway/tasks` | yes | Needs change | C21 | Put-away queue (02.89 / 02.68) |
| POST | `/v1/admin/wms/putaway/tasks` | yes | Ready |  | Create a put-away task for a CN line |
| GET | `/v1/admin/wms/putaway/tasks/:id` | yes | Ready |  | Put-away task (02.13) |
| PATCH | `/v1/admin/wms/putaway/tasks/:id` | yes | Needs change | C21 | Assign / prioritise (02.69) |
| POST | `/v1/admin/wms/putaway/tasks/:id/allocate` | yes | Ready |  | Allocate the suggested bin |
| POST | `/v1/admin/wms/putaway/tasks/:id/approvals` | yes | Ready |  | Request an override / deviation (02.74 / 02.77) |
| GET | `/v1/admin/wms/putaway/tasks/:id/bins` | yes | Ready |  | Other compatible bins (02.73) |
| POST | `/v1/admin/wms/putaway/tasks/:id/cancel` | yes | Ready |  | Cancel a task |
| POST | `/v1/admin/wms/putaway/tasks/:id/confirm` | yes | Ready |  | Confirm put-away (02.84 / 02.85 / 02.80 / 02.81) |
| GET | `/v1/admin/wms/putaway/tasks/:id/preview` | yes | Ready |  | Inventory effect (02.17) |
| POST | `/v1/admin/wms/putaway/tasks/:id/scan` | yes | Ready |  | Scan items (02.14 / 02.70–02.72) |
| POST | `/v1/admin/wms/putaway/tasks/:id/start` | yes | Ready |  | Start a task |
| POST | `/v1/admin/wms/putaway/tasks/:id/suggest` | yes | Ready |  | Suggested bin (02.15) |
| POST | `/v1/admin/wms/putaway/tasks/:id/verify-bin` | yes | Ready |  | Scan / verify the bin (02.16 / 02.76–02.79) |
| GET | `/v1/admin/wms/putaway/tasks/summary` | yes | Needs change | C21 | Put-away summary chips |
| GET | `/v1/admin/wms/replenishment/tasks` | yes | Ready |  | Replenishment tasks (02.103) |
| POST | `/v1/admin/wms/replenishment/tasks` | yes | Ready |  | Create a replenishment task |
| GET | `/v1/admin/wms/replenishment/tasks/:id` | yes | Ready |  | Replenishment task (02.104) |
| POST | `/v1/admin/wms/replenishment/tasks/:id/cancel` | yes | Ready |  | Cancel a replenishment |
| POST | `/v1/admin/wms/replenishment/tasks/:id/complete` | yes | Ready |  | Complete a replenishment (02.107) |
| POST | `/v1/admin/wms/replenishment/tasks/:id/scan-destination` | yes | Ready |  | Scan the destination bin (02.106) |
| POST | `/v1/admin/wms/replenishment/tasks/:id/scan-source` | yes | Ready |  | Scan the source bin (02.105) |
| GET | `/v1/admin/wms/storage/bins/:binId` | yes | Needs change | C23 | Bin details (02.92 / 02.94) |
| GET | `/v1/admin/wms/storage/bins/:binId/capacity` | yes | Ready |  | Bin capacity (02.93) |
| PATCH | `/v1/admin/wms/storage/bins/:binId/capacity` | yes | Ready |  | Edit bin capacity (02.96 / 02.97) |
| POST | `/v1/admin/wms/storage/bins/:binId/exceptions` | yes | Ready |  | Report a bin exception (02.90 / 02.91) |
| GET | `/v1/admin/wms/storage/bins/:binId/history` | yes | Ready |  | Bin history (02.95) |
| GET | `/v1/admin/wms/storage/grid` | yes | Ready |  | Storage grid (02.88) |

## warehouse / fulfilment (186)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| DELETE | `/v1/admin/wms/dispatch/trips/:id/driver-link` | yes | Ready |  | Revoke driver trip link |
| POST | `/v1/admin/wms/dispatch/trips/:id/driver-link` | yes | Ready |  | Create 3PL driver trip link |
| GET | `/v1/admin/wms/exports` | yes | Ready |  | My exports |
| POST | `/v1/admin/wms/exports` | yes | Ready |  | Request an export (POD archive / CSV) |
| GET | `/v1/admin/wms/exports/:id` | yes | Ready |  | Export status |
| GET | `/v1/admin/wms/exports/:id/download` | yes | Ready |  | Download export (CSV) |
| GET | `/v1/admin/wms/fulfilment/backorders` | yes | Not on new Figma |  | Backorder queue |
| PATCH | `/v1/admin/wms/fulfilment/backorders/:id` | yes | Not on new Figma |  | Change promise date / note |
| POST | `/v1/admin/wms/fulfilment/backorders/:id/cancel` | yes | Not on new Figma |  | Cancel a backorder (refund) |
| GET | `/v1/admin/wms/fulfilment/control/summary` | yes | Ready |  | 05.01 control overview |
| GET | `/v1/admin/wms/fulfilment/dashboard/fulfilment-rate` | yes | Needs change | C42 | Dashboard: fulfilment-rate donut |
| GET | `/v1/admin/wms/fulfilment/dashboard/kpis` | yes | Needs change | C42 | Dashboard: 5 KPI cards |
| GET | `/v1/admin/wms/fulfilment/dashboard/ops-status` | yes | Needs change | C42 | Dashboard: ops footer |
| GET | `/v1/admin/wms/fulfilment/dashboard/recent-orders` | yes | Needs change | C42 | Dashboard: recent orders |
| GET | `/v1/admin/wms/fulfilment/dashboard/status-mix` | yes | Needs change | C42 | Dashboard: order status donut |
| GET | `/v1/admin/wms/fulfilment/dashboard/status-strip` | yes | Needs change | C42 | Dashboard: 8-status strip |
| GET | `/v1/admin/wms/fulfilment/dashboard/trend` | yes | Needs change | C42 | Dashboard: orders vs fulfilled trend |
| GET | `/v1/admin/wms/fulfilment/dashboard/warehouse-performance` | yes | Needs change | C42 | Dashboard: warehouse performance |
| GET | `/v1/admin/wms/fulfilment/delivered` | yes | Ready |  | Delivered orders (W3.09) |
| GET | `/v1/admin/wms/fulfilment/delivered/kpis` | yes | Ready |  | Delivered KPIs |
| GET | `/v1/admin/wms/fulfilment/dispatch-slots` | yes | Ready |  | Dispatch slots of a node |
| GET | `/v1/admin/wms/fulfilment/exception-rules` | yes | Not on new Figma |  | W15.07 Exception SLA rules |
| PUT | `/v1/admin/wms/fulfilment/exception-rules/:type/:severity` | yes | Not on new Figma |  | W15.07 Save exception SLA rule |
| GET | `/v1/admin/wms/fulfilment/exceptions` | yes | Needs change | C35 | Exceptions list |
| POST | `/v1/admin/wms/fulfilment/exceptions` | yes | Ready |  | Raise an exception |
| GET | `/v1/admin/wms/fulfilment/exceptions/:id` | yes | Ready |  | Exception detail |
| PATCH | `/v1/admin/wms/fulfilment/exceptions/:id` | yes | Ready |  | Update exception |
| POST | `/v1/admin/wms/fulfilment/exceptions/:id/approve` | yes | Ready |  | W15.05 Approve resolution |
| POST | `/v1/admin/wms/fulfilment/exceptions/:id/assign` | yes | Ready |  | W15.04 Assign exception |
| POST | `/v1/admin/wms/fulfilment/exceptions/:id/cancel` | yes | Ready |  | Cancel exception (raised in error) |
| POST | `/v1/admin/wms/fulfilment/exceptions/:id/escalate` | yes | Ready |  | Escalate exception |
| GET | `/v1/admin/wms/fulfilment/exceptions/:id/history` | yes | Ready |  | W15.06 Exception history |
| POST | `/v1/admin/wms/fulfilment/exceptions/:id/investigation` | yes | Ready |  | W15.04 Submit investigation |
| POST | `/v1/admin/wms/fulfilment/exceptions/:id/resolve` | yes | Ready |  | Resolve exception |
| POST | `/v1/admin/wms/fulfilment/exceptions/:id/return` | yes | Ready |  | W15.05 Return for rework |
| GET | `/v1/admin/wms/fulfilment/exceptions/analysis` | yes | Ready |  | W15.08 Root cause & cost analysis |
| GET | `/v1/admin/wms/fulfilment/exceptions/analysis/export.csv` | yes | Ready |  | W15.08 Analysis export (CSV) |
| POST | `/v1/admin/wms/fulfilment/exceptions/bulk` | yes | Ready |  | Mass re-route / hold / close / assign |
| GET | `/v1/admin/wms/fulfilment/exceptions/export.csv` | yes | Ready |  | Export exceptions (CSV) |
| GET | `/v1/admin/wms/fulfilment/exceptions/kpis` | yes | Ready |  | Exceptions KPIs + tabs |
| GET | `/v1/admin/wms/fulfilment/fulfilled` | yes | Ready |  | Fulfilled orders (W3.10) |
| GET | `/v1/admin/wms/fulfilment/fulfilled/kpis` | yes | Ready |  | Fulfilled KPIs + tabs (W3.10) |
| GET | `/v1/admin/wms/fulfilment/nav-counts` | yes | Ready |  | Sidebar badges |
| GET | `/v1/admin/wms/fulfilment/operators` | yes | Needs change | C05 | Operators (with open-task load) |
| GET | `/v1/admin/wms/fulfilment/ops/orders` | yes | Ready |  | 05.20 priority orders |
| GET | `/v1/admin/wms/fulfilment/orders` | yes | Needs change | C04 | New Orders: list |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId` | yes | Ready |  | Order details (header, totals, actions) |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/activity` | yes | Ready |  | Order activity timeline |
| POST | `/v1/admin/wms/fulfilment/orders/:orderId/allocate` | yes | Ready |  | Assign to a warehouse (reallocate) |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/allocation` | yes | Ready |  | 05.06 auto allocation decision |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/allocation-candidates` | yes | Ready |  | Warehouse allocation candidates |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/allocation-map` | yes | Ready |  | Warehouse allocation map |
| POST | `/v1/admin/wms/fulfilment/orders/:orderId/amendments` | yes | Ready |  | Save & update order changes |
| POST | `/v1/admin/wms/fulfilment/orders/:orderId/amendments/quote` | yes | Ready |  | Amendment quote (what a save would do) |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/audit` | yes | Ready |  | Order audit trail (W3.15) |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/customer` | yes | Ready |  | Order customer & farm |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/hold` | yes | Ready |  | Hold parameters |
| PATCH | `/v1/admin/wms/fulfilment/orders/:orderId/hold` | yes | Ready |  | Update hold (override expiration) |
| POST | `/v1/admin/wms/fulfilment/orders/:orderId/hold` | yes | Ready |  | Hold order |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/items` | yes | Ready |  | Order items |
| POST | `/v1/admin/wms/fulfilment/orders/:orderId/partial` | yes | Ready |  | Partial fulfilment |
| POST | `/v1/admin/wms/fulfilment/orders/:orderId/release-hold` | yes | Ready |  | Release hold (back to picking) |
| POST | `/v1/admin/wms/fulfilment/orders/:orderId/reroute` | yes | Ready |  | Cancel & re-route the whole order |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/shelf-life-check` | yes | Ready |  | Shelf-life check (W3.15) |
| POST | `/v1/admin/wms/fulfilment/orders/:orderId/split` | yes | Ready |  | Save & Execute the split |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/split-context` | yes | Ready |  | Order header, shortage banner, node fit |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/split-map` | yes | Ready |  | Corridors map |
| POST | `/v1/admin/wms/fulfilment/orders/:orderId/split-preview` | yes | Ready |  | Plan summary, freight policy, customer notice, SOP checks |
| GET | `/v1/admin/wms/fulfilment/orders/:orderId/split-proposal` | yes | Ready |  | Proposed legs for a strategy |
| GET | `/v1/admin/wms/fulfilment/orders/export.csv` | yes | Ready |  | D-74 01.10 Export orders CSV (processing filters) |
| GET | `/v1/admin/wms/fulfilment/orders/filter-options` | yes | Ready |  | New Orders: PIN / customer filter options |
| GET | `/v1/admin/wms/fulfilment/orders/kpis` | yes | Ready |  | New Orders: KPIs + tab counts |
| GET | `/v1/admin/wms/fulfilment/pack-materials` | yes | Ready |  | 06.31 packing materials |
| POST | `/v1/admin/wms/fulfilment/pack-materials` | yes | Ready |  | 06.31 add a packing material |
| PATCH | `/v1/admin/wms/fulfilment/pack-materials/:id` | yes | Ready |  | 06.31 change a packing material |
| PATCH | `/v1/admin/wms/fulfilment/pack-materials/:id/stock` | yes | Ready |  | 06.32 set minimum / reorder quantity |
| GET | `/v1/admin/wms/fulfilment/pack-materials/requests` | yes | Ready |  | 06.33 restock requests |
| POST | `/v1/admin/wms/fulfilment/pack-materials/requests` | yes | Ready |  | 06.33 request a restock |
| POST | `/v1/admin/wms/fulfilment/pack-materials/requests/:id/approve` | yes | Ready |  | 06.33 approve a restock |
| POST | `/v1/admin/wms/fulfilment/pack-materials/requests/:id/cancel` | yes | Ready |  | 06.33 cancel a restock |
| POST | `/v1/admin/wms/fulfilment/pack-materials/requests/:id/receive` | yes | Ready |  | 06.33 receive a restock |
| POST | `/v1/admin/wms/fulfilment/pack-materials/requests/:id/reject` | yes | Ready |  | 06.33 reject a restock |
| GET | `/v1/admin/wms/fulfilment/pack-materials/stock` | yes | Ready |  | 06.32 packing material stock |
| GET | `/v1/admin/wms/fulfilment/pack-stations` | yes | Needs change | C37 | 06.07 packing stations |
| POST | `/v1/admin/wms/fulfilment/pack-stations` | yes | Ready |  | 06.07 add a packing station |
| PATCH | `/v1/admin/wms/fulfilment/pack-stations/:id` | yes | Ready |  | 06.07 change a packing station |
| GET | `/v1/admin/wms/fulfilment/pick-containers` | yes | Ready |  | 06.46 carts & put-walls |
| POST | `/v1/admin/wms/fulfilment/pick-containers` | yes | Ready |  | Add a cart / put-wall |
| GET | `/v1/admin/wms/fulfilment/pick-containers/:id` | yes | Ready |  | Cart / put-wall |
| PATCH | `/v1/admin/wms/fulfilment/pick-containers/:id` | yes | Ready |  | Edit a cart / put-wall |
| POST | `/v1/admin/wms/fulfilment/pick-containers/:id/slots/:slotNo/empty` | yes | Ready |  | Confirm a slot was emptied |
| GET | `/v1/admin/wms/fulfilment/pnp/summary` | yes | Needs change | C36 | 06.01 / 06.30 pick & pack dashboard |
| GET | `/v1/admin/wms/fulfilment/processing` | yes | Needs change | C34 | Processing list |
| POST | `/v1/admin/wms/fulfilment/processing/bulk` | yes | Ready |  | Processing bulk update |
| GET | `/v1/admin/wms/fulfilment/processing/by-zone` | yes | Ready |  | 06.02 open picks by zone |
| GET | `/v1/admin/wms/fulfilment/processing/counts` | yes | Ready |  | Processing stage tabs + live batch |
| GET | `/v1/admin/wms/fulfilment/processing/kpis` | yes | Ready |  | Processing footer KPIs |
| GET | `/v1/admin/wms/fulfilment/reallocations/:id` | yes | Not on new Figma |  | Reallocation status |
| GET | `/v1/admin/wms/fulfilment/scans/recent` | yes | Ready |  | 06.30 recent scans |
| GET | `/v1/admin/wms/fulfilment/settings` | no | Not on new Figma |  | Fulfilment settings |
| PUT | `/v1/admin/wms/fulfilment/settings` | no | Not on new Figma |  | Change fulfilment settings |
| GET | `/v1/admin/wms/fulfilment/shelf-life-rules` | yes | Not on new Figma |  | Shelf-life rules |
| POST | `/v1/admin/wms/fulfilment/shelf-life-rules` | no | Not on new Figma |  | Create shelf-life rule |
| DELETE | `/v1/admin/wms/fulfilment/shelf-life-rules/:id` | no | Not on new Figma |  | Delete shelf-life rule |
| PATCH | `/v1/admin/wms/fulfilment/shelf-life-rules/:id` | no | Not on new Figma |  | Update shelf-life rule |
| GET | `/v1/admin/wms/fulfilment/shipments/:id` | yes | Ready |  | Shipment header (FEFO / assign) |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/allocation-summary` | yes | Ready |  | Allocation summary |
| DELETE | `/v1/admin/wms/fulfilment/shipments/:id/allocations` | yes | Ready |  | Release allocations |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/allocations` | yes | Ready |  | Pick list (allocated lots + bins) |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/allocations` | yes | Ready |  | Reserve stock (FEFO) |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/allocations/change-batch` | yes | Ready |  | Change batch |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/assign` | yes | Ready |  | 05.07 Confirm & assign |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/cartonisation` | yes | Needs change | C38 | 06.31 carton recommendation |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/cartonisation/apply` | yes | Ready |  | 06.31 save the packing plan |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/deliver` | yes | Ready |  | Deliver with OTP + POD |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/deliver-override` | yes | Ready |  | Deliver without OTP (override) |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/delivery-attempts` | yes | Ready |  | W11.10 delivery attempts |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/delivery-failed` | yes | Ready |  | Delivery failed |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/documents` | yes | Ready |  | 05.04 payment & documents |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/documents` | yes | Ready |  | W11.05 enter e-way bill / LR copy |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/documents/:docId/cancel` | yes | Ready |  | W11.05 cancel a document |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/fulfil` | yes | Ready |  | Confirm final quantities (fulfil) |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/invoice` | yes | Ready |  | Issue / retry the confirmation invoice |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/invoice.pdf` | yes | Ready |  | Print the shipment’s GST invoice (PDF) |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/lines` | yes | Ready |  | Shipment lines (allocated x/y) |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/lines/:lineNo/lots` | yes | Ready |  | FEFO lots of a line |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/manifest` | yes | Ready |  | Shipment manifest |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/manifest.pdf` | yes | Ready |  | 05.04 delivery note (PDF) |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/notifications` | yes | Ready |  | W11.13 messages sent (log) |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/notify` | yes | Ready |  | W11.13 message the buyer |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/otp/resend` | yes | Ready |  | Send a new delivery code |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/out-for-delivery` | yes | Ready |  | Out for delivery (issue OTP) |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/pack` | yes | Ready |  | Pack |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/pack/complete` | yes | Ready |  | 06.10 complete packing |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/pack/scan` | yes | Ready |  | 06.34 scan picked units |
| PUT | `/v1/admin/wms/fulfilment/shipments/:id/packages` | yes | Ready |  | 06.07 / 06.08 save packages |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/packages/:packageId/verify` | yes | Needs change | C39 | 06.09 verify a package |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/packing` | yes | Ready |  | 06.07 pack order |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/pick` | yes | Ready |  | Pick units |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/pick-path` | yes | Ready |  | 06.51 pick path of a shipment |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/pick-plan` | yes | Ready |  | 05.07 auto pick plan |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/pick/complete` | yes | Needs change | C41 | Pick complete |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/pick/scan` | yes | Ready |  | 06.04 scan & pick |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/pod` | yes | Needs change | C46 | View POD |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/qc` | yes | Ready |  | QC result |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/return-to-warehouse` | yes | Ready |  | Return to warehouse |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/settle` | yes | Ready |  | Settle now (prepaid reconciliation) |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/short-picks` | yes | Ready |  | 06.M03b report a short pick |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/stage` | yes | Needs change | C40 | Stage (ready to dispatch) |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/tasks` | yes | Ready |  | Assign pick-pack task |
| GET | `/v1/admin/wms/fulfilment/shipments/:id/tracking-link` | yes | Ready |  | W11.13 tracking link (masked) |
| POST | `/v1/admin/wms/fulfilment/shipments/:id/tracking-link` | yes | Ready |  | W11.13 rotate the tracking link |
| GET | `/v1/admin/wms/fulfilment/short-picks` | yes | Ready |  | 06.53 short picks |
| GET | `/v1/admin/wms/fulfilment/short-picks/:id` | yes | Ready |  | 06.54 short pick |
| POST | `/v1/admin/wms/fulfilment/short-picks/:id/cancel` | yes | Ready |  | Withdraw a short pick |
| POST | `/v1/admin/wms/fulfilment/short-picks/:id/escalate` | yes | Ready |  | 06.54 escalate a short pick |
| POST | `/v1/admin/wms/fulfilment/short-picks/:id/reallocate` | yes | Ready |  | 06.54 reallocate a short pick |
| GET | `/v1/admin/wms/fulfilment/task-templates/:type` | yes | Ready |  | Checklist template |
| GET | `/v1/admin/wms/fulfilment/tasks` | yes | Needs change | C33 | Tasks (my tasks) |
| GET | `/v1/admin/wms/fulfilment/tasks/:taskId` | yes | Ready |  | Task detail |
| PATCH | `/v1/admin/wms/fulfilment/tasks/:taskId` | yes | Ready |  | Reassign / reprioritise / cancel task |
| PUT | `/v1/admin/wms/fulfilment/tasks/:taskId/checklist/:key` | yes | Ready |  | Tick checklist item |
| GET | `/v1/admin/wms/fulfilment/tasks/:taskId/pick-lines` | yes | Ready |  | 06.M02 pick lines of a task |
| POST | `/v1/admin/wms/fulfilment/tasks/batch` | yes | Ready |  | Create pick batch (waves-lite) |
| GET | `/v1/admin/wms/fulfilment/waves` | yes | Ready |  | 06.42 waves |
| POST | `/v1/admin/wms/fulfilment/waves` | yes | Ready |  | 06.42 plan a wave |
| GET | `/v1/admin/wms/fulfilment/waves/:id` | yes | Ready |  | 06.43 wave |
| POST | `/v1/admin/wms/fulfilment/waves/:id/cancel` | yes | Ready |  | Cancel a planned wave |
| POST | `/v1/admin/wms/fulfilment/waves/:id/close` | yes | Ready |  | 06.43 close a wave |
| POST | `/v1/admin/wms/fulfilment/waves/:id/consolidate` | yes | Ready |  | 06.47 consolidate |
| GET | `/v1/admin/wms/fulfilment/waves/:id/pick-path` | yes | Ready |  | 06.51 wave pick path |
| POST | `/v1/admin/wms/fulfilment/waves/:id/release` | yes | Ready |  | 06.43 release a wave |
| POST | `/v1/admin/wms/fulfilment/waves/:id/slots` | yes | Ready |  | 06.46–06.48 assign cart / put-wall slots |
| PATCH | `/v1/admin/wms/fulfilment/waves/:id/zones/:zoneId` | yes | Ready |  | 06.45 zone operator |
| GET | `/v1/admin/wms/fulfilment/waves/eligible` | yes | Ready |  | 06.42 orders ready for a wave |
| GET | `/v1/admin/wms/metrics/coa` | no | Not on new Figma |  | COA coverage (K3, #59) per delivered consignment, by node |
| GET | `/v1/admin/wms/metrics/delivery-cost` | no | Not on new Figma |  | Delivery cost, warehouse part (#44): trip running costs per node, package type and weight band |
| GET | `/v1/admin/wms/metrics/fulfilment` | no | Not on new Figma |  | Fulfilment metrics (K6, OTIF, fill rate, perfect order, cycle time, split, cancellations, failures, POD) |
| GET | `/v1/admin/wms/metrics/nodes` | no | Not on new Figma |  | Node health (#45): status, reason, days limited, weather holds |
| GET | `/v1/admin/wms/ops/reconcile/allocation` | no | Not on new Figma |  | Allocation reconcile report |
| GET | `/v1/admin/wms/settings/sop` | yes | Not on new Figma |  | SOP card |
| PUT | `/v1/admin/wms/settings/sop` | no | Not on new Figma |  | Edit SOP card |
| GET | `/v1/admin/wms/stock/reservations` | yes | Ready |  | Reserved stock list (W4.05) |
| GET | `/v1/admin/wms/stock/reservations/:allocationId` | yes | Ready |  | Reservation detail |
| GET | `/v1/admin/wms/stock/reservations/kpis` | yes | Ready |  | Reserved stock KPIs (W4.05) |
| GET | `/v1/admin/wms/sync-status` | yes | Ready |  | Sync status (Live / SYNC) |

## warehouse / gate (92)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/warehouses/:id/gate-settings` | scoped | Ready |  | Gate settings (effective values) |
| PUT | `/v1/admin/warehouses/:id/gate-settings` | scoped | Ready |  | Override gate settings for this warehouse |
| GET | `/v1/admin/warehouses/:id/weigh-scales` | scoped | Ready |  | Weighbridge scales of a warehouse |
| POST | `/v1/admin/warehouses/:id/weigh-scales` | scoped | Ready |  | Add a weighbridge scale |
| DELETE | `/v1/admin/warehouses/:id/weigh-scales/:scaleId` | scoped | Ready |  | Delete an unused scale |
| PATCH | `/v1/admin/warehouses/:id/weigh-scales/:scaleId` | scoped | Ready |  | Edit a scale (calibration, status) |
| GET | `/v1/admin/wms/gate/activity` | yes | Ready |  | W5.01 Recent activity (gate in / out, weighed, blocked) |
| GET | `/v1/admin/wms/gate/appointments` | yes | Needs change | C10 | W5.11 Booked vendor appointments |
| POST | `/v1/admin/wms/gate/appointments` | yes | Ready |  | W5.11a Book a dock appointment |
| GET | `/v1/admin/wms/gate/appointments/:id` | yes | Ready |  | One dock appointment |
| PATCH | `/v1/admin/wms/gate/appointments/:id` | yes | Ready |  | Reschedule a dock appointment |
| POST | `/v1/admin/wms/gate/appointments/:id/cancel` | yes | Ready |  | Cancel a dock appointment |
| POST | `/v1/admin/wms/gate/appointments/:id/confirm` | yes | Ready |  | Mark an appointment confirmed by the vendor |
| GET | `/v1/admin/wms/gate/appointments/bays` | yes | Ready |  | W5.11 Bay cards |
| GET | `/v1/admin/wms/gate/appointments/slots` | yes | Ready |  | W5.11 Time-slot strip of a day |
| GET | `/v1/admin/wms/gate/appointments/summary` | yes | Ready |  | W5.11 KPI cards (slots, booked, available, delayed) |
| GET | `/v1/admin/wms/gate/approvals` | yes | Ready |  | Supervisor inbox (overrides, holds, security holds) |
| GET | `/v1/admin/wms/gate/arrivals` | yes | Ready |  | W5.05 Expected arrivals (shipment dropdown, prefilled) |
| GET | `/v1/admin/wms/gate/asns` | yes | Needs change | C06 | W5.12 Incoming advance shipping notices |
| POST | `/v1/admin/wms/gate/asns` | yes | Ready |  | Record a vendor ASN |
| GET | `/v1/admin/wms/gate/asns/:id` | yes | Ready |  | W5.12 ASN detail card |
| POST | `/v1/admin/wms/gate/asns/:id/convert` | yes | Ready |  | Create shipment from ASN (all or some lines) |
| GET | `/v1/admin/wms/gate/asns/:id/documents` | yes | Ready |  | D-74 W5.02 ASN documents |
| POST | `/v1/admin/wms/gate/asns/:id/documents` | yes | Ready |  | D-74 W5.02 Attach a document to an ASN |
| POST | `/v1/admin/wms/gate/asns/:id/link-shipment` | yes | Ready |  | D-74 W5.12a Link the ASN to an existing shipment |
| POST | `/v1/admin/wms/gate/asns/:id/match` | yes | Ready |  | W5.12a Match ASN to purchase order |
| POST | `/v1/admin/wms/gate/asns/:id/request-document` | yes | Ready |  | D-74 W5.02 Request a document from the vendor |
| GET | `/v1/admin/wms/gate/asns/summary` | yes | Ready |  | W5.12 ASN KPI cards |
| GET | `/v1/admin/wms/gate/bays` | yes | Ready |  | Inbound bays (unloading doors) and status now |
| GET | `/v1/admin/wms/gate/documents/:docId/preview` | yes | Ready |  | W5.06a Document preview (5-minute signed URL) |
| POST | `/v1/admin/wms/gate/documents/:docId/verify` | yes | Ready |  | Verify / reject / exempt a document |
| GET | `/v1/admin/wms/gate/entries` | yes | Ready |  | Entries unloaded without a goods receipt (W6 follow-up) |
| POST | `/v1/admin/wms/gate/entries` | yes | Needs change | C07 | W5.05 Gate entry (+ optional gross weight) |
| GET | `/v1/admin/wms/gate/entries/:id` | yes | Needs change | C07 | Gate entry details (W5.05 / W5.08) |
| PATCH | `/v1/admin/wms/gate/entries/:id` | yes | Needs change | C07 | Correct vehicle / driver / bay before approval |
| POST | `/v1/admin/wms/gate/entries/:id/approve` | yes | Ready |  | W5.06b Approve entry → inward gate pass |
| POST | `/v1/admin/wms/gate/entries/:id/block` | yes | Ready |  | W5.06c Block gate entry |
| POST | `/v1/admin/wms/gate/entries/:id/cancel` | yes | Ready |  | Cancel a gate entry created by mistake (ARRIVED only) |
| GET | `/v1/admin/wms/gate/entries/:id/documents` | yes | Ready |  | W5.06 Document checklist + KPI cards + clearance hint |
| POST | `/v1/admin/wms/gate/entries/:id/exit` | yes | Ready |  | W5.09d Confirm exit |
| POST | `/v1/admin/wms/gate/entries/:id/handover` | yes | Ready |  | W5.07 Proceed to receiving (handover) |
| POST | `/v1/admin/wms/gate/entries/:id/hold` | yes | Needs change | C08 | W5.10b Record a weight hold |
| POST | `/v1/admin/wms/gate/entries/:id/hold/resolve` | yes | Ready |  | Resolve a hold (accept / reweigh / debit note) |
| POST | `/v1/admin/wms/gate/entries/:id/outward-pass` | yes | Ready |  | W5.09c Issue the outward gate pass |
| GET | `/v1/admin/wms/gate/entries/:id/passes` | yes | Ready |  | W5.07 Gate passes + QR + handover chips |
| GET | `/v1/admin/wms/gate/entries/:id/receipts` | yes | Ready |  | Goods receipts (CN) linked to the entry |
| GET | `/v1/admin/wms/gate/entries/:id/reconciliation` | yes | Ready |  | W5.09b / W5.10 Net weight reconciliation + tolerance |
| GET | `/v1/admin/wms/gate/entries/:id/timeline` | yes | Ready |  | W5.08 Timeline (gate events) |
| POST | `/v1/admin/wms/gate/entries/:id/turn-away` | yes | Ready |  | Turn the truck away (before unloading) |
| POST | `/v1/admin/wms/gate/entries/:id/unblock` | yes | Ready |  | Unblock (resume where it paused) |
| POST | `/v1/admin/wms/gate/entries/:id/unloaded` | yes | Ready |  | W5.07b Unloading complete (manual) |
| GET | `/v1/admin/wms/gate/entries/:id/weighment-slip.pdf` | yes | Ready |  | Weighment slip PDF |
| GET | `/v1/admin/wms/gate/entries/:id/weighments` | yes | Ready |  | W5.09 / W5.10 Weighments (gross, tare, KPI row, history) |
| POST | `/v1/admin/wms/gate/entries/:id/weighments` | yes | Ready |  | Capture a reading (gross / tare / exit check) |
| GET | `/v1/admin/wms/gate/entries/live` | yes | Needs change | C09 | D-74 W5.05a Live vehicle register (at gate / weighbridge / blocked) |
| GET | `/v1/admin/wms/gate/lookups` | yes | Ready |  | Gate lookups (types, purposes, documents, reasons, tolerance) |
| GET | `/v1/admin/wms/gate/outward-materials` | yes | Ready |  | W5.13 Outward material register |
| POST | `/v1/admin/wms/gate/outward-materials` | yes | Ready |  | W5.13b Record outward material (OM pass) |
| POST | `/v1/admin/wms/gate/outward-materials/:id/authorize` | yes | Ready |  | Authorize / reject outward material |
| POST | `/v1/admin/wms/gate/outward-materials/:id/exit` | yes | Ready |  | Outward material leaves |
| POST | `/v1/admin/wms/gate/outward-materials/:id/reject` | yes | Ready |  | Authorize / reject outward material |
| GET | `/v1/admin/wms/gate/passes/:passNo/pdf` | yes | Ready |  | W5.07a Gate pass PDF (print / download) |
| POST | `/v1/admin/wms/gate/passes/:passNo/reissue` | yes | Ready |  | Reissue a gate pass (expired / damaged) |
| POST | `/v1/admin/wms/gate/passes/scan` | yes | Ready |  | Scan a gate pass QR (receiving desk / exit gate) |
| GET | `/v1/admin/wms/gate/products` | yes | Ready |  | Product search for shipment lines (name / SKU, pack, weight) |
| GET | `/v1/admin/wms/gate/purchase-orders` | yes | Ready |  | Open purchase orders (approved procurement requests) with remaining qty |
| GET | `/v1/admin/wms/gate/scales` | yes | Ready |  | Weighbridge scales (calibration, method, last weighed) |
| GET | `/v1/admin/wms/gate/security-checks` | yes | Ready |  | W5.13 Recent security checks |
| POST | `/v1/admin/wms/gate/security-checks` | yes | Ready |  | W5.13c Save a security check |
| POST | `/v1/admin/wms/gate/security-checks/:id/resolve` | yes | Ready |  | Resolve a security hold |
| GET | `/v1/admin/wms/gate/security/summary` | yes | Ready |  | W5.13 KPI cards |
| GET | `/v1/admin/wms/gate/shipments` | yes | Ready |  | W5.01 Inbound shipments table (tabs, search, bay, dates) |
| POST | `/v1/admin/wms/gate/shipments` | yes | Ready |  | W5.04 Save inbound shipment |
| GET | `/v1/admin/wms/gate/shipments/:id` | yes | Ready |  | Inbound shipment (review / view) |
| PATCH | `/v1/admin/wms/gate/shipments/:id` | yes | Ready |  | Edit an expected shipment |
| POST | `/v1/admin/wms/gate/shipments/:id/cancel` | yes | Ready |  | Cancel an expected shipment (soft delete) |
| POST | `/v1/admin/wms/gate/shipments/:id/documents` | yes | Ready |  | Attach a document (upload receipt and/or reference) |
| DELETE | `/v1/admin/wms/gate/shipments/:id/documents/:docId` | yes | Ready |  | Remove an unverified document |
| GET | `/v1/admin/wms/gate/shipments/:id/lines` | yes | Ready |  | Products manifest of a shipment |
| GET | `/v1/admin/wms/gate/shipments/counts` | yes | Ready |  | W5.01 Tab badges (All / Expected / Arrived / In progress / Blocked) |
| POST | `/v1/admin/wms/gate/shipments/preview` | yes | Ready |  | W5.02–W5.04 Wizard preview (no write) |
| GET | `/v1/admin/wms/gate/status-mix` | yes | Ready |  | W5.01 Vehicle Entry Status donut |
| GET | `/v1/admin/wms/gate/summary` | yes | Needs change | C11 | W5.01 KPI cards + empty-state cards |
| GET | `/v1/admin/wms/gate/visitors` | yes | Ready |  | W5.13 Visitor and contractor register |
| POST | `/v1/admin/wms/gate/visitors` | yes | Ready |  | W5.13a Record visitor entry |
| GET | `/v1/admin/wms/gate/visitors/:id` | yes | Ready |  | One visitor |
| POST | `/v1/admin/wms/gate/visitors/:id/check-in` | yes | Ready |  | Visitor check-in / check-out / deny |
| POST | `/v1/admin/wms/gate/visitors/:id/check-out` | yes | Ready |  | Visitor check-in / check-out / deny |
| POST | `/v1/admin/wms/gate/visitors/:id/deny` | yes | Ready |  | Visitor check-in / check-out / deny |
| GET | `/v1/admin/wms/gate/weighbridge/lookup` | yes | Ready |  | W5.09 Find the active entry of a vehicle + next reading |
| POST | `/v1/admin/wms/gate/weighments/:id/override` | yes | Ready |  | W5.10c Manual weighment override (save for review) |
| POST | `/v1/admin/wms/gate/weighments/:id/review` | yes | Ready |  | Approve / reject a manual weighment |

## warehouse / labels (34)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/labels` | yes | Ready |  | Generated labels (02.63) |
| GET | `/v1/admin/wms/labels/:code` | yes | Ready |  | Label detail (parent or unit) |
| GET | `/v1/admin/wms/labels/:code/history` | yes | Ready |  | Label history (prints + scans) |
| POST | `/v1/admin/wms/labels/:code/relabel` | yes | Ready |  | Relabel (02.66) |
| POST | `/v1/admin/wms/labels/:code/reprint` | yes | Needs change | C20 | Reprint one label |
| GET | `/v1/admin/wms/labels/barcode-maps` | yes | Ready |  | Vendor barcode maps (02.65) |
| POST | `/v1/admin/wms/labels/barcode-maps` | yes | Ready |  | Map a vendor barcode |
| PATCH | `/v1/admin/wms/labels/barcode-maps/:id` | yes | Ready |  | Change a vendor barcode map |
| POST | `/v1/admin/wms/labels/barcode-maps/:id/retire` | yes | Ready |  | Retire a vendor barcode map |
| GET | `/v1/admin/wms/labels/consignments/:receiptId` | yes | Ready |  | CN label detail (lines, hierarchy, jobs) |
| POST | `/v1/admin/wms/labels/consignments/:receiptId/complete` | yes | Ready |  | Complete a CN's labels |
| GET | `/v1/admin/wms/labels/consignments/:receiptId/completion` | yes | Ready |  | Label completion check (02.12) |
| PUT | `/v1/admin/wms/labels/consignments/:receiptId/hierarchy` | yes | Ready |  | Set the label hierarchy per CN line (02.62) |
| POST | `/v1/admin/wms/labels/jobs` | yes | Ready |  | Generate labels for a CN line (Idempotency-Key) |
| GET | `/v1/admin/wms/labels/jobs/:id` | yes | Ready |  | Label job (status + progress) |
| POST | `/v1/admin/wms/labels/jobs/:id/cancel` | yes | Ready |  | Cancel a label job (before printing) |
| GET | `/v1/admin/wms/labels/jobs/:id/manifest.csv` | yes | Ready |  | Label manifest CSV of a job |
| POST | `/v1/admin/wms/labels/jobs/:id/retry` | yes | Ready |  | Retry a FAILED label job |
| POST | `/v1/admin/wms/labels/jobs/preview` | yes | Ready |  | Preview a label job (counts per level) |
| POST | `/v1/admin/wms/labels/print-jobs` | yes | Ready |  | Create a print job (02.11) |
| GET | `/v1/admin/wms/labels/print-jobs/:id` | yes | Ready |  | Print job |
| GET | `/v1/admin/wms/labels/print-jobs/:id/file` | yes | Ready |  | Print file (PDF or ZPL) |
| POST | `/v1/admin/wms/labels/print-jobs/:id/progress` | yes | Ready |  | Report print progress |
| POST | `/v1/admin/wms/labels/print-jobs/:id/retry` | yes | Ready |  | Retry a FAILED print job |
| GET | `/v1/admin/wms/labels/print-log` | yes | Needs change | C18 | Print log (02.64) |
| GET | `/v1/admin/wms/labels/print-log/export.csv` | yes | Ready |  | Print log export (CSV) |
| GET | `/v1/admin/wms/labels/print-log/kpis` | yes | Needs change | C18 | Print log KPIs |
| GET | `/v1/admin/wms/labels/print-settings` | yes | Needs change | C19 | Label print settings |
| PUT | `/v1/admin/wms/labels/print-settings` | yes | Needs change | C19 | Change label print settings |
| GET | `/v1/admin/wms/labels/queue` | yes | Needs change | C17 | Label queue per CN (02.09 / 02.59 / 02.61) |
| GET | `/v1/admin/wms/labels/queue/kpis` | yes | Needs change | C17 | Label queue KPIs |
| POST | `/v1/admin/wms/labels/reprint` | yes | Needs change | C20 | Reprint labels |
| GET | `/v1/admin/wms/labels/resolve` | yes | Ready |  | Resolve a scanned code |
| POST | `/v1/admin/wms/labels/scan` | yes | Ready |  | Scan-verify a label |

## warehouse / orders (1)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/warehouses/:id/orders` | scoped | Ready |  | Active orders of a warehouse (W2.03 tab) |

## warehouse / payments-view (5)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/payments-view/customers/:userId` | yes | Ready |  | Customer panel |
| GET | `/v1/admin/wms/payments-view/kpis` | yes | Ready |  | KPI cards |
| GET | `/v1/admin/wms/payments-view/orders` | yes | Ready |  | Payment ledger |
| GET | `/v1/admin/wms/payments-view/orders/export.csv` | yes | Ready |  | Export ledger (CSV) |
| GET | `/v1/admin/wms/payments-view/sla` | yes | Not on new Figma |  | Reconciliation SLA (payment clearance) |

## warehouse / portal (3)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/me` | yes | Needs change | C53 | Who am I (after login) |
| GET | `/v1/admin/wms/scan` | yes | Ready |  | Scan resolver |
| GET | `/v1/admin/wms/search` | yes | Ready |  | Header search |

## warehouse / quarantine (31)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| POST | `/v1/admin/wms/quarantine/dispositions` | yes | Ready |  | W14.05 Return or dispose expired / damaged stock |
| GET | `/v1/admin/wms/quarantine/expiry` | yes | Ready |  | W14.04 / W14.05 Near-expiry and expired stock |
| GET | `/v1/admin/wms/quarantine/holds` | yes | Needs change | C49 | W14.01 Quality holds |
| POST | `/v1/admin/wms/quarantine/holds` | yes | Ready |  | W14.03 Place a quality hold |
| GET | `/v1/admin/wms/quarantine/holds/:id` | yes | Ready |  | W14.02 Quality hold detail |
| POST | `/v1/admin/wms/quarantine/holds/:id/cancel` | yes | Ready |  | Cancel a hold raised in error |
| POST | `/v1/admin/wms/quarantine/holds/:id/disposition` | yes | Ready |  | W14.08 Release / return / dispose a hold |
| POST | `/v1/admin/wms/quarantine/holds/:id/escalate` | yes | Ready |  | W14.02 Escalate a hold to QA |
| POST | `/v1/admin/wms/quarantine/holds/:id/investigation` | yes | Ready |  | W14.02 Start the investigation of a hold |
| GET | `/v1/admin/wms/quarantine/investigations` | yes | Ready |  | W14.07 Investigations |
| GET | `/v1/admin/wms/quarantine/investigations/:id` | yes | Ready |  | W14.07 Investigation detail (= W10.07) |
| PATCH | `/v1/admin/wms/quarantine/investigations/:id` | yes | Ready |  | W14.07 Update an investigation |
| POST | `/v1/admin/wms/quarantine/investigations/:id/cancel` | yes | Ready |  | Cancel an investigation |
| POST | `/v1/admin/wms/quarantine/investigations/:id/decide` | yes | Ready |  | W14.07 QA decision |
| POST | `/v1/admin/wms/quarantine/investigations/:id/submit` | yes | Ready |  | Submit an investigation |
| GET | `/v1/admin/wms/quarantine/kpis` | yes | Ready |  | W14.01 Quarantine dashboard KPIs |
| GET | `/v1/admin/wms/quarantine/vendor-returns` | yes | Ready |  | W14.10 Returns to vendor |
| GET | `/v1/admin/wms/quarantine/vendor-returns/:id` | yes | Ready |  | W14.10 Return-to-vendor detail |
| POST | `/v1/admin/wms/quarantine/vendor-returns/:id/approve` | no | Admin-only (stays) |  | Approve a return to vendor |
| POST | `/v1/admin/wms/quarantine/vendor-returns/:id/cancel` | yes | Ready |  | Cancel a return to vendor |
| POST | `/v1/admin/wms/quarantine/vendor-returns/:id/close` | yes | Ready |  | Close a return to vendor |
| POST | `/v1/admin/wms/quarantine/vendor-returns/:id/dispatch` | yes | Ready |  | Dispatch a return to vendor |
| GET | `/v1/admin/wms/quarantine/vendor-returns/:id/pdf` | yes | Ready |  | Return-to-vendor PDF |
| GET | `/v1/admin/wms/quarantine/write-offs` | yes | Ready |  | W14.09 Write-offs |
| GET | `/v1/admin/wms/quarantine/write-offs/:id` | yes | Ready |  | W14.09 Write-off detail |
| POST | `/v1/admin/wms/quarantine/write-offs/:id/cancel` | yes | Ready |  | Cancel a draft write-off |
| POST | `/v1/admin/wms/quarantine/write-offs/:id/certificate` | yes | Ready |  | Destruction certificate → post the write-off |
| POST | `/v1/admin/wms/quarantine/write-offs/:id/finance-approve` | no | Admin-only (stays) |  | Finance approval of a write-off |
| POST | `/v1/admin/wms/quarantine/write-offs/:id/qa-approve` | no | Admin-only (stays) |  | QA approval of a write-off |
| POST | `/v1/admin/wms/quarantine/write-offs/:id/reject` | no | Admin-only (stays) |  | Reject a write-off |
| POST | `/v1/admin/wms/quarantine/write-offs/:id/submit` | yes | Ready |  | Submit a write-off |

## warehouse / receiving (49)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/receiving` | yes | Needs change | C12 | Receiving queue (tabs pending / received / variances) |
| POST | `/v1/admin/wms/receiving` | yes | Ready |  | Start a receiving without a gate entry |
| GET | `/v1/admin/wms/receiving/:id` | yes | Needs change | C16 | Receiving detail (stepper, lines, CNs, variances) |
| GET | `/v1/admin/wms/receiving/:id/blind` | yes | Ready |  | Blind count: scans so far (expected hidden) |
| POST | `/v1/admin/wms/receiving/:id/blind/scans` | yes | Ready |  | Blind count scan |
| POST | `/v1/admin/wms/receiving/:id/blind/scans/:scanId/void` | yes | Ready |  | Void a blind scan |
| POST | `/v1/admin/wms/receiving/:id/blind/submit` | yes | Ready |  | Submit the blind count |
| PUT | `/v1/admin/wms/receiving/:id/challan` | yes | Ready |  | Capture the delivery challan |
| POST | `/v1/admin/wms/receiving/:id/confirm` | yes | Ready |  | Confirm: one CN per PO (Idempotency-Key) |
| POST | `/v1/admin/wms/receiving/:id/grn` | yes | Ready |  | Post the GRN: one per CN (Idempotency-Key) |
| GET | `/v1/admin/wms/receiving/:id/grn.pdf` | yes | Ready |  | GRN PDF |
| GET | `/v1/admin/wms/receiving/:id/inspection` | yes | Needs change | C15 | Inspection screen (CN lines, sample size, checks) |
| PUT | `/v1/admin/wms/receiving/:id/inspection` | yes | Needs change | C15 | Save inspection checks |
| POST | `/v1/admin/wms/receiving/:id/inspection/decide` | yes | Ready |  | Inspection decision per CN line (QC-) |
| PUT | `/v1/admin/wms/receiving/:id/lines` | yes | Needs change | C14 | Save the standard count (verify + variance + photos) |
| POST | `/v1/admin/wms/receiving/:id/rejected/dispose` | yes | Ready |  | Raise a disposal of rejected stock (WRITE_OFF) |
| PUT | `/v1/admin/wms/receiving/:id/staging` | yes | Ready |  | Set dock / staging area |
| GET | `/v1/admin/wms/receiving/:id/summary` | yes | Ready |  | Receiving summary before the CN |
| GET | `/v1/admin/wms/receiving/:id/verification` | yes | Ready |  | GRN verification (reconciliation + prerequisites) |
| POST | `/v1/admin/wms/receiving/:id/void` | yes | Ready |  | Void / cancel a receiving |
| GET | `/v1/admin/wms/receiving/counts` | yes | Needs change | C12 | Receiving tab badges |
| GET | `/v1/admin/wms/receiving/debit-notes` | yes | Ready |  | Debit notes |
| POST | `/v1/admin/wms/receiving/debit-notes` | yes | Ready |  | Create a debit note |
| GET | `/v1/admin/wms/receiving/debit-notes/:id` | yes | Ready |  | Debit note detail |
| PATCH | `/v1/admin/wms/receiving/debit-notes/:id` | yes | Ready |  | Edit a draft debit note |
| POST | `/v1/admin/wms/receiving/debit-notes/:id/approve` | no | Admin-only (stays) |  | Approve a debit note |
| POST | `/v1/admin/wms/receiving/debit-notes/:id/cancel` | yes | Ready |  | Cancel a debit note |
| GET | `/v1/admin/wms/receiving/debit-notes/:id/pdf` | yes | Ready |  | Debit note PDF |
| POST | `/v1/admin/wms/receiving/debit-notes/:id/reject` | no | Admin-only (stays) |  | Reject a debit note (back to DRAFT) |
| POST | `/v1/admin/wms/receiving/debit-notes/:id/submit` | yes | Ready |  | Submit a debit note |
| GET | `/v1/admin/wms/receiving/debit-notes/sla` | no | Not on new Figma |  | Approvals SLA: debit notes |
| GET | `/v1/admin/wms/receiving/disposals` | yes | Ready |  | Disposals |
| POST | `/v1/admin/wms/receiving/disposals/:id/approve` | no | Admin-only (stays) |  | Approve a disposal |
| POST | `/v1/admin/wms/receiving/disposals/:id/reject` | no | Admin-only (stays) |  | Reject a disposal |
| GET | `/v1/admin/wms/receiving/disposals/sla` | no | Not on new Figma |  | Approvals SLA: rejected stock to write off |
| GET | `/v1/admin/wms/receiving/export.csv` | yes | Ready |  | Receiving export (CSV) |
| GET | `/v1/admin/wms/receiving/overview` | yes | Needs change | C13 | Inbound overview (02.01 / 02.114) |
| GET | `/v1/admin/wms/receiving/top-vendors` | yes | Ready |  | Top suppliers by GRNs |
| GET | `/v1/admin/wms/receiving/variances` | yes | Ready |  | Receiving variances |
| GET | `/v1/admin/wms/receiving/variances/:id` | yes | Ready |  | Variance detail (+ approval tier preview) |
| PATCH | `/v1/admin/wms/receiving/variances/:id` | yes | Ready |  | Edit an open variance |
| POST | `/v1/admin/wms/receiving/variances/:id/approve` | no | Admin-only (stays) |  | Approve a variance |
| POST | `/v1/admin/wms/receiving/variances/:id/reject` | no | Admin-only (stays) |  | Reject a variance (back to OPEN) |
| POST | `/v1/admin/wms/receiving/variances/:id/resolve` | yes | Ready |  | Resolve an approved variance |
| POST | `/v1/admin/wms/receiving/variances/:id/submit` | yes | Ready |  | Submit a variance for approval |
| POST | `/v1/admin/wms/receiving/variances/:id/vendor-response` | yes | Ready |  | Record the vendor response |
| GET | `/v1/admin/wms/receiving/variances/sla` | no | Not on new Figma |  | Approvals SLA: receiving variances |
| GET | `/v1/admin/wms/receiving/vendor-scorecard` | yes | Ready |  | Vendor scorecard (02.50) |
| GET | `/v1/admin/wms/receiving/vendor-scorecard/shipments` | yes | Ready |  | Scorecard shipments |

## warehouse / restock (17)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/stock/restock-requests` | yes | Needs change | C32 | Restock requests (W4.07 Submitted) |
| POST | `/v1/admin/wms/stock/restock-requests` | yes | Needs change | C32 | Create a restock request (draft) |
| GET | `/v1/admin/wms/stock/restock-requests/:id` | yes | Ready |  | Restock request + approval summary (W4.08) |
| PATCH | `/v1/admin/wms/stock/restock-requests/:id` | yes | Needs change | C32 | Edit a draft request |
| POST | `/v1/admin/wms/stock/restock-requests/:id/approve` | no | Admin-only (stays) |  | Approve a restock request |
| POST | `/v1/admin/wms/stock/restock-requests/:id/cancel` | yes | Ready |  | Cancel a request |
| POST | `/v1/admin/wms/stock/restock-requests/:id/close` | no | Admin-only (stays) |  | Short-close a PO (D-74) |
| POST | `/v1/admin/wms/stock/restock-requests/:id/dispatch` | yes | Ready |  | Dispatch an approved transfer (source warehouse) |
| GET | `/v1/admin/wms/stock/restock-requests/:id/po.pdf` | yes | Ready |  | PO PDF (D-74) |
| POST | `/v1/admin/wms/stock/restock-requests/:id/reject` | no | Admin-only (stays) |  | Reject a restock request |
| POST | `/v1/admin/wms/stock/restock-requests/:id/submit` | yes | Ready |  | Submit for approval (confirm modal) |
| GET | `/v1/admin/wms/stock/restock-requests/prefill` | yes | Ready |  | Prefill products to replenish (W4.01 Plan restock / W4.08) |
| GET | `/v1/admin/wms/stock/restock-requests/sla` | no | Not on new Figma |  | Approvals SLA: restock requests |
| GET | `/v1/admin/wms/stock/transfers` | yes | Needs change | C47 | Transfers (in / out) |
| GET | `/v1/admin/wms/stock/transfers/:id` | yes | Ready |  | Transfer detail |
| POST | `/v1/admin/wms/stock/transfers/:id/packages` | yes | Ready |  | Pack a transfer into boxes (source) |
| POST | `/v1/admin/wms/stock/transfers/:id/receive` | yes | Ready |  | Receive a transfer (destination) |

## warehouse / returns (9)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/returns` | yes | Needs change | C51 | W17.04–06 Returns at the warehouse |
| GET | `/v1/admin/wms/returns/:id` | yes | Needs change | C51 | W17 Return detail |
| POST | `/v1/admin/wms/returns/:id/cancel` | yes | Ready |  | Cancel an expected return |
| POST | `/v1/admin/wms/returns/:id/disposition` | yes | Ready |  | W17.08 Disposition of returned units |
| POST | `/v1/admin/wms/returns/:id/inspect` | yes | Ready |  | W17.07 Grade the returned units |
| POST | `/v1/admin/wms/returns/:id/picked-up` | yes | Ready |  | W17.05 Mark picked up |
| POST | `/v1/admin/wms/returns/:id/pickup` | yes | Ready |  | W17.05 Schedule a reverse pickup |
| POST | `/v1/admin/wms/returns/:id/pickup-failed` | yes | Ready |  | W17.05 Pickup failed |
| POST | `/v1/admin/wms/returns/:id/receive` | yes | Ready |  | W17.06 Receive returned goods |

## warehouse / routing (22)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/routing/audit` | yes | Not on new Figma |  | Audit Logs tab |
| GET | `/v1/admin/wms/routing/condition-catalog` | yes | Not on new Figma |  | Condition builder options |
| GET | `/v1/admin/wms/routing/fallback` | yes | Not on new Figma |  | Fallback Rules tab / W3.04 fallback policy |
| PUT | `/v1/admin/wms/routing/fallback` | no | Not on new Figma |  | Save the fallback policy |
| GET | `/v1/admin/wms/routing/history` | yes | Not on new Figma |  | Rule History tab |
| GET | `/v1/admin/wms/routing/node-load` | yes | Not on new Figma |  | Node Load Factor |
| POST | `/v1/admin/wms/routing/republish` | no | Not on new Figma |  | Re-publish the routing snapshot |
| GET | `/v1/admin/wms/routing/rules` | yes | Not on new Figma |  | Rule table (priority order) |
| POST | `/v1/admin/wms/routing/rules` | no | Not on new Figma |  | Add a rule |
| DELETE | `/v1/admin/wms/routing/rules/:id` | no | Not on new Figma |  | Delete a rule (soft; history kept) |
| GET | `/v1/admin/wms/routing/rules/:id` | yes | Not on new Figma |  | One rule |
| PATCH | `/v1/admin/wms/routing/rules/:id` | no | Not on new Figma |  | Edit a rule (also publish / unpublish a draft, move priority) |
| POST | `/v1/admin/wms/routing/rules/:id/disable` | no | Not on new Figma |  | Disable a rule (toggle off) |
| POST | `/v1/admin/wms/routing/rules/:id/duplicate` | no | Not on new Figma |  | Duplicate a rule (row ⋮) |
| POST | `/v1/admin/wms/routing/rules/:id/enable` | no | Not on new Figma |  | Enable a rule (toggle on) |
| GET | `/v1/admin/wms/routing/rules/:id/history` | yes | Not on new Figma |  | Rule history (row ⋮) |
| GET | `/v1/admin/wms/routing/rules/export.csv` | yes | Not on new Figma |  | Export rules (CSV) |
| PUT | `/v1/admin/wms/routing/rules/order` | no | Not on new Figma |  | Drag reorder |
| POST | `/v1/admin/wms/routing/simulate` | yes | Not on new Figma |  | Rule Simulation (decision tree) |
| POST | `/v1/admin/wms/routing/simulate-matrix` | yes | Not on new Figma |  | Test Matrix |
| GET | `/v1/admin/wms/routing/summary` | yes | Not on new Figma |  | Header counts (active, inactive, draft, routed %) |
| PUT | `/v1/admin/wms/routing/throttles/:warehouseId` | no | Not on new Figma |  | Adjust throttle of a node |

## warehouse / service-areas (10)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| DELETE | `/v1/admin/warehouses/:id/service-areas` | scoped | Ready |  | Delete several areas (bulk) |
| GET | `/v1/admin/warehouses/:id/service-areas` | scoped | Ready |  | Service areas (W2.04, wizard step 2) |
| POST | `/v1/admin/warehouses/:id/service-areas` | scoped | Ready |  | Assign a district |
| DELETE | `/v1/admin/warehouses/:id/service-areas/:areaId` | scoped | Ready |  | Delete an area |
| GET | `/v1/admin/warehouses/:id/service-areas/:areaId` | scoped | Ready |  | One area with its PINs (edit form) |
| PATCH | `/v1/admin/warehouses/:id/service-areas/:areaId` | scoped | Ready |  | Edit an area |
| POST | `/v1/admin/warehouses/:id/service-areas/:areaId/reassign` | scoped | Ready |  | Move imported PINs to a district |
| GET | `/v1/admin/warehouses/coverage/:pinCode` | scoped | Ready |  | Who serves a PIN (routing preview) |
| GET | `/v1/admin/warehouses/lookups` | scoped | Ready |  | Form lookups |
| GET | `/v1/admin/warehouses/lookups/districts` | scoped | Ready |  | District suggestions for a state |

## warehouse / stats (2)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/warehouses/:id/overview` | scoped | Ready |  | Warehouse overview cards (W2.03) |
| GET | `/v1/admin/warehouses/:id/stock-by-category` | scoped | Ready |  | Stock by category (W2.03 Stock tab + donut) |

## warehouse / stock (94)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/metrics/depth` | no | Not on new Figma |  | Market depth (#13): in-stock SKUs per PIN × root category, thinnest first |
| GET | `/v1/admin/wms/metrics/stock-risk` | no | Not on new Figma |  | Consignment stock and expiry metrics (K14, #52–58) |
| GET | `/v1/admin/wms/metrics/vendors` | no | Not on new Figma |  | Vendor metrics (#14–19): active, new, churned, cohorts, GMV retention, concentration |
| GET | `/v1/admin/wms/metrics/write-off` | no | Not on new Figma |  | FarmX write-off (K5, #50) at cost |
| GET | `/v1/admin/wms/ops/jobs` | no | Not on new Figma |  | Background jobs |
| POST | `/v1/admin/wms/ops/jobs/dlq/:id/replay` | no | Not on new Figma |  | Replay a dead-lettered job |
| GET | `/v1/admin/wms/ops/maintenance` | yes | Not on new Figma |  | Maintenance banner |
| GET | `/v1/admin/wms/ops/reconcile` | no | Not on new Figma |  | Latest reconcile report |
| GET | `/v1/admin/wms/stock/accounting/kpis` | yes | Needs change | C24 | D-74 Physical vs accounting stock KPIs (01.01, 03.01) |
| GET | `/v1/admin/wms/stock/accounting/reconciliation` | yes | Ready |  | D-74 End-of-day reconciliation (01.01) |
| GET | `/v1/admin/wms/stock/accounting/unposted` | yes | Ready |  | D-74 Unposted receivings drill-down (GRN pending / rejected awaiting disposal) |
| GET | `/v1/admin/wms/stock/adjustments` | yes | Needs change | C27 | Adjustments |
| POST | `/v1/admin/wms/stock/adjustments` | yes | Needs change | C27 | Adjust quantities (count correction) |
| POST | `/v1/admin/wms/stock/adjustments/:id/approve` | yes | Ready |  | Approve adjustment |
| POST | `/v1/admin/wms/stock/adjustments/:id/reject` | yes | Ready |  | Reject adjustment |
| GET | `/v1/admin/wms/stock/adjustments/approval-preview` | yes | Ready |  | Approval tier preview (03.30 "Approval: Super Admin") |
| GET | `/v1/admin/wms/stock/adjustments/sla` | no | Not on new Figma |  | Approvals SLA: warehouse stock adjustments |
| GET | `/v1/admin/wms/stock/ageing` | yes | Ready |  | D-74 03.01 Ageing & turnover buckets |
| GET | `/v1/admin/wms/stock/alerts` | yes | Ready |  | W4.06 SKU depletion alerts (all / low / out) |
| GET | `/v1/admin/wms/stock/alerts/count` | yes | Ready |  | Header badge "Alerts · n" |
| GET | `/v1/admin/wms/stock/alerts/kpis` | yes | Ready |  | W4.06 Depletion KPIs |
| GET | `/v1/admin/wms/stock/batches/:batchId` | yes | Needs change | C28 | W4.04 Batch header (CN, warehouse, mfg, expiry, bins, ownership, quality) |
| GET | `/v1/admin/wms/stock/batches/:batchId/kpis` | yes | Ready |  | W4.04 Batch KPIs |
| GET | `/v1/admin/wms/stock/batches/:batchId/movements` | yes | Ready |  | W4.04 Batch movement history |
| GET | `/v1/admin/wms/stock/batches/:batchId/quality` | yes | Ready |  | W4.04 COA & quality tab |
| GET | `/v1/admin/wms/stock/batches/:batchId/traceability` | yes | Needs change | C28 | W4.04 Batch overview / traceability |
| GET | `/v1/admin/wms/stock/batches/:batchId/units` | yes | Ready |  | W4.04 QR units tab |
| POST | `/v1/admin/wms/stock/batches/:batchId/units/generate` | yes | Ready |  | Generate unit QR for a batch |
| GET | `/v1/admin/wms/stock/category-matrix` | yes | Not on new Figma |  | Inspect matrix (category × warehouse) |
| GET | `/v1/admin/wms/stock/cutover` | no | Not on new Figma |  | Cutover status (inventory → warehouse) |
| POST | `/v1/admin/wms/stock/cutover/abort` | no | Not on new Figma |  | Abort the freeze |
| POST | `/v1/admin/wms/stock/cutover/freeze` | no | Not on new Figma |  | Freeze stock writes (cutover step 2) |
| POST | `/v1/admin/wms/stock/cutover/rollback` | no | Not on new Figma |  | Roll back to inventory (≤ 72 h) |
| POST | `/v1/admin/wms/stock/cutover/run` | no | Not on new Figma |  | Run the cutover (steps 3–6) |
| GET | `/v1/admin/wms/stock/filter-options` | yes | Ready |  | Filter dropdown options (typeahead) |
| GET | `/v1/admin/wms/stock/landing/by-category` | yes | Needs change | C03 | W4.00 Stock by category or brand (+ location text, top mover) |
| GET | `/v1/admin/wms/stock/landing/kpis` | yes | Ready |  | W4.00 In-stock KPIs (total, available, reserved, on hold) |
| GET | `/v1/admin/wms/stock/landing/status-mix` | yes | Ready |  | W4.00 Stock by status + fulfilment readiness |
| GET | `/v1/admin/wms/stock/lifecycle` | yes | Not on new Figma |  | Lifecycle overview (journey + side states) |
| GET | `/v1/admin/wms/stock/lifecycle/proposals` | yes | Not on new Figma |  | Rule change history (proposals) |
| POST | `/v1/admin/wms/stock/lifecycle/proposals` | yes | Not on new Figma |  | Propose a transition rule |
| POST | `/v1/admin/wms/stock/lifecycle/proposals/:id/approve` | no | Not on new Figma |  | Approve a transition proposal |
| POST | `/v1/admin/wms/stock/lifecycle/proposals/:id/reject` | no | Not on new Figma |  | Reject a transition proposal |
| GET | `/v1/admin/wms/stock/lifecycle/proposals/sla` | no | Not on new Figma |  | Approvals SLA: status rule changes |
| GET | `/v1/admin/wms/stock/lifecycle/transitions` | yes | Not on new Figma |  | Allowed transitions |
| GET | `/v1/admin/wms/stock/lookups` | yes | Ready |  | D-74 Reason codes and status labels |
| GET | `/v1/admin/wms/stock/movements` | yes | Needs change | C25 | W4.09 Movement ledger |
| GET | `/v1/admin/wms/stock/movements/:id` | yes | Ready |  | W4.09 Movement details |
| GET | `/v1/admin/wms/stock/movements/export.csv` | yes | Ready |  | W4.09 Export ledger CSV |
| POST | `/v1/admin/wms/stock/moves` | yes | Ready |  | Move stock to another bin |
| POST | `/v1/admin/wms/stock/opening/:positionId/relabel` | yes | Not on new Figma |  | Relabel opening stock into real batches |
| GET | `/v1/admin/wms/stock/overview/kpis` | yes | Needs change | C24 | W4.01 KPIs (on hand, available, reserved, QC hold, damaged, quarantined) |
| GET | `/v1/admin/wms/stock/overview/status-mix` | yes | Ready |  | W4.01 Stock status donut |
| GET | `/v1/admin/wms/stock/overview/warehouses` | yes | Ready |  | W4.01 Warehouse stock table (+ share of stock) |
| GET | `/v1/admin/wms/stock/ownership` | yes | Ready |  | W4.10 Stock by ownership |
| GET | `/v1/admin/wms/stock/ownership/ageing` | yes | Ready |  | D-74 01.05 Ownership ageing & return buckets |
| GET | `/v1/admin/wms/stock/ownership/kpis` | yes | Ready |  | W4.10 Ownership KPIs (SOR, FarmX, JIT) |
| GET | `/v1/admin/wms/stock/ownership/vendors` | yes | Ready |  | D-74 01.05 Ownership by vendor |
| POST | `/v1/admin/wms/stock/positions/:id/owner` | yes | Not on new Figma |  | Fix the owner of a stock position |
| GET | `/v1/admin/wms/stock/products` | yes | Needs change | C01 | Product list (one row per SKU) |
| GET | `/v1/admin/wms/stock/products/:variantId` | yes | Ready |  | W4.03 Product header (image, SKU, brand, category, vendor) |
| GET | `/v1/admin/wms/stock/products/:variantId/availability` | yes | Ready |  | W4.03 Availability tab |
| GET | `/v1/admin/wms/stock/products/:variantId/batches` | yes | Ready |  | W4.03 Batches tab |
| GET | `/v1/admin/wms/stock/products/:variantId/kpis` | yes | Ready |  | W4.03 Product KPIs |
| GET | `/v1/admin/wms/stock/products/:variantId/movements` | yes | Ready |  | W4.03 Movement history |
| GET | `/v1/admin/wms/stock/products/:variantId/units` | yes | Ready |  | Unit QR records of a product |
| GET | `/v1/admin/wms/stock/products/:variantId/warehouses` | yes | Ready |  | W4.03 Stock by warehouse |
| GET | `/v1/admin/wms/stock/products/export.csv` | yes | Ready |  | D-74 03.49 Export product list CSV (same filters) |
| GET | `/v1/admin/wms/stock/products/kpis` | yes | Ready |  | D-74 03.49 Product KPIs + health donut |
| GET | `/v1/admin/wms/stock/products/search` | yes | Ready |  | Product list (one row per SKU) |
| POST | `/v1/admin/wms/stock/quality/hold` | yes | Ready |  | Quality hold / quarantine |
| POST | `/v1/admin/wms/stock/quality/release` | yes | Ready |  | Quality release (QC hold / quarantine / returned → available) |
| GET | `/v1/admin/wms/stock/quality/release-check` | yes | Ready |  | Release check (02.86 / 02.18) |
| POST | `/v1/admin/wms/stock/quality/review` | yes | Ready |  | Keep on quality hold (02.86) |
| GET | `/v1/admin/wms/stock/receipts` | yes | Ready |  | Receipts (CN list) |
| POST | `/v1/admin/wms/stock/receipts` | yes | Ready |  | Receive stock (CN) / customer return (RT) |
| GET | `/v1/admin/wms/stock/receipts/:id` | yes | Ready |  | Receipt detail |
| GET | `/v1/admin/wms/stock/records` | yes | Needs change | C02 | W4.02 All stock (warehouse × batch × bin × owner) |
| GET | `/v1/admin/wms/stock/records/export.csv` | yes | Ready |  | W4.02 Export CSV (same filters) |
| GET | `/v1/admin/wms/stock/restock-plan` | yes | Ready |  | W4.07 Monthly restock plan |
| GET | `/v1/admin/wms/stock/restock-plan/item` | yes | Ready |  | W4.07 Review one plan line |
| GET | `/v1/admin/wms/stock/settings` | no | Not on new Figma |  | Stock settings |
| PUT | `/v1/admin/wms/stock/settings` | no | Not on new Figma |  | Change stock settings |
| GET | `/v1/admin/wms/stock/slow-moving` | yes | Ready |  | D-74 03.49 Slow moving SKUs |
| POST | `/v1/admin/wms/stock/status-changes` | yes | Ready |  | Change stock status (lifecycle move) |
| GET | `/v1/admin/wms/stock/thresholds/:warehouseId/:variantId` | yes | Ready |  | Thresholds of one SKU at a warehouse |
| PUT | `/v1/admin/wms/stock/thresholds/:warehouseId/:variantId` | yes | Ready |  | Set thresholds (min, safety, target) |
| PUT | `/v1/admin/wms/stock/thresholds/bulk` | yes | Ready |  | Set thresholds for many SKUs |
| GET | `/v1/admin/wms/stock/units/:qrCode` | yes | Ready |  | View one unit (QR) |
| GET | `/v1/admin/wms/vendors` | yes | Ready |  | Vendors |
| POST | `/v1/admin/wms/vendors` | no | Admin-only (stays) |  | Add vendor |
| GET | `/v1/admin/wms/vendors/:id` | yes | Ready |  | Vendor detail (+ supplied SKUs) |
| PATCH | `/v1/admin/wms/vendors/:id` | no | Admin-only (stays) |  | Edit vendor |
| PUT | `/v1/admin/wms/vendors/:id/variants` | no | Admin-only (stays) |  | Set supplied SKUs (ownership, lead time, MOQ, preferred, unit QR) |

## warehouse / storage (13)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/warehouses/:id/bins` | scoped | Ready |  | Bins table |
| DELETE | `/v1/admin/warehouses/:id/bins/:binId` | scoped | Ready |  | Delete bin |
| PATCH | `/v1/admin/warehouses/:id/bins/:binId` | scoped | Ready |  | Edit bin |
| GET | `/v1/admin/warehouses/:id/racks` | scoped | Ready |  | Racks table |
| DELETE | `/v1/admin/warehouses/:id/racks/:rackId` | scoped | Ready |  | Delete rack |
| PATCH | `/v1/admin/warehouses/:id/racks/:rackId` | scoped | Ready |  | Edit rack |
| POST | `/v1/admin/warehouses/:id/racks/:rackId/bins` | scoped | Ready |  | Add bins |
| GET | `/v1/admin/warehouses/:id/storage/layout` | scoped | Ready |  | Storage layout grid (W2.05) |
| GET | `/v1/admin/warehouses/:id/zones` | scoped | Ready |  | Zones table |
| POST | `/v1/admin/warehouses/:id/zones` | scoped | Ready |  | Add zone |
| DELETE | `/v1/admin/warehouses/:id/zones/:zoneId` | scoped | Ready |  | Delete zone |
| PATCH | `/v1/admin/warehouses/:id/zones/:zoneId` | scoped | Ready |  | Edit zone |
| POST | `/v1/admin/warehouses/:id/zones/:zoneId/racks` | scoped | Ready |  | Add rack |

## warehouse / storage-rules (5)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/warehouses/:id/storage-rules` | scoped | Ready |  | Storage compatibility rules (W2.08) |
| POST | `/v1/admin/warehouses/:id/storage-rules` | scoped | Ready |  | Add rule |
| DELETE | `/v1/admin/warehouses/:id/storage-rules/:ruleId` | scoped | Ready |  | Delete rule |
| PATCH | `/v1/admin/warehouses/:id/storage-rules/:ruleId` | scoped | Ready |  | Edit rule |
| GET | `/v1/admin/warehouses/:id/storage-rules/summary` | scoped | Ready |  | Rule KPIs |

## warehouse / team (8)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/warehouses/:id/team` | scoped | Ready |  | Warehouse team (W2.06) |
| POST | `/v1/admin/warehouses/:id/team` | scoped | Ready |  | Add employee (invite) |
| DELETE | `/v1/admin/warehouses/:id/team/:userId` | scoped | Ready |  | Remove employee |
| PATCH | `/v1/admin/warehouses/:id/team/:userId` | scoped | Ready |  | Edit employee |
| GET | `/v1/admin/warehouses/:id/team/:userId/documents` | scoped | Ready |  | A member's documents |
| PUT | `/v1/admin/warehouses/:id/team/:userId/documents` | scoped | Ready |  | Attach a document |
| POST | `/v1/admin/warehouses/:id/team/:userId/resend-invite` | scoped | Ready |  | Resend invitation |
| GET | `/v1/admin/warehouses/team/roles` | scoped | Ready |  | Role templates + module access (read-only) |

## warehouse / transfers (29)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| POST | `/v1/admin/wms/stock/replenishment/run` | yes | Ready |  | W21.08 Run the replenishment engine now |
| GET | `/v1/admin/wms/stock/replenishment/suggestions` | yes | Ready |  | W21.08 Replenishment suggestions |
| POST | `/v1/admin/wms/stock/replenishment/suggestions/:id/approve` | yes | Ready |  | W21.08 Approve a suggestion |
| POST | `/v1/admin/wms/stock/replenishment/suggestions/:id/dismiss` | yes | Ready |  | W21.08 Dismiss a suggestion |
| POST | `/v1/admin/wms/stock/replenishment/suggestions/:id/flag` | yes | Ready |  | W21.08 Flag a suggestion |
| GET | `/v1/admin/wms/stock/transfer-claims` | yes | Ready |  | W12.10 Transfer claims |
| POST | `/v1/admin/wms/stock/transfer-claims` | yes | Ready |  | W12.10 Raise a transfer claim |
| GET | `/v1/admin/wms/stock/transfer-claims/:id` | yes | Ready |  | W12.10 Transfer claim detail |
| POST | `/v1/admin/wms/stock/transfer-claims/:id/approve` | no | Admin-only (stays) |  | Approve a transfer claim (moves stock) |
| POST | `/v1/admin/wms/stock/transfer-claims/:id/cancel` | yes | Ready |  | Cancel a draft transfer claim |
| POST | `/v1/admin/wms/stock/transfer-claims/:id/reject` | no | Admin-only (stays) |  | Reject a transfer claim |
| POST | `/v1/admin/wms/stock/transfer-claims/:id/submit` | yes | Ready |  | Submit a transfer claim |
| GET | `/v1/admin/wms/stock/transfer-lanes` | yes | Ready |  | W12.09 Lane rules |
| POST | `/v1/admin/wms/stock/transfer-lanes` | yes | Ready |  | W12.09 Add a lane rule |
| DELETE | `/v1/admin/wms/stock/transfer-lanes/:id` | yes | Ready |  | W12.09 Delete a lane rule |
| PATCH | `/v1/admin/wms/stock/transfer-lanes/:id` | yes | Ready |  | W12.09 Change a lane rule |
| POST | `/v1/admin/wms/stock/transfers/:id/cancel` | yes | Ready |  | Cancel a transfer before departure |
| POST | `/v1/admin/wms/stock/transfers/:id/complete` | yes | Ready |  | W12.07 Complete a transfer |
| GET | `/v1/admin/wms/stock/transfers/:id/documents` | yes | Ready |  | W12.08 Transfer documents |
| POST | `/v1/admin/wms/stock/transfers/:id/documents` | yes | Ready |  | W12.08 Issue challan / stock-transfer invoice |
| POST | `/v1/admin/wms/stock/transfers/:id/documents/:docId/cancel` | yes | Ready |  | Cancel a transfer document |
| POST | `/v1/admin/wms/stock/transfers/:id/documents/:docId/eway` | yes | Ready |  | Record the e-way bill number |
| GET | `/v1/admin/wms/stock/transfers/:id/documents/:docId/pdf` | yes | Ready |  | W12.08 Document PDF |
| POST | `/v1/admin/wms/stock/transfers/:id/scan-out` | yes | Ready |  | W12.04 Confirm scan-out |
| POST | `/v1/admin/wms/stock/transfers/:id/scan/in` | yes | Ready |  | W12.06 Scan in (destination) |
| POST | `/v1/admin/wms/stock/transfers/:id/scan/out` | yes | Ready |  | W12.04 Scan out (source) |
| GET | `/v1/admin/wms/stock/transfers/:id/timeline` | yes | Ready |  | W12.05 Transfer timeline |
| GET | `/v1/admin/wms/stock/transfers/kpis` | yes | Needs change | C47 | W12.01 Transfer KPIs |
| GET | `/v1/admin/wms/stock/transfers/preview` | yes | Ready |  | W12.02 Transfer preview (stock both ends) |

## warehouse / valuation (8)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/wms/receiving/:id/charges` | yes | Not on new Figma |  | Landed charges of a receiving |
| POST | `/v1/admin/wms/receiving/:id/charges` | yes | Not on new Figma |  | Add a landed charge |
| GET | `/v1/admin/wms/valuation/periods` | yes | Not on new Figma |  | Valued months |
| GET | `/v1/admin/wms/valuation/periods/:period` | yes | Not on new Figma |  | Month valuation summary |
| POST | `/v1/admin/wms/valuation/periods/:period/lock` | no | Not on new Figma |  | Lock a month |
| POST | `/v1/admin/wms/valuation/periods/:period/review` | no | Not on new Figma |  | Mark a month reviewed |
| POST | `/v1/admin/wms/valuation/runs` | no | Not on new Figma |  | Value a month (re-run until locked) |
| GET | `/v1/admin/wms/valuation/snapshots` | yes | Not on new Figma |  | Valuation per SKU |

## warehouse / warehouses (12)

| Method | Path | Panel | Class | Ref | Summary |
|---|---|---|---|---|---|
| GET | `/v1/admin/warehouses` | scoped | Ready |  | All warehouses (W2.01 table) |
| POST | `/v1/admin/warehouses` | scoped | Needs change | C52 | Add warehouse (W2.02 step 1) |
| DELETE | `/v1/admin/warehouses/:id` | scoped | Ready |  | Discard a draft |
| GET | `/v1/admin/warehouses/:id` | scoped | Ready |  | Warehouse details (W2.03 header, W2.02 review) |
| PATCH | `/v1/admin/warehouses/:id` | scoped | Needs change | C52 | Edit warehouse |
| POST | `/v1/admin/warehouses/:id/activate` | scoped | Ready |  | Activate (W2.02 step 5) |
| POST | `/v1/admin/warehouses/:id/deactivate` | scoped | Ready |  | Deactivate |
| POST | `/v1/admin/warehouses/:id/limit` | scoped | Ready |  | Limit |
| POST | `/v1/admin/warehouses/:id/reactivate` | scoped | Ready |  | Reactivate |
| GET | `/v1/admin/warehouses/code-availability` | scoped | Ready |  | Is a warehouse code free? |
| GET | `/v1/admin/warehouses/export.csv` | scoped | Ready |  | Export (CSV) |
| GET | `/v1/admin/warehouses/summary` | scoped | Ready |  | KPI cards (W2.01) |

## auth / account (21)

| Method | Path | Class | Ref |
|---|---|---|---|
| GET | `/v1/auth/admin/audit-logs` | Ready |  |
| POST | `/v1/auth/auth/admin/login` | Ready |  |
| DELETE | `/v1/auth/auth/admin/session` | Ready |  |
| POST | `/v1/auth/auth/admin/session` | Ready |  |
| POST | `/v1/auth/auth/admin/session/mfa` | Ready |  |
| POST | `/v1/auth/auth/admin/session/refresh` | Ready |  |
| POST | `/v1/auth/auth/invitations/accept` | Ready |  |
| POST | `/v1/auth/auth/logout` | Ready |  |
| POST | `/v1/auth/auth/logout-all` | Ready |  |
| POST | `/v1/auth/auth/password/change` | Ready |  |
| POST | `/v1/auth/auth/password/forgot` | Ready |  |
| POST | `/v1/auth/auth/password/reset` | Ready |  |
| GET | `/v1/auth/me` | Needs change | C54 |
| PATCH | `/v1/auth/me` | Needs change | C54 |
| DELETE | `/v1/auth/me/mfa/totp` | Ready |  |
| POST | `/v1/auth/me/mfa/totp/confirm` | Ready |  |
| POST | `/v1/auth/me/mfa/totp/enroll` | Ready |  |
| POST | `/v1/auth/me/phone/otp` | Ready |  |
| POST | `/v1/auth/me/phone/verify` | Ready |  |
| GET | `/v1/auth/me/sessions` | Ready |  |
| DELETE | `/v1/auth/me/sessions/:id` | Ready |  |

## notification / user (12)

| Method | Path | Class | Ref |
|---|---|---|---|
| GET | `/v1/notifications` | Ready |  |
| GET | `/v1/notifications/:id` | Ready |  |
| POST | `/v1/notifications/:id/acknowledge` | Ready |  |
| POST | `/v1/notifications/:id/read` | Ready |  |
| GET | `/v1/notifications/devices` | Ready |  |
| POST | `/v1/notifications/devices` | Ready |  |
| DELETE | `/v1/notifications/devices/:id` | Ready |  |
| GET | `/v1/notifications/preferences` | Needs change | C55 |
| PUT | `/v1/notifications/preferences` | Needs change | C55 |
| POST | `/v1/notifications/read-all` | Ready |  |
| GET | `/v1/notifications/stream` | Ready |  |
| GET | `/v1/notifications/unread-count` | Ready |  |

## Totals

| Class | Routes |
|---|---|
| Ready | 778 |
| Needs change | 88 |
| Not on new Figma | 132 |
| Admin-only (stays) | 26 |
| Needs panel read | 12 |
| **Total** | **1036** |
