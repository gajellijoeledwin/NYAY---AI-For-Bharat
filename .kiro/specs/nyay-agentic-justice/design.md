# NYAY - System Design Document

## 1. System Overview

NYAY is a serverless, agentic legal assistance platform that enables rural Indian citizens to file formal legal petitions through WhatsApp. The system leverages AWS AI services to provide multimodal input processing, intelligent conversation management, legal knowledge retrieval, and automated document generation.

### 1.1 Design Principles

- **Zero-Install Access**: WhatsApp-only interface requiring no app downloads
- **Serverless-First**: Scale-to-zero architecture for cost efficiency
- **Privacy-by-Design**: Ephemeral storage and automatic PII redaction
- **Accessibility-First**: Voice and image input for illiterate users
- **Legal Accuracy**: RAG-based citation of actual Indian legal statutes

## 2. System Architecture

### 2.1 High-Level Architecture

```
┌─────────────────┐
│  WhatsApp User  │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                    WhatsApp Business API                     │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                   Amazon API Gateway (REST)                  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              AWS Lambda: Webhook Handler                     │
│  - Validates webhook signature                               │
│  - Routes to appropriate handler                             │
└────────┬────────────────────────────────────────────────────┘
         │
         ├──────────────────┬──────────────────┬───────────────┐
         ▼                  ▼                  ▼               ▼
┌────────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐
│ Text Message   │  │ Voice Message│  │ Image Message│  │ Status      │
│ Handler Lambda │  │ Handler      │  │ Handler      │  │ Handler     │
└───────┬────────┘  └──────┬───────┘  └──────┬───────┘  └─────────────┘
        │                  │                  │
        │                  ▼                  │
        │          ┌──────────────┐           │
        │          │ Amazon       │           │
        │          │ Transcribe   │           │
        │          └──────┬───────┘           │
        │                 │                   │
        └─────────────────┴───────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│              Amazon Bedrock Agent                            │
│  - Manages conversation state                                │
│  - Orchestrates multi-turn dialogue                          │
│  - Invokes action groups                                     │
└────────┬────────────────────────────────────────────────────┘
         │
         ├──────────────────┬──────────────────┬───────────────┐
         ▼                  ▼                  ▼               ▼
┌────────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐
│ Image Analysis │  │ Legal Search │  │ Generate PDF │  │ Save        │
│ Action Group   │  │ Action Group │  │ Action Group │  │ Grievance   │
│                │  │              │  │              │  │ Action Group│
└───────┬────────┘  └──────┬───────┘  └──────┬───────┘  └──────┬──────┘
        │                  │                  │                 │
        ▼                  ▼                  │                 ▼
┌──────────────┐  ┌──────────────┐           │         ┌──────────────┐
│ Claude 3     │  │ Bedrock      │           │         │  DynamoDB    │
│ Sonnet       │  │ Knowledge    │           │         │  Grievances  │
│ (Vision)     │  │ Base         │           │         │  Table       │
└──────────────┘  └──────┬───────┘           │         └──────────────┘
                         │                   │
                         ▼                   ▼
                  ┌──────────────┐   ┌──────────────┐
                  │ OpenSearch   │   │ PDF Lambda   │
                  │ Serverless   │   │ (ReportLab)  │
                  └──────────────┘   └──────┬───────┘
                                            │
                                            ▼
                                     ┌──────────────┐
                                     │  S3 Bucket   │
                                     │  (PDFs)      │
                                     └──────────────┘
```

### 2.2 Component Descriptions

#### 2.2.1 WhatsApp Integration Layer
- **Technology**: WhatsApp Business API (Cloud API or On-Premises)
- **Webhook Endpoint**: API Gateway → Lambda
- **Message Types Supported**: Text, Audio, Image, Document
- **Security**: Webhook signature verification using app secret

#### 2.2.2 API Gateway
- **Type**: REST API
- **Endpoints**:
  - `POST /webhook` - Receives WhatsApp messages
  - `GET /webhook` - Webhook verification
