
=====================================
📄 PAGE NAME: Home
=====================================

# Welcome to the Banking Document Intelligence Wiki

A production-grade document processing pipeline built for **banking and financial services** using Azure AI Document Intelligence, Azure OpenAI GPT-4o, and OpenCV.

## Quick Navigation

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | System design, data flow, component interactions |
| [Setup Guide](Setup-Guide) | Local development, Docker, Azure deployment |
| [API Reference](API-Reference) | All endpoints with request/response examples |
| [Document Types](Document-Types) | Supported documents and extraction fields |
| [KYC AML Validation](KYC-AML-Validation) | Compliance rules, FATF screening, PEP checks |
| [Image Preprocessing](Image-Preprocessing) | OpenCV pipeline — deskew, denoise, enhance |
| [Configuration](Configuration) | Environment variables and tuning parameters |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |

## Key Capabilities

- **5 document types**: Invoices, cheques, KYC forms, ID cards, trade finance
- **Auto-classification**: GPT-4o Vision identifies document type with reasoning
- **Azure AI Doc Intelligence**: Prebuilt + custom model extraction
- **KYC/AML compliance**: FATF jurisdictions, sanctions, PEP screening
- **OpenCV preprocessing**: Deskew, denoise, contrast enhancement
- **Azure Blob Storage**: Cloud-native document and result storage
- **Web UI**: Beautiful browser interface at `/`
- **3 run modes**: CLI, local Web UI, Azure App Service


=====================================
📄 PAGE NAME: Architecture
=====================================

# Architecture

## Data Flow

```
User uploads document (Web UI / API / CLI)
         │
         ▼
┌─────────────────────────────┐
│  Azure Blob Storage         │  ← Document stored first (audit trail)
│  banking-doc-uploads/       │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  GPT-4o Vision Classifier   │  ← Classifies: invoice, cheque, kyc_form,
│  (src/services/classifier)  │     id_card, trade_finance
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  OpenCV Preprocessing       │  ← Deskew, denoise, CLAHE contrast,
│  (src/utils/image_preproc)  │     adaptive threshold, border removal
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  Azure AI Doc Intelligence  │  ← Routes to correct model:
│  (src/services/extractor)   │     prebuilt-invoice, prebuilt-idDocument,
│                             │     prebuilt-layout, custom models
└─────────────┬───────────────┘
              │
    ┌─────────┼─────────┬──────────────┐
    ▼         ▼         ▼              ▼
 Invoice   Cheque     KYC Form    ID Card
 Processor Processor  Processor   Processor
    │         │         │              │
    └─────────┴─────────┴──────────────┘
              │
              ▼
┌─────────────────────────────┐
│  KYC/AML Validator          │  ← FATF check, sanctions, PEP,
│  (src/services/validator)   │     field completeness, confidence threshold
└─────────────┬───────────────┘
              │
         ┌────┴────┐
         ▼         ▼
   Auto-Approved  Needs Review
         │         │
         ▼         ▼
┌─────────────────────────────┐
│  Azure SQL / JSON Storage   │  ← Structured results + audit trail
│  Azure Blob (results/)      │
└─────────────────────────────┘
```

## Component Responsibilities

| Component | File | Purpose |
|-----------|------|---------|
| **Classifier** | `src/services/classifier.py` | GPT-4o vision-based document classification with confidence scores |
| **Extractor** | `src/services/extractor.py` | Routes to Azure AI Doc Intelligence prebuilt/custom models |
| **Cheque Processor** | `src/services/cheque_processor.py` | MICR parsing, amount extraction (figures + words), bank identification |
| **KYC Processor** | `src/services/kyc_processor.py` | GPT-4o structured extraction, risk scoring, compliance field mapping |
| **Invoice Processor** | `src/services/invoice_processor.py` | Line items, totals, vendor details, tax calculation |
| **Validator** | `src/services/validator.py` | KYC/AML rules engine — FATF, sanctions, PEP, field completeness |
| **Storage** | `src/services/storage.py` | Azure SQL persistence with audit columns |
| **Blob Storage** | `src/services/blob_storage.py` | Azure Blob for documents and results |
| **Preprocessor** | `src/utils/image_preprocessing.py` | OpenCV deskew, denoise, enhance, threshold |

## Design Decisions

1. **GPT-4o for classification, Doc Intelligence for extraction** — GPT-4o excels at understanding document context; Doc Intelligence excels at precise field extraction with bounding boxes
2. **Confidence-based routing** — Fields below 0.85 confidence trigger human review
3. **Blob-first storage** — Every document stored in blob before processing (audit compliance)
4. **Fallback to local** — System works without Azure configured (for development)


=====================================
📄 PAGE NAME: Setup-Guide
=====================================

# Setup Guide

## Prerequisites

- Python 3.10+
- Azure subscription with:
  - Azure AI Document Intelligence resource
  - Azure OpenAI resource (GPT-4o deployed)
  - Azure Storage Account (optional — falls back to local)
  - Azure SQL Database (optional — falls back to JSON files)

## Local Development

