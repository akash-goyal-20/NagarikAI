# Design Document: NagarikAI

## Overview

NagarikAI is an AI-powered Universal Government Benefits Platform that helps Indian citizens discover and apply for 1,500+ welfare schemes. The system uses a microservices architecture deployed on AWS, leveraging AI services (Amazon Bedrock, Textract, Transcribe) for intelligent eligibility matching, document verification, and voice interaction.

The platform serves both literate and illiterate citizens through web, mobile, and voice channels with multilingual support. The architecture prioritizes scalability (500M users), security (encryption, RBAC), low latency (<3s eligibility matching), and responsible AI practices (explainability, bias monitoring).

**Key Design Principles:**
- **AI-First**: Use AI where it provides clear value (complex eligibility reasoning, document verification, natural language explanations)
- **Serverless**: Leverage Lambda, DynamoDB, and managed services for automatic scaling and reduced operational overhead
- **Security by Design**: Encrypt all PII, implement RBAC, maintain comprehensive audit logs
- **Multilingual**: Support 5 Indian languages with seamless translation
- **Accessibility**: Provide voice-based interaction for illiterate citizens
- **Explainability**: Make all AI decisions transparent and understandable

## Architecture

### High-Level Architecture

The system follows a layered microservices architecture:

**Presentation Layer:**
- Web Application (React SPA hosted on CloudFront + S3)
- Mobile Application (React Native)
- IVR System (Amazon Connect)

**API Layer:**
- API Gateway (REST APIs with authentication, throttling, and request validation)
- Lambda Authorizer (JWT-based authentication with Cognito)

**Business Logic Layer:**
- Registration Service (Lambda): Handles citizen profile creation and updates
- Eligibility Service (Lambda + Step Functions): Orchestrates AI-based scheme matching
- Application Service (Lambda): Manages application submission and tracking
- Document Service (Lambda): Handles document upload, verification, and storage
- Notification Service (Lambda + SNS/SES/EventBridge): Sends multi-channel notifications
- Scheme Management Service (Lambda): Admin operations for scheme CRUD

**AI/ML Layer:**
- Amazon Bedrock (Claude/Titan): Complex eligibility reasoning and natural language explanations
- Amazon Textract: Document text extraction and classification
- Amazon Transcribe: Speech-to-text for IVR
- Amazon Translate: Multilingual content translation
- Custom Bias Monitor (Lambda + SageMaker): Tracks demographic fairness metrics

**Data Layer:**
- DynamoDB: Citizen profiles, applications, documents metadata
- Neptune: Scheme eligibility graph (nodes: schemes, citizens; edges: eligibility relationships)
- S3: Document storage (encrypted)
- ElastiCache (Redis): Session management and caching

**Integration Layer:**
- Government Portal Connectors (Lambda): API integrations with scheme portals
- PDF Generator (Lambda + Puppeteer): Pre-filled form generation for non-API schemes

**Observability Layer:**
- CloudWatch Logs: Centralized logging
- CloudWatch Metrics: Custom business and technical metrics
- X-Ray: Distributed tracing
- CloudWatch Alarms: Automated alerting

### Justification for AI Usage

**1. Eligibility Matching (Amazon Bedrock):**
- **Problem**: Scheme eligibility criteria are complex, often involving multiple conditions with AND/OR logic, income thresholds, age ranges, and contextual rules (e.g., "widowed women with children under 18 in rural areas")
- **Why AI**: Rule-based systems become unmaintainable with 1,500+ schemes. LLMs can reason about natural language criteria and handle edge cases
- **Value**: Reduces false negatives (missed benefits) and false positives (wasted applications)

**2. Document Verification (Amazon Textract):**
- **Problem**: Citizens upload documents in various formats, qualities, and languages. Manual verification doesn't scale
- **Why AI**: OCR with ML can extract structured data from unstructured documents and validate against requirements
- **Value**: Automates verification, reduces processing time from days to seconds

**3. Explainability (Amazon Bedrock):**
- **Problem**: Citizens need to understand why they are/aren't eligible to trust the system
- **Why AI**: LLMs can generate natural language explanations from structured eligibility rules in the citizen's language
- **Value**: Builds trust, enables citizens to take corrective actions

**4. Voice Interaction (Amazon Transcribe + Bedrock):**
- **Problem**: 25%+ of Indian population is illiterate and cannot use text-based interfaces
- **Why AI**: Speech recognition and natural language understanding enable voice-based interaction
- **Value**: Makes the platform accessible to all citizens regardless of literacy

## Components and Interfaces

### 1. Registration Service

**Responsibility**: Manage citizen profile creation, updates, and retrieval.

**Interfaces:**
- `POST /api/v1/citizens/register`: Create new citizen profile
  - Input: `{name, age, gender, address, income, caste, disability, occupation, family_details, aadhaar, phone, email, language_preference}`
  - Output: `{citizen_id, status, message}`
  - Validation: Aadhaar format (12 digits), phone (10 digits), email format, mandatory fields

- `PUT /api/v1/citizens/{citizen_id}/profile`: Update existing profile
  - Input: Partial profile fields
  - Output: `{citizen_id, updated_fields, version, timestamp}`

- `GET /api/v1/citizens/{citizen_id}/profile`: Retrieve profile
  - Output: Complete citizen profile with masked sensitive fields

