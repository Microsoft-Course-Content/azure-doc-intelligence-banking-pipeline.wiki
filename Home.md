
=====================================
📄 PAGE NAME: Home
=====================================

# Welcome to the CV & OCR Banking Pipeline Wiki

Computer Vision and OCR system purpose-built for banking documents. Six specialized tools in one pipeline.

## Quick Navigation

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | System design, processing pipelines |
| [Setup Guide](Setup-Guide) | Local, Docker, Azure deployment |
| [API Reference](API-Reference) | All 6 endpoints with examples |
| [Cheque Reader](Cheque-Reader) | MICR extraction, amount OCR, bank identification |
| [ID Card Verifier](ID-Card-Verifier) | MRZ parsing, face detection, expiry check |
| [Signature Verifier](Signature-Verifier) | ORB features, similarity matching |
| [Fraud Detector](Fraud-Detector) | ELA, noise analysis, copy-move detection |
| [Quality Assessor](Quality-Assessor) | Blur, skew, DPI, noise, contrast metrics |
| [OpenCV Techniques](OpenCV-Techniques) | CV algorithms used and why |
| [Configuration](Configuration) | Environment variables |


=====================================
📄 PAGE NAME: Architecture
=====================================

# Architecture

## System Overview

```
                        ┌─────────────────────────┐
                        │     Web UI (index.html)  │
                        │     6 tabbed tools       │
                        └───────────┬─────────────┘
                                    │
                                    ▼
                        ┌─────────────────────────┐
                        │    FastAPI Application   │
                        │    (src/main.py)         │
                        └───────────┬─────────────┘
                                    │
         ┌──────────┬───────────┬───┴───┬───────────┬──────────┐
         ▼          ▼           ▼       ▼           ▼          ▼
    ┌─────────┐ ┌────────┐ ┌────────┐ ┌─────────┐ ┌────────┐ ┌──────┐
    │ Cheque  │ │ ID     │ │ Sig.   │ │ Fraud   │ │Quality │ │ OCR  │
    │ Reader  │ │ Card   │ │ Verify │ │ Detect  │ │Assess  │ │Engine│
    └────┬────┘ └────┬───┘ └────┬───┘ └────┬────┘ └────┬───┘ └──┬───┘
         │          │           │          │           │         │
         ▼          ▼           ▼          ▼           ▼         ▼
    ┌──────────────────────────────────────────────────────────────┐
    │  Shared Layer:                                               │
    │  • OpenCV utilities (deskew, enhance, ROI, hash)             │
    │  • Azure AI Vision Read API (OCR)                            │
    │  • Azure Blob Storage (upload + results)                     │
    └──────────────────────────────────────────────────────────────┘
```

Each service can be used independently or as part of a larger workflow.


=====================================
📄 PAGE NAME: Setup-Guide
=====================================

# Setup Guide

## Local

```bash
git clone https://github.com/Microsoft-Course-Content/cv-ocr-banking-pipeline.git
cd cv-ocr-banking-pipeline
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn src.main:app --reload --port 8002
```

Open `http://localhost:8002` for Web UI with all 6 tools.

## Azure Deployment

```bash
az group create --name rg-cv-ocr --location uaenorth
az appservice plan create --name plan-cv-ocr --resource-group rg-cv-ocr --sku B1 --is-linux
az webapp create --name cv-ocr-banking-app --resource-group rg-cv-ocr \
  --plan plan-cv-ocr --runtime "PYTHON:3.11"

az webapp config appsettings set --name cv-ocr-banking-app --resource-group rg-cv-ocr --settings \
  AZURE_VISION_ENDPOINT="..." AZURE_VISION_API_KEY="..." \
  AZURE_OPENAI_ENDPOINT="..." AZURE_OPENAI_API_KEY="..." \
  AZURE_STORAGE_CONNECTION_STRING="..."

zip -r deploy.zip . -x "venv/*" "__pycache__/*" ".env"
az webapp deploy --name cv-ocr-banking-app --resource-group rg-cv-ocr --src-path deploy.zip --type zip
az webapp config set --name cv-ocr-banking-app --resource-group rg-cv-ocr \
  --startup-file "uvicorn src.main:app --host 0.0.0.0 --port 8000"
```

