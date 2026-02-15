# Design Document - InvoiceAI Pro
## AI-Powered E-Invoice & Compliance Platform for Indian SMEs

**Generated using:** Kiro Platform  
**Date:** February 13, 2025  
**Version:** 1.0  
**Team:** InvoiceAI Innovators  
**Lead:** Prince Kumar

---

## 1. System Overview

### 1.1 Purpose

InvoiceAI Pro is designed to solve the critical problem of GST invoice compliance for Indian SMEs by providing an intelligent, automated validation system powered by AWS AI services (Amazon Bedrock and Amazon Q). The system reduces manual effort, prevents costly errors, and makes GST compliance accessible to non-technical business owners.

### 1.2 Scope

**In Scope:**
- Invoice validation for all GST transaction types (B2B, B2C, Export, Import)
- AI-powered error detection and explanation
- Conversational GST compliance assistant
- Bulk invoice processing
- Analytics and reporting
- RESTful API for integrations

**Out of Scope (Future Phases):**
- Direct GST portal submission
- Mobile applications (iOS/Android)
- International compliance (Peppol, KSeF)
- Real-time collaboration features
- Blockchain-based audit trail

### 1.3 Design Goals

1. **Simplicity:** Non-technical users should understand errors without GST expertise
2. **Speed:** Validate invoices in under 3 seconds
3. **Accuracy:** > 99% error detection rate with < 5% false positives
4. **Scalability:** Handle 10,000+ concurrent users and 10M invoices/month
5. **Reliability:** 99.9% uptime with automated failover
6. **Security:** Bank-grade encryption and DPDPA 2023 compliance
7. **Cost-Efficiency:** Serverless architecture to minimize operational costs

---

## 2. Architecture

### 2.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                      CLIENT LAYER                             │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐             │
│  │  Web App   │  │  REST API  │  │  Webhooks  │             │
│  │ (Browser)  │  │  Clients   │  │  (Future)  │             │
│  └────────────┘  └────────────┘  └────────────┘             │
└────────────────────────┬─────────────────────────────────────┘
                         │ HTTPS / TLS 1.3
                         ▼
┌──────────────────────────────────────────────────────────────┐
│                      API GATEWAY                              │
│  • Load Balancing  • Rate Limiting  • Authentication         │
│  • Request Routing  • CORS  • Caching                        │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│                   APPLICATION LAYER                           │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           Streamlit Web Application                   │   │
│  │  (Frontend + Backend in Python)                      │   │
│  └──────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │              FastAPI REST Services                    │   │
│  │  • /validate  • /bulk  • /query  • /analytics       │   │
│  └──────────────────────────────────────────────────────┘   │
└────────────────────────┬─────────────────────────────────────┘
                         │
            ┌────────────┼────────────┐
            ▼            ▼            ▼
┌──────────────────────────────────────────────────────────────┐
│                     SERVICE LAYER                             │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐   │
│  │    Invoice    │  │   Validation  │  │  AI Assistant │   │
│  │    Parser     │  │    Engine     │  │    Service    │   │
│  │   Service     │  │   Service     │  │               │   │
│  └───────────────┘  └───────────────┘  └───────────────┘   │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐   │
│  │     Bulk      │  │   Analytics   │  │   Learning    │   │
│  │   Processing  │  │   Service     │  │    Engine     │   │
│  │   Service     │  │               │  │               │   │
│  └───────────────┘  └───────────────┘  └───────────────┘   │
└────────────────────────┬─────────────────────────────────────┘
                         │
            ┌────────────┼────────────┐
            ▼            ▼            ▼
┌──────────────────────────────────────────────────────────────┐
│                      AWS AI LAYER                             │
│  ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓   │
│  ┃        🧠 Amazon Bedrock (Claude 3.5 Sonnet)        ┃   │
│  ┃                                                      ┃   │
│  ┃  • Document Understanding & Field Extraction        ┃   │
│  ┃  • Error Explanation in Natural Language           ┃   │
│  ┃  • Auto-fix Suggestion Generation                   ┃   │
│  ┃  • Contextual Analysis                              ┃   │
│  ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛   │
│                                                              │
│  ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓   │
│  ┃           💬 Amazon Q (Knowledge Assistant)         ┃   │
│  ┃                                                      ┃   │
│  ┃  • Conversational Interface                         ┃   │
│  ┃  • GST Knowledge Base (RAG)                        ┃   │
│  ┃  • Query Understanding & Response Generation        ┃   │
│  ┃  • Context Management                               ┃   │
│  ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛   │
│                                                              │
│  ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓   │
│  ┃          ⚡ AWS Lambda (Serverless Functions)       ┃   │
│  ┃                                                      ┃   │
│  ┃  • Bulk Invoice Processing (Parallel)              ┃   │
│  ┃  • Scheduled Jobs (Rules Update)                    ┃   │
│  ┃  • Event-driven Workflows                          ┃   │
│  ┃  • API Rate Limiting                               ┃   │
│  ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛   │
└────────────────────────┬─────────────────────────────────────┘
                         │
            ┌────────────┼────────────┐
            ▼            ▼            ▼