- **Features**: Request validation, throttling, API keys

#### 2.2.3 Lambda Functions

**Webhook Handler Lambda**
- Runtime: Python 3.11
- Memory: 512 MB
- Timeout: 30 seconds
- Responsibilities:
  - Validate WhatsApp webhook signatures
  - Parse incoming message payloads
  - Route to specialized handlers
  - Return 200 OK immediately to WhatsApp

**Text Message Handler Lambda**
- Runtime: Python 3.11
- Memory: 1024 MB
- Timeout: 60 seconds
- Responsibilities:
  - Extract text content
  - Invoke Bedrock Agent with user message
  - Handle agent responses
  - Send reply via WhatsApp API

**Voice Message Handler Lambda**
- Runtime: Python 3.11
- Memory: 1024 MB
- Timeout: 120 seconds
- Responsibilities:
  - Download audio file from WhatsApp CDN
  - Transcribe using Amazon Transcribe (Hindi/regional languages)
  - Pass transcribed text to Bedrock Agent
  - Delete audio file after processing

**Image Message Handler Lambda**
- Runtime: Python 3.11
- Memory: 2048 MB
- Timeout: 120 seconds
- Responsibilities:
  - Download image from WhatsApp CDN
  - Store temporarily in S3 (ephemeral bucket with 1-hour lifecycle)
  - Pass S3 URI to Bedrock Agent
  - Trigger image analysis action group

**PDF Generation Lambda**
- Runtime: Python 3.11
- Memory: 3008 MB
- Timeout: 300 seconds
- Layers: ReportLab, Pillow
- Responsibilities:
  - Generate formatted legal petition PDF
  - Include user details, grievance description, legal citations
  - Store in S3 with 7-day expiration
  - Generate pre-signed URL (24-hour validity)
  - Return URL to agent

#### 2.2.4 Amazon Bedrock Agent

**Agent Configuration**
- Foundation Model: Claude 3 Sonnet
- Instruction: "You are NYAY, a legal assistant for rural Indian citizens. Your role is to gather complete information about their grievance, analyze evidence, search relevant laws, and draft a formal petition. Always ask follow-up questions if information is missing. Be empathetic and use simple language."

**Action Groups**

1. **analyze_image**
   - Lambda: Image Analysis Lambda
   - Purpose: Analyze uploaded photos for evidence
   - Input: S3 URI of image
   - Output: Structured description of image content

2. **search_legal_knowledge**
   - Lambda: Legal Search Lambda
   - Purpose: Query Indian legal statutes
   - Input: Query string
   - Output: Relevant legal sections with citations

3. **generate_petition_pdf**
   - Lambda: PDF Generation Lambda
   - Purpose: Create final petition document
   - Input: Structured grievance data
   - Output: Pre-signed S3 URL

4. **save_grievance**
   - Lambda: Save Grievance Lambda
   - Purpose: Store anonymized grievance data
   - Input: Grievance metadata
   - Output: Confirmation

**Session Management**
- Session ID: WhatsApp phone number
- Session Timeout: 30 minutes
- State Storage: Bedrock Agent built-in session management

#### 2.2.5 Amazon Bedrock Knowledge Base

**Configuration**
- Vector Database: Amazon OpenSearch Serverless
- Embedding Model: Amazon Titan Embeddings G1 - Text
- Data Source: S3 bucket containing legal documents
- Chunking Strategy: Fixed-size (1000 tokens, 200 overlap)

**Legal Document Corpus**
- Indian Penal Code (IPC)
- Right to Information Act (RTI)
- Consumer Protection Act
- Motor Vehicles Act
- Relevant state-level acts
- Format: Markdown/Text files with section numbers

**Retrieval Configuration**
- Number of results: 5
- Similarity threshold: 0.7
- Metadata filtering: By act name, section number

#### 2.2.6 Data Storage

