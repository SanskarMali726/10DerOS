# 10DerOS — Smart Tender Reader for Pump Teams

10DerOS is a full-stack AI-powered tender analysis application designed for pump manufacturers, sales engineers, and estimation teams. It simplifies the process of reviewing large tender documents by extracting technical specifications, identifying commercial conditions, detecting discrepancies, and generating structured reports.

The application helps engineering teams reduce manual document analysis, avoid missing critical tender requirements, and make more informed bidding decisions.

## Key Features

### 1. Multi-Document Tender Processing
- Upload multiple files belonging to a single tender.
- Supports PDF documents, Excel spreadsheets, corrigenda, and engineering drawings.
- Processes tender documents together to maintain context between related files.
- Designed to handle scanned and rotated document pages.

### 2. AI-Powered Pump Specification Extraction
Extracts important engineering parameters, including:
- Flow rate and discharge.
- Total dynamic head.
- Pressure and operating speed.
- Liquid properties.
- Material of construction.
- Motor power and specifications.
- Applicable standards and approved manufacturers.

Extracted values are normalized into standard engineering units such as `m³/hr`, `m`, and `bar`.

### 3. Corrigendum and Discrepancy Detection
- Identifies changes introduced through corrigenda.
- Highlights conflicting information across tender documents.
- Distinguishes new pump requirements from existing or reference-only equipment.
- Helps prevent incorrect technical quotations.

### 4. Commercial Risk Analysis
Identifies important non-technical tender requirements, including:
- Earnest Money Deposit (EMD).
- Eligibility and turnover requirements.
- Submission deadlines and site visit conditions.
- Payment terms.
- Penalties and performance requirements.

### 5. Reliable Information Extraction
10DerOS follows a no-assumption approach. When information is unavailable in the uploaded documents, the application marks the field as **NOT STATED** rather than generating unsupported values.

## Application Architecture

The application is organized into separate frontend, backend, data, and AI-processing responsibilities.

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Next.js, React, TypeScript | User interface and tender reports |
| Backend | Node.js, Express.js (planned integration) | REST API and application logic |
| Database | MongoDB Atlas, Mongoose | User accounts and tender records |
| AI Integration | Google Gemini API | Document understanding and extraction |
| Validation | Zod | Input and data validation |
| Authentication | bcryptjs, jose | Password hashing and session management |
| File Processing | SheetJS and document parsers | Excel and tender document processing |
| Styling | Tailwind CSS, Lucide Icons | Responsive interface |

**Architecture note:** Express.js backend integration is planned to satisfy the assessment's explicit backend requirement. The existing application currently uses Next.js API routes.

## Accounts and Data Privacy

10DerOS provides two account options:

### Demo Sales Engineer
- Access the application without registration.
- Explore a preloaded sample tender.
- Upload and analyze sample tenders in the shared demo workspace.
- Demo data may be visible to other demo users.

### Private Account
- Register using an email and password.
- Sign in securely.
- Access only the tender reports associated with the user's account.
- Keep private tender records isolated from other users.

## How to Use

1. **Sign In:** Open the application and choose the demo account or create a private account.
2. **Upload Documents:** Upload all documents belonging to the same tender.
3. **Start Analysis:** Select Extract Tender Requirements to initiate document processing.
4. **Review Results:** Examine extracted specifications, commercial conditions, and discrepancies.
5. **Export Reports:** Download the results in the required format.

## Report Modules

### Part A — Pump Specifications
- Side-by-side pump comparison matrix.
- Individual pump datasheets.
- Technical specifications and operating parameters.
- Approved makes and manufacturer details.
- Corrigendum-related changes.

### Part B — Non-Technical Conditions
- EMD and eligibility requirements.
- Submission deadlines.
- Payment conditions.
- Penalties and other contractual obligations.

### Part C — Discrepancies and Traps
- Conflicting specifications.
- Outdated BOQ information.
- Reference-only pump identification.
- Important tender warnings.

### Part D — Allied Non-Pump Scope and Files
- Separate identification of valves, cranes, pipes, tanks, and electrical panels.
- Uploaded document inventory.
- File-level processing summaries.

## Export Options

| Format | Purpose |
|---|---|
| Interactive Web Report | Searchable and filterable tender analysis |
| Excel (.xlsx) | Multi-sheet engineering and estimation workbook |
| JSON (.json) | Structured data for further integration |
| PDF | Printable tender analysis report |

## Validation and Error Handling

The application is designed to handle:
- Missing or invalid input data.
- Unsupported file formats.
- Empty or incomplete tender documents.
- AI processing failures.
- Database connection errors.
- Authentication and authorization failures.

Input validation and meaningful error responses help improve reliability and make failures easier to diagnose.

## Testing

Testing covers important application workflows, including:
- Authentication and account access.
- Tender document ingestion.
- Data extraction and processing.
- Database persistence.
- Report generation and exports.
- Invalid input and error scenarios.

## Code0 Usage and AI-Assisted Development

Code0 is used as a development assistant during the implementation and improvement of the application.

The following activities will be documented with actual prompts, assistance received, independent verification, and outcomes:

1. Codebase exploration and architecture understanding.
2. Backend API design and implementation.
3. Input validation and error handling.
4. Testing and debugging.
5. Code review and documentation improvements.

All AI-assisted changes will be reviewed and tested before being included in the final submission.

## Installation and Setup

### Prerequisites
- Node.js
- npm
- MongoDB Atlas account
- Google Gemini API key

### Installation

```bash
git clone <YOUR_PUBLIC_GITHUB_REPOSITORY_URL>
cd 10DerOS
npm install
```

### Environment Variables

Create a `.env.local` file in the project root:

```env
MONGODB_URI=your_mongodb_connection_string
GEMINI_API_KEY=your_gemini_api_key
JWT_SECRET=your_random_secret
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Never commit actual credentials or environment files to GitHub.

### Run Locally

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

## Future Improvements

- Dedicated Express.js REST API backend.
- Improved document extraction and processing reliability.
- More comprehensive automated testing.
- Enhanced processing status and error reporting.
- Additional engineering document formats.

## Project Objective

The objective of 10DerOS is to make tender analysis faster, more structured, and more reliable by combining document processing, AI-assisted information extraction, engineering unit normalization, and commercial risk identification in one application.