┌──────────────────────────────────────────────────────────────┐
│                      DATA LAYER                               │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────┐ │
│  │   PostgreSQL    │  │     AWS S3      │  │    Redis    │ │
│  │   (RDS)         │  │                 │  │             │ │
│  ├─────────────────┤  ├─────────────────┤  ├─────────────┤ │
│  │ • Invoices      │  │ • Invoice Files │  │ • Cache     │ │
│  │ • GST Rules     │  │ • Reports       │  │ • Sessions  │ │
│  │ • Users         │  │ • Backups       │  │ • Rate Lmt  │ │
│  │ • Analytics     │  │ • Exports       │  │             │ │
│  └─────────────────┘  └─────────────────┘  └─────────────┘ │
└──────────────────────────────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│                  INFRASTRUCTURE LAYER                         │
│  • AWS VPC (Network Isolation)                               │
│  • AWS CloudWatch (Monitoring & Logging)                     │
│  • AWS KMS (Encryption Key Management)                       │
│  • AWS IAM (Identity & Access Management)                    │
│  • AWS CloudFront (CDN for static assets)                    │
│  • AWS Route 53 (DNS Management)                             │
└──────────────────────────────────────────────────────────────┘
```

### 2.2 Component Architecture

#### 2.2.1 Invoice Parser Service

**Purpose:** Extract structured data from various invoice formats

**Components:**
- **Excel Parser:** Uses `openpyxl` to read .xlsx files
- **JSON Parser:** Validates and normalizes GST JSON schema
- **XML Parser:** Handles UBL and custom XML formats
- **PDF Parser:** Uses `PyPDF2` + Amazon Bedrock for OCR and extraction

**Flow:**
```
Upload File → Detect Format → Parse Content → Extract Fields
    ↓              ↓              ↓               ↓
  S3 Store    Format Router   Field Mapper   Validation
```

**Technology:**
- Python: `openpyxl`, `xmltodict`, `PyPDF2`, `json`
- AWS: Bedrock (for PDF OCR), S3 (storage)

#### 2.2.2 Validation Engine Service

**Purpose:** Validate invoices against GST compliance rules

**Validation Layers:**

1. **Schema Validation**
   - Check mandatory fields presence
   - Validate data types and formats
   - Check field length constraints

2. **Business Rule Validation**
   - GSTIN checksum verification
   - HSN code format validation
   - Date range checks
   - Invoice number sequence

3. **Compliance Validation**
   - HSN-GST rate mapping
   - Place of supply rules
   - Tax calculation verification
   - Transaction type rules

4. **AI-Powered Validation (Bedrock)**
   - Contextual anomaly detection
   - Historical pattern matching
   - Industry-specific checks

**Flow:**
```
Invoice Data → Schema Check → Business Rules → Compliance Check
                    ↓               ↓                ↓
              If Invalid     If Invalid        If Invalid
                    ↓               ↓                ↓
              Error List ← Error List ← Error List
                              ↓
                         AI Explanation
                              ↓
                    Final Validation Result
```

**Technology:**
- Python: `pydantic` (validation), `sqlalchemy` (rules DB)
- AWS: Bedrock (AI validation), RDS (rules storage)

#### 2.2.3 AI Assistant Service

**Purpose:** Conversational GST compliance assistant

**Architecture:**
```
User Query → Intent Recognition → Context Retrieval → Response Generation
                  ↓                      ↓                    ↓
            (Amazon Q)           (Knowledge Base)      (Amazon Bedrock)
                                       ↓
                            ┌──────────┴──────────┐
                            │  GST Rules DB       │
                            │  FAQs               │
                            │  Notifications      │
                            │  Case Studies       │
                            └─────────────────────┘