**DynamoDB Tables**

1. **Grievances Table**
   - Partition Key: `grievance_id` (UUID)
   - Sort Key: `created_at` (ISO timestamp)
   - Attributes:
     - `user_phone_hash` (SHA-256 of phone number)
     - `district`
     - `category` (infrastructure, corruption, etc.)
     - `status` (draft, submitted, resolved)
     - `legal_sections` (list of cited laws)
     - `sentiment_score`
   - GSI: `district-created_at-index` for analytics
   - TTL: None (permanent for analytics)

2. **Sessions Table**
   - Partition Key: `session_id` (phone number)
   - Attributes:
     - `conversation_state` (JSON)
     - `last_activity` (timestamp)
   - TTL: 1 hour after last_activity

**S3 Buckets**

1. **Legal Documents Bucket**
   - Purpose: Source for Knowledge Base
   - Versioning: Enabled
   - Encryption: SSE-S3

2. **Generated PDFs Bucket**
   - Purpose: Store petition PDFs
   - Lifecycle: Delete after 7 days
   - Encryption: SSE-S3
   - CORS: Enabled for pre-signed URLs

3. **Ephemeral Media Bucket**
   - Purpose: Temporary storage for user images/audio
   - Lifecycle: Delete after 1 hour
   - Encryption: SSE-S3

#### 2.2.7 Amazon QuickSight

**Data Source**: DynamoDB Grievances Table (via Athena)

**Dashboards**
1. **Civic Heatmap**
   - Visualization: Map of India with district-level color coding
   - Metric: Grievance count per district
   - Filters: Date range, category

2. **Category Breakdown**
   - Visualization: Pie chart
   - Metric: Grievance distribution by category

3. **Trend Analysis**
   - Visualization: Line chart
   - Metric: Grievances over time

**Access Control**: IAM-based, restricted to government administrators

## 3. Data Flow Diagrams

### 3.1 Text Message Flow

```
User sends text → WhatsApp API → API Gateway → Webhook Handler
→ Text Handler → Bedrock Agent → [Action Groups] → Response
→ Text Handler → WhatsApp API → User receives reply
```

### 3.2 Voice Message Flow

```
User sends voice → WhatsApp API → API Gateway → Webhook Handler
→ Voice Handler → Download audio → Transcribe (Amazon Transcribe)
→ Bedrock Agent → [Action Groups] → Response → WhatsApp API → User
```

### 3.3 Image Analysis Flow

```
User sends image → WhatsApp API → API Gateway → Webhook Handler
→ Image Handler → Download image → Store in S3 (ephemeral)
→ Bedrock Agent → analyze_image action → Claude 3 Sonnet (Vision)
→ Extract context → Continue conversation → Delete image after 1 hour
```

### 3.4 Petition Generation Flow

```
Agent collects all info → generate_petition_pdf action
→ PDF Lambda → Fetch legal citations from Knowledge Base
→ Generate PDF with ReportLab → Store in S3 → Generate pre-signed URL
→ Return URL to agent → Agent sends URL to user via WhatsApp
```

### 3.5 Analytics Flow

```
save_grievance action → Save Lambda → Anonymize data
→ Store in DynamoDB → QuickSight queries via Athena
→ District admin views dashboard
```

## 4. Security & Privacy Design

### 4.1 PII Protection

**Data Minimization**
- Only collect essential information for petition
- Do not store raw audio or images beyond processing
- Hash phone numbers before storing in DynamoDB

**Redaction Pipeline**
- Use Amazon Comprehend PII detection on transcribed text
- Redact Aadhaar numbers, bank accounts before analytics storage
- Store only anonymized data in Grievances table

**Ephemeral Storage**
- Audio files: Deleted immediately after transcription
- Images: S3 lifecycle policy deletes after 1 hour
- Session data: DynamoDB TTL expires after 1 hour

### 4.2 Authentication & Authorization

