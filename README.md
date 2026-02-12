# NagarikAI - Universal Government Benefits Platform

[![AWS](https://img.shields.io/badge/AWS-Serverless-orange)](https://aws.amazon.com/)
[![Python](https://img.shields.io/badge/Python-3.11+-blue)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

## Overview

NagarikAI is an AI-powered Universal Government Benefits Platform that helps Indian citizens discover and apply for 1,500+ central and state welfare schemes. The platform addresses the critical problem of unclaimed benefits due to fragmented portals, complex eligibility criteria, language barriers, and manual application processes.

### Key Features

- **One-Time Profile Creation**: Citizens register once with demographic and socioeconomic data
- **AI-Powered Eligibility Matching**: Automatically matches citizens to eligible schemes using Amazon Bedrock
- **Explainable AI**: Provides clear explanations for eligibility decisions in the citizen's language
- **One-Click Applications**: Auto-fills forms and submits applications to government portals
- **Document AI Verification**: Uses Amazon Textract to verify uploaded documents
- **Voice Interaction**: IVR system for illiterate citizens using Amazon Connect
- **Multi-Channel Notifications**: SMS, Email, and WhatsApp updates
- **Application Tracking**: Real-time status tracking from submission to disbursement
- **Multilingual Support**: Hindi, English, Tamil, Bengali, and Marathi

## Problem Statement

India has 1,500+ welfare schemes, but most citizens don't know their eligibility:
- Fragmented government portals across central and state levels
- Complex eligibility criteria with multi-condition logic
- Language barriers preventing access to scheme information
- Manual application processes requiring repeated data entry
- Result: Billions of rupees in benefits go unclaimed annually

## Solution Architecture

NagarikAI uses a serverless microservices architecture on AWS:

```
┌─────────────────────────────────────────────────────────────┐
│                    Presentation Layer                       │
│  Web App (React) │ Mobile App (React Native) │ IVR (Connect)│
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                      API Gateway + Lambda                   │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    Business Logic Layer                     │
│  Registration │ Eligibility │ Application │ Document │ IVR  │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                       AI/ML Layer                           │
│  Bedrock (LLM) │ Textract (OCR) │ Transcribe │ Translate    │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                       Data Layer                            │
│  DynamoDB │ Neptune (Graph) │ S3 │ ElastiCache (Redis)      │
└─────────────────────────────────────────────────────────────┘
```

### Core Components

1. **Registration Service**: Manages citizen profiles with encrypted PII storage
2. **Eligibility Engine**: AI-powered matching using Neptune graph + Bedrock LLM
3. **Explainability Module**: Generates natural language explanations for decisions
4. **Application Service**: Auto-fills forms and submits to government portals
5. **Document Service**: AI verification using Textract with secure S3 storage
6. **IVR System**: Voice-based interaction for illiterate citizens
7. **Notification Service**: Multi-channel alerts via SNS, SES, and third-party APIs
8. **Bias Monitor**: Tracks demographic fairness metrics

## Technology Stack

### AWS Services
- **Compute**: Lambda, Step Functions
- **Storage**: DynamoDB, S3, Neptune (Graph DB), ElastiCache (Redis)
- **AI/ML**: Amazon Bedrock (Claude/Titan), Textract, Transcribe, Translate
- **Integration**: API Gateway, EventBridge, SNS, SES
- **Voice**: Amazon Connect
- **Security**: KMS, Cognito, IAM
- **Observability**: CloudWatch, X-Ray

### Development
- **Language**: Python 3.11+
- **Testing**: pytest, Hypothesis (property-based testing)
- **IaC**: AWS CDK or CloudFormation
- **Data Validation**: Pydantic

## Getting Started

### Prerequisites

- Python 3.11 or higher
- AWS Account with appropriate permissions
- AWS CLI configured
- Node.js 18+ (for CDK)

### Installation

```bash
# Clone the repository
git clone https://github.com/your-org/nagarik-ai.git
cd nagarik-ai

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install development dependencies
pip install -r requirements-dev.txt
```

### Configuration

```bash
# Copy environment template
cp .env.example .env

# Edit .env with your AWS credentials and configuration
# Required variables:
# - AWS_REGION=ap-south-1
# - AWS_ACCOUNT_ID=your-account-id
# - KMS_KEY_ID=your-kms-key-id
# - BEDROCK_MODEL_ID=anthropic.claude-v2
```

### Deployment

```bash
# Deploy infrastructure
cd infrastructure
cdk deploy --all

# Deploy Lambda functions
cd ../services
./deploy.sh

# Load schemes into Neptune
python scripts/load_schemes.py --file data/schemes.json
```

## Project Structure

```
nagarik-ai/
├── .kiro/
│   └── specs/
│       └── nagarik-ai/
│           ├── requirements.md    # Functional requirements
│           ├── design.md          # Architecture & design
│           └── tasks.md           # Implementation plan
├── services/
│   ├── registration/              # Citizen registration service
│   ├── eligibility/               # AI eligibility matching
│   ├── application/               # Application submission
│   ├── document/                  # Document verification
│   ├── notification/              # Multi-channel notifications
│   └── ivr/                       # Voice interaction handlers
├── models/
│   ├── citizen.py                 # Pydantic data models
│   ├── scheme.py
│   ├── application.py
│   └── document.py
├── utils/
│   ├── encryption.py              # KMS encryption utilities
│   ├── bedrock_client.py          # Bedrock API wrapper
│   ├── neptune_client.py          # Neptune graph queries
│   └── validators.py              # Input validation
├── tests/
│   ├── unit/                      # Unit tests
│   ├── property/                  # Property-based tests
│   └── integration/               # Integration tests
├── infrastructure/
│   ├── cdk/                       # AWS CDK stacks
│   └── cloudformation/            # CloudFormation templates
├── data/
│   └── schemes.json               # Scheme database seed
├── scripts/
│   ├── load_schemes.py            # Data loading scripts
│   └── deploy.sh                  # Deployment automation
├── requirements.txt               # Python dependencies
├── requirements-dev.txt           # Development dependencies
└── README.md                      # This file
```

## Development Workflow

### Running Tests

```bash
# Run all tests
pytest

# Run unit tests only
pytest tests/unit/

# Run property-based tests
pytest tests/property/

# Run with coverage
pytest --cov=services --cov-report=html
```

### Local Development

```bash
# Start local DynamoDB
docker-compose up dynamodb

# Run Lambda function locally
sam local start-api

# Test eligibility matching
curl -X POST http://localhost:3000/api/v1/eligibility/match \
  -H "Content-Type: application/json" \
  -d '{"citizen_id": "C12345"}'
```

## MVP Scope (2-Week Prototype)

The MVP focuses on core functionality:

✅ **Included**:
- Citizen registration with basic profile fields
- 50 high-impact central government schemes
- AI eligibility matching (rule-based + Bedrock)
- Web-based interaction in Hindi and English
- One-click application for 10 API-integrated schemes
- PDF generation for non-API schemes
- SMS notifications
- Basic application tracking dashboard
- Explainability for eligibility decisions

❌ **Not Included in MVP**:
- IVR voice interaction
- WhatsApp notifications
- Full document AI verification
- Admin dashboard
- Mobile app
- Additional languages (Tamil, Bengali, Marathi)

## Security & Privacy

- **Encryption**: AES-256 for data at rest, TLS 1.3 for data in transit
- **Authentication**: Multi-factor authentication via Cognito + OTP
- **Authorization**: Role-based access control (Citizen, Admin, System)
- **Audit Logging**: All automated decisions logged to CloudWatch
- **Compliance**: Adheres to India's Digital Personal Data Protection Act
- **Data Minimization**: Only collects necessary information
- **Right to Deletion**: Citizens can request data removal within 30 days

## Responsible AI

- **Explainability**: All AI decisions include human-readable explanations
- **Bias Monitoring**: Tracks eligibility match rates across demographics
- **Fairness**: Alerts when disparities exceed 10% threshold
- **Transparency**: Quarterly reports on demographic match rates
- **Human Oversight**: Edge cases reviewed by human operators
- **Balanced Training**: Uses representative datasets across all demographics

## Performance Targets

- **Eligibility Matching**: < 3 seconds for 1,500+ schemes
- **API Response Time**: < 500ms (95th percentile)
- **Document Verification**: < 10 seconds for 5MB file
- **Concurrent Users**: 1 million without degradation
- **Uptime**: 99.9% availability
- **Scale**: 500 million citizen profiles

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Development Process

1. Check the [tasks.md](.kiro/specs/nagarik-ai/tasks.md) for available tasks
2. Create a feature branch: `git checkout -b feature/task-name`
3. Implement the task with tests (unit + property-based)
4. Ensure all tests pass: `pytest`
5. Submit a pull request with task reference

## Documentation

- [Requirements Document](.kiro/specs/nagarik-ai/requirements.md) - Detailed functional requirements
- [Design Document](.kiro/specs/nagarik-ai/design.md) - Architecture and component design
- [Implementation Plan](.kiro/specs/nagarik-ai/tasks.md) - Task breakdown with testing strategy
- [API Documentation](docs/api.md) - REST API reference
- [Deployment Guide](docs/deployment.md) - Production deployment instructions

## Roadmap

### Phase 1: MVP (Weeks 1-2)
- ✅ Core registration and eligibility matching
- ✅ Web interface in Hindi/English
- ✅ SMS notifications
- ✅ Basic application tracking

### Phase 2: Enhanced Features (Weeks 3-6)
- 🔄 IVR voice interaction
- 🔄 WhatsApp notifications
- 🔄 Full document AI verification
- 🔄 Admin dashboard
- 🔄 Additional languages

### Phase 3: Scale & Optimization (Weeks 7-12)
- 📋 Performance optimization for 500M users
- 📋 Advanced bias monitoring
- 📋 Mobile app (iOS/Android)
- 📋 Integration with 100+ government portals

### Phase 4: Advanced AI (Months 4-6)
- 📋 Predictive eligibility (life event triggers)
- 📋 Personalized scheme recommendations
- 📋 Chatbot for scheme queries
- 📋 Automated document generation

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## Support

- **Email**: support@nagarik.ai
- **Documentation**: https://docs.nagarik.ai
- **Issues**: https://github.com/your-org/nagarik-ai/issues
- **Slack**: [Join our community](https://nagarik-ai.slack.com)

## Acknowledgments

- Government of India for scheme data and API access
- AWS for cloud infrastructure and AI services
- Open source community for testing frameworks and libraries

---