```

**Features:**
- Multi-turn conversations
- Context awareness (last 10 messages)
- Multilingual (Hindi/English)
- Code examples (HSN lookup)
- Citation of GST notifications

**Technology:**
- Amazon Q: Conversational AI
- Amazon Bedrock: Response generation
- Vector Database: Knowledge base embeddings
- Redis: Conversation history cache

#### 2.2.4 Bulk Processing Service

**Purpose:** Process multiple invoices in parallel

**Architecture:**
```
Upload Files → S3 Bucket → S3 Event → Lambda Trigger
                              ↓
                    Spawn Multiple Lambdas
                    (Fan-out pattern)
                              ↓
         ┌──────────┬─────────┼─────────┬──────────┐
         ↓          ↓         ↓         ↓          ↓
    Lambda 1   Lambda 2   Lambda 3   ...   Lambda N
    (Invoice 1) (Invoice 2) (Invoice 3)    (Invoice N)
         ↓          ↓         ↓         ↓          ↓
         └──────────┴─────────┼─────────┴──────────┘
                              ↓
                      Aggregation Lambda
                              ↓
                     Consolidated Report
```

**Processing Flow:**
1. User uploads ZIP/folder
2. Files stored in S3
3. S3 trigger invokes coordinator Lambda
4. Coordinator spawns worker Lambdas (max 100 concurrent)
5. Each worker processes one invoice
6. Results written to DynamoDB/RDS
7. Aggregator generates final report
8. User notified via webhook/email

**Technology:**
- AWS Lambda: Serverless processing
- AWS S3: File storage and event triggers
- AWS SQS: Message queue for coordination
- AWS Step Functions: Workflow orchestration

---

## 3. Data Design

### 3.1 Database Schema (PostgreSQL)

#### Table: `users`
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(255) NOT NULL,
    company_name VARCHAR(255),
    gstin VARCHAR(15),
    phone VARCHAR(15),
    language_preference VARCHAR(10) DEFAULT 'en',
    role VARCHAR(20) DEFAULT 'user', -- admin, user, viewer
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    is_active BOOLEAN DEFAULT true
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_gstin ON users(gstin);
```

#### Table: `invoices`
```sql
CREATE TABLE invoices (
    invoice_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id) ON DELETE CASCADE,
    
    -- Invoice Details
    invoice_number VARCHAR(50) NOT NULL,
    invoice_date DATE NOT NULL,
    invoice_type VARCHAR(20) NOT NULL, -- B2B, B2C, EXPORT, IMPORT
    
    -- Party Details
    gstin_seller VARCHAR(15) NOT NULL,
    gstin_buyer VARCHAR(15),
    seller_name VARCHAR(255),
    buyer_name VARCHAR(255),
    place_of_supply VARCHAR(2), -- State code
    
    -- Financial Details
    total_taxable_value DECIMAL(15, 2),
    total_cgst DECIMAL(15, 2),
    total_sgst DECIMAL(15, 2),
    total_igst DECIMAL(15, 2),
    total_cess DECIMAL(15, 2),
    total_amount DECIMAL(15, 2),
    
    -- Validation Details
    validation_status VARCHAR(20) DEFAULT 'pending', -- valid, invalid, pending
    error_count INTEGER DEFAULT 0,
    warning_count INTEGER DEFAULT 0,
    
    -- Metadata
    file_format VARCHAR(10), -- xlsx, json, xml, pdf
    file_path VARCHAR(500), -- S3 path
    raw_data JSONB, -- Original invoice data
    validated_data JSONB, -- After validation
    errors JSONB, -- List of errors
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT check_invoice_type CHECK (invoice_type IN ('B2B', 'B2C', 'EXPORT', 'IMPORT')),
    CONSTRAINT check_validation_status CHECK (validation_status IN ('valid', 'invalid', 'pending'))
);

CREATE INDEX idx_invoices_user_id ON invoices(user_id);
CREATE INDEX idx_invoices_number ON invoices(invoice_number);
CREATE INDEX idx_invoices_date ON invoices(invoice_date);
CREATE INDEX idx_invoices_status ON invoices(validation_status);
CREATE INDEX idx_invoices_gstin_seller ON invoices(gstin_seller);
```