**WhatsApp Webhook Security**
- Verify `X-Hub-Signature-256` header on all incoming requests
- Use environment variable for webhook secret
- Reject requests with invalid signatures

**AWS IAM Policies**
- Least privilege for all Lambda execution roles
- S3 bucket policies restrict access to specific Lambda functions
- Bedrock Agent has read-only access to Knowledge Base

**API Gateway Security**
- API key required for webhook endpoint
- Rate limiting: 100 requests/second per IP
- AWS WAF rules to block malicious traffic

### 4.3 Data Encryption

**In Transit**
- TLS 1.2+ for all API calls
- WhatsApp Business API uses HTTPS

**At Rest**
- S3: SSE-S3 encryption
- DynamoDB: Encryption at rest enabled
- OpenSearch Serverless: Encryption enabled

## 5. Scalability & Performance

### 5.1 Concurrency Management

**Lambda Concurrency**
- Reserved concurrency: 50 per handler Lambda
- Provisioned concurrency: 5 for Webhook Handler (warm start)

**Bedrock Agent**
- Supports concurrent sessions (one per user)
- No explicit limit, scales automatically

**DynamoDB**
- On-demand capacity mode for auto-scaling
- Handles spiky traffic patterns

### 5.2 Performance Targets

- Webhook response: < 200ms (return 200 OK)
- Text message processing: < 5 seconds
- Voice transcription: < 15 seconds
- Image analysis: < 10 seconds
- PDF generation: < 20 seconds
- End-to-end petition creation: < 3 minutes

### 5.3 Cost Optimization

**Serverless Benefits**
- Pay only for actual usage
- Scale to zero during low traffic
- No idle infrastructure costs

**Estimated Monthly Cost (1000 users, 10 petitions/day)**
- Lambda: ~$50
- Bedrock (Claude 3 Sonnet): ~$200
- Transcribe: ~$30
- S3: ~$5
- DynamoDB: ~$10
- OpenSearch Serverless: ~$100
- **Total**: ~$395/month

## 6. Error Handling & Resilience

### 6.1 Retry Logic

**Lambda Invocations**
- Asynchronous invocations: 2 retries with exponential backoff
- DLQ: SQS queue for failed messages

**Bedrock Agent**
- Timeout: 60 seconds per action
- Retry on throttling: 3 attempts with exponential backoff

**WhatsApp API**
- Retry failed sends: 3 attempts
- Fallback: Log error, notify user of technical issue

### 6.2 Graceful Degradation

**Knowledge Base Unavailable**
- Agent continues conversation without legal citations
- Notifies user that citations may be incomplete

**Transcribe Failure**
- Ask user to send text message instead
- Provide helpful error message in local language

**PDF Generation Failure**
- Send petition content as plain text via WhatsApp
- Log error for manual review

### 6.3 Monitoring & Alerting

**CloudWatch Metrics**
- Lambda errors, duration, throttles
- Bedrock Agent invocation count, latency
- DynamoDB read/write capacity
- S3 request count

**CloudWatch Alarms**
- Lambda error rate > 5%
- Bedrock Agent latency > 30 seconds
- DynamoDB throttling events

**X-Ray Tracing**
- End-to-end request tracing
- Identify bottlenecks in multi-service calls

## 7. Deployment Architecture

### 7.1 Infrastructure as Code

**Tool**: AWS CDK (Python)

**Stacks**
1. **Networking Stack**: VPC, subnets (if needed for OpenSearch)
2. **Storage Stack**: S3 buckets, DynamoDB tables
3. **AI Stack**: Bedrock Agent, Knowledge Base, OpenSearch
4. **Compute Stack**: Lambda functions, API Gateway
5. **Analytics Stack**: QuickSight dashboards

### 7.2 CI/CD Pipeline

**Source Control**: GitHub

**Pipeline Stages**
1. **Build**: Install dependencies, run linters
2. **Test**: Unit tests, integration tests
3. **Deploy to Dev**: CDK deploy to dev account
4. **Manual Approval**: Review changes
5. **Deploy to Prod**: CDK deploy to prod account

