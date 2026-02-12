# Requirements Document: NagarikAI

## Introduction

NagarikAI is an AI-powered Universal Government Benefits Platform designed to help Indian citizens discover, understand eligibility for, and apply to 1,500+ central and state welfare schemes. The platform addresses critical challenges including fragmented government portals, complex eligibility criteria, language barriers, and manual application processes that result in billions of rupees in unclaimed benefits annually.

The system serves both literate and illiterate citizens through multiple interaction channels (web, mobile, voice IVR) with multilingual support, while maintaining strict privacy, security, and responsible AI practices.

## Glossary

- **Citizen**: An Indian resident who registers on the platform to discover and apply for welfare schemes
- **Scheme**: A government welfare program (central or state) offering benefits to eligible citizens
- **Profile**: A citizen's demographic, socioeconomic, and document data stored in the system
- **Eligibility_Engine**: The AI-powered component that matches citizens to schemes based on criteria
- **Application**: A formal request submitted by a citizen to a government scheme
- **Document_Verifier**: The AI component that validates uploaded documents against scheme requirements
- **IVR_System**: Interactive Voice Response system for voice-based interaction
- **Admin**: Government official or platform operator with monitoring and oversight privileges
- **Explainability_Module**: Component that provides human-readable reasons for eligibility decisions
- **Notification_Service**: System that sends updates via SMS, Email, and WhatsApp
- **Application_Tracker**: Component that monitors application status from submission to disbursement
- **Scheme_Database**: Repository containing details of 1,500+ welfare schemes with eligibility criteria

## Requirements

### Requirement 1: Citizen Registration and Profile Management

**User Story:** As a citizen, I want to create a profile once with my personal, demographic, and socioeconomic information, so that I can discover all schemes I'm eligible for without repeated data entry.

#### Acceptance Criteria

1. WHEN a new citizen accesses the platform, THE Registration_System SHALL collect name, age, gender, address, income, caste, disability status, occupation, and family details
2. WHEN a citizen provides Aadhaar number, THE Registration_System SHALL validate it against UIDAI format specifications
3. WHEN profile data is submitted, THE Profile_Storage SHALL encrypt sensitive fields using AES-256 before storing in DynamoDB
4. WHEN a citizen updates their profile, THE Profile_Storage SHALL maintain version history with timestamps
5. WHEN profile data is incomplete, THE Registration_System SHALL identify missing mandatory fields and prompt the citizen
6. THE Registration_System SHALL support profile creation in Hindi, English, Tamil, Bengali, and Marathi for MVP
7. WHEN a citizen completes registration, THE System SHALL generate a unique Citizen_ID for future authentication

### Requirement 2: AI-Based Eligibility Matching

**User Story:** As a citizen, I want the system to automatically identify all schemes I'm eligible for based on my profile, so that I don't miss benefits due to lack of awareness.

#### Acceptance Criteria

1. WHEN a citizen profile is complete, THE Eligibility_Engine SHALL evaluate the profile against all 1,500+ schemes in the Scheme_Database
2. WHEN evaluating eligibility, THE Eligibility_Engine SHALL query the Neptune graph database to match citizen attributes with scheme criteria
3. WHEN a scheme has complex multi-condition eligibility rules, THE Eligibility_Engine SHALL use Amazon Bedrock LLM to reason about qualification
4. WHEN eligibility is determined, THE Eligibility_Engine SHALL compute a confidence score between 0 and 1 for each matched scheme
5. WHEN multiple schemes match, THE Ranking_Module SHALL order schemes by relevance score, benefit amount, and application deadline urgency
6. THE Eligibility_Engine SHALL complete matching for all schemes within 3 seconds of profile submission
7. WHEN a citizen's profile changes, THE Eligibility_Engine SHALL automatically re-evaluate eligibility and notify of new matches

### Requirement 3: Explainable Eligibility Decisions

**User Story:** As a citizen, I want to understand why I am or am not eligible for a scheme, so that I can trust the system and take corrective actions if needed.

#### Acceptance Criteria