#### Table: `invoice_items`
```sql
CREATE TABLE invoice_items (
    item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id UUID REFERENCES invoices(invoice_id) ON DELETE CASCADE,
    
    -- Item Details
    item_number INTEGER NOT NULL,
    item_name VARCHAR(255) NOT NULL,
    hsn_code VARCHAR(8) NOT NULL,
    description TEXT,
    
    -- Quantity & Pricing
    quantity DECIMAL(15, 3) NOT NULL,
    unit VARCHAR(50),
    unit_price DECIMAL(15, 2) NOT NULL,
    discount DECIMAL(15, 2) DEFAULT 0,
    
    -- Tax Details
    taxable_value DECIMAL(15, 2) NOT NULL,
    gst_rate DECIMAL(5, 2) NOT NULL,
    cgst DECIMAL(15, 2),
    sgst DECIMAL(15, 2),
    igst DECIMAL(15, 2),
    cess DECIMAL(15, 2),
    
    -- Total
    total_amount DECIMAL(15, 2) NOT NULL,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_items_invoice_id ON invoice_items(invoice_id);
CREATE INDEX idx_items_hsn_code ON invoice_items(hsn_code);
```

#### Table: `gst_rules`
```sql
CREATE TABLE gst_rules (
    rule_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    hsn_code VARCHAR(8) UNIQUE NOT NULL,
    description TEXT NOT NULL,
    category VARCHAR(100),
    
    -- GST Rates
    gst_rate DECIMAL(5, 2) NOT NULL,
    cgst_rate DECIMAL(5, 2),
    sgst_rate DECIMAL(5, 2),
    igst_rate DECIMAL(5, 2),
    cess_applicable BOOLEAN DEFAULT false,
    cess_rate DECIMAL(5, 2),
    
    -- Applicability
    effective_from DATE NOT NULL,
    effective_to DATE,
    notification_number VARCHAR(100),
    
    -- Metadata
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_gst_rules_hsn ON gst_rules(hsn_code);
CREATE INDEX idx_gst_rules_category ON gst_rules(category);
CREATE INDEX idx_gst_rules_active ON gst_rules(is_active);
```

#### Table: `validation_errors`
```sql
CREATE TABLE validation_errors (
    error_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    invoice_id UUID REFERENCES invoices(invoice_id) ON DELETE CASCADE,
    
    -- Error Details
    error_code VARCHAR(50) NOT NULL,
    error_type VARCHAR(50) NOT NULL, -- schema, business, compliance
    field_name VARCHAR(100),
    current_value TEXT,
    expected_value TEXT,
    severity VARCHAR(20) DEFAULT 'high', -- high, medium, low
    
    -- AI Explanation
    ai_explanation TEXT,
    suggested_fix TEXT,
    
    -- Resolution
    is_resolved BOOLEAN DEFAULT false,
    resolved_at TIMESTAMP,
    resolution_method VARCHAR(50), -- auto, manual
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_errors_invoice_id ON validation_errors(invoice_id);
CREATE INDEX idx_errors_code ON validation_errors(error_code);
CREATE INDEX idx_errors_resolved ON validation_errors(is_resolved);
```

#### Table: `chat_conversations`
```sql
CREATE TABLE chat_conversations (
    conversation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id) ON DELETE CASCADE,
    session_id VARCHAR(255) NOT NULL,
    
    -- Message Details
    message_type VARCHAR(20) NOT NULL, -- user, assistant, system
    message_text TEXT NOT NULL,
    
    -- Context
    context JSONB, -- Related invoice, rules, etc.
    
    -- Metadata
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_chat_user_id ON chat_conversations(user_id);
CREATE INDEX idx_chat_session_id ON chat_conversations(session_id);
```

#### Table: `analytics_events`
```sql
CREATE TABLE analytics_events (
    event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id) ON DELETE SET NULL,
    
    -- Event Details
    event_type VARCHAR(50) NOT NULL, -- invoice_uploaded, validated, error_fixed
    event_data JSONB,
    
    -- Metadata
    ip_address INET,
    user_agent TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_analytics_user_id ON analytics_events(user_id);
CREATE INDEX idx_analytics_type ON analytics_events(event_type);
CREATE INDEX idx_analytics_created_at ON analytics_events(created_at);
```

### 3.2 Data Flow Diagrams

#### 3.2.1 Invoice Validation Flow