**Tools**: GitHub Actions, AWS CDK

### 7.3 Environment Management

**Environments**
- **Dev**: For development and testing
- **Staging**: Pre-production testing with real WhatsApp sandbox
- **Prod**: Production environment

**Configuration**
- Environment variables stored in AWS Systems Manager Parameter Store
- Secrets (API keys) stored in AWS Secrets Manager

## 8. Testing Strategy

### 8.1 Unit Tests

**Coverage**: All Lambda functions

**Framework**: pytest

**Mocking**: boto3 calls, WhatsApp API calls

### 8.2 Integration Tests

**Scenarios**
- End-to-end message flow (text, voice, image)
- Bedrock Agent action group invocations
- Knowledge Base retrieval accuracy
- PDF generation with various inputs

**Environment**: Staging with WhatsApp sandbox

### 8.3 Property-Based Tests

**Properties to Test**

1. **Message Idempotency**
   - **Property**: Processing the same WhatsApp message ID twice produces identical results
   - **Validates**: Requirements 1.1, 1.2

2. **Session State Consistency**
   - **Property**: For any sequence of user messages, the agent's conversation state remains consistent
   - **Validates**: Requirements 2.1, 2.2

3. **PII Redaction Completeness**
   - **Property**: All Aadhaar numbers (12 digits) are redacted from analytics data
   - **Validates**: Requirements 6.1, 6.2

4. **Legal Citation Validity**
   - **Property**: All cited legal sections exist in the Knowledge Base corpus
   - **Validates**: Requirements 4.1, 4.2

5. **PDF Generation Determinism**
   - **Property**: Given identical input data, PDF generation produces byte-identical outputs
   - **Validates**: Requirements 5.1

**Framework**: Hypothesis (Python)

### 8.4 Load Testing

**Tool**: Locust

**Scenarios**
- 100 concurrent users sending messages
- Burst traffic: 500 messages in 1 minute
- Sustained load: 50 messages/minute for 1 hour

**Metrics**
- Response time (p50, p95, p99)
- Error rate
- Lambda throttling
- DynamoDB throttling

## 9. Localization & Accessibility

### 9.1 Language Support

**Supported Languages**
- Hindi (primary)
- English
- Regional languages: Tamil, Telugu, Bengali, Marathi (future)

**Implementation**
- Amazon Transcribe: Hindi language model
- Bedrock Agent: Multilingual prompt engineering
- PDF generation: Unicode support for Devanagari script

### 9.2 Accessibility Features

**Voice Input**
- Primary input method for illiterate users
- No typing required

**Simple Language**
- Agent uses conversational, non-legal jargon
- Explains legal terms in simple words

**Visual Evidence**
- Users can photograph issues instead of describing
- Claude Vision extracts context automatically

## 10. Future Enhancements

### 10.1 Phase 2 Features

- **SMS Fallback**: For users without WhatsApp
- **Petition Tracking**: Check status of submitted petitions
- **Legal Aid Matching**: Connect users with pro-bono lawyers
- **Multilingual Expansion**: Support 10+ Indian languages

### 10.2 Advanced AI Features

- **Sentiment Analysis**: Detect urgency in grievances
- **Automatic Categorization**: ML-based grievance classification
- **Predictive Analytics**: Identify emerging civic issues

### 10.3 Integration Opportunities

- **e-Courts API**: Auto-submit petitions to court systems
- **Government Portals**: Integration with CPGRAMS, RTI portals
- **Payment Gateway**: For court fees (if applicable)

## 11. Correctness Properties

### 11.1 Functional Correctness

**Property 1.1: Message Delivery Guarantee**
- For every valid WhatsApp message received, the system must send exactly one response within 30 seconds
- **Validates**: Requirements 1.1, 1.2

