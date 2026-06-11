# AI-Driven Pre-Sales Automation Platform
### ELV Quotation Engine — Workflow Prototype

> **Prototype status:** This repository contains a fully interactive demo of the quotation workflow — catalog management, BOQ parsing, AI-assisted part-number mapping, pricing engine, scope validation, engineer review, and SAR/VAT Excel export. The production build targets FastAPI + Supabase + Claude Sonnet API + openpyxl.

---

## What This Is

A pre-sales automation platform for ELV (Extra-Low Voltage) contractors operating in Saudi Arabia. It turns a raw client BOQ Excel file into a formatted, structured quotation workbook — with AI-assisted catalog matching, per-vendor pricing rules, scope validation findings, and engineer review at every step before anything goes to the client.

**Live demo app:** React 19 + Vite, runs fully in the browser.
**Source code:** [`demo_AI-Driven Pre-sales Automation Platform`](../demo_AI-Driven%20Pre-sales%20Automation%20Platform/)

---

## 7-Step Workflow

```
1. BOQ Upload         →  Engineer uploads client BOQ (.xlsx) + spec PDF
2. Document Parsing   →  Line items extracted: description, quantity, unit, discipline
3. AI Catalog Match   →  Each row matched to part-number catalog via Claude Sonnet or keyword scoring
4. Pricing Engine     →  costPrice = listPrice × multiplier × exchangeRate
                         sellPrice = costPrice ÷ (1 − margin)
                         totalIncVAT = sellTotal × 1.15  (Saudi VAT 15%)
5. Scope Validation   →  Automated findings: quantity anomalies, NVR capacity, compliance gaps
6. Engineer Review    →  Override any mapped item, adjust qty/margin inline, mark findings reviewed
7. Excel Export       →  3-sheet workbook: Cover Page · Material BOQ · Internal Analysis
```

---

## Repository Structure

```
AI-Driven-Pre-sales-Automation-Platform/
│
├── screenshots/                     ← 15 workflow screenshots (full pipeline)
│   ├── 01-login-quotation-platform.png
│   ├── 02-dashboard-overview.png
│   ├── 03-product-catalog-management.png
│   ├── 04-catalog-import-pricing-rules.png
│   ├── 05a-new-quotation-step1.png
│   ├── 05b-commercial-parameters.png
│   ├── 05-new-quotation-upload.png
│   ├── 06-processing-pipeline.png
│   ├── 07-boq-review-ai-mapping.png
│   ├── 08-engineer-override-item-review.png
│   ├── 09-quotation-validation-flags.png
│   ├── 10-pricing-analysis-sar-vat.png
│   ├── 11-excel-export-ready.png
│   ├── 12-generated-excel-workbook.png
│   └── 13-arabic-rtl-interface.png
│
├── samples/                         ← Sample input files (BOQ + spec + expected output)
│   ├── sample_cctv_boq.xlsx             CCTV system BOQ — 7 line items
│   ├── sample_access_control_boq.xlsx   Access control BOQ — 8 line items
│   ├── sample_fire_alarm_boq.xlsx       Fire alarm BOQ — 9 line items
│   ├── sample_elv_specification.pdf     Spec document (standards, NDAA, EN54)
│   └── expected_output_quotation_sample.xlsx  Reference output workbook
│
├── catalog-data/                    ← Catalog and pricing system data
│   ├── part_number_catalog.xlsx         45+ ELV products (part number, brand, discipline, list price, currency)
│   ├── vendor_pricing_parameters.xlsx   Pricing rules per vendor/discipline (multiplier, exchange rate, margin, VAT)
│   └── quotation_output_schema_example.xlsx  Generated quotation schema (Cover Page, Material BOQ, Analysis)
│
├── excel-output/                    ← Generated quotation workbooks
│   ├── Quotation_RUH-ELV-2026-014_Riyadh-Business-Tower_Rev1_SAR.xlsx  App-generated
│   └── Quotation_RUH-ELV-2026-014_Riyadh-Business-Tower_Rev0_SAR.xlsx  Script-generated
│
├── README.md                        ← This file
├── README-portfolio-note.html       ← Full technical documentation (open in browser / print to PDF)
└── bid-proposal.md                  ← Bid message, evidence index, video script
```

---

## Screenshots