```
┌─────────────┐
│ User Upload │
│   Invoice   │
└──────┬──────┘
       │
       ▼
┌──────────────────┐
│ Upload to S3     │ ← Store file for processing
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Parse Invoice    │ ← Extract fields (Bedrock)
│ Create Record    │ ← Insert into `invoices` table
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Fetch GST Rules  │ ← Query `gst_rules` table
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Validate Schema  │ ← Check mandatory fields
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Validate Rules   │ ← Business logic checks
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ AI Validation    │ ← Bedrock contextual check
└──────┬───────────┘
       │
       ▼
    Errors? ──Yes──► ┌──────────────────┐
       │              │ Generate AI      │ ← Bedrock explanation
       No             │ Explanations     │
       │              └────────┬─────────┘
       │                       │
       │              ┌────────▼─────────┐
       │              │ Store Errors     │ ← Insert `validation_errors`
       │              └────────┬─────────┘
       │                       │
       ▼◄──────────────────────┘
┌──────────────────┐
│ Update Status    │ ← Update `invoices.validation_status`
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Return Result    │ ← Display to user
│ to User          │
└──────────────────┘
```

#### 3.2.2 Chat Assistant Flow

```
┌─────────────┐
│ User Query  │ (e.g., "What HSN for rice?")
└──────┬──────┘
       │
       ▼
┌──────────────────┐
│ Save Message     │ ← Insert `chat_conversations`
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Fetch Context    │ ← Get last 10 messages (Redis)
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Query Knowledge  │ ← Search `gst_rules` by keyword
│ Base             │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Amazon Q         │ ← Intent recognition + RAG
│ Process Query    │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Bedrock Generate │ ← Natural language response
│ Response         │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Save Response    │ ← Insert `chat_conversations`
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│ Return to User   │ ← Display in chat UI
└──────────────────┘
```

---

## 4. API Design

### 4.1 RESTful API Endpoints

#### Base URL: `https://api.invoiceai.pro/v1`

#### 4.1.1 Authentication

**POST /auth/register**
```json
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "full_name": "John Doe",
  "company_name": "ABC Pvt Ltd",
  "gstin": "29AABCU9603R1ZV"
}

Response (201):
{
  "user_id": "uuid",
  "email": "user@example.com",
  "message": "Registration successful. Please verify email."
}
```

**POST /auth/login**
```json
Request:
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}

Response (200):
{
  "access_token": "jwt_token",
  "refresh_token": "refresh_token",
  "token_type": "bearer",
  "expires_in": 86400
}
```

#### 4.1.2 Invoice Validation

**POST /invoices/validate**
```json
Request (multipart/form-data):
{
  "file": <invoice.xlsx>,
  "language": "en" // or "hi"
}

Response (200):
{
  "invoice_id": "uuid",
  "validation_status": "invalid",
  "error_count": 3,
  "warning_count": 1,
  "errors": [
    {
      "error_id": "uuid",
      "field_name": "items[0].hsn_code",
      "error_type": "compliance",
      "current_value": "123",
      "expected_value": "1001",
      "severity": "high",
      "ai_explanation": "HSN code must be 4 or 8 digits. For wheat products, use HSN 1001.",
      "suggested_fix": "Change HSN code to 1001"
    }
  ],
  "invoice_data": { /* parsed invoice */ }
}
```

**GET /invoices/{invoice_id}**
```json
Response (200):
{
  "invoice_id": "uuid",
  "invoice_number": "INV/2025/001",
  "invoice_date": "2025-02-13",
  "validation_status": "valid",
  "total_amount": 5250.00,
  "created_at": "2025-02-13T10:30:00Z"
}
```

**GET /invoices**
Query params: `?page=1&limit=20&status=valid&from_date=2025-01-01&to_date=2025-02-13`

```json
Response (200):
{
  "total": 150,
  "page": 1,
  "limit": 20,
  "invoices": [
    {
      "invoice_id": "uuid",
      "invoice_number": "INV/2025/001",
      "invoice_date": "2025-02-13",
      "validation_status": "valid",
      "total_amount": 5250.00
    }
  ]
}
```

#### 4.1.3 Bulk Processing

**POST /invoices/bulk**
```json
Request (multipart/form-data):
{
  "files": [<invoice1.xlsx>, <invoice2.json>, <invoice3.xml>]
}

Response (202 Accepted):
{
  "job_id": "uuid",
  "status": "processing",
  "total_files": 3,
  "message": "Bulk processing started. Check status at /jobs/{job_id}"
}
```

**GET /jobs/{job_id}**
```json
Response (200):
{
  "job_id": "uuid",
  "status": "completed", // processing, completed, failed
  "total_files": 3,
  "processed": 3,
  "valid": 2,
  "invalid": 1,
  "results": [
    {
      "filename": "invoice1.xlsx",
      "invoice_id": "uuid",
      "status": "valid"
    },
    {
      "filename": "invoice2.json",
      "invoice_id": "uuid",
      "status": "invalid",
      "error_count": 2
    }
  ],
  "report_url": "https://s3.amazonaws.com/reports/job-uuid.pdf"
}
```

