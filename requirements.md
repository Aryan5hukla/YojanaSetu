# Yojana-Setu: Requirements Document

## 1. Project Overview

### Problem Statement
Millions of Indian citizens, particularly in rural areas, remain unaware of government welfare schemes they are eligible for. The current discovery process requires:
- Navigating complex government portals with English-heavy interfaces
- Understanding bureaucratic terminology and eligibility criteria
- Physical visits to government offices for guidance
- High digital literacy and reliable internet connectivity

This creates a significant barrier for the intended beneficiaries, resulting in low scheme adoption rates and missed opportunities for financial assistance.

### Solution
Yojana-Setu is an AI-driven voice-first platform that democratizes access to government welfare schemes through:
- Natural language conversations in Indian regional languages
- Intelligent mapping of life situations to scheme eligibility
- Step-by-step application guidance via audio
- Proactive notifications for newly launched relevant schemes

The system leverages AWS AI services (Amazon Bedrock, Kendra) to provide accurate, contextual recommendations while operating efficiently on low-bandwidth networks.

---

## 2. Target Audience (User Persona)

### Primary Persona: Ramesh - The Rural Farmer

**Demographics:**
- Age: 45 years old
- Occupation: Small-scale farmer (2-acre landholding)
- Location: Rural Maharashtra
- Primary Language: Marathi (limited Hindi comprehension)
- Education: 5th grade education (functional literacy)

**Technology Profile:**
- Device: Basic Android smartphone (₹5,000-8,000 range)
- Connectivity: Primarily 2G network, occasional 3G access
- Digital Literacy: Can use WhatsApp for voice messages, limited text reading
- Internet Usage: <500MB monthly data plan

**Pain Points:**
- Cannot read complex government documents in English/Hindi
- Unaware of schemes like PM-KISAN, Crop Insurance, or Soil Health Card
- Intimidated by government office visits
- Loses crops to natural disasters but doesn't know about compensation schemes
- Struggles with form-filling and documentation requirements

**Goals:**
- Discover schemes relevant to his farming situation
- Understand eligibility without visiting offices
- Get guidance in Marathi through voice
- Receive timely alerts about new agricultural schemes

---

## 3. Functional Requirements

### 3.1 Voice Interface & Multi-Language Support

- **FR-1.1:** System MUST accept audio input in the following Indian languages:
  - Hindi (primary)
  - Marathi
  - Bhojpuri
  - Tamil (future phase)
  - Telugu (future phase)

- **FR-1.2:** System MUST support dialect variations within each language (e.g., Vidarbha Marathi vs. Konkan Marathi)

- **FR-1.3:** System MUST provide audio responses in the same language as user input

- **FR-1.4:** System MUST handle background noise typical in rural environments (farm sounds, traffic, family conversations)

- **FR-1.5:** Audio input duration MUST support 5-60 second voice messages

### 3.2 Intelligent Scheme Discovery

- **FR-2.1:** System MUST accept vague, situation-based queries such as:
  - "My crops were destroyed by hail"
  - "I want to buy a tractor but don't have money"
  - "My daughter is getting married next year"
  - "I am 65 years old and have no income"

- **FR-2.2:** System MUST map user situations to specific government schemes using AI reasoning (not keyword matching)

- **FR-2.3:** System MUST provide top 3 most relevant scheme recommendations ranked by eligibility match

- **FR-2.4:** For each recommended scheme, system MUST provide:
  - Scheme name in user's language
  - Brief description (30-second audio summary)
  - Eligibility criteria in simple terms
  - Benefit amount/type
  - Application deadline (if applicable)

- **FR-2.5:** System MUST ask clarifying questions when user input is ambiguous (e.g., "How many acres of land do you have?")

- **FR-2.6:** System MUST support follow-up questions about recommended schemes

### 3.3 Application Guidance

- **FR-3.1:** System MUST provide step-by-step audio guidance for scheme application process

- **FR-3.2:** Guidance MUST include:
  - Required documents checklist
  - Where to submit application (online portal URL, physical office address)
  - Whom to contact for help (helpline numbers)
  - Expected processing timeline

- **FR-3.3:** System MUST allow users to replay any guidance step