**Property 1.2: Conversation State Persistence**
- If a user sends message M1, then M2, the agent's response to M2 must reflect context from M1
- **Validates**: Requirements 2.1, 2.2

**Property 1.3: Multimodal Input Handling**
- For any image I uploaded by user, the agent must acknowledge receipt and describe image content within 15 seconds
- **Validates**: Requirements 3.1, 3.2

**Property 1.4: Legal Citation Accuracy**
- Every legal section cited in a generated petition must exist in the Knowledge Base with exact section number
- **Validates**: Requirements 4.1, 4.2

**Property 1.5: PDF Generation Completeness**
- Every generated PDF must contain: user details, grievance description, at least one legal citation, and date
- **Validates**: Requirements 5.1, 5.2

### 11.2 Security & Privacy Correctness

**Property 2.1: PII Redaction**
- No Aadhaar number (12-digit pattern) may appear in DynamoDB Grievances table
- **Validates**: Requirements 6.1, 6.2

**Property 2.2: Ephemeral Storage**
- No audio or image file may exist in S3 ephemeral bucket for more than 1 hour after upload
- **Validates**: Requirements 6.3

**Property 2.3: Webhook Authentication**
- Any request to /webhook endpoint without valid X-Hub-Signature-256 must be rejected with 401
- **Validates**: Requirements 6.4

### 11.3 Performance Correctness

**Property 3.1: Response Time**
- 95% of text message responses must be delivered within 5 seconds
- **Validates**: Requirements 7.1

**Property 3.2: Concurrent Session Handling**
- System must handle 100 concurrent user sessions without errors
- **Validates**: Requirements 7.2

### 11.4 Data Integrity Correctness

**Property 4.1: Grievance Persistence**
- Every petition generated must have a corresponding entry in DynamoDB Grievances table
- **Validates**: Requirements 8.1

**Property 4.2: Analytics Consistency**
- Sum of grievances in QuickSight dashboard must equal count in DynamoDB table (within 5-minute lag)
- **Validates**: Requirements 8.2

## 12. Implementation Notes

### 12.1 Development Priorities

**Phase 1 (MVP - 2 weeks)**
1. WhatsApp webhook integration
2. Text message handling
3. Bedrock Agent setup with basic conversation
4. Simple PDF generation (no legal citations)

**Phase 2 (Core Features - 3 weeks)**
1. Voice message transcription
2. Image analysis with Claude Vision
3. Knowledge Base setup with legal documents
4. Legal citation in PDFs

**Phase 3 (Analytics & Polish - 2 weeks)**
1. DynamoDB grievance storage
2. QuickSight dashboards
3. PII redaction pipeline
4. Load testing and optimization

### 12.2 Key Technical Decisions

**Why Bedrock Agent over Custom Orchestration?**
- Built-in conversation state management
- Native integration with Knowledge Bases
- Reduces custom code for multi-turn dialogue

**Why ReportLab over HTML-to-PDF?**
- Better control over PDF layout
- Smaller Lambda package size
- No headless browser overhead

**Why OpenSearch Serverless over Aurora?**
- Purpose-built for vector search
- Serverless scaling
- Native Bedrock Knowledge Base integration

**Why DynamoDB over RDS?**
- Serverless, no capacity planning
- Single-digit millisecond latency
- Better fit for key-value grievance data

### 12.3 Risk Mitigation

**Risk**: WhatsApp API rate limits
- **Mitigation**: Implement SQS queue for outbound messages, throttle sends

**Risk**: Bedrock Agent hallucinations
- **Mitigation**: Strict prompt engineering, validate outputs, human review for critical petitions

**Risk**: Knowledge Base retrieval failures
- **Mitigation**: Fallback to generic legal advice, log for manual review

**Risk**: High AWS costs
- **Mitigation**: Set billing alarms, use Lambda reserved concurrency limits, optimize Bedrock calls

---

**Document Version**: 1.0  
**Last Updated**: 2026-02-15  
**Author**: NYAY Development Team