#### 4.1.4 AI Assistant

**POST /chat/query**
```json
Request:
{
  "message": "What HSN code for dairy products?",
  "language": "en",
  "session_id": "uuid"
}

Response (200):
{
  "response": "Dairy products use different HSN codes: Fresh milk (0401), Cream (0402), Yogurt (0403), Cheese (0406).",
  "context": {
    "hsn_codes": ["0401", "0402", "0403", "0406"],
    "related_rules": [/* GST rules */]
  },
  "follow_up_questions": [
    "Tell me GST rates for dairy",
    "What about paneer?"
  ]
}
```

#### 4.1.5 Analytics

**GET /analytics/dashboard**
```json
Response (200):
{
  "total_invoices": 1247,
  "compliance_score": 94,
  "errors_prevented": 156,
  "time_saved_hours": 85,
  "top_errors": [
    {
      "error_type": "wrong_hsn_code",
      "count": 45,
      "percentage": 35
    }
  ],
  "trend": [
    {"date": "2025-01-01", "invoices": 50, "errors": 10},
    {"date": "2025-01-02", "invoices": 55, "errors": 8}
  ]
}
```

### 4.2 WebSocket API (Future)

**Real-time Updates:**
```
ws://api.invoiceai.pro/ws/notifications

Events:
- invoice.validated
- bulk.completed
- rule.updated
```

---

## 5. Security Design

### 5.1 Authentication & Authorization

**Authentication Flow:**
```
User Login → Credentials Validated → JWT Generated
                                          ↓
                               ┌──────────┴──────────┐
                               │  Access Token       │
                               │  (15 min expiry)    │
                               │  + Refresh Token    │
                               │  (7 days expiry)    │
                               └─────────────────────┘
```

**Authorization Matrix:**

| Resource | Admin | User | Viewer |
|----------|-------|------|--------|
| Upload Invoice | ✅ | ✅ | ❌ |
| View Invoice | ✅ | ✅ (own) | ✅ (own) |
| Delete Invoice | ✅ | ✅ (own) | ❌ |
| Update Rules | ✅ | ❌ | ❌ |
| View Analytics | ✅ | ✅ (own) | ✅ (own) |
| Manage Users | ✅ | ❌ | ❌ |

### 5.2 Data Encryption

**Encryption at Rest:**
- Database: AWS RDS encryption (AES-256)
- Files: AWS S3 server-side encryption (SSE-KMS)
- Keys: AWS KMS managed keys

**Encryption in Transit:**
- HTTPS/TLS 1.3 for all API calls
- Certificate: AWS Certificate Manager

**PII Data Handling:**
- GSTIN: Encrypted in database
- Email: Hashed for search, encrypted for storage
- Phone: Encrypted
- Passwords: Bcrypt hashing (cost factor 12)

### 5.3 DPDPA 2023 Compliance

**Data Protection Measures:**
1. **Consent Management:** Explicit user consent for data processing
2. **Data Minimization:** Collect only necessary fields
3. **Right to Access:** Users can download their data
4. **Right to Erasure:** Users can delete their account and data
5. **Data Portability:** Export in standard formats (JSON, CSV)
6. **Breach Notification:** Alert users within 72 hours
7. **Data Localization:** All data stored in AWS India regions

### 5.4 Input Validation

**All inputs validated for:**
- SQL injection prevention (parameterized queries)
- XSS prevention (output encoding)
- File upload restrictions (type, size, virus scan)
- Rate limiting (100 requests/hour for free tier)
- CSRF tokens for state-changing operations

---

## 6. Performance Design

### 6.1 Caching Strategy

**Cache Layers:**

1. **Application Cache (Redis):**
   - GST rules: 24-hour TTL
   - User sessions: Session lifetime
   - API responses: 5-minute TTL
   - Chat context: 1-hour TTL

2. **CDN Cache (CloudFront):**
   - Static assets: 30-day TTL
   - API responses (GET): 1-minute TTL

3. **Database Query Cache:**
   - Common queries cached in PostgreSQL

**Cache Invalidation:**
- GST rules: Manual invalidation on updates
- User data: Invalidate on user actions
- Invoice data: Invalidate on validation

### 6.2 Load Balancing

**Strategy:**
- AWS Application Load Balancer (ALB)
- Round-robin distribution
- Health checks every 30 seconds
- Auto-scaling based on CPU (> 70%) or memory (> 80%)

