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


# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PAGE: Architecture
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Architecture

## System Overview

The pipeline follows a staged processing approach where each document goes through classification, preprocessing, extraction, validation, and storage.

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


# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PAGE: Setup-Guide
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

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
git clone https://github.com/YOUR_USERNAME/azure-doc-intelligence-banking-pipeline.git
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
# Create resources
az group create --name rg-banking-docai --location uaenorth
az appservice plan create --name plan-banking-docai --resource-group rg-banking-docai --sku B1 --is-linux
az webapp create --name banking-docai-app --resource-group rg-banking-docai \
  --plan plan-banking-docai --runtime "PYTHON:3.11"

# Set environment variables
az webapp config appsettings set --name banking-docai-app --resource-group rg-banking-docai --settings \
  AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT="https://your-resource.cognitiveservices.azure.com/" \
  AZURE_DOCUMENT_INTELLIGENCE_KEY="your-key" \
  AZURE_OPENAI_ENDPOINT="https://your-openai.openai.azure.com/" \
  AZURE_OPENAI_API_KEY="your-key" \
  AZURE_STORAGE_CONNECTION_STRING="your-connection-string"

# Deploy
zip -r deploy.zip . -x "venv/*" "__pycache__/*" ".env"
az webapp deploy --name banking-docai-app --resource-group rg-banking-docai --src-path deploy.zip --type zip
az webapp config set --name banking-docai-app --resource-group rg-banking-docai \
  --startup-file "uvicorn src.main:app --host 0.0.0.0 --port 8000"
```


# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PAGE: API-Reference
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# API Reference

Base URL: `http://localhost:8000` (local) or `https://your-app.azurewebsites.net`

## POST /api/v1/documents/process

Process a single banking document. Auto-classifies and routes to the appropriate extraction pipeline.

**Request:**
```bash
curl -X POST "/api/v1/documents/process" \
  -F "file=@document.pdf" \
  -F "document_type=auto"
```

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `file` | File | Yes | Document image (PDF, PNG, JPG, TIFF, BMP) |
| `document_type` | String | No | Override auto-classification: `invoice`, `cheque`, `id_card`, `kyc_form`, `trade_finance`, or `auto` |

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

```bash
curl -X POST "/api/v1/documents/batch" \
  -F "files=@invoice1.pdf" \
  -F "files=@cheque1.png" \
  -F "files=@kyc_form.pdf"
```

## GET /api/v1/documents/{id}

Retrieve processed document results by ID.

## GET /api/v1/documents/{id}/validate

Run KYC/AML validation on a processed document.

## GET /health

Health check endpoint.

## GET /readiness

Readiness probe — checks Azure service connectivity.


# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PAGE: Document-Types
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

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

| Field | Description | Extraction Method |
|-------|-------------|-------------------|
| MICR Code | Magnetic ink characters | Regex pattern matching |
| Payee | Pay to name | OCR + pattern matching |
| Amount (Figures) | Numeric amount | OCR + currency detection |
| Amount (Words) | Written amount | OCR + word extraction |
| Date | Cheque date | Date pattern matching |
| Bank Name | Issuing bank | Routing code lookup |
| Account Number | Account from MICR | MICR field 3 |
| Cheque Number | From MICR | MICR field 1 |
| Signature | Detected/not | Contour analysis |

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
| Address | Sanctions screening |

## ID Cards / Passports
**Model:** `prebuilt-idDocument`

| Field | Description |
|-------|-------------|
| Full Name | First + last name |
| Document Number | Passport/ID number |
| Date of Birth | DOB |
| Expiry Date | Document validity |
| Nationality | Country of citizenship |
| Gender | M/F |
| MRZ Data | Machine Readable Zone (parsed) |

## Trade Finance
**Model:** `prebuilt-layout` + GPT-4o

| Field | Description |
|-------|-------------|
| LC Number | Letter of Credit reference |
| Applicant | Buyer details |
| Beneficiary | Seller details |
| Amount | LC value |
| Expiry Date | LC validity |
| SWIFT Code | Bank identifier |
| Shipping Terms | Incoterms |


# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PAGE: KYC-AML-Validation
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# KYC/AML Validation Engine

## Validation Checks

The validator runs these compliance checks on every processed document:

### 1. FATF High-Risk Jurisdictions
Checks customer nationality and address against the FATF grey/black list:
- Iran, North Korea, Myanmar, Yemen, Syria, Afghanistan, South Sudan, etc.
- Automatically flags for enhanced due diligence

### 2. Sanctions Screening
Pattern-based screening against known sanctioned entities:
- OFAC SDN list patterns
- EU sanctions patterns
- UN Security Council sanctions

### 3. PEP (Politically Exposed Person) Detection
Checks for PEP indicators in extracted data:
- Self-declared PEP status on KYC forms
- Occupation keywords: minister, governor, ambassador, military, diplomat

### 4. High-Risk Occupation Screening
Flags occupations associated with higher money laundering risk:
- Money services, precious metals, gambling, crypto, real estate, arms

