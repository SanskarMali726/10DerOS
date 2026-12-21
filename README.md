# 10DerOS — Smart Tender Reader for Pump Teams

10DerOS is a full-stack AI-powered tender analysis application designed for pump manufacturers, sales engineers, and estimation teams. It simplifies the process of reviewing large tender documents by extracting technical specifications, identifying commercial conditions, detecting discrepancies, and generating structured reports.

The objective is to reduce manual document analysis, avoid missing critical tender requirements, and help engineering teams make informed bidding decisions.

## Key Features

### 1. Multi-Document Tender Processing
- Upload multiple files belonging to a single tender.
- Supports PDF documents, Excel spreadsheets, corrigenda, and engineering drawings.
- Processes related tender documents together.
- Designed to handle scanned and rotated document pages.

### 2. AI-Powered Pump Specification Extraction
Extracts important engineering parameters:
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
Identifies important non-technical tender requirements:
- Earnest Money Deposit (EMD).
- Eligibility and turnover requirements.
- Submission deadlines and site visit conditions.
- Payment terms.
- Penalties and performance requirements.

### 5. Reliable Information Extraction
10DerOS follows a no-assumption approach. When information is unavailable in uploaded documents, the application marks the field as **NOT STATED** instead of generating unsupported values.

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | Next.js, React, TypeScript | User interface and reports |
| Backend | Node.js, Express.js | Dedicated REST API (planned) |
| Database | MongoDB Atlas, Mongoose | Persistent data storage |
| AI | Google Gemini API | Document understanding and extraction |
| Validation | Zod | Input and data validation |
| Authentication | bcryptjs, jose | Password hashing and session management |
| File Processing | SheetJS and document parsers | Tender document processing |
| Styling | Tailwind CSS, Lucide Icons | Responsive user interface |

**Implementation note:** The existing application currently uses Next.js API routes. A dedicated Express.js backend is planned to satisfy the assessment's explicit backend requirement.

## System Architecture

### High-Level Architecture

```mermaid
flowchart TD
    A[User] --> B[Next.js Frontend]
    B --> C[Backend API]
    C --> D[Authentication]
    C --> E[Tender Processing]
    C --> F[File Validation]
    E --> G[Gemini AI]
    E --> H[Document Parsers]
    D --> I[MongoDB Atlas]
    E --> I
    I --> J[Structured Tender Report]
    J --> K[Excel / JSON / PDF Export]
    J --> B
```

**Note:** This represents the intended architecture. The Express.js integration and final component connections will be updated after implementation.

### Application Components

| Component | Responsibility |
|---|---|
| Frontend | User interaction, uploads, dashboard and reports |
| Authentication | Registration, login, session handling and authorization |
| Backend API | Request handling and application business logic |
| AI Processing | Extracting and structuring tender requirements |
| Document Parsers | Reading PDF and Excel documents |
| Database | Storing user accounts and tender analysis records |
| Export Module | Generating downloadable reports |

## Application Modules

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
- Penalties and contractual obligations.

### Part C — Discrepancies and Traps
- Conflicting specifications.
- Outdated BOQ information.
- Reference-only pump identification.
- Important tender warnings.

### Part D — Allied Non-Pump Scope and Files
- Separate identification of valves, cranes, pipes, tanks, and electrical panels.
- Uploaded document inventory.
- File-level processing summaries.

## Accounts and Data Privacy

### Demo Sales Engineer
- Access without registration.
- Preloaded sample tender.
- Shared demo workspace.
- Uploaded demo tenders may be visible to other demo users.

### Private Account
- Registration using an email and password.
- Secure login.
- Access restricted to the user's own tender reports.
- Separation between private and demo workspaces.

## API Documentation

The following API documentation will be completed and verified during backend development.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |
| POST | `/api/auth/logout` | End user session |
| GET | `/api/auth/me` | Retrieve authenticated user |
| POST | `/api/auth/demo` | Access demo workspace |
| GET | `/api/health` | Application health check |
| GET | `/api/tenders` | Retrieve tender records |
| POST | `/api/tenders` | Upload and process tender |
| GET | `/api/tenders/:id` | Retrieve tender details |
| GET | `/api/tenders/:id/export` | Export tender report |

**Status:** Existing Next.js API routes are present. Express.js route implementation and final API verification are pending.

## Validation and Error Handling

The application will be tested for the following scenarios:

- Missing or invalid input data.
- Unsupported file formats.
- Empty or incomplete tender documents.
- Invalid authentication credentials.
- Unauthorized access to private tender records.
- AI processing failures.
- Database connection errors.
- Export and file-processing failures.

Meaningful error responses and input validation will be documented after implementation and testing.

## Security Considerations

- Password hashing using bcryptjs.
- Session handling using jose.
- Environment variables for sensitive credentials.
- User-level access control for private tender records.
- Validation of uploaded documents.
- Protection of database connection credentials and API keys.
- No sensitive environment files committed to the public repository.

## Testing

The following testing activities will be documented:

| Test Area | What Will Be Verified | Status |
|---|---|---|
| Authentication | Registration, login and logout | Pending verification |
| Authorization | Private account data isolation | Pending verification |
| File Upload | Supported and unsupported files | Pending verification |
| AI Processing | Extraction accuracy and missing values | Pending verification |
| Database | Saving and retrieving tender records | Pending verification |
| Export | Excel, JSON and PDF generation | Pending verification |
| Error Handling | Invalid input and service failures | Pending verification |

Test execution results and evidence will be added before final submission.

## Code0 Usage Documentation

Code0 is a mandatory development assistant for this assessment. Its actual use will be documented here.

The following activities are planned for documentation:

| No. | Development Activity | Prompt / Assistance | Independent Verification | Outcome |
|---|---|---|---|---|
| 1 | Codebase exploration | To be documented | To be documented | Pending |
| 2 | Backend API development | To be documented | To be documented | Pending |
| 3 | Input validation and error handling | To be documented | To be documented | Pending |
| 4 | Testing and debugging | To be documented | To be documented | Pending |
| 5 | Code review and documentation | To be documented | To be documented | Pending |

Actual prompts, changes, verification steps, and outcomes will be recorded after using Code0. No unperformed activities will be reported as completed.

## Installation and Setup

### Prerequisites
- Node.js
- npm
- MongoDB Atlas account
- Google Gemini API key

### Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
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

**Note:** The Express.js backend startup instructions will be added after its implementation.

## Export Options

| Format | Purpose |
|---|---|
| Interactive Web Report | Searchable and filterable tender analysis |
| Excel (.xlsx) | Multi-sheet engineering and estimation workbook |
| JSON (.json) | Structured data for further integration |
| PDF | Printable tender analysis report |

## Screenshots

Screenshots of the following application screens will be added:

1. Login and registration.
2. Demo workspace.
3. Tender document upload.
4. Pump specification report.
5. Commercial conditions and discrepancy analysis.
6. Exported reports.

## Future Improvements

- Dedicated Express.js REST API backend.
- Improved document extraction reliability.
- More comprehensive automated testing.
- Enhanced processing status and error reporting.
- Additional engineering document formats.

## Project Objective

10DerOS aims to make tender analysis faster, more structured, and more reliable by combining document processing, AI-assisted information extraction, engineering unit normalization, and commercial risk identification in one application.

---

**Assessment Documentation:** This README will be updated throughout development to reflect the actual implementation, testing results, architecture, and Code0-assisted development activities.