**Auto-scaling Rules:**
- Scale up: Add instance if CPU > 70% for 5 minutes
- Scale down: Remove instance if CPU < 30% for 10 minutes
- Min instances: 2 (high availability)
- Max instances: 10 (cost control)

### 6.3 Database Optimization

**Indexing:**
- Primary keys: All tables
- Foreign keys: All relationships
- Search fields: email, GSTIN, invoice_number, HSN codes
- Date fields: created_at, invoice_date

**Query Optimization:**
- Use EXPLAIN ANALYZE for slow queries
- Pagination for large result sets
- Database connection pooling (max 20 connections)
- Read replicas for analytics queries

**Partitioning:**
- Invoices table: Partition by invoice_date (monthly)
- Analytics events: Partition by created_at (monthly)

---

## 7. Deployment Design

### 7.1 Infrastructure as Code

**Tool:** Terraform

**Resources:**
```hcl
# VPC
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

# RDS PostgreSQL
resource "aws_db_instance" "invoiceai_db" {
  engine         = "postgres"
  engine_version = "15.4"
  instance_class = "db.t3.medium"
  allocated_storage = 100
  multi_az       = true
}

# S3 Bucket
resource "aws_s3_bucket" "invoices" {
  bucket = "invoiceai-invoices"
  versioning {
    enabled = true
  }
}

# Lambda Function
resource "aws_lambda_function" "bulk_processor" {
  function_name = "bulk-invoice-processor"
  runtime       = "python3.11"
  handler       = "main.handler"
  memory_size   = 1024
  timeout       = 300
}
```

### 7.2 CI/CD Pipeline

**Tool:** GitHub Actions

**Stages:**
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
      - name: Install dependencies
      - name: Run tests (pytest)
      - name: Code coverage (> 80%)
      - name: Linting (flake8, black)

  build:
    needs: test
    steps:
      - name: Build Docker image
      - name: Push to ECR

  deploy:
    needs: build
    steps:
      - name: Deploy to ECS
      - name: Run smoke tests
      - name: Health check
```

### 7.3 Monitoring & Alerting

**CloudWatch Metrics:**
- API response time (target: < 2s)
- Error rate (target: < 1%)
- Database connections
- Lambda invocations
- S3 storage usage

**Alerts:**
- Error rate > 5% → Email + Slack
- Response time > 5s → Email
- Database CPU > 80% → Scaling trigger
- Failed Lambda > 10 → Investigation

**Logging:**
- Application logs: CloudWatch Logs
- Access logs: ALB logs to S3
- Audit logs: Separate log group

---

## 8. Testing Strategy

### 8.1 Unit Testing

**Coverage:** > 80%

**Key Areas:**
- Invoice parser functions
- Validation rule functions
- GST calculation functions
- Error generation functions

**Tool:** Pytest

```python
def test_parse_invoice_excel():
    parser = InvoiceParser()
    result = parser.parse_excel("test_invoice.xlsx")
    assert result['invoice_number'] == "INV/2025/001"
    assert len(result['items']) == 3

def test_validate_gstin():
    validator = GSTValidator()
    result = validator.validate_gstin("29AABCU9603R1ZV")
    assert result == True

def test_calculate_gst():
    calculator = GSTCalculator()
    result = calculator.calculate(
        taxable_value=1000,
        gst_rate=18,
        transaction_type="intrastate"
    )
    assert result['cgst'] == 90
    assert result['sgst'] == 90