## Note on OpenCV in Azure
The Dockerfile includes `libgl1-mesa-glx` and `libglib2.0-0` required for `opencv-python-headless`.


=====================================
📄 PAGE NAME: API-Reference
=====================================

# API Reference

Base URL: `http://localhost:8002`

## POST /api/v1/cheque/read
```bash
curl -X POST "/api/v1/cheque/read" -F "file=@cheque.png"
```
Returns: payee, amounts, MICR, bank, signature detection, fraud flags

## POST /api/v1/id-card/verify
```bash
curl -X POST "/api/v1/id-card/verify" -F "file=@passport.jpg"
```
Returns: name, DOB, nationality, document number, expiry, face detection, MRZ data

## POST /api/v1/signature/verify
```bash
curl -X POST "/api/v1/signature/verify" \
  -F "document=@signed_doc.png" \
  -F "reference=@ref_signature.png"
```
Returns: match verdict, similarity score, keypoints found/matched

## POST /api/v1/fraud/detect
```bash
curl -X POST "/api/v1/fraud/detect" -F "file=@document.png"
```
Returns: risk level, overall score, 5 check results, flags, recommendations

## POST /api/v1/quality/assess
```bash
curl -X POST "/api/v1/quality/assess" -F "file=@scan.png"
```
Returns: overall score, blur, skew, DPI, noise, brightness, contrast, recommendations

## POST /api/v1/ocr/extract
```bash
curl -X POST "/api/v1/ocr/extract" -F "file=@document.pdf"
```
Returns: full text, line count, processing time


=====================================
📄 PAGE NAME: Cheque-Reader
=====================================

# Cheque Reader

**File:** `src/services/cheque_reader.py`

## Processing Pipeline

```
Image → Quality Check → Preprocess → OCR → Field Extraction → Signature Detection → Fraud Check
```

### Preprocessing
- **Deskew**: Hough line detection → median angle → rotation
- **Denoise**: Bilateral filter (d=9, σ=75)
- **Enhance**: CLAHE on LAB L-channel (clipLimit=2.0)

### Field Extraction

| Field | Method |
|-------|--------|
| **MICR Code** | Regex: `(\d{6})\s+(\d{9})\s+(\d{6,12})` |
| **Payee** | Pattern: `Pay/Payee:` + text until `or bearer/or order` |
| **Amount (figures)** | Currency symbol + digits, or `***digits***` |
| **Amount (words)** | `Rupees/Dirhams/Dollars` + text until `Only` |
| **Date** | DD/MM/YYYY, DD-Mon-YYYY patterns |
| **Bank Name** | Routing code lookup from MICR |
| **Signature** | Bottom-right quadrant contour analysis |

### Bank Code Lookup

| Code | Bank |
|------|------|
| 033 | ADCB |
| 044 | Emirates NBD |
| 046 | ADIB |
| 035 | FAB |
| 050 | Mashreq |
| 002 | HDFC |
| 004 | ICICI |

### Fraud Flags

| Flag | Trigger |
|------|---------|
| `NO_SIGNATURE_DETECTED` | No signature in expected region |
| `AMOUNT_WORDS_MISSING` | Figures present but words missing |
| `DATE_MISSING` | No date detected |
| `LOW_IMAGE_QUALITY` | Quality score < 0.5 |


=====================================
📄 PAGE NAME: ID-Card-Verifier
=====================================

# ID Card Verifier

**File:** `src/services/id_card_reader.py`

## Supported Documents