**Data Model:**
```
CitizenProfile {
  citizen_id: string (PK)
  name: string (encrypted)
  age: number
  gender: enum [Male, Female, Other]
  address: {
    state: string
    district: string
    pincode: string
    full_address: string (encrypted)
  }
  income: number (annual, in INR)
  caste: enum [General, OBC, SC, ST]
  disability: boolean
  disability_type: string (optional)
  occupation: string
  family_details: {
    marital_status: enum
    dependents: number
    children_count: number
  }
  aadhaar: string (encrypted, hashed for lookup)
  phone: string (encrypted)
  email: string (encrypted)
  language_preference: enum [Hindi, English, Tamil, Bengali, Marathi]
  created_at: timestamp
  updated_at: timestamp
  version: number
}
```

**Storage**: DynamoDB table `CitizenProfiles` with `citizen_id` as partition key.

**Security**: Encrypt `name`, `aadhaar`, `phone`, `email`, `full_address` using AWS KMS before storing.

### 2. Eligibility Service

**Responsibility**: Match citizen profiles to eligible schemes using AI-powered reasoning.

**Interfaces:**
- `POST /api/v1/eligibility/match`: Find eligible schemes for a citizen
  - Input: `{citizen_id}`
  - Output: `{citizen_id, matched_schemes: [{scheme_id, scheme_name, confidence_score, relevance_rank, benefit_amount, deadline}], total_matches, timestamp}`

- `GET /api/v1/eligibility/{citizen_id}/schemes/{scheme_id}/explain`: Get eligibility explanation
  - Output: `{scheme_id, eligible: boolean, explanation: string, criteria_met: [string], criteria_not_met: [{criterion, gap}]}`

**Algorithm:**

1. **Retrieve Citizen Profile**: Fetch from DynamoDB
2. **Query Scheme Graph**: Use Neptune Gremlin query to find schemes matching basic criteria (state, age range, income threshold)
3. **AI Reasoning for Complex Criteria**: For schemes with complex rules, invoke Bedrock with prompt:
   ```
   Given citizen profile: {profile_json}
   And scheme eligibility criteria: {criteria_text}
   Determine if citizen is eligible. Respond with:
   {
     "eligible": true/false,
     "confidence": 0.0-1.0,
     "reasoning": "explanation"
   }
   ```
4. **Rank Schemes**: Score = (confidence * 0.4) + (benefit_amount_normalized * 0.3) + (urgency_score * 0.3)
5. **Return Top Matches**: Sort by score, return top 50

**Data Model:**
```
SchemeNode (Neptune) {
  scheme_id: string
  name: string
  description: string
  category: enum [Health, Education, Agriculture, Housing, Employment]
  level: enum [Central, State]
  state: string (for state schemes)
  eligibility_criteria: {
    age_min: number
    age_max: number
    income_max: number
    gender: enum (optional)
    caste: enum[] (optional)
    occupation: string[] (optional)
    complex_rules: string (natural language)
  }
  benefits: {
    type: enum [Cash, Subsidy, Service]
    amount: number (if cash)
    description: string
  }
  deadline: date (optional)
  application_url: string
  api_integration: boolean
}
```

**Performance Optimization:**
- Cache frequently accessed schemes in ElastiCache (TTL: 1 hour)
- Use Neptune read replicas for query scaling
- Batch Bedrock invocations for multiple schemes (max 10 per batch)

### 3. Explainability Module

**Responsibility**: Generate human-readable explanations for eligibility decisions.

**Interfaces:**
- Internal function called by Eligibility Service
- Input: `{citizen_profile, scheme_criteria, eligibility_result, language}`
- Output: `{explanation: string, criteria_met: [string], criteria_not_met: [{criterion, gap}]}`

**Algorithm:**

1. **Structure Criteria**: Parse scheme eligibility criteria into structured format
2. **Compare with Profile**: For each criterion, check if citizen meets it
3. **Generate Explanation**: Invoke Bedrock with prompt:
   ```
   Language: {language}
   Citizen Profile: {profile_summary}
   Scheme: {scheme_name}
   Criteria Met: {met_list}
   Criteria Not Met: {not_met_list}
   
   Generate a clear, empathetic explanation in {language} for why the citizen is/isn't eligible.
   If not eligible, suggest what they need to change.
   ```
4. **Return Explanation**: Format as user-friendly text

**Example Output (Hindi):**
```
आप "प्रधानमंत्री आवास योजना" के लिए पात्र हैं क्योंकि:
✓ आपकी वार्षिक आय ₹3,00,000 है जो ₹6,00,000 की सीमा से कम है
✓ आप EWS श्रेणी में आते हैं
✓ आपके पास पक्का मकान नहीं है

आप "किसान सम्मान निधि" के लिए पात्र नहीं हैं क्योंकि:
✗ आपका व्यवसाय "शिक्षक" है, लेकिन यह योजना केवल किसानों के लिए है
```

### 4. Application Service

**Responsibility**: Handle application submission, tracking, and status updates.

**Interfaces:**
- `POST /api/v1/applications/submit`: Submit application for a scheme
  - Input: `{citizen_id, scheme_id, documents: [{doc_type, doc_id}], consent: boolean}`
  - Output: `{application_id, status, submission_timestamp, tracking_url}`

- `GET /api/v1/applications/{application_id}/status`: Get application status
  - Output: `{application_id, scheme_id, status, status_history: [{status, timestamp, notes}], disbursement_info}`