```

### 8.2 Integration Testing

**Test Scenarios:**
1. Upload invoice → Parse → Validate → Store
2. Bulk upload → Process → Generate report
3. Chat query → Bedrock → Response
4. API authentication → Request → Response

**Tool:** Pytest + Docker Compose (test DB, Redis)

### 8.3 End-to-End Testing

**User Flows:**
1. Register → Login → Upload invoice → View results
2. Upload multiple invoices → Check bulk status → Download report
3. Ask chat question → Get answer → Follow-up question

**Tool:** Selenium / Playwright

### 8.4 Performance Testing

**Load Testing:**
- 1,000 concurrent users
- 10,000 invoices per hour
- Average response time < 3s

**Tool:** Apache JMeter / Locust

**Stress Testing:**
- Gradual load increase until failure
- Identify breaking point
- Verify auto-scaling

### 8.5 Security Testing

**Tests:**
- SQL injection attempts
- XSS payloads
- Unauthorized access attempts
- File upload vulnerabilities
- API rate limiting

**Tool:** OWASP ZAP

---

## 9. Error Handling & Recovery

### 9.1 Error Categories

**1. User Errors (4xx):**
- 400 Bad Request: Invalid input
- 401 Unauthorized: Missing/invalid token
- 403 Forbidden: Insufficient permissions
- 404 Not Found: Resource doesn't exist
- 429 Too Many Requests: Rate limit exceeded

**2. Server Errors (5xx):**
- 500 Internal Server Error: Unexpected error
- 502 Bad Gateway: Upstream service failure
- 503 Service Unavailable: Maintenance mode
- 504 Gateway Timeout: Request timeout

### 9.2 Recovery Strategies

**Transient Failures:**
- Automatic retry with exponential backoff
- Max 3 retries
- Circuit breaker pattern for downstream services

**Database Failures:**
- Connection pool recovery
- Read replica failover
- Automated RDS failover (Multi-AZ)

**AWS Service Failures:**
- Bedrock: Fallback to cached responses
- Lambda: DLQ for failed invocations
- S3: Versioning for data recovery

### 9.3 Logging Strategy

**Log Levels:**
- DEBUG: Detailed diagnostic info (dev only)
- INFO: General informational messages
- WARN: Warning messages (degraded but functional)
- ERROR: Error events (requires attention)
- CRITICAL: Critical failures (immediate action)

**Log Format:**
```json
{
  "timestamp": "2025-02-13T10:30:00Z",
  "level": "ERROR",
  "service": "validation-engine",
  "message": "Failed to validate invoice",
  "invoice_id": "uuid",
  "error": "HSN code not found in database",
  "stack_trace": "...",
  "user_id": "uuid"
}
```

---

## 10. Future Enhancements

### Phase 2 (Post-Hackathon, 3 months)

1. **Direct GST Portal Integration**
   - Auto-submit validated invoices
   - Fetch IRN (Invoice Reference Number)
   - Download signed invoices

2. **Mobile Applications**
   - Native Android app
   - Native iOS app
   - Offline mode with sync

3. **Advanced Analytics**
   - Predictive compliance scoring
   - Supplier risk analysis
   - Audit preparation reports

### Phase 3 (6 months)

1. **International Compliance**
   - Peppol (UAE, Singapore)
   - KSeF (Poland)
   - E-invoicing standards (EU)

2. **Blockchain Integration**
   - Immutable audit trail
   - Smart contracts for auto-validation
   - Decentralized storage

3. **API Marketplace**
   - Public API with tiered pricing
   - Zapier integration
   - Make.com connectors

### Phase 4 (12 months)

1. **AI-Powered Features**
   - Auto-categorization of expenses
   - Fraud detection (duplicate invoices)
   - Anomaly detection (unusual patterns)

2. **Collaboration Tools**
   - Multi-user access
   - Approval workflows
   - Real-time collaboration

3. **Enterprise Features**
   - Custom compliance rules
   - White-label solution
   - On-premise deployment option

---

## 11. Appendices

### Appendix A: Technology Versions

| Technology | Version |
|------------|---------|
| Python | 3.11+ |
| PostgreSQL | 15.4 |
| Redis | 7.0 |
| Streamlit | 1.30+ |
| FastAPI | 0.109+ |
| Boto3 | 1.34+ |
| Docker | 24.0+ |

### Appendix B: AWS Service Configuration

**Amazon Bedrock:**
- Model: `anthropic.claude-3-5-sonnet-20241022-v2:0`
- Region: `ap-south-1` (Mumbai)
- Max tokens: 4096
- Temperature: 0.3 (for consistent explanations)

**Amazon Q:**
- Application: GST Compliance Assistant
- Data source: GST knowledge base (vectorized)
- Region: `ap-south-1`

**AWS Lambda:**
- Runtime: Python 3.11
- Memory: 1024 MB
- Timeout: 300 seconds (5 minutes)
- Concurrency: 100

**AWS RDS:**
- Instance: db.t3.medium (2 vCPU, 4 GB RAM)
- Storage: 100 GB SSD
- Multi-AZ: Yes
- Backup retention: 7 days

### Appendix C: Glossary

See requirements.md Appendix C for complete glossary.

---

**Document End**

**Approval:**
- System Architect: Prince Kumar
- Reviewed: [Date]
- Approved: [Date]

**Version History:**
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-02-13 | Prince Kumar | Initial design document |

---

**Contact:**
For questions about this design, contact:
- Email: prince.kumar@invoiceai.pro
- GitHub: @princekumar/invoiceai-pro
