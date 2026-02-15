# Yojana-Setu: Technical Design Document

## 1. System Architecture Overview

Yojana-Setu uses an **Event-Driven Serverless Architecture** on AWS to provide scalable, low-latency voice interactions for government scheme discovery.

### Architecture Flow

```mermaid
flowchart LR
    A[User Phone] -->|Voice Input| B[Amazon Connect/WhatsApp]
    B -->|Audio Stream| C[Amazon Transcribe]
    C -->|Text| D[AWS Lambda Orchestrator]
    D -->|Query| E[Amazon Kendra RAG]
    D -->|Prompt + Context| F[Amazon Bedrock]
    E -->|Scheme Documents| F
    F -->|Response Text| D
    D -->|Text| G[Amazon Polly]
    G -->|Audio| B
    B -->|Voice Output| A
    
    D <-->|Read/Write| H[(DynamoDB)]
    D -->|PII Detection| I[Amazon Comprehend]
```

### Key Architectural Decisions

- **Serverless-First:** AWS Lambda for auto-scaling and cost efficiency
- **Event-Driven:** Asynchronous processing with SQS for queue management
- **Multi-Modal AI:** Transcribe (STT) + Bedrock (Reasoning) + Polly (TTS)
- **RAG Pattern:** Kendra indexes government PDFs for accurate, grounded responses

---

## 2. Component Design

### 2.1 Frontend Interface

**Option A: WhatsApp Business API (Primary)**
- Leverages existing user behavior (700M+ WhatsApp users in India)
- Voice message support via WhatsApp Cloud API
- No app installation required

**Option B: React Native Voice-First App (Secondary)**
```javascript
// Core Voice Component
<VoiceRecorder
  onRecordingComplete={(audioBlob) => uploadToS3(audioBlob)}
  maxDuration={60}
  language="hi-IN"
/>
```

### 2.2 Orchestration Layer (AWS Lambda Functions)

**Lambda 1: Input Handler**
```python
def lambda_handler(event, context):
    # Extract audio from WhatsApp/Connect
    audio_url = event['audio_url']
    user_id = event['user_id']
    
    # Trigger Transcribe job
    transcribe_job = start_transcription(audio_url, language_code='hi-IN')
    
    # Store interaction metadata
    dynamodb.put_item(
        TableName='InteractionLogs',
        Item={'user_id': user_id, 'timestamp': now(), 'status': 'processing'}
    )
    
    return {'job_id': transcribe_job['TranscriptionJobName']}
```

**Lambda 2: Logic Processor (Core AI Workflow)**
```python
def process_query(transcribed_text, user_profile):
    # Step 1: PII Redaction
    redacted_text = comprehend.detect_pii_entities(Text=transcribed_text)
    
    # Step 2: RAG - Retrieve relevant schemes from Kendra
    kendra_response = kendra.query(
        IndexId='scheme-index',
        QueryText=redacted_text,
        AttributeFilter={'EqualsTo': {'Key': 'state', 'Value': user_profile['state']}}
    )
    
    # Step 3: Build context for Bedrock
    context_docs = [doc['DocumentExcerpt']['Text'] for doc in kendra_response['ResultItems'][:3]]
    
    # Step 4: Prompt Engineering
    system_prompt = """You are an empathetic government assistant helping rural Indians discover welfare schemes.
    - Speak in simple, conversational language
    - Ask clarifying questions if eligibility is unclear
    - Provide actionable next steps
    - Never hallucinate scheme details - only use provided context"""
    
    user_prompt = f"""User Query: {redacted_text}
    User Profile: Age {user_profile['age']}, Occupation: {user_profile['occupation']}
    
    Relevant Schemes:
    {context_docs}
    
    Recommend the top 3 schemes and explain why they match."""
    
    # Step 5: Invoke Bedrock
    bedrock_response = bedrock.invoke_model(
        modelId='anthropic.claude-3-sonnet-20240229-v1:0',
        body=json.dumps({
            'anthropic_version': 'bedrock-2023-05-31',
            'max_tokens': 500,
            'system': system_prompt,
            'messages': [{'role': 'user', 'content': user_prompt}]
        })
    )
    
    return bedrock_response['content'][0]['text']
```