1. WHEN a scheme is marked as eligible, THE Explainability_Module SHALL generate a human-readable explanation listing which criteria were satisfied
2. WHEN a scheme is marked as ineligible, THE Explainability_Module SHALL specify which criteria were not met and by how much
3. WHEN an explanation is generated, THE Explainability_Module SHALL present it in the citizen's selected language
4. THE Explainability_Module SHALL use Amazon Bedrock to generate natural language explanations from structured eligibility rules
5. WHEN a citizen requests explanation, THE System SHALL display it within 2 seconds

### Requirement 4: Automated Application Submission

**User Story:** As a citizen, I want to apply to eligible schemes with one click, so that I can avoid manual form-filling and reduce application time.

#### Acceptance Criteria

1. WHEN a citizen selects a scheme to apply for, THE Auto_Application_System SHALL pre-fill all form fields using data from the citizen's profile
2. WHEN a scheme requires documents, THE Auto_Application_System SHALL identify required document types and prompt the citizen
3. WHEN all required data and documents are available, THE Auto_Application_System SHALL submit the application to the scheme's government portal API
4. WHEN a government portal lacks API integration, THE Auto_Application_System SHALL generate a downloadable pre-filled PDF form
5. WHEN submission succeeds, THE Application_Tracker SHALL store the application ID and initial status
6. THE Auto_Application_System SHALL complete form submission within 5 seconds for API-integrated schemes

### Requirement 5: Document Upload and AI Verification

**User Story:** As a citizen, I want to upload documents once and have them automatically verified, so that I can reuse them across multiple applications without repeated manual checks.

#### Acceptance Criteria

1. WHEN a citizen uploads a document, THE Document_Verifier SHALL accept PDF, JPG, and PNG formats up to 5MB per file
2. WHEN a document is uploaded, THE Document_Verifier SHALL use Amazon Textract to extract text and structured data
3. WHEN extracted data is available, THE Document_Verifier SHALL validate it against scheme-specific requirements
4. WHEN a document type is recognized, THE Document_Verifier SHALL classify it as Aadhaar, PAN, Income Certificate, Caste Certificate, or Other
5. WHEN document verification fails, THE Document_Verifier SHALL provide specific reasons for rejection
6. THE Document_Storage SHALL encrypt documents using AES-256 and store them in S3 with citizen-specific access controls
7. WHEN a document is verified once, THE System SHALL mark it as reusable for other scheme applications requiring the same document type

### Requirement 6: Voice-Based Interaction for Illiterate Citizens

**User Story:** As an illiterate citizen, I want to interact with the platform using voice in my local language, so that I can access benefits without needing to read or write.

#### Acceptance Criteria

1. WHEN a citizen calls the IVR number, THE IVR_System SHALL greet them and offer language selection from Hindi, English, Tamil, Bengali, and Marathi
2. WHEN a citizen selects a language, THE IVR_System SHALL conduct the entire interaction in that language using Amazon Connect
3. WHEN a citizen provides voice input, THE IVR_System SHALL use Amazon Transcribe to convert speech to text
4. WHEN profile data is needed, THE IVR_System SHALL ask questions one at a time and validate responses
5. WHEN eligible schemes are found, THE IVR_System SHALL read out the top 3 schemes with brief descriptions
6. WHEN a citizen wants to apply, THE IVR_System SHALL collect consent and initiate application submission
7. THE IVR_System SHALL support touch-tone input as a fallback for voice recognition failures

### Requirement 7: Multi-Channel Notifications

**User Story:** As a citizen, I want to receive timely updates about my applications via SMS, Email, and WhatsApp, so that I stay informed without needing to check the portal repeatedly.

#### Acceptance Criteria

1. WHEN an application is submitted, THE Notification_Service SHALL send confirmation via SMS, Email, and WhatsApp within 1 minute
2. WHEN application status changes, THE Notification_Service SHALL send updates to the citizen's registered contact channels
3. WHEN a new scheme matches a citizen's profile, THE Notification_Service SHALL send a notification within 24 hours
4. WHEN a scheme deadline is approaching, THE Notification_Service SHALL send reminder notifications 7 days and 1 day before expiry
5. THE Notification_Service SHALL include application ID, scheme name, and status in all notifications
6. WHEN a citizen opts out of a notification channel, THE Notification_Service SHALL respect the preference and not send to that channel

### Requirement 8: Application Lifecycle Tracking

**User Story:** As a citizen, I want to track my application status from submission to benefit disbursement, so that I know the progress and can follow up if needed.

#### Acceptance Criteria

