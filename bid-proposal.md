# Bid Proposal — AI-Powered ELV Quotation Engine

---

You need a system that takes a client BOQ Excel, matches each line to your part-number catalog, applies vendor pricing rules (multiplier, exchange rate, margin, SAR, VAT 15%), lets the engineer review and override every mapped item, validates scope completeness, and generates a formatted quotation workbook. I built a working prototype of that exact workflow — you can review the full evidence before deciding.

## What the Prototype Covers

**Catalog management** — Product table with part numbers, brands, disciplines, list prices, active/inactive status. Import/export via Excel. Vendor pricing rules: list price multiplier, USD→SAR exchange rate (default 3.75), margin %, minimum margin %, VAT 15%, output currency SAR. Full CRUD for products, vendors, and pricing rules. Backed by IndexedDB (Dexie.js) in the prototype — replaceable with Supabase PostgreSQL in production.

**BOQ upload and parsing** — Engineer creates a project (client name, city, discipline, preferred vendor), uploads the BOQ xlsx and optional spec PDF, and starts processing. The pipeline runs visibly: File Intake → BOQ Extraction → Spec Extraction → Catalog Matching → Pricing Calculation → Scope Validation → Workbook Preparation.

**AI catalog matching** — Each BOQ row is matched against the catalog using Claude Sonnet structured output (live, via OpenRouter) or a deterministic keyword-scoring engine (offline fallback). Each match returns a matched part number, product name, brand, confidence score (0–100%), and a plain-language mapping reason. Low-confidence rows are flagged amber in the review table.

**Pricing engine** — `costPrice = listPrice × multiplier × exchangeRate`. `sellPrice = costPrice ÷ (1 − margin)`. `totalIncVAT = sellTotal × 1.15`. All parameters are configurable per vendor and discipline through the pricing rules table — not hardcoded. Inline editing of quantity, multiplier, and margin per row directly in the BOQ table.

**Scope validation** — Automated findings for quantity anomalies, NVR channel capacity mismatches, missing accessories, and NDAA/EN54 compliance gaps. Engineers mark findings reviewed before export.

**Engineer review and override** — Pre-sales engineer reviews the full mapped table, opens any row's detail drawer (mapping reason, pricing formula, suggested alternatives), and overrides the matched part number from a live catalog search. The system never blocks the engineer.

**Excel export** — 3-sheet workbook:
- **Cover Page** — project details, financial summary, Total Excl. VAT / VAT 15% / Total Incl. VAT
- **Material BOQ** — formatted line items with part numbers, brands, SAR unit prices, totals, VAT rows
- **Internal Analysis** — cost vs sell, confidence scores, margin per item, validation notes (confidential)

**Arabic/English RTL** — Full Arabic interface using react-i18next. All UI translated. RTL layout switches on toggle and persists in localStorage.

## Production Stack

FastAPI (Python) backend. Supabase for PostgreSQL catalog + project storage, Auth (JWT + RLS), and file storage. Claude Sonnet API (Anthropic SDK) for BOQ-to-catalog mapping with structured JSON output and confidence scoring. openpyxl for server-side Excel generation. The prototype already defines the database schema, API contract, and Excel output format — production migration is a direct port.

## Evidence

15 screenshots covering every workflow step, the generated Excel workbook (real output from the prototype), a technical README with full stack details, and a 90-second video script. The prototype is not the final system, but it shows every feature described above working end-to-end.

If the approach matches your requirements, let's align on your catalog format (column names, discipline structure, pricing rule layout) and I will send a fixed-price Phase 1 breakdown.

---

## Evidence Package Contents

### Screenshots — `/screenshots/` (15 files)

| File | Content |
|---|---|
| `01-login-quotation-platform.png` | Branded login, Qutoor ELV, Arabic/English switcher |
| `02-dashboard-overview.png` | 7 Saudi projects, SAR 1.49M pipeline, status badges |
| `03-product-catalog-management.png` | Part numbers, brands, disciplines, list prices, active/inactive |
| `04-catalog-import-pricing-rules.png` | Hikvision CCTV: mult 0.620, rate 3.75, margin 22%, VAT 15%, SAR |
| `05a-new-quotation-step1.png` | Client: Riyadh Business Tower, CCTV, Hikvision, Riyadh |
| `05b-commercial-parameters.png` | SAR, USD→SAR 3.75, margin 22%, VAT 15% fixed |
| `05-new-quotation-upload.png` | BOQ file attached: sample_cctv_boq.xlsx 17.4 KB, File ready |
| `06-processing-pipeline.png` | Live 7-step pipeline with step-by-step status |
| `07-boq-review-ai-mapping.png` | 7 BOQ rows, SAR 65,062 excl. VAT, part numbers, confidence scores |
| `08-engineer-override-item-review.png` | Item drawer: mapping reason, pricing breakdown, Override Match |
| `09-quotation-validation-flags.png` | 3 findings: 108 cameras vs 64-ch NVR (high severity), compliance gap |
| `10-pricing-analysis-sar-vat.png` | SAR totals, VAT 15%, gross margin, cost vs sell |
| `11-excel-export-ready.png` | Export checklist complete, filename preview, Generate button |
| `12-generated-excel-workbook.png` | Post-generation state after Excel download triggered |
| `13-arabic-rtl-interface.png` | Full Arabic RTL — pricing page right-to-left |

### Excel Output — `/excel-output/`
- `Quotation_RUH-ELV-2026-014_Riyadh-Business-Tower_Rev1_SAR.xlsx` — App-generated. 3 sheets: Cover Page, Material BOQ, Internal Analysis
- `Quotation_RUH-ELV-2026-014_Riyadh-Business-Tower_Rev0_SAR.xlsx` — Script-generated with 12 CCTV line items, full SAR/VAT formatting

### Technical README
`README-portfolio-note.html` — Open in browser or print to PDF. Workflow steps, tech stack, screenshot index, Saudi context, Excel format.

---

## Video Script (90 seconds — record separately)

**0–10s — Dashboard**
Show 7 Saudi projects, SAR 1.49M pipeline, status badges.
*"Prototype of an ELV quotation automation workflow for pre-sales engineering teams."*

**10–25s — Catalog + Pricing Rules**
Catalog → Products (part numbers, brands, prices). Click Pricing Rules.
Show Hikvision/CCTV: multiplier 0.620, exchange rate 3.75, margin 22%, VAT 15%, SAR.
*"The system uses an internal catalog and vendor pricing rules as the source of truth."*

**25–40s — New Quotation**
Fill: Riyadh Business Tower, CCTV, Riyadh, Hikvision, SAR. Upload BOQ file.
*"Engineers upload the client BOQ through the normal intake workflow."*

**40–55s — Processing Pipeline**
Start Processing — show steps running: File Intake → BOQ Extraction → Catalog Matching → Pricing → Validation.
*"Items are extracted, matched to catalog products, and priced automatically."*

**55–70s — BOQ Review**
Show BOQ table: SAR 65,062, 7 rows, part numbers, confidence scores.
Click a row → drawer opens → mapping reason, pricing formula, Override Match button.
*"AI mapping reviewed and controlled by the engineer before anything is sent to the client."*

**70–80s — Validation**
Scope Validation: 3 findings — quantity anomaly, NVR capacity, compliance risk. Mark one reviewed.
*"Validation catches scope gaps and compliance risks before submission."*

**80–90s — Pricing + Export**
Pricing: SAR totals, VAT 15%, gross margin. Export → click Generate → file downloads.
*"The final output is a structured SAR quotation workbook ready for commercial review."*