**Lambda 3: Response Generator**
```python
def generate_audio_response(text, language='hi-IN'):
    # Convert text to speech using Polly
    polly_response = polly.synthesize_speech(
        Text=text,
        OutputFormat='mp3',
        VoiceId='Aditi',  # Hindi female voice
        Engine='neural',
        LanguageCode=language
    )
    
    # Upload to S3 with 24-hour expiry
    audio_url = upload_to_s3(polly_response['AudioStream'], expiry=86400)
    
    return audio_url
```

### 2.3 The AI Brain (GenAI Workflow)

**Prompt Engineering Strategy**

```python
# System Prompt Template
SYSTEM_PROMPT = """You are Yojana-Setu, a compassionate AI assistant helping Indians access government welfare schemes.

RULES:
1. Use simple language - avoid bureaucratic jargon
2. Ask ONE clarifying question at a time if needed
3. Recommend maximum 3 schemes, ranked by relevance
4. Always cite the scheme name and source document
5. If unsure, say "I don't have confirmed information" and suggest calling the helpline

RESPONSE FORMAT:
- Scheme Name (in user's language)
- Why you're eligible
- Benefit amount
- How to apply (2-3 simple steps)

CONTEXT: You have access to official government scheme documents. Only use information from these documents."""

# Dynamic User Prompt Construction
def build_user_prompt(query, profile, kendra_results):
    return f"""
    User Situation: {query}
    
    User Details:
    - Age: {profile['age']}
    - Occupation: {profile['occupation']}
    - Location: {profile['district']}, {profile['state']}
    - Land: {profile.get('land_acres', 'N/A')} acres
    
    Retrieved Scheme Information:
    {format_kendra_results(kendra_results)}
    
    Task: Recommend relevant schemes and explain eligibility.
    """
```

**RAG Flow with Amazon Kendra**

1. **Indexing Phase** (One-time setup):
```python
# Index government PDFs
kendra.create_data_source(
    IndexId='scheme-index',
    Type='S3',
    Configuration={
        'S3Configuration': {
            'BucketName': 'yojana-setu-schemes',
            'DocumentsMetadataConfiguration': {
                'S3Prefix': 'metadata/'
            }
        }
    }
)
```

2. **Query Phase** (Real-time):
```python
# Semantic search with filters
kendra_response = kendra.query(
    IndexId='scheme-index',
    QueryText=user_query,
    AttributeFilter={
        'AndAllFilters': [
            {'EqualsTo': {'Key': 'state', 'Value': user_state}},
            {'EqualsTo': {'Key': 'category', 'Value': 'agriculture'}}
        ]
    },
    PageSize=5
)

# Extract top results with confidence scores
relevant_docs = [
    {
        'title': item['DocumentTitle']['Text'],
        'excerpt': item['DocumentExcerpt']['Text'],
        'confidence': item['ScoreAttributes']['ScoreConfidence']
    }
    for item in kendra_response['ResultItems']
    if item['ScoreAttributes']['ScoreConfidence'] in ['HIGH', 'VERY_HIGH']
]
```

### 2.4 Data Layer (Amazon DynamoDB)

**Users Table Schema**
```json
{
  "TableName": "YojanaSetu-Users",
  "KeySchema": [
    {"AttributeName": "user_id", "KeyType": "HASH"}
  ],
  "AttributeDefinitions": [
    {"AttributeName": "user_id", "AttributeType": "S"},
    {"AttributeName": "phone_number", "AttributeType": "S"}
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "PhoneNumberIndex",
      "KeySchema": [{"AttributeName": "phone_number", "KeyType": "HASH"}]
    }
  ],
  "BillingMode": "PAY_PER_REQUEST",
  "StreamSpecification": {"StreamEnabled": true, "StreamViewType": "NEW_AND_OLD_IMAGES"}
}
```

**Sample User Record**
```json
{
  "user_id": "usr_12345",
  "phone_number": "+919876543210",
  "preferred_language": "mr",
  "profile": {
    "age": 45,
    "occupation": "farmer",
    "state": "Maharashtra",
    "district": "Ahmednagar",
    "land_acres": 2,
    "family_size": 5
  },
  "created_at": "2026-02-15T10:30:00Z",
  "last_interaction": "2026-02-15T14:20:00Z"
}
```