- `GET /api/v1/applications/citizen/{citizen_id}`: List all applications for a citizen
  - Output: `{applications: [{application_id, scheme_name, status, submitted_at}], total_count}`

**Workflow (Step Functions):**

1. **Validate Application**: Check if citizen is eligible, all required documents uploaded
2. **Pre-fill Form**: Map citizen profile fields to scheme application form fields
3. **Submit to Government Portal**:
   - If API available: POST to portal API, receive application_id
   - If no API: Generate PDF using Puppeteer, store in S3, return download link
4. **Store Application**: Save to DynamoDB with status "Submitted"
5. **Send Notification**: Trigger Notification Service
6. **Poll for Updates** (for API-integrated schemes): Lambda scheduled every 6 hours to check status

**Data Model:**
```
Application {
  application_id: string (PK)
  citizen_id: string (GSI PK)
  scheme_id: string
  status: enum [Submitted, Under_Review, Approved, Rejected, Disbursed]
  status_history: [{
    status: string
    timestamp: timestamp
    notes: string
  }]
  submitted_at: timestamp
  documents: [{
    doc_type: string
    doc_id: string
  }]
  government_application_id: string (from portal)
  disbursement_info: {
    amount: number
    date: date
    mode: string
  } (optional)
  rejection_reason: string (optional)
}
```

### 5. Document Service

**Responsibility**: Handle document upload, AI-based verification, and secure storage.

**Interfaces:**
- `POST /api/v1/documents/upload`: Upload document
  - Input: Multipart form with file (PDF/JPG/PNG, max 5MB)
  - Output: `{doc_id, doc_type, verification_status, extracted_data, message}`

- `GET /api/v1/documents/{doc_id}`: Retrieve document metadata
  - Output: `{doc_id, doc_type, uploaded_at, verification_status, extracted_data}`

- `GET /api/v1/documents/{doc_id}/download`: Download document (pre-signed S3 URL)
  - Output: `{download_url, expires_in: 300}` (5 minutes)

**Workflow:**

1. **Upload to S3**: Store in `nagarik-documents/{citizen_id}/{doc_id}` with server-side encryption (SSE-KMS)
2. **Extract Text**: Invoke Textract `AnalyzeDocument` API with `FORMS` and `TABLES` features
3. **Classify Document**: Use extracted text patterns to classify:
   - Aadhaar: 12-digit number pattern
   - PAN: 10-character alphanumeric pattern
   - Income Certificate: Keywords "income", "certificate", "annual"
   - Caste Certificate: Keywords "caste", "certificate", "SC/ST/OBC"
4. **Validate Data**: Check if extracted data matches citizen profile (name, DOB if available)
5. **Store Metadata**: Save to DynamoDB with verification status

**Data Model:**
```
Document {
  doc_id: string (PK)
  citizen_id: string (GSI PK)
  doc_type: enum [Aadhaar, PAN, Income_Certificate, Caste_Certificate, Other]
  s3_key: string
  verification_status: enum [Pending, Verified, Failed]
  extracted_data: {
    text: string
    key_value_pairs: [{key, value}]
    tables: [array]
  }
  uploaded_at: timestamp
  verified_at: timestamp (optional)
  verification_notes: string (optional)
}
```

### 6. IVR System (Amazon Connect)

**Responsibility**: Provide voice-based interaction for illiterate citizens.

**Architecture:**
- Amazon Connect contact flow with Lambda integrations
- Amazon Transcribe for speech-to-text (real-time streaming)
- Amazon Polly for text-to-speech (multilingual)
- Lambda functions for business logic (profile lookup, eligibility check, application submission)

**Call Flow:**

1. **Greeting**: "नमस्ते, नागरिक AI में आपका स्वागत है। कृपया अपनी भाषा चुनें: हिंदी के लिए 1 दबाएं..."
2. **Language Selection**: Set language preference for session
3. **Authentication**: "कृपया अपना आधार नंबर बोलें या दर्ज करें"
   - Transcribe speech → validate Aadhaar → lookup citizen profile
4. **Main Menu**: "आप क्या करना चाहते हैं? 1. योजनाएं खोजें, 2. आवेदन स्थिति जांचें, 3. नया पंजीकरण"
5. **Eligibility Check** (if option 1):
   - Invoke Eligibility Service Lambda
   - Read top 3 schemes: "आप {scheme_name} के लिए पात्र हैं। लाभ: {benefit}. आवेदन करने के लिए 1 दबाएं"
6. **Application Submission** (if user presses 1):
   - Collect consent: "क्या आप आवेदन करना चाहते हैं? हां के लिए 1 दबाएं"
   - Invoke Application Service Lambda
   - Confirm: "आपका आवेदन सफलतापूर्वक जमा हो गया है। आवेदन संख्या {application_id}"

**Integration Points:**
- Lambda: `IVR_ProfileLookup`, `IVR_EligibilityCheck`, `IVR_ApplicationSubmit`
- DynamoDB: Read citizen profiles, write IVR session logs
- SNS: Send SMS with application details after call

### 7. Notification Service

**Responsibility**: Send multi-channel notifications (SMS, Email, WhatsApp).

**Interfaces:**
- Internal event-driven (triggered by EventBridge events)
- Events: `ApplicationSubmitted`, `ApplicationStatusChanged`, `NewSchemeMatched`, `DeadlineReminder`