| # | File | What It Shows |
|---|---|---|
| 01 | `01-login-quotation-platform.png` | Login page — Qutoor ELV branding, Arabic/English switcher |
| 02 | `02-dashboard-overview.png` | Dashboard — 7 Saudi projects, SAR 1.49M pipeline, status badges |
| 03 | `03-product-catalog-management.png` | Product catalog — part numbers, brands, disciplines, list prices |
| 04 | `04-catalog-import-pricing-rules.png` | Pricing rules — multiplier, exchange rate, margin %, VAT 15%, SAR |
| 05a | `05a-new-quotation-step1.png` | New quotation step 1 — client, discipline, city, vendor |
| 05b | `05b-commercial-parameters.png` | Step 2 — SAR, USD→SAR exchange rate, margin %, VAT fixed 15% |
| 05 | `05-new-quotation-upload.png` | Step 3 — BOQ file attached and ready |
| 06 | `06-processing-pipeline.png` | Processing pipeline — 7 steps running in sequence |
| 07 | `07-boq-review-ai-mapping.png` | BOQ review — 7 rows, SAR 65,062 excl. VAT, AI-matched part numbers |
| 08 | `08-engineer-override-item-review.png` | Item detail drawer — mapping reason, pricing, Override Match button |
| 09 | `09-quotation-validation-flags.png` | Scope validation — 3 findings (high/medium severity) |
| 10 | `10-pricing-analysis-sar-vat.png` | Pricing analysis — SAR totals, VAT 15%, gross margin |
| 11 | `11-excel-export-ready.png` | Export — checklist complete, filename preview, generate button |
| 12 | `12-generated-excel-workbook.png` | Post-generation — Excel download triggered |
| 13 | `13-arabic-rtl-interface.png` | Arabic RTL — full right-to-left layout, translated labels |

---

## Catalog Data Format

### `part_number_catalog.xlsx` — Required columns

| Column | Description | Example |
|---|---|---|
| `part_number` | Vendor part number | `DS-2CD2143G2-IU` |
| `product_name` | Full product description | `4MP AcuSense Fixed Dome Network Camera` |
| `discipline` | ELV system type | `CCTV` |
| `brand` | Vendor/manufacturer | `Hikvision` |
| `category` | Product category | `IP Camera` |
| `unit` | Unit of measure | `No.` |
| `list_price` | Vendor list price (USD) | `89.99` |
| `currency` | Price currency | `USD` |

### `vendor_pricing_parameters.xlsx` — Required columns

| Column | Description | Example |
|---|---|---|
| `vendor` | Vendor name | `Hikvision` |
| `discipline` | ELV discipline | `CCTV` |
| `list_price_multiplier` | Cost factor (list × mult = cost) | `0.62` |
| `exchange_rate` | USD→SAR conversion | `3.75` |
| `default_margin` | Default sell margin % | `22` |
| `min_margin` | Minimum acceptable margin % | `12` |
| `vat_rate` | VAT rate % (Saudi = 15) | `15` |
| `currency` | Output currency | `SAR` |

---

## Pricing Formula

```
costPrice  = listPrice (USD) × listPriceMultiplier × exchangeRate (USD→SAR)
sellPrice  = costPrice ÷ (1 − marginDecimal)
totalSell  = sellPrice × quantity
vatAmount  = totalSell × 0.15
totalIncVAT = totalSell × 1.15
```

---

## Technology Stack

**Frontend (prototype)**
- React 19 + Vite · Tailwind CSS · Dexie.js (IndexedDB) · ExcelJS · react-i18next · XLSX.js

**Production stack (planned)**
- FastAPI (Python) · Supabase (PostgreSQL + Auth + Storage) · Claude Sonnet API (Anthropic SDK) · openpyxl · pdfplumber · Railway / Vercel

**AI Layer**
- Claude Sonnet structured output — BOQ description → catalog part number with confidence score and reasoning
- Offline fallback: deterministic keyword-scoring engine (always works, no API key required)

---

## Supported ELV Disciplines

`CCTV` · `Access Control` · `Fire Alarm` · `Structured Cabling` · `Public Address` · `Intercom` · `SMATV` · `Gate Barrier` · `Intrusion Alarm` · `AV System` · `Nurse Call` · `Master Clock` · `Lighting Control` · `BMS Interface` · `Parking Guidance`

---

## Saudi Context

- **Currency:** SAR primary output · USD catalog prices converted at configurable exchange rate
- **VAT:** 15% Saudi standard rate, mandatory line on all quotation sheets
- **Language:** Arabic / English with full RTL layout support
- **Standards:** NDAA Section 889, ONVIF, EN 54, NFPA 72, EN 60839, EN 60849, TIA-568C

---

*Built as a Phase 1 workflow prototype. Production deployment targets FastAPI + Supabase + Claude Sonnet API.*