| Type | MRZ Format | Characters |
|------|-----------|------------|
| Passport | TD3 | 2 lines × 44 chars |
| National ID / Emirates ID | TD2 | 2 lines × 36 chars |
| Travel Document | TD1 | 3 lines × 30 chars |

## MRZ Parsing (TD3 Passport)

```
Line 1: P<UAEAHMED<<ALI<<<<<<<<<<<<<<<<<<<<<<<<<<<
         │ │   │      └── First name
         │ │   └── Last name
         │ └── Issuing country
         └── Document type (P = Passport)

Line 2: N12345678<3UAE8506150M2806141<<<<<<<<<<<<04
         │         │ │   │     │ │       └── Check digits
         │         │ │   │     │ └── Expiry (YYMMDD)
         │         │ │   │     └── Gender
         │         │ │   └── DOB (YYMMDD)
         │         │ └── Nationality
         └── Document number
```

### MRZ Detection Algorithm
1. OCR extracts all text lines
2. Filter: length ≥ 30, matches `^[A-Z0-9<]+$`
3. Take last 2 qualifying lines (MRZ is at bottom)
4. Parse based on length (44=TD3, 36=TD2, 30=TD1)

### Date Parsing
YY < 50 → 20XX | YY ≥ 50 → 19XX

### Face Detection
OpenCV Haar cascade (`haarcascade_frontalface_default.xml`):
- Scale factor: 1.1, min neighbors: 5, min size: 30×30


=====================================
📄 PAGE NAME: Signature-Verifier
=====================================

# Signature Verifier

**File:** `src/services/signature_verifier.py`

## Algorithm: ORB Feature Matching

### Step 1: Region Detection
- Focus on bottom-right quadrant (65% down, 40% right)
- Adaptive threshold → morphological dilation → contour filtering
- Area > 500, aspect ratio 1.5–10

### Step 2: Preprocessing
- Resize to 300×150
- Otsu's binarization
- Erosion (2×2 kernel)

### Step 3: Feature Extraction
**ORB** (Oriented FAST and Rotated BRIEF) with 500 features. Rotation-invariant, 10× faster than SIFT.

### Step 4: Matching
**BFMatcher** with Hamming distance + **Lowe's Ratio Test** (best < 0.75 × second-best).

Similarity = good_matches / min(keypoints_1, keypoints_2)

### Verdict Thresholds

| Similarity | Verdict | Confidence |
|-----------|---------|------------|
| ≥ 0.40 | **Match** | 0.50 + similarity |
| 0.25 – 0.39 | **Inconclusive** | 0.40 + similarity × 0.3 |
| < 0.25 | **Mismatch** | 0.70 |
| No reference | **Detected Only** | 0.80 |
| No signature | **No Signature** | 0.00 |


=====================================
📄 PAGE NAME: Fraud-Detector
=====================================

# Fraud Detector

**File:** `src/services/fraud_detector.py`

Five independent checks:

## Check 1: Error Level Analysis (ELA) — Weight: 0.30
Re-compress at quality=90 → pixel difference → block variance analysis.
Max block variance > 3× mean = suspicious.
**Detects:** Pasted regions, edited text, Photoshopped areas.

## Check 2: Noise Consistency — Weight: 0.25
Laplacian std per 64×64 block → coefficient of variation.
CV > 0.8 = suspicious.
**Detects:** Composite documents, mixed scanned + digital.

## Check 3: Edge Analysis — Weight: 0.20
Canny edges → density per quadrant.
Density range > 0.15 across quadrants = suspicious.
**Detects:** Cut-paste boundaries, inserted text blocks.

## Check 4: Copy-Move Detection — Weight: 0.35
1000 ORB features → self-match → check spatial distance > 50px AND feature distance < 30.
> 5% distant matches = suspicious.
**Detects:** Duplicated stamps, cloned text, covered signatures.

## Check 5: JPEG Artifact Analysis — Weight: 0.15
Pixel difference at 8×8 DCT block boundaries → std > 5.0 = suspicious.
**Detects:** Double-compressed regions.