**Architecture:**
- EventBridge rule triggers Lambda function
- Lambda reads notification template, personalizes with citizen data
- Sends via:
  - **SMS**: Amazon SNS
  - **Email**: Amazon SES
  - **WhatsApp**: Third-party API (Twilio/Gupshup) via HTTP

**Notification Templates:**
```
ApplicationSubmitted (SMS):
"आपका {scheme_name} के लिए आवेदन सफलतापूर्वक जमा हो गया है। आवेदन संख्या: {application_id}। स्थिति जांचने के लिए: {tracking_url}"

StatusChanged (Email):
Subject: "Application Status Update - {scheme_name}"
Body: "Dear {name}, Your application {application_id} for {scheme_name} is now {status}. {additional_notes}"

DeadlineReminder (WhatsApp):
"⚠️ Reminder: {scheme_name} का आवेदन {days_left} दिनों में बंद हो रहा है। अभी आवेदन करें: {apply_url}"
```

**Preferences**: Citizens can opt-out of specific channels via profile settings.

### 8. Scheme Management Service

**Responsibility**: Admin operations for adding, updating, and managing schemes.

**Interfaces:**
- `POST /api/v1/admin/schemes`: Add new scheme
  - Input: Complete scheme details (name, description, eligibility, benefits, deadlines)
  - Output: `{scheme_id, status}`

- `PUT /api/v1/admin/schemes/{scheme_id}`: Update scheme
  - Input: Partial scheme fields
  - Output: `{scheme_id, updated_fields, timestamp}`

- `POST /api/v1/admin/schemes/{scheme_id}/trigger-reeval`: Trigger re-evaluation of all citizens
  - Output: `{job_id, estimated_time, citizens_to_process}`

**Re-evaluation Workflow:**
- When scheme criteria change, trigger Step Functions workflow
- Process citizens in batches of 1000
- For each batch: invoke Eligibility Service, update matches, send notifications for new matches
- Track progress in DynamoDB job table

### 9. Bias Monitor

**Responsibility**: Track demographic fairness metrics and detect bias in AI decisions.

**Architecture:**
- Lambda function triggered daily
- Queries DynamoDB and Neptune for eligibility match rates
- Segments by: gender, caste, state, income bracket, age group
- Calculates: match rate, application success rate, average benefit amount
- Flags disparities exceeding 10% threshold
- Stores metrics in CloudWatch custom metrics
- Sends alert to admin SNS topic if bias detected

**Metrics:**
```
EligibilityMatchRate {
  dimension: {demographic_group}
  value: percentage
  threshold: 10% deviation from overall average
}

ApplicationSuccessRate {
  dimension: {demographic_group, scheme_category}
  value: percentage
}
```

### 10. Admin Dashboard

**Responsibility**: Provide monitoring and analytics for platform operators.

**Interfaces:**
- `GET /api/v1/admin/stats/overview`: High-level statistics
  - Output: `{total_citizens, active_applications, schemes_count, daily_registrations, daily_applications}`

- `GET /api/v1/admin/stats/schemes`: Scheme-wise statistics
  - Query params: `?state=&category=&date_from=&date_to=`
  - Output: `{schemes: [{scheme_id, name, application_count, approval_rate, avg_processing_days}]}`

- `GET /api/v1/admin/stats/trends`: Time-series data
  - Output: `{registrations: [{date, count}], applications: [{date, count}]}`

**Data Source**: CloudWatch Metrics and DynamoDB aggregations.

## Data Models

### DynamoDB Tables

**1. CitizenProfiles**
- Partition Key: `citizen_id`
- Attributes: See Registration Service section
- GSI: `aadhaar-index` (for lookup by Aadhaar hash)
- Encryption: KMS encryption for sensitive fields

