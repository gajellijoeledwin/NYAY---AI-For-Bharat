<div align="center">

![NYAY Logo](assets/nyay-logo.png)

# ⚖️ NYAY
### Agentic Justice for Bharat

**Empowering Rural India with AI-Powered Legal Access Through WhatsApp**

[![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?style=for-the-badge&logo=aws-lambda&logoColor=white)](https://aws.amazon.com/lambda/)
[![Amazon Bedrock](https://img.shields.io/badge/Amazon-Bedrock-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/bedrock/)
[![DynamoDB](https://img.shields.io/badge/Amazon-DynamoDB-4053D6?style=for-the-badge&logo=amazon-dynamodb&logoColor=white)](https://aws.amazon.com/dynamodb/)
[![Amazon S3](https://img.shields.io/badge/Amazon-S3-569A31?style=for-the-badge&logo=amazon-s3&logoColor=white)](https://aws.amazon.com/s3/)
[![WhatsApp Business](https://img.shields.io/badge/WhatsApp-Business_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://business.whatsapp.com/)
[![Claude 3](https://img.shields.io/badge/Claude_3-Sonnet-8B5CF6?style=for-the-badge&logo=anthropic&logoColor=white)](https://www.anthropic.com/claude)

[📋 Requirements](/.kiro/specs/nyay-agentic-justice/requirements.md) • [🏗️ Design Document](/.kiro/specs/nyay-agentic-justice/design.md) • [🚀 Architecture](#-system-architecture)

</div>

---

## 🎯 The Elevator Pitch

> **700 million Indians live in rural areas. Most are illiterate. Few have smartphones. None have access to legal services.**

NYAY bridges the **Justice Gap** for the Next Billion Users by transforming legal petition filing from a complex, literacy-dependent process into a simple WhatsApp conversation. 

**No apps. No forms. No lawyers required.**

Just speak your grievance in your local dialect, upload a photo of the issue, and receive a formal, legally-cited petition PDF—ready to submit to authorities. All powered by Amazon Bedrock's agentic AI, running 100% serverless on AWS.

---

## 🌟 The 3 Key Innovations

### 1️⃣ 📱 WhatsApp-First Interface
**Zero-Install Access for the Masses**

- No app downloads, no web portals, no smartphone required
- Works on basic feature phones with WhatsApp
- Voice messages automatically transcribed (Amazon Transcribe)
- Optimized for low-bandwidth rural networks
- Supports 7+ Indian languages (Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, English)

### 2️⃣ 🤖 Bedrock Agentic Workflow
**Autonomous Information Gathering**

- Amazon Bedrock Agent manages multi-turn conversations
- Intelligently asks follow-up questions when information is incomplete
- Maintains conversation state across sessions
- Adapts to user's language and comprehension level
- Orchestrates complex workflows: evidence analysis → legal search → document generation

### 3️⃣ 👁️ Claude 3 Multimodal Evidence Analysis
**See What Users Can't Describe**

- Claude 3 Sonnet (Vision) analyzes user-uploaded photographs
- Extracts context from images: broken roads, damaged property, official documents
- Converts visual evidence into structured legal descriptions
- Strengthens petitions with objective, AI-verified evidence
- Privacy-first: Images deleted within 1 hour after analysis

---

## 🏗️ System Architecture

<div align="center">

![NYAY Architecture](assets/architecture-diagram.png)

**100% Serverless • Scale-to-Zero • Cost-Optimized**

</div>

### Architecture Highlights

```
WhatsApp User → WhatsApp Business API → API Gateway → Lambda Functions
                                                            ↓
                                                    Bedrock Agent
                                                            ↓
                        ┌───────────────────────────────────┼───────────────────────────────┐
                        ↓                                   ↓                               ↓
                Claude 3 Sonnet                    Bedrock Knowledge Base          PDF Generation
                (Vision Analysis)                  (Legal RAG System)              (ReportLab)
                        ↓                                   ↓                               ↓
                    S3 (Images)                    OpenSearch Serverless               S3 (PDFs)
                                                            ↓
                                                    DynamoDB (Grievances)
                                                            ↓
                                                    QuickSight (Analytics)
```

### Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Conversation AI** | Amazon Bedrock Agent + Claude 3 Sonnet | Multi-turn dialogue, agentic orchestration |
| **Vision AI** | Claude 3 Sonnet (Vision) | Multimodal image analysis |
| **Legal RAG** | Bedrock Knowledge Base + OpenSearch Serverless | Semantic search of Indian legal statutes |
| **Embeddings** | Amazon Titan Embeddings G1 | Vector representations of legal documents |
| **Speech-to-Text** | Amazon Transcribe | Voice message transcription (Hindi + regional) |
| **Compute** | AWS Lambda (Python 3.11) | Serverless functions for all processing |
| **Storage** | Amazon S3 + DynamoDB | PDFs, ephemeral media, grievance data |
| **Analytics** | Amazon QuickSight | Civic heatmaps for district administrators |
| **API Gateway** | Amazon API Gateway | WhatsApp webhook management |
| **Messaging** | WhatsApp Business API | User interface layer |

---

## 📊 Key Features

### For Citizens 🧑‍🌾
- ✅ File legal petitions in 3 minutes via WhatsApp
- ✅ Speak in your native language (voice or text)
- ✅ Upload photos as evidence (no description needed)
- ✅ Receive formal PDF with legal citations
- ✅ No literacy, smartphone, or legal knowledge required

### For Administrators 🏛️
- ✅ Real-time civic analytics dashboards (QuickSight)
- ✅ Heatmaps showing grievance concentration by district
- ✅ Trend analysis for resource allocation
- ✅ Privacy-compliant: All data anonymized (no PII)

### For Developers 🛠️
- ✅ 100% serverless architecture (scale-to-zero)
- ✅ Infrastructure as Code (AWS CDK)
- ✅ Property-based testing for correctness
- ✅ Comprehensive monitoring (CloudWatch + X-Ray)
- ✅ Estimated cost: ~$395/month for 10,000 petitions

---

## 🔒 Privacy & Security

NYAY is built with **Privacy-by-Design** principles:

- 🔐 **Ephemeral Storage**: Audio deleted in 1 hour, images in 24 hours
- 🔐 **PII Redaction**: Automatic removal of Aadhaar numbers, phone numbers, addresses
- 🔐 **Encryption**: TLS 1.3 in transit, AWS KMS at rest
- 🔐 **Webhook Security**: WhatsApp signature verification on all requests
- 🔐 **IAM Least Privilege**: Role-based access for all Lambda functions
- 🔐 **No Third-Party Sharing**: User data never leaves AWS infrastructure

---

## 📚 Documentation

### 📋 [Requirements Document](/.kiro/specs/nyay-agentic-justice/requirements.md)
Comprehensive functional and non-functional requirements with 12 detailed user stories and acceptance criteria.

### 🏗️ [Design Document](/.kiro/specs/nyay-agentic-justice/design.md)
Complete system architecture, component specifications, data flow diagrams, security design, and 12 testable correctness properties.

---

## 🚀 Getting Started

> **Note**: This is a design submission for the AWS Hackathon. Implementation is in progress.

### Prerequisites
- AWS Account with Bedrock access
- WhatsApp Business API account
- Python 3.11+
- AWS CDK v2

### Quick Start (Coming Soon)
```bash
# Clone the repository
git clone https://github.com/team-aivoria/nyay.git
cd nyay

# Install dependencies
pip install -r requirements.txt

# Deploy infrastructure
cdk deploy --all

# Configure WhatsApp webhook
./scripts/setup-whatsapp.sh
```

---

## 🎯 Project Roadmap

### Phase 1: MVP (2 weeks)
- [x] Requirements & Design Documentation
- [ ] WhatsApp webhook integration
- [ ] Basic text message handling
- [ ] Bedrock Agent setup
- [ ] Simple PDF generation

### Phase 2: Core Features (3 weeks)
- [ ] Voice message transcription
- [ ] Claude 3 Vision integration
- [ ] Legal Knowledge Base (RAG)
- [ ] Legal citation in PDFs

### Phase 3: Analytics & Polish (2 weeks)
- [ ] DynamoDB grievance storage
- [ ] QuickSight dashboards
- [ ] PII redaction pipeline
- [ ] Load testing & optimization

---

## 🏆 Why NYAY Matters

### The Problem
- **70% of rural Indians** have never filed a legal complaint
- **Average cost** of legal petition: ₹5,000-₹10,000 (lawyer fees)
- **Literacy barrier**: 25% of rural population is illiterate
- **Digital divide**: Only 30% have smartphones with internet

### The Solution
- **₹0 cost** to file a petition (only WhatsApp data charges)
- **3-minute process** from grievance to PDF
- **Voice-first**: No reading or writing required
- **Works on feature phones** with WhatsApp

### The Impact
- **Democratizes legal access** for 700M rural Indians
- **Reduces corruption** through transparent grievance tracking
- **Empowers citizens** to hold authorities accountable
- **Provides civic insights** for better governance

---

## 🤝 Contributing

We welcome contributions from the community! Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting PRs.

### Areas We Need Help
- 🌐 Regional language support (Kannada, Malayalam, Punjabi, Odia)
- 📜 Legal document corpus expansion (state-specific laws)
- 🧪 Property-based testing for correctness properties
- 📊 QuickSight dashboard templates
- 📖 Documentation and tutorials

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Team

<div align="center">

### Built with ❤️ by Team AIVORIA

**Team Leader**: G. Joel Edwin

*Empowering the Next Billion Users with Agentic AI*

---

**AWS Hackathon 2026** | **Category**: Generative AI for Social Good

[![GitHub](https://img.shields.io/badge/GitHub-Team_AIVORIA-181717?style=for-the-badge&logo=github)](https://github.com/gajellijoeledwin)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/gajelli-joel-edwin/)

</div>

---

<div align="center">

### 🌟 Star this repo if you believe in accessible justice for all! 🌟

**"Justice delayed is justice denied. NYAY ensures justice is just a WhatsApp message away."**

</div>