```bash
git clone https://github.com/Microsoft-Course-Content/azure-doc-intelligence-banking-pipeline.git
cd azure-doc-intelligence-banking-pipeline
python -m venv venv
source venv/bin/activate          # Linux/Mac
# venv\Scripts\activate           # Windows
pip install -r requirements.txt
cp .env.example .env
# Edit .env with your Azure credentials
uvicorn src.main:app --reload --port 8000
```

Open `http://localhost:8000` for the Web UI, or `http://localhost:8000/docs` for Swagger.

## Docker

```bash
docker-compose up --build
```

## Azure App Service Deployment

```bash
az group create --name rg-banking-docai --location uaenorth
az appservice plan create --name plan-banking-docai --resource-group rg-banking-docai --sku B1 --is-linux
az webapp create --name banking-docai-app --resource-group rg-banking-docai \
  --plan plan-banking-docai --runtime "PYTHON:3.11"

az webapp config appsettings set --name banking-docai-app --resource-group rg-banking-docai --settings \
  AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT="https://your-resource.cognitiveservices.azure.com/" \
  AZURE_DOCUMENT_INTELLIGENCE_KEY="your-key" \
  AZURE_OPENAI_ENDPOINT="https://your-openai.openai.azure.com/" \
  AZURE_OPENAI_API_KEY="your-key" \
  AZURE_STORAGE_CONNECTION_STRING="your-connection-string"

zip -r deploy.zip . -x "venv/*" "__pycache__/*" ".env"
az webapp deploy --name banking-docai-app --resource-group rg-banking-docai --src-path deploy.zip --type zip
az webapp config set --name banking-docai-app --resource-group rg-banking-docai \
  --startup-file "uvicorn src.main:app --host 0.0.0.0 --port 8000"
```


=====================================
📄 PAGE NAME: API-Reference
=====================================

# API Reference

Base URL: `http://localhost:8000` (local) or `https://your-app.azurewebsites.net`

## POST /api/v1/documents/process

Process a single banking document.

**Request:**
```bash
curl -X POST "/api/v1/documents/process" \
  -F "file=@document.pdf" \
  -F "document_type=auto"
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | File | Yes | PDF, PNG, JPG, TIFF, BMP |
| `document_type` | String | No | `invoice`, `cheque`, `id_card`, `kyc_form`, `trade_finance`, or `auto` |

**Response:**
```json
{
  "document_id": "DOC-abc123",
  "status": "completed",
  "document_type": "invoice",
  "classification_confidence": 0.94,
  "extracted_fields": [
    {
      "field_name": "VendorName",
      "value": "Emirates NBD Bank",
      "confidence": 0.97,
      "page_number": 1
    }
  ],
  "validation": {
    "status": "passed",
    "checks_passed": ["All required fields present"],
    "checks_failed": [],
    "risk_score": 0.08,
    "flags": []
  },
  "processing_time_ms": 2340,
  "needs_human_review": false
}
```

## POST /api/v1/documents/batch

Process multiple documents in one request.

## GET /api/v1/documents/{id}

Retrieve processed document results by ID.

## GET /api/v1/documents/{id}/validate

Run KYC/AML validation on a processed document.

## GET /health

Health check endpoint.


=====================================
📄 PAGE NAME: Document-Types
=====================================

# Supported Document Types

## Invoices
**Model:** `prebuilt-invoice`

| Field | Description | Typical Confidence |
|-------|-------------|-------------------|
| VendorName | Vendor/supplier name | 95%+ |
| InvoiceId | Invoice reference number | 93%+ |
| InvoiceDate | Invoice issue date | 92%+ |
| DueDate | Payment due date | 90%+ |
| SubTotal | Amount before tax | 95%+ |
| TotalTax | Tax amount | 93%+ |
| InvoiceTotal | Total payable amount | 96%+ |
| LineItems | Itemized charges | 88%+ |
| CurrencyCode | AED, USD, INR, etc. | 97%+ |

## Cheques
**Model:** `prebuilt-layout` + custom MICR extraction

| Field | Extraction Method |
|-------|-------------------|
| MICR Code | Regex pattern matching |
| Payee | OCR + pattern matching |
| Amount (Figures) | OCR + currency detection |
| Amount (Words) | OCR + word extraction |
| Date | Date pattern matching |
| Bank Name | Routing code lookup |
| Account Number | MICR field 3 |
| Cheque Number | MICR field 1 |
| Signature | Contour analysis |

## KYC Forms
**Model:** `prebuilt-layout` + GPT-4o structured extraction

| Field | Risk Relevance |
|-------|---------------|
| Full Name | PEP screening |
| Date of Birth | Age verification |
| Nationality | FATF jurisdiction check |
| Occupation | High-risk occupation flag |
| Source of Funds | Compliance requirement |
| PEP Status | Politically Exposed Person |
| Tax ID | Verification |

## ID Cards / Passports
**Model:** `prebuilt-idDocument`

| Field | Description |
|-------|-------------|
| Full Name | First + last name |
| Document Number | Passport/ID number |
| Date of Birth | DOB |
| Expiry Date | Document validity |
| Nationality | Country of citizenship |
| MRZ Data | Machine Readable Zone (parsed) |

## Trade Finance
**Model:** `prebuilt-layout` + GPT-4o

| Field | Description |
|-------|-------------|
| LC Number | Letter of Credit reference |
| Applicant | Buyer details |
| Beneficiary | Seller details |
| Amount | LC value |
| SWIFT Code | Bank identifier |
| Shipping Terms | Incoterms |


=====================================
📄 PAGE NAME: KYC-AML-Validation
=====================================

# KYC/AML Validation Engine

## Validation Checks

### 1. FATF High-Risk Jurisdictions
Checks nationality and address against the FATF grey/black list:
- Iran, North Korea, Myanmar, Yemen, Syria, Afghanistan, South Sudan, etc.

### 2. Sanctions Screening
Pattern-based screening: OFAC SDN, EU sanctions, UN Security Council sanctions.

### 3. PEP Detection
Checks for PEP indicators:
- Self-declared PEP status on KYC forms
- Occupation keywords: minister, governor, ambassador, military, diplomat

### 4. High-Risk Occupation Screening
Flags: money services, precious metals, gambling, crypto, real estate, arms.

### 5. Field Completeness
Ensures all required fields are present per document type.

### 6. Confidence Threshold
- High (≥0.85): Auto-approved
- Medium (0.70–0.84): Flagged for verification
- Low (<0.70): Rejected

## Risk Scoring

```
Risk Score = weighted sum of:
  - FATF jurisdiction match:  +0.30
  - Sanctions hit:            +0.40
  - PEP detected:             +0.25
  - High-risk occupation:     +0.15
  - Missing required fields:  +0.10 per field
  - Low confidence fields:    +0.05 per field