1. WHEN a citizen logs in, THE Application_Tracker SHALL display all submitted applications with current status
2. WHEN an application status is updated by the government system, THE Application_Tracker SHALL reflect the change within 1 hour
3. THE Application_Tracker SHALL support status values: Submitted, Under Review, Approved, Rejected, Disbursed
4. WHEN an application is rejected, THE Application_Tracker SHALL display the rejection reason provided by the government system
5. WHEN benefit is disbursed, THE Application_Tracker SHALL show disbursement date and amount
6. THE Application_Tracker SHALL allow citizens to download application receipts and status certificates

### Requirement 9: Multilingual Support

**User Story:** As a citizen who speaks a regional language, I want to use the platform in my preferred language, so that I can understand scheme details and eligibility without language barriers.

#### Acceptance Criteria

1. THE System SHALL support Hindi, English, Tamil, Bengali, and Marathi for all user-facing text in MVP
2. WHEN a citizen selects a language, THE System SHALL display all UI elements, scheme descriptions, and notifications in that language
3. WHEN scheme data is stored in English, THE Translation_Module SHALL use Amazon Translate to convert to the selected language
4. WHEN AI-generated explanations are created, THE System SHALL generate them directly in the citizen's selected language using Bedrock
5. THE System SHALL maintain language preference across sessions for logged-in citizens

### Requirement 10: Admin Dashboard and Monitoring

**User Story:** As a government administrator, I want to monitor platform usage, application success rates, and system health, so that I can ensure the platform serves citizens effectively.

#### Acceptance Criteria

1. WHEN an admin logs in, THE Admin_Dashboard SHALL display total registered citizens, active applications, and scheme-wise statistics
2. THE Admin_Dashboard SHALL show daily, weekly, and monthly trends for registrations and applications
3. WHEN viewing scheme statistics, THE Admin_Dashboard SHALL display application count, approval rate, and average processing time per scheme
4. THE Admin_Dashboard SHALL provide filters by state, district, scheme category, and date range
5. WHEN system errors occur, THE Admin_Dashboard SHALL display error counts and types in real-time
6. THE Admin_Dashboard SHALL allow admins to export reports in CSV and PDF formats

### Requirement 11: Security and Privacy

**User Story:** As a citizen, I want my personal data to be secure and private, so that I can trust the platform with sensitive information.

#### Acceptance Criteria

1. THE System SHALL encrypt all personally identifiable information using AES-256 before storing in DynamoDB
2. THE System SHALL use TLS 1.3 for all data transmission between client and server
3. WHEN a citizen accesses their profile, THE Authentication_System SHALL require multi-factor authentication using OTP
4. THE System SHALL implement role-based access control with separate permissions for Citizen, Admin, and System roles
5. WHEN any automated decision is made, THE Audit_Logger SHALL record the decision, timestamp, input data, and reasoning in CloudWatch Logs
6. THE System SHALL comply with India's Digital Personal Data Protection Act requirements for data minimization and purpose limitation
7. WHEN a citizen requests data deletion, THE System SHALL remove all personal data within 30 days while retaining anonymized analytics

### Requirement 12: Scalability and Performance

**User Story:** As a platform operator, I want the system to handle millions of concurrent users without degradation, so that all citizens can access benefits during peak times.

#### Acceptance Criteria

1. THE System SHALL support 500 million registered citizen profiles
2. WHEN concurrent users reach 1 million, THE System SHALL maintain response times under 3 seconds for eligibility matching
3. THE System SHALL use DynamoDB auto-scaling to handle variable load patterns
4. THE System SHALL deploy Lambda functions with provisioned concurrency for critical paths
5. WHEN API request rate exceeds 10,000 requests per second, THE System SHALL use API Gateway throttling to protect backend services
6. THE System SHALL achieve 99.9% uptime measured monthly

### Requirement 13: Responsible AI and Bias Mitigation

**User Story:** As a platform operator, I want to ensure AI decisions are fair and unbiased, so that all citizens receive equal treatment regardless of background.

#### Acceptance Criteria