**Interaction Logs Table**
```json
{
  "TableName": "YojanaSetu-Interactions",
  "KeySchema": [
    {"AttributeName": "user_id", "KeyType": "HASH"},
    {"AttributeName": "timestamp", "KeyType": "RANGE"}
  ],
  "TimeToLiveSpecification": {"Enabled": true, "AttributeName": "ttl"},
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Sample Interaction Record**
```json
{
  "user_id": "usr_12345",
  "timestamp": "2026-02-15T14:20:00Z",
  "query_text": "My crops were damaged by hail",
  "recommended_schemes": ["PM-FASAL-BIMA", "PMKSY"],
  "audio_duration_sec": 12,
  "response_latency_ms": 2800,
  "user_feedback": "helpful",
  "ttl": 1739635200
}
```

---

## 3. API Specifications

### REST API Endpoints (API Gateway + Lambda)

**POST /voice-input**
```json
{
  "endpoint": "/voice-input",
  "method": "POST",
  "description": "Accept voice input from user",
  "request": {
    "user_id": "usr_12345",
    "audio_url": "https://s3.amazonaws.com/audio/input.mp3",
    "language": "hi-IN"
  },
  "response": {
    "interaction_id": "int_67890",
    "status": "processing",
    "estimated_time_sec": 3
  }
}
```

**GET /schemes/search**
```json
{
  "endpoint": "/schemes/search",
  "method": "GET",
  "description": "Search schemes by criteria",
  "query_params": {
    "category": "agriculture",
    "state": "Maharashtra",
    "age": 45
  },
  "response": {
    "schemes": [
      {
        "scheme_id": "PM-KISAN",
        "name": "प्रधानमंत्री किसान सम्मान निधि",
        "eligibility_match": 0.95,
        "benefit": "₹6000/year in 3 installments"
      }
    ]
  }
}
```

**GET /interaction/{interaction_id}**
```json
{
  "endpoint": "/interaction/{interaction_id}",
  "method": "GET",
  "description": "Get interaction result",
  "response": {
    "interaction_id": "int_67890",
    "status": "completed",
    "response_audio_url": "https://s3.amazonaws.com/audio/response.mp3",
    "response_text": "आपके लिए 3 योजनाएं हैं...",
    "schemes_recommended": ["PM-KISAN", "PMFBY"]
  }
}
```

---

## 4. Security & Responsible AI

### 4.1 Data Privacy

**PII Redaction Pipeline**
```python
def redact_sensitive_info(text):
    # Detect PII using Amazon Comprehend
    pii_entities = comprehend.detect_pii_entities(
        Text=text,
        LanguageCode='hi'
    )
    
    # Redact Aadhaar, phone numbers, bank accounts
    for entity in pii_entities['Entities']:
        if entity['Type'] in ['AADHAAR', 'PHONE', 'BANK_ACCOUNT_NUMBER']:
            text = text.replace(entity['Text'], '[REDACTED]')
    
    return text
```

**Data Retention Policy**
- Voice recordings: Deleted after 24 hours
- Transcripts: Anonymized after 90 days
- User profiles: Retained until user requests deletion

### 4.2 IAM Roles (Least Privilege)

```yaml
LambdaExecutionRole:
  Type: AWS::IAM::Role
  Properties:
    AssumeRolePolicyDocument:
      Statement:
        - Effect: Allow
          Principal:
            Service: lambda.amazonaws.com
          Action: sts:AssumeRole
    ManagedPolicyArns:
      - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
    Policies:
      - PolicyName: YojanaSetu-Lambda-Policy
        PolicyDocument:
          Statement:
            - Effect: Allow
              Action:
                - transcribe:StartTranscriptionJob
                - transcribe:GetTranscriptionJob
              Resource: "*"
            - Effect: Allow
              Action:
                - bedrock:InvokeModel
              Resource: "arn:aws:bedrock:*::foundation-model/anthropic.claude-*"
            - Effect: Allow
              Action:
                - kendra:Query
              Resource: "arn:aws:kendra:*:*:index/scheme-index"
            - Effect: Allow
              Action:
                - dynamodb:PutItem
                - dynamodb:GetItem
                - dynamodb:Query
              Resource: "arn:aws:dynamodb:*:*:table/YojanaSetu-*"