- **FR-3.4:** System MUST provide guidance in a conversational, non-technical tone

- **FR-3.5:** System MUST save user's application progress for later retrieval

### 3.4 Proactive Alerts & Notifications

- **FR-4.1:** System MUST send WhatsApp voice note alerts when new schemes matching user profile are launched

- **FR-4.2:** System MUST send reminders for:
  - Upcoming application deadlines
  - Document submission dates
  - Scheme renewal periods

- **FR-4.3:** Alert frequency MUST be configurable (daily/weekly/monthly)

- **FR-4.4:** Users MUST be able to opt-out of alerts via voice command

- **FR-4.5:** System MUST send alerts in user's preferred language

### 3.5 User Profile Management

- **FR-5.1:** System MUST collect and store user profile information:
  - Age, occupation, location (district/state)
  - Land ownership details (for farmers)
  - Family composition (dependents, elderly parents)
  - Income category (BPL/APL)

- **FR-5.2:** Profile collection MUST happen conversationally through voice

- **FR-5.3:** Users MUST be able to update profile information via voice commands

- **FR-5.4:** System MUST use profile data to personalize scheme recommendations

---

## 4. Non-Functional Requirements

### 4.1 Performance & Latency

- **NFR-1.1:** Voice response latency MUST be under 3 seconds (95th percentile) to maintain conversational flow

- **NFR-1.2:** Speech-to-text transcription MUST complete within 1 second for 30-second audio

- **NFR-1.3:** AI reasoning and scheme matching MUST complete within 1.5 seconds

- **NFR-1.4:** Text-to-speech synthesis MUST complete within 0.5 seconds for 100-word responses

- **NFR-1.5:** System MUST handle concurrent requests with <5% latency degradation up to 1000 simultaneous users

### 4.2 Accessibility & User Experience

- **NFR-2.1:** UI MUST be "Voice-First" with minimal text dependency

- **NFR-2.2:** All interactive elements MUST have:
  - Minimum touch target size of 48x48 dp
  - High contrast colors (WCAG AA compliant)
  - Large, readable fonts (minimum 18sp)

- **NFR-2.3:** System MUST provide audio feedback for all user actions

- **NFR-2.4:** Navigation MUST be possible entirely through voice commands

- **NFR-2.5:** System MUST support screen readers for visually impaired users

- **NFR-2.6:** Error messages MUST be communicated in simple, non-technical language via audio

### 4.3 Connectivity & Offline Support

- **NFR-3.1:** System MUST function on low-bandwidth networks (2G: 50-100 Kbps, 3G: 200-400 Kbps)

- **NFR-3.2:** Audio files MUST be compressed to minimize data usage (<50KB per 30-second clip)

- **NFR-3.3:** System MUST implement progressive loading for scheme information

- **NFR-3.4:** System MUST cache frequently accessed scheme data locally

- **NFR-3.5:** System MUST provide graceful degradation when network is unavailable:
  - Queue voice messages for later processing
  - Display cached scheme information
  - Notify user of offline status

- **NFR-3.6:** System MUST auto-retry failed requests with exponential backoff

### 4.4 Scalability & Reliability

- **NFR-4.1:** System MUST support horizontal scaling to handle 100,000+ daily active users

- **NFR-4.2:** System MUST use AWS Serverless architecture (Lambda, API Gateway) for automatic scaling

- **NFR-4.3:** System MUST maintain 99.5% uptime (excluding planned maintenance)

- **NFR-4.4:** Database read/write operations MUST scale automatically with demand

- **NFR-4.5:** System MUST implement circuit breakers for external service dependencies

- **NFR-4.6:** System MUST handle traffic spikes (e.g., post-disaster scheme announcements) without degradation

### 4.5 Security & Privacy

- **NFR-5.1:** All data transmission MUST be encrypted using TLS 1.3

- **NFR-5.2:** User voice recordings MUST be deleted after transcription (within 24 hours)

- **NFR-5.3:** Personal information MUST be encrypted at rest using AES-256

- **NFR-5.4:** System MUST comply with India's Digital Personal Data Protection Act (DPDPA) 2023