## Risk Scoring

```
Score = sum of failed check weights
```

| Score | Risk Level | Action |
|-------|-----------|--------|
| 0.0 – 0.29 | **Low** | PASS |
| 0.3 – 0.59 | **Medium** | REVIEW |
| 0.6 – 1.0 | **High** | REJECT |


=====================================
📄 PAGE NAME: Quality-Assessor
=====================================

# Quality Assessor

**File:** `src/services/quality_assessor.py`

## Metrics

| # | Metric | Method | Threshold |
|---|--------|--------|-----------|
| 1 | **Blur** | Laplacian variance | < 100 = blurry |
| 2 | **Skew** | Hough line median angle | > 5° = flag |
| 3 | **DPI** | Dimension-based estimation | < 200 = low |
| 4 | **Noise** | Laplacian std (normalized) | High = noisy |
| 5 | **Brightness** | Mean pixel intensity | < 50 or > 230 = flag |
| 6 | **Contrast** | Pixel std deviation | < 30 = low |
| 7 | **Text Presence** | Canny edge density | < 2% = no text |

## Overall Score

```
score = 0.30 × blur_ok + 0.15 × skew_ok + 0.15 × dpi_ok +
        0.10 × noise_ok + 0.10 × brightness_ok + 0.10 × contrast_ok +
        0.10 × text_ok
```

`is_acceptable` = score ≥ 0.6


=====================================
📄 PAGE NAME: OpenCV-Techniques
=====================================

# OpenCV Techniques Used

| Technique | OpenCV Function | Used In | Purpose |
|-----------|----------------|---------|---------|
| Hough Line Transform | `HoughLinesP` | Deskew, Skew | Detect lines for angle |
| CLAHE | `createCLAHE` | Preprocessing | Adaptive contrast |
| Bilateral Filter | `bilateralFilter` | Preprocessing | Denoise, preserve edges |
| Adaptive Threshold | `adaptiveThreshold` | MICR, Signature | Binarize uneven lighting |
| Canny Edge | `Canny` | Quality, Fraud | Edge detection |
| Haar Cascades | `CascadeClassifier` | Face detection | Detect faces on IDs |
| ORB Features | `ORB_create` | Signature, Fraud | Keypoint + descriptor |
| BFMatcher | `BFMatcher` | Signature, Fraud | Feature matching (Hamming) |
| Contour Detection | `findContours` | Signature, Border | Shape detection |
| Morphological Ops | `dilate`, `erode` | Signature, MICR | Connect/thin strokes |
| Laplacian | `Laplacian` | Blur, Noise | High-frequency analysis |
| Rotation | `getRotationMatrix2D` | Deskew | Image rotation |
| Perceptual Hash | Custom (resize+diff) | Deduplication | Image fingerprinting |


=====================================
📄 PAGE NAME: Configuration
=====================================

# Configuration

## Required

| Variable | Service |
|----------|---------|
| `AZURE_VISION_ENDPOINT` | Azure AI Vision (OCR) |
| `AZURE_VISION_API_KEY` | Azure AI Vision |

## Optional

| Variable | Default | Description |
|----------|---------|-------------|
| `AZURE_OPENAI_ENDPOINT` | — | GPT-4o classification |
| `AZURE_OPENAI_API_KEY` | — | GPT-4o |
| `AZURE_STORAGE_CONNECTION_STRING` | — | Blob storage (falls back to local) |
| `BLOB_CONTAINER_CV` | `cv-ocr-documents` | Container name |
| `MIN_QUALITY_SCORE` | `0.6` | Minimum acceptable quality |
| `BLUR_THRESHOLD` | `100.0` | Laplacian variance threshold |
| `MIN_RESOLUTION_DPI` | `200` | Minimum acceptable DPI |

**Note:** Fraud detector and quality assessor work entirely offline using OpenCV — no Azure services required.