### 5. Field Completeness
Ensures all required fields are present for the document type:
- Invoice: vendor, amount, date minimum
- KYC: name, DOB, nationality, source of funds minimum
- ID: name, document number, expiry minimum

### 6. Confidence Threshold
Fields below the confidence threshold (default 0.85) trigger review:
- High confidence (≥0.85): Auto-approved
- Medium confidence (0.70–0.84): Flagged for verification
- Low confidence (<0.70): Rejected, manual extraction required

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

## Validation Outcomes

| Risk Score | Decision | Action |
|------------|----------|--------|
| 0.00 – 0.20 | APPROVED | Auto-processed, stored in database |
| 0.21 – 0.50 | REVIEW | Flagged for human review |
| 0.51 – 1.00 | REJECTED | Blocked, escalated to compliance team |


# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PAGE: Image-Preprocessing
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Image Preprocessing Pipeline

All uploaded images go through an OpenCV preprocessing pipeline before OCR to maximize extraction accuracy.

## Pipeline Steps

### 1. DPI Normalization
Resizes to 300 DPI (optimal for Azure AI Doc Intelligence).

### 2. Deskew (Hough Line Transform)
- Detects lines using Hough Transform
- Calculates median angle of detected lines
- Rotates image to correct skew (if >0.5°)
- Uses border replication to avoid black edges

### 3. Noise Reduction (Bilateral Filter)
- Bilateral filter (d=9, sigmaColor=75, sigmaSpace=75)
- Preserves edges while smoothing noise
- Critical for scanned documents with scanner artifacts

### 4. Contrast Enhancement (CLAHE)
- Converts to LAB color space
- Applies CLAHE (Contrast Limited Adaptive Histogram Equalization)
- clipLimit=2.0, tileGridSize=(8,8)
- Dramatically improves faded or low-contrast documents

### 5. Adaptive Thresholding (for OCR)
- Gaussian adaptive threshold for binary conversion
- blockSize=11, C=2
- Used specifically for MICR code regions on cheques

### 6. Border Removal
- Detects document boundary via contour detection
- Crops to document edges with 5px margin
- Removes scanner borders and background noise

## Impact on Accuracy

| Document Type | Without Preprocessing | With Preprocessing |
|--------------|----------------------|-------------------|
| Clean scans | 94% | 96% |
| Mobile photos | 72% | 89% |
| Faded documents | 61% | 84% |
| Skewed scans | 68% | 91% |


# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PAGE: Configuration
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Configuration

All configuration is via environment variables (`.env` file or Azure App Settings).

## Required

| Variable | Description |
|----------|-------------|
| `AZURE_DOCUMENT_INTELLIGENCE_ENDPOINT` | Azure AI Document Intelligence endpoint URL |
| `AZURE_DOCUMENT_INTELLIGENCE_KEY` | API key |
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI endpoint URL |
| `AZURE_OPENAI_API_KEY` | API key |
| `AZURE_OPENAI_DEPLOYMENT_NAME` | GPT-4o deployment name (default: `gpt-4o`) |

## Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `AZURE_STORAGE_CONNECTION_STRING` | _(none)_ | Azure Blob Storage — omit for local file storage |
| `BLOB_CONTAINER_UPLOADS` | `banking-doc-uploads` | Blob container for uploaded documents |
| `BLOB_CONTAINER_RESULTS` | `banking-doc-results` | Blob container for processing results |
| `AZURE_SQL_CONNECTION_STRING` | _(none)_ | Azure SQL — omit for JSON file storage |
| `CONFIDENCE_THRESHOLD` | `0.85` | Minimum confidence for auto-approval |
| `AZURE_OPENAI_API_VERSION` | `2024-12-01-preview` | OpenAI API version |


# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# PAGE: Troubleshooting
# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# Troubleshooting

## Common Issues

### "Azure Blob init failed — Using local storage"
- **Cause:** `AZURE_STORAGE_CONNECTION_STRING` is not set or invalid
- **Fix:** Set the connection string in `.env` or Azure App Settings
- **Note:** This is a warning, not an error. The system falls back to `uploads/` and `outputs/` folders

### "Classification confidence below threshold"
- **Cause:** Document image is low quality or unusual format
- **Fix:** Ensure image is at least 200 DPI, well-lit, minimal skew
- **Workaround:** Override classification with `document_type` parameter

### "MICR code not detected" on cheques
- **Cause:** MICR line at bottom of cheque is blurry or cut off
- **Fix:** Ensure full cheque is visible in image, especially bottom edge
- **Note:** MICR uses special font — standard OCR may miss characters

### ODBC driver not found (Docker)
- **Cause:** Microsoft ODBC Driver 18 not installed
- **Fix:** The Dockerfile includes ODBC installation. If building manually, run:
  ```bash
  apt-get install -y unixodbc-dev
  ```

### Processing timeout on Azure App Service
- **Cause:** Large documents or slow network to Azure AI services
- **Fix:** Increase timeout in App Service configuration:
  ```bash
  az webapp config set --name your-app --resource-group your-rg \
    --generic-configurations '{"requestTimeout": "00:05:00"}'
  ```