- **NFR-5.5:** Users MUST be able to request data deletion (Right to be Forgotten)

- **NFR-5.6:** System MUST implement rate limiting to prevent abuse (max 50 requests/user/hour)

### 4.6 Monitoring & Observability

- **NFR-6.1:** System MUST log all user interactions for debugging and improvement

- **NFR-6.2:** System MUST track key metrics:
  - Voice query success rate
  - Average response latency
  - Scheme recommendation accuracy
  - User satisfaction scores

- **NFR-6.3:** System MUST send alerts for:
  - Error rates exceeding 5%
  - Latency exceeding 5 seconds
  - Service downtime

- **NFR-6.4:** System MUST provide real-time dashboards for operational monitoring

---

## 5. AI & Data Requirements

### 5.1 AI Reasoning & Intelligence

- **AI-1.1:** System MUST use Amazon Bedrock with Claude 3 Sonnet model for natural language understanding

- **AI-1.2:** AI MUST perform semantic reasoning to map user life situations to scheme eligibility criteria, NOT simple keyword matching

- **AI-1.3:** AI MUST handle ambiguous queries by:
  - Identifying missing information
  - Asking targeted clarifying questions
  - Maintaining conversation context across multiple turns

- **AI-1.4:** AI MUST understand context such as:
  - Seasonal farming cycles (Kharif/Rabi)
  - Regional disasters (drought, floods, cyclones)
  - Life events (marriage, death, childbirth)

- **AI-1.5:** AI MUST provide reasoning transparency:
  - Explain why a scheme was recommended
  - Clarify which eligibility criteria the user meets

### 5.2 Knowledge Base & Information Retrieval

- **AI-2.1:** System MUST use Amazon Kendra to index government scheme documents

- **AI-2.2:** Knowledge base MUST include:
  - Central government schemes (PM-KISAN, PMAY, PMJAY, etc.)
  - State-specific schemes (Maharashtra, UP, Bihar, etc.)
  - District-level schemes
  - Scheme guidelines (PDF documents from official portals)

- **AI-2.3:** System MUST update knowledge base automatically when new schemes are published

- **AI-2.4:** System MUST support semantic search across scheme documents (not just keyword search)

- **AI-2.5:** System MUST extract structured information from unstructured PDFs:
  - Eligibility criteria
  - Benefit amounts
  - Application procedures
  - Required documents

- **AI-2.6:** Knowledge base MUST be versioned to track scheme changes over time

### 5.3 Hallucination Control & Accuracy

- **AI-3.1:** System MUST implement Amazon Bedrock Guardrails to prevent:
  - Inventing fake schemes
  - Providing incorrect eligibility criteria
  - Hallucinating benefit amounts
  - Fabricating application procedures

- **AI-3.2:** System MUST cite source documents for all scheme information provided

- **AI-3.3:** System MUST validate AI responses against knowledge base before presenting to user

- **AI-3.4:** System MUST use confidence scoring:
  - High confidence (>90%): Provide direct answer
  - Medium confidence (70-90%): Provide answer with disclaimer
  - Low confidence (<70%): Admit uncertainty and suggest contacting helpline

- **AI-3.5:** System MUST implement human-in-the-loop review for:
  - New scheme additions
  - Eligibility criteria changes
  - User-reported inaccuracies

- **AI-3.6:** System MUST maintain accuracy metrics:
  - Scheme recommendation precision/recall
  - Eligibility criteria accuracy
  - User feedback on response quality

### 5.4 Speech Processing

- **AI-4.1:** System MUST use AWS Transcribe for speech-to-text with Indian language support

- **AI-4.2:** System MUST use AWS Polly for text-to-speech with natural-sounding Indian voices

- **AI-4.3:** Speech recognition MUST achieve >85% accuracy for supported languages

- **AI-4.4:** System MUST handle code-mixing (e.g., Hindi-English, Marathi-Hindi)

- **AI-4.5:** System MUST improve speech recognition over time using user corrections

### 5.5 Data Management

- **AI-5.1:** System MUST maintain structured scheme database with fields:
  - Scheme ID, name (multilingual)
  - Eligibility criteria (structured rules)
  - Benefit type and amount
  - 