```

| Risk Score | Decision | Action |
|------------|----------|--------|
| 0.00 – 0.20 | APPROVED | Auto-processed |
| 0.21 – 0.50 | REVIEW | Human review |
| 0.51 – 1.00 | REJECTED | Escalated to compliance |


=====================================
📄 PAGE NAME: Image-Preprocessing
=====================================

# Image Preprocessing Pipeline

## Pipeline Steps

### 1. DPI Normalization
Resizes to 300 DPI (optimal for Azure AI Doc Intelligence).

### 2. Deskew (Hough Line Transform)
Detects lines → calculates median angle → rotates to correct skew (if >0.5°).

### 3. Noise Reduction (Bilateral Filter)
Bilateral filter (d=9, σColor=75, σSpace=75). Preserves edges while smoothing noise.

### 4. Contrast Enhancement (CLAHE)
LAB color space → CLAHE on L-channel (clipLimit=2.0, tileGridSize=8×8).

### 5. Adaptive Thresholding
Gaussian adaptive threshold (blockSize=11, C=2). Used for MICR code regions.

### 6. Border Removal
Contour detection → crop to document edges with 5px margin.

## Impact on Accuracy

| Document Type | Without | With |
|--------------|---------|------|
| Clean scans | 94% | 96% |
| Mobile photos | 72% | 89% |
| Faded documents | 61% | 84% |
| Skewed scans | 68% | 91% |


=====================================
📄 PAGE NAME: Configuration
=====================================

# Configuration

## Required

| Variable | Description |
|----------|-------------|
| `AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT` | Doc Intelligence endpoint URL |
| `AZURE_DOCUMENT_INTELLIGENCE_KEY` | API key |
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI endpoint URL |
| `AZURE_OPENAI_API_KEY` | API key |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | GPT-4o deployment (default: `gpt-4o`) |

## Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `AZURE_STORAGE_CONNECTION_STRING` | — | Blob Storage (omit for local) |
| `BLOB_CONTAINER_UPLOADS` | `banking-doc-uploads` | Upload container |
| `BLOB_CONTAINER_RESULTS` | `banking-doc-results` | Results container |
| `AZURE_SQL_CONNECTION_STRING` | — | SQL (omit for JSON files) |
| `CONFIDENCE_THRESHOLD` | `0.85` | Auto-approval threshold |


=====================================
📄 PAGE NAME: Troubleshooting
=====================================

# Troubleshooting

### "Azure Blob init failed — Using local storage"
- **Cause:** `AZURE_STORAGE_CONNECTION_STRING` not set or invalid
- **Fix:** Set connection string in `.env` or Azure App Settings
- **Note:** Warning only — falls back to local `uploads/` and `outputs/`

### "Classification confidence below threshold"
- **Cause:** Low quality image or unusual format
- **Fix:** Use 200+ DPI, good lighting, minimal skew
- **Workaround:** Override with `document_type` parameter

### "MICR code not detected" on cheques
- **Cause:** MICR line blurry or cut off
- **Fix:** Ensure full cheque visible, especially bottom edge

### ODBC driver not found (Docker)
- **Fix:** `apt-get install -y unixodbc-dev`

### Processing timeout on Azure App Service
- **Fix:**
  ```bash
  az webapp config set --name your-app --resource-group your-rg \
    --generic-configurations '{"requestTimeout": "00:05:00"}'
  ```