```

### 4.3 Responsible AI Guardrails

**Amazon Bedrock Guardrails Configuration**
```python
guardrail_config = {
    'guardrailIdentifier': 'yojana-setu-guardrail',
    'guardrailVersion': '1',
    'contentPolicyConfig': {
        'filtersConfig': [
            {'type': 'HATE', 'inputStrength': 'HIGH', 'outputStrength': 'HIGH'},
            {'type': 'VIOLENCE', 'inputStrength': 'HIGH', 'outputStrength': 'HIGH'}
        ]
    },
    'topicPolicyConfig': {
        'topicsConfig': [
            {
                'name': 'Financial Advice',
                'definition': 'Providing investment or financial planning advice',
                'type': 'DENY'
            }
        ]
    },
    'wordPolicyConfig': {
        'wordsConfig': [
            {'text': 'guaranteed approval'},
            {'text': 'instant money'}
        ],
        'managedWordListsConfig': [{'type': 'PROFANITY'}]
    }
}
```

---

## 5. Feasibility & Constraints

### 5.1 Handling Dialect Nuances

**Challenge:** Vidarbha Marathi vs. Konkan Marathi pronunciation differences

**Solution Strategy:**
1. **Transcribe with Custom Vocabulary:**
```python
transcribe.create_vocabulary(
    VocabularyName='marathi-dialects',
    LanguageCode='mr-IN',
    Phrases=['शेतकरी', 'पीक विमा', 'अनुदान']  # Common agricultural terms
)
```

2. **LLM-Based Correction:**
```python
# Post-transcription correction using Bedrock
correction_prompt = f"""
The following text was transcribed from Marathi speech but may have errors due to dialect variations.
Correct any obvious mistakes while preserving the original meaning:

Transcribed Text: {raw_transcript}

Corrected Text:"""
```

### 5.2 Cost Optimization

**Tiered Model Selection**

| Query Complexity | Model | Cost per 1K tokens | Use Case |
|-----------------|-------|-------------------|----------|
| Simple (FAQ) | Bedrock Haiku | $0.00025 | "What is PM-KISAN?" |
| Medium (Eligibility) | Bedrock Sonnet | $0.003 | "Am I eligible for crop insurance?" |
| Complex (Multi-scheme) | Bedrock Sonnet | $0.003 | "Compare schemes for my situation" |

**Implementation:**
```python
def select_model(query_complexity):
    if query_complexity < 0.3:  # Simple query
        return 'anthropic.claude-3-haiku-20240307-v1:0'
    else:
        return 'anthropic.claude-3-sonnet-20240229-v1:0'

# Classify complexity using lightweight model first
complexity_score = classify_query_complexity(user_query)
model_id = select_model(complexity_score)
```

**Estimated Monthly Cost (10,000 users, 3 queries/user/month)**
- Transcribe: 30,000 minutes × $0.024/min = $720
- Bedrock (avg): 30,000 queries × 500 tokens × $0.002 = $30
- Polly: 30,000 responses × 200 chars × $0.000004 = $24
- DynamoDB: Pay-per-request ~$10
- **Total: ~$784/month** (~₹65,000)

### 5.3 Latency Optimization

**Target: <3 seconds end-to-end**

- Transcribe (streaming): 800ms
- Kendra query: 400ms
- Bedrock inference: 1200ms
- Polly synthesis: 300ms
- Network overhead: 300ms
- **Total: 3000ms**

**Optimization Techniques:**
- Use Transcribe streaming API for real-time processing
- Cache frequent scheme queries in ElastiCache
- Pre-warm Lambda functions using provisioned concurrency
- Compress audio using Opus codec (50% size reduction)

---

## 6. Deployment Architecture

```yaml
# AWS SAM Template (Simplified)
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  InputHandlerFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: python3.11
      Handler: handlers.input_handler
      Timeout: 30
      Environment:
        Variables:
          TRANSCRIBE_BUCKET: !Ref AudioBucket
          DYNAMODB_TABLE: !Ref InteractionTable
      Events:
        ApiEvent:
          Type: Api
          Properties:
            Path: /voice-input
            Method: POST

  LogicProcessorFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: python3.11
      Handler: handlers.logic_processor
      Timeout: 60
      ReservedConcurrentExecutions: 100
      Environment:
        Variables:
          KENDRA_INDEX_ID: !Ref SchemeIndex
          BEDROCK_MODEL_ID: anthropic.claude-3-sonnet-20240229-v1:0

  SchemeIndex:
    Type: AWS::Kendra::Index
    Properties:
      Name: YojanaSetu-SchemeIndex
      RoleArn: !GetAtt KendraRole.Arn
      Edition: DEVELOPER_EDITION
```

---

**Document Version:** 1.0  
**Last Updated:** February 15, 2026  
**Author:** Principal Software Engineer & AWS Cloud Architect