**2. Applications**
- Partition Key: `application_id`
- GSI: `citizen_id-index` (for listing citizen's applications)
- GSI: `scheme_id-index` (for scheme-wise analytics)
- Attributes: See Application Service section

**3. Documents**
- Partition Key: `doc_id`
- GSI: `citizen_id-index`
- Attributes: See Document Service section

**4. SchemeCache** (ElastiCache Redis)
- Key: `scheme:{scheme_id}`
- Value: JSON serialized scheme details
- TTL: 3600 seconds (1 hour)

### Neptune Graph Model

**Nodes:**
- `Citizen`: Properties: `citizen_id`, `age`, `income`, `state`, `caste`, `gender`
- `Scheme`: Properties: `scheme_id`, `name`, `category`, `level`, `state`, `eligibility_criteria_json`

**Edges:**
- `ELIGIBLE_FOR`: Citizen → Scheme (properties: `confidence_score`, `computed_at`)
- `APPLIED_TO`: Citizen → Scheme (properties: `application_id`, `status`, `applied_at`)

**Query Examples:**
```gremlin
// Find all schemes a citizen is eligible for
g.V().has('Citizen', 'citizen_id', 'C12345')
  .out('ELIGIBLE_FOR')
  .has('Scheme', 'state', 'Maharashtra')
  .values('name')

// Find citizens eligible for a scheme
g.V().has('Scheme', 'scheme_id', 'S67890')
  .in('ELIGIBLE_FOR')
  .has('Citizen', 'income', lt(300000))
  .count()
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I've identified the following consolidations to eliminate redundancy:

**Consolidations:**
1. Properties 3.1, 3.2, 3.3 (explainability) can be combined into one comprehensive property about explanation completeness and language consistency
2. Properties 7.1, 7.2, 7.3, 7.4 (notifications) can be consolidated into properties about notification triggering and content completeness
3. Properties 9.2, 9.4, 9.5 (language consistency) can be combined into one property about system-wide language preference
4. Properties 11.1, 11.3, 11.5 (security) cover different aspects and should remain separate
5. Properties 1.3 and 5.6 (encryption) can be combined into one property about PII encryption
6. Properties 2.7 and 14.3 (re-evaluation) are the same behavior and should be one property

**Unique Properties Retained:**
- Each property provides distinct validation value
- Properties testing different aspects of the same feature (e.g., eligibility matching logic vs. performance) are kept separate
- Properties covering different data types or workflows remain independent

### Core Correctness Properties

**Property 1: Profile Data Completeness**
*For any* citizen registration request, if all mandatory fields (name, age, gender, address, income, caste, occupation) are provided, the system should successfully create a profile; if any mandatory field is missing, the system should reject the registration and identify the missing fields.
**Validates: Requirements 1.1, 1.5**

**Property 2: Aadhaar Validation**
*For any* string input as Aadhaar number, the system should accept it if and only if it matches the 12-digit numeric format specified by UIDAI.
**Validates: Requirements 1.2**

**Property 3: PII Encryption at Rest**
*For any* citizen profile or document stored in the system, all personally identifiable information fields (name, Aadhaar, phone, email, address) should be encrypted using AES-256 before storage.
**Validates: Requirements 1.3, 5.6, 11.1**

**Property 4: Profile Version History**
*For any* profile update operation, the system should increment the version number and record a timestamp, maintaining a complete history of changes.
**Validates: Requirements 1.4**

**Property 5: Unique Citizen ID Generation**
*For any* set of citizen registrations, all generated Citizen_IDs should be unique with no collisions.
**Validates: Requirements 1.7**

**Property 6: Comprehensive Scheme Evaluation**
*For any* complete citizen profile, the eligibility engine should evaluate the profile against all active schemes in the database, not just a subset.
**Validates: Requirements 2.1**

**Property 7: Complex Eligibility Reasoning**
*For any* scheme with multi-condition eligibility rules (AND/OR logic, contextual requirements), the eligibility engine should correctly determine qualification based on all conditions.
**Validates: Requirements 2.3**

**Property 8: Confidence Score Bounds**
*For any* eligibility determination, the computed confidence score should be a value between 0.0 and 1.0 inclusive.
**Validates: Requirements 2.4**

**Property 9: Scheme Ranking Order**
*For any* set of matched schemes, the returned list should be sorted in descending order by the ranking score (computed from confidence, benefit amount, and deadline urgency).
**Validates: Requirements 2.5**

**Property 10: Profile Change Triggers Re-evaluation**
*For any* citizen profile update that changes eligibility-relevant fields (income, age, caste, state), the system should automatically trigger eligibility re-evaluation.
**Validates: Requirements 2.7, 14.3**

**Property 11: Explanation Completeness and Language Consistency**
*For any* eligibility decision (eligible or ineligible), the system should generate an explanation in the citizen's selected language that lists all criteria evaluated and their satisfaction status.
**Validates: Requirements 3.1, 3.2, 3.3, 9.4**

**Property 12: Application Form Pre-filling**
*For any* scheme application initiated by a citizen, all form fields that have corresponding data in the citizen's profile should be automatically pre-filled with correct values.
**Validates: Requirements 4.1**

**Property 13: Required Document Identification**
*For any* scheme, the system should correctly identify all document types required by that scheme and prompt the citizen for any missing documents.
**Validates: Requirements 4.2**

**Property 14: Application Submission with Complete Data**
*For any* application where all required data and documents are available, the system should successfully submit the application to the government portal (via API or PDF generation).
**Validates: Requirements 4.3**

**Property 15: Application State Persistence**
*For any* successful application submission, the system should store the application with an initial status of "Submitted" and a unique application_id.
**Validates: Requirements 4.5**

**Property 16: Document Format Validation**
*For any* document upload, the system should accept files in PDF, JPG, or PNG format up to 5MB and reject all other formats or sizes.
**Validates: Requirements 5.1**

**Property 17: Document Data Validation**
*For any* uploaded document with extracted data, the system should validate the data against scheme-specific requirements and citizen profile data.
**Validates: Requirements 5.3**

**Property 18: Document Classification**
*For any* uploaded document, the system should classify it into one of the categories: Aadhaar, PAN, Income Certificate, Caste Certificate, or Other, based on extracted content patterns.
**Validates: Requirements 5.4**

**Property 19: Document Verification Failure Explanation**
*For any* document that fails verification, the system should provide specific reasons for rejection (e.g., "Name mismatch", "Expired certificate", "Unreadable text").
**Validates: Requirements 5.5**

**Property 20: Document Reusability**
*For any* document that has been verified once, the system should mark it as reusable and allow it to be attached to multiple applications requiring the same document type without re-verification.
**Validates: Requirements 5.7**

**Property 21: IVR Language Consistency**
*For any* IVR session, once a citizen selects a language, all subsequent prompts and responses should be in that language.
**Validates: Requirements 6.2**

**Property 22: IVR Response Validation**
*For any* IVR question requiring citizen input, the system should validate the response before proceeding to the next question.
**Validates: Requirements 6.4**

**Property 23: IVR Consent Requirement**
*For any* application initiated through IVR, the system should only submit the application after explicitly collecting and recording citizen consent.
**Validates: Requirements 6.6**

**Property 24: Multi-Channel Notification Triggering**
*For any* application submission, the system should trigger notifications on all enabled channels (SMS, Email, WhatsApp) for that citizen.
**Validates: Requirements 7.1**

**Property 25: Status Change Notifications**
*For any* application status change, the system should send notifications to the citizen's registered contact channels.
**Validates: Requirements 7.2**

**Property 26: New Scheme Match Notifications**
*For any* new scheme that matches a citizen's profile (either new scheme added or profile updated), the system should send a notification to the citizen.
**Validates: Requirements 7.3**

**Property 27: Deadline Reminder Scheduling**
*For any* scheme with an application deadline, the system should send reminder notifications to eligible citizens at 7 days and 1 day before the deadline.
**Validates: Requirements 7.4**

**Property 28: Notification Content Completeness**
*For any* notification sent, it should include the application_id (if applicable), scheme_name, and current status.
**Validates: Requirements 7.5**

**Property 29: Notification Opt-out Respect**
*For any* citizen who has opted out of a specific notification channel, the system should not send notifications to that channel.
**Validates: Requirements 7.6**

**Property 30: Application List Completeness**
*For any* citizen, when they view their application dashboard, the system should display all applications they have submitted, with no omissions.
**Validates: Requirements 8.1**

**Property 31: Application Status Synchronization**
*For any* application status update received from a government system, the system should reflect the change in the application tracker.
**Validates: Requirements 8.2**

**Property 32: Valid Application Status Values**
*For any* application, its status should be one of: Submitted, Under_Review, Approved, Rejected, or Disbursed.
**Validates: Requirements 8.3**

**Property 33: Rejection Reason Display**
*For any* application with status "Rejected", the system should display the rejection reason provided by the government system.
**Validates: Requirements 8.4**

**Property 34: Disbursement Information Display**
*For any* application with status "Disbursed", the system should display the disbursement date and amount.
**Validates: Requirements 8.5**

**Property 35: Application Receipt Generation**
*For any* submitted application, the system should generate a downloadable receipt containing application details.
**Validates: Requirements 8.6**

**Property 36: System-Wide Language Consistency**
*For any* logged-in citizen, all UI elements, scheme descriptions, notifications, and AI-generated content should be displayed in the citizen's selected language preference, and this preference should persist across sessions.
**Validates: Requirements 9.2, 9.5**

**Property 37: Scheme Statistics Calculation**
*For any* scheme, the admin dashboard should correctly calculate and display application count, approval rate, and average processing time based on all applications for that scheme.
**Validates: Requirements 10.3**

**Property 38: Dashboard Filter Application**
*For any* combination of filters (state, district, scheme category, date range) applied on the admin dashboard, the results should include only records matching all selected filters.
**Validates: Requirements 10.4**

**Property 39: Error Monitoring Display**
*For any* system error that occurs, the admin dashboard should capture and display the error with its type and count.
**Validates: Requirements 10.5**

**Property 40: Multi-Factor Authentication Requirement**
*For any* citizen attempting to access their profile, the system should require successful OTP verification before granting access.
**Validates: Requirements 11.3**

**Property 41: Role-Based Access Control**
*For any* user (Citizen, Admin, System), the system should only allow access to resources and operations permitted for that role.
**Validates: Requirements 11.4**

**Property 42: Audit Logging Completeness**
*For any* automated decision (eligibility determination, document verification, application submission), the system should log the decision, timestamp, input data, and reasoning.
**Validates: Requirements 11.5**

**Property 43: Data Deletion with Anonymization**
*For any* citizen data deletion request, the system should remove all personally identifiable information within the specified timeframe while retaining anonymized data for analytics.
**Validates: Requirements 11.7**

**Property 44: API Rate Limiting**
*For any* API endpoint, when the request rate exceeds the configured threshold (10,000 req/s), the system should apply throttling and return HTTP 429 responses.
**Validates: Requirements 12.5**

**Property 45: Bias Detection and Alerting**
*For any* demographic group, if the eligibility match rate differs from the overall average by more than 10%, the bias monitor should flag the disparity and alert administrators.
**Validates: Requirements 13.2, 13.3**

**Property 46: AI Decision Explainability Coverage**
*For any* AI-driven eligibility decision, the system should provide a human-readable explanation.
**Validates: Requirements 13.4**

**Property 47: Edge Case Flagging**
*For any* application that the AI identifies as an edge case (low confidence, conflicting criteria), the system should flag it for human review.
**Validates: Requirements 13.5**

**Property 48: Scheme Data Persistence**
*For any* new scheme added by an admin, all provided fields (name, description, eligibility criteria, benefits, deadlines) should be correctly stored and retrievable.
**Validates: Requirements 14.1**

**Property 49: Complex Rule Storage**
*For any* scheme with complex eligibility rules entered through the form interface, the rules should be stored in a structured format that can be correctly interpreted by the eligibility engine.
**Validates: Requirements 14.2**

**Property 50: Expired Scheme Exclusion**
*For any* scheme marked as expired or inactive, the system should exclude it from eligibility matching for all citizens.
**Validates: Requirements 14.5**

## Error Handling

### Error Categories and Handling Strategies

**1. User Input Errors**
- **Invalid Aadhaar Format**: Return HTTP 400 with message "Invalid Aadhaar number format. Please enter 12 digits."
- **Missing Mandatory Fields**: Return HTTP 400 with list of missing fields
- **Invalid Document Format**: Return HTTP 400 with message "Unsupported file format. Please upload PDF, JPG, or PNG."
- **File Size Exceeded**: Return HTTP 413 with message "File size exceeds 5MB limit."

**2. Authentication/Authorization Errors**
- **Invalid OTP**: Return HTTP 401 with message "Invalid OTP. Please try again."
- **Expired Session**: Return HTTP 401 with message "Session expired. Please log in again."
- **Insufficient Permissions**: Return HTTP 403 with message "You don't have permission to access this resource."

**3. External Service Errors**
- **Bedrock API Failure**: Retry up to 3 times with exponential backoff. If all retries fail, fall back to rule-based eligibility matching and log error.
- **Textract API Failure**: Retry up to 3 times. If all retries fail, mark document as "Verification Pending" and notify admin.
- **Government Portal API Failure**: Retry up to 3 times. If all retries fail, generate PDF form and notify citizen to submit manually.
- **Translation API Failure**: Fall back to English content and log error.

**4. Data Consistency Errors**
- **Duplicate Citizen ID**: This should never happen due to UUID generation. If detected, log critical error and alert on-call engineer.
- **Missing Profile Data**: Return HTTP 404 with message "Citizen profile not found."
- **Missing Scheme Data**: Return HTTP 404 with message "Scheme not found or has been removed."

**5. System Errors**
- **DynamoDB Throttling**: Implement exponential backoff with jitter. If throttling persists, alert on-call engineer.
- **Lambda Timeout**: Set timeout to 30 seconds for most functions, 5 minutes for batch processing. If timeout occurs, log error with input data for debugging.
- **Neptune Query Timeout**: Set timeout to 10 seconds. If timeout occurs, fall back to DynamoDB scan (slower but more reliable).

**6. Business Logic Errors**
- **Application Already Submitted**: Return HTTP 409 with message "You have already applied to this scheme. Application ID: {id}"
- **Scheme Deadline Passed**: Return HTTP 400 with message "Application deadline for this scheme has passed."
- **Ineligible Application Attempt**: Return HTTP 400 with message "You are not eligible for this scheme. Reason: {explanation}"

### Error Response Format

All API errors follow this structure:
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      "field": "specific_field_name",
      "reason": "detailed_reason"
    },
    "request_id": "unique_request_id_for_debugging"
  }
}
```

### Retry and Circuit Breaker Patterns

**Retry Strategy:**
- Transient errors (5xx from external APIs): Retry up to 3 times with exponential backoff (1s, 2s, 4s)
- Rate limiting (429): Retry with backoff based on Retry-After header
- Timeout errors: Retry once with increased timeout

**Circuit Breaker:**
- If external service (Bedrock, Textract, Government Portal) fails >50% of requests in 1 minute, open circuit for 5 minutes
- During open circuit, use fallback mechanisms (rule-based matching, manual verification, PDF generation)
- After 5 minutes, attempt half-open state with single test request

### Graceful Degradation

**Priority Levels:**
1. **Critical**: Citizen registration, profile retrieval, application tracking (must always work)
2. **High**: Eligibility matching, application submission (use fallbacks if AI fails)
3. **Medium**: Notifications, document verification (can be delayed)
4. **Low**: Admin dashboard, analytics (can be temporarily unavailable)

**Degradation Strategy:**
- If Bedrock unavailable: Use rule-based eligibility matching (covers 80% of schemes)
- If Textract unavailable: Queue documents for manual verification
- If Translation unavailable: Serve content in English with apology message
- If Neptune unavailable: Fall back to DynamoDB scans (slower but functional)

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests:**
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions (invalid formats, missing data, service failures)
- Integration points between components
- Mock external services (Bedrock, Textract, Government APIs)

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Minimum 100 iterations per property test
- Each test references its design document property

### Property-Based Testing Configuration

**Framework Selection:**
- **Python**: Use Hypothesis library
- **TypeScript/JavaScript**: Use fast-check library
- **Java**: Use jqwik library

**Test Configuration:**
```python
# Example for Python/Hypothesis
from hypothesis import given, settings
import hypothesis.strategies as st

@settings(max_examples=100)
@given(
    name=st.text(min_size=1, max_size=100),
    age=st.integers(min_value=0, max_value=120),
    income=st.integers(min_value=0, max_value=10000000)
)
def test_profile_creation_completeness(name, age, income):
    """
    Feature: nagarik-ai, Property 1: Profile Data Completeness
    For any citizen registration request, if all mandatory fields are provided,
    the system should successfully create a profile.
    """
    profile_data = {
        "name": name,
        "age": age,
        "gender": "Male",
        "address": {"state": "Maharashtra", "district": "Mumbai", "pincode": "400001"},
        "income": income,
        "caste": "General",
        "occupation": "Engineer"
    }
    
    response = registration_service.create_profile(profile_data)
    
    assert response.status == "success"
    assert response.citizen_id is not None
    assert len(response.citizen_id) > 0
```

**Test Tagging:**
Every property-based test must include a comment with:
- Feature name: `nagarik-ai`
- Property number and title from design document
- Brief property statement

### Unit Test Coverage Requirements

**Minimum Coverage Targets:**
- Line coverage: 80%
- Branch coverage: 75%
- Critical paths (registration, eligibility, application): 95%

**Key Unit Test Scenarios:**

1. **Registration Service:**
   - Valid registration with all fields
   - Registration with missing optional fields
   - Invalid Aadhaar format rejection
   - Duplicate Aadhaar handling
   - Profile update with version increment

2. **Eligibility Service:**
   - Simple rule matching (age, income, state)
   - Complex rule matching with Bedrock
   - Confidence score calculation
   - Scheme ranking algorithm
   - Empty scheme database handling

3. **Application Service:**
   - Successful API submission
   - PDF generation for non-API schemes
   - Missing document detection
   - Duplicate application prevention
   - Status update synchronization

4. **Document Service:**
   - Valid document upload and storage
   - Textract extraction and classification
   - Document verification logic
   - Reusability marking
   - S3 encryption verification

5. **Notification Service:**
   - Multi-channel notification triggering
   - Template rendering with citizen data
   - Opt-out preference handling
   - Retry logic for failed notifications

6. **IVR System:**
   - Language selection flow
   - Voice input transcription
   - Touch-tone fallback
   - Consent collection
   - Application submission via voice

7. **Security:**
   - PII encryption before storage
   - OTP generation and validation
   - Role-based access control enforcement
   - Audit log creation for decisions

### Integration Testing

**Test Environments:**
- **Development**: Mock all external services
- **Staging**: Use AWS service sandboxes (Bedrock, Textract with test data)
- **Production**: Canary deployments with 5% traffic

**Integration Test Scenarios:**
1. End-to-end citizen journey: Registration → Eligibility → Application → Tracking
2. IVR flow: Call → Language selection → Eligibility check → Application
3. Admin workflow: Add scheme → Trigger re-evaluation → View statistics
4. Notification flow: Application submission → Multi-channel delivery → Opt-out
5. Document workflow: Upload → Textract extraction → Verification → Reuse

### Load and Performance Testing

**Tools:** Apache JMeter, AWS Load Testing Solution

**Test Scenarios:**
1. **Eligibility Matching Load:**
   - 10,000 concurrent eligibility requests
   - Target: <3 seconds response time for 95th percentile
   - Measure: Bedrock API latency, Neptune query time, Lambda cold starts

2. **Application Submission Load:**
   - 5,000 concurrent application submissions
   - Target: <5 seconds for API submissions, <10 seconds for PDF generation
   - Measure: DynamoDB write latency, S3 upload time, external API response time

3. **Document Upload Load:**
   - 2,000 concurrent document uploads (5MB each)
   - Target: <10 seconds for upload + Textract extraction
   - Measure: S3 upload bandwidth, Textract processing time

4. **Sustained Load:**
   - 1 million users over 24 hours
   - Target: 99.9% success rate, <3 seconds average response time
   - Measure: DynamoDB throttling, Lambda concurrency limits, API Gateway errors

### Security Testing

**Automated Security Scans:**
- OWASP ZAP for API vulnerability scanning
- AWS Inspector for infrastructure security
- Snyk for dependency vulnerability scanning
- AWS Secrets Manager rotation testing

**Manual Security Testing:**
- Penetration testing by third-party security firm (quarterly)
- PII encryption verification in DynamoDB
- TLS configuration validation
- RBAC bypass attempts
- SQL injection and XSS testing (though using DynamoDB, still test input validation)

### Bias and Fairness Testing

**Methodology:**
1. Create synthetic citizen profiles representing all demographic groups
2. Run eligibility matching for all profiles
3. Calculate match rates by: gender, caste, state, income bracket, age group
4. Flag disparities >10% from overall average
5. Investigate flagged disparities for root cause (data imbalance, biased criteria, model bias)

**Metrics:**
- Eligibility match rate by demographic group
- Application approval rate by demographic group
- Average benefit amount by demographic group
- Time to disbursement by demographic group

**Frequency:** Run bias tests weekly in staging, monthly in production

### Monitoring and Observability in Testing

**Test Observability:**
- All tests emit metrics to CloudWatch
- Failed tests trigger SNS notifications
- Test execution traces stored in X-Ray
- Test coverage reports published to S3

**Production Monitoring:**
- Real-time dashboards for eligibility match rates, application success rates, API latencies
- Alarms for error rate >1%, latency >5 seconds, bias disparity >10%
- Weekly reports on system health, usage trends, bias metrics
- Quarterly transparency reports on demographic fairness

### Continuous Testing

**CI/CD Pipeline:**
1. **Commit Stage:** Unit tests, linting, security scans (5 minutes)
2. **Integration Stage:** Integration tests with mocked services (15 minutes)
3. **Staging Stage:** Full integration tests with AWS sandboxes (30 minutes)
4. **Production Stage:** Canary deployment with 5% traffic, monitor for 1 hour, then full rollout

**Automated Rollback:**
- If error rate >5% during canary: automatic rollback
- If latency >10 seconds for 95th percentile: automatic rollback
- If bias disparity >15% detected: alert and manual review before rollback