1. WHEN training or fine-tuning AI models, THE System SHALL use balanced datasets representing all states, castes, genders, and income levels
2. THE Bias_Monitor SHALL track eligibility match rates across demographic groups and flag disparities exceeding 10%
3. WHEN bias is detected, THE System SHALL alert admins and trigger a model review process
4. THE Explainability_Module SHALL provide explanations for all AI-driven eligibility decisions to enable human oversight
5. THE System SHALL maintain human-in-the-loop review for applications flagged as edge cases by the AI
6. THE System SHALL publish quarterly transparency reports showing eligibility match rates by demographic category

### Requirement 14: Scheme Database Management

**User Story:** As a scheme administrator, I want to add and update scheme details easily, so that citizens always see current eligibility criteria and benefits.

#### Acceptance Criteria

1. WHEN a new scheme is launched, THE Scheme_Management_System SHALL allow admins to add scheme details including name, description, eligibility criteria, benefits, and deadlines
2. WHEN eligibility criteria are complex, THE Scheme_Management_System SHALL support structured rule entry using a form-based interface
3. WHEN a scheme is updated, THE System SHALL automatically re-evaluate all citizen profiles against the new criteria within 24 hours
4. THE Scheme_Database SHALL store scheme data in Neptune graph format with nodes for schemes and edges for eligibility relationships
5. WHEN a scheme expires, THE Scheme_Management_System SHALL mark it as inactive and exclude it from future eligibility matching

### Requirement 15: MVP Scope Definition

**User Story:** As a product manager, I want to define a minimal viable product that can be built in 2 weeks, so that we can validate the concept with real users quickly.

#### Acceptance Criteria

1. THE MVP SHALL support citizen registration with basic profile fields: name, age, gender, state, income, and caste
2. THE MVP SHALL include 50 high-impact central government schemes in the Scheme_Database
3. THE MVP SHALL implement eligibility matching using rule-based logic for simple criteria and Bedrock LLM for complex criteria
4. THE MVP SHALL support web-based interaction in Hindi and English only
5. THE MVP SHALL implement one-click application for 10 API-integrated schemes and PDF generation for others
6. THE MVP SHALL include SMS notifications for application submission and status updates
7. THE MVP SHALL provide basic application tracking dashboard for citizens
8. THE MVP SHALL implement explainability for eligibility decisions
9. THE MVP SHALL deploy on AWS in ap-south-1 region with basic security controls
10. THE MVP SHALL NOT include IVR, WhatsApp notifications, document AI verification, or admin dashboard

## Non-Functional Requirements

### Performance

- Eligibility matching SHALL complete within 3 seconds for a citizen profile against 1,500+ schemes
- API response time SHALL be under 500ms for 95th percentile requests
- Document upload and verification SHALL complete within 10 seconds for a 5MB file
- The system SHALL support 1 million concurrent users without degradation

### Scalability

- The system SHALL scale to 500 million registered citizen profiles
- DynamoDB tables SHALL use on-demand capacity mode to handle unpredictable traffic spikes
- Lambda functions SHALL scale automatically to handle up to 10,000 concurrent executions

### Availability

- The system SHALL maintain 99.9% uptime measured monthly
- The system SHALL implement multi-AZ deployment for all critical components
- The system SHALL perform automated health checks every 60 seconds

### Security

- All data at rest SHALL be encrypted using AES-256
- All data in transit SHALL use TLS 1.3
- The system SHALL implement role-based access control with least privilege principle
- The system SHALL log all access to personally identifiable information
- The system SHALL comply with India's Digital Personal Data Protection Act

### Compliance

- The system SHALL maintain audit logs for all automated decisions for minimum 7 years
- The system SHALL provide data export functionality for citizen data portability
- The system SHALL implement data deletion within 30 days of citizen request
- The system SHALL obtain explicit consent before processing sensitive personal data

### Observability

- The system SHALL log all errors and warnings to CloudWatch Logs
- The system SHALL emit custom metrics for eligibility match rates, application success rates, and API latencies
- The system SHALL implement distributed tracing using AWS X-Ray for request flow analysis
- The system SHALL alert on-call engineers when error rate exceeds 1% or latency exceeds 5 seconds

### Deployment

- The system SHALL deploy in AWS ap-south-1 (Mumbai) region for data residency compliance
- The system SHALL use Infrastructure as Code (CloudFormation or CDK) for all resource provisioning
- The system SHALL implement blue-green deployment for zero-downtime updates
- The system SHALL maintain separate environments for development, staging, and production
