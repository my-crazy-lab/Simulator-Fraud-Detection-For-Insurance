# Design Document: Fraud Detection System for Insurance Claims

## Overview

The fraud detection system is a distributed, microservices-based platform designed to detect insurance fraud in real-time through a combination of graph analytics, machine learning, and stream processing. The system processes over 10,000 claims per hour, providing sub-500ms fraud risk scores while maintaining 99.9% uptime.

### Core Design Principles

1. **Real-time Processing**: All fraud detection occurs in near real-time using Kafka stream processing with exactly-once semantics
2. **Scalability**: Horizontal scaling of all microservices to handle peak loads up to 150% of normal traffic
3. **Explainability**: All ML predictions include SHAP-based explanations for investigator transparency
4. **Multi-tenancy**: Complete data isolation at database, stream, and graph levels for SaaS deployment
5. **Resilience**: Automated failover, circuit breakers, and graceful degradation for 99.9% uptime
6. **Compliance**: Built-in GDPR, CCPA, and NAIC compliance with automated audit trails

### System Context

The system integrates with:
- **External Data Sources**: Credit bureaus, vehicle databases, medical provider registries, social media APIs
- **Insurance Core Systems**: Policy administration, claims management, payment systems
- **Regulatory Systems**: NAIC reporting portals, state insurance departments
- **Investigation Tools**: Case management systems, evidence repositories, communication platforms

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Ingestion Layer"
        CP[Claim Processor<br/>Go]
        API[REST API Gateway]
        DOC[Document Processor<br/>OCR/NLP]
    end
    
    subgraph "Stream Processing Layer"
        KAFKA[Apache Kafka<br/>Event Streaming]
        KAFKA_CONNECT[Kafka Connect<br/>CDC & Integration]
    end
    
    subgraph "Detection Layer"
        FS[Fraud Scorer<br/>Python]
        GA[Graph Analyzer<br/>Python]
        ML[ML Inference<br/>Python/ONNX]
        RE[Rules Engine<br/>Go]
    end
    
    subgraph "Investigation Layer"
        IM[Investigation Mgmt<br/>Java/Camunda]
        AS[Alert Service<br/>Go]
        SS[Search Service<br/>Go/Elasticsearch]
        COLLAB[Collaboration<br/>WebSocket]
    end
    
    subgraph "Analytics Layer"
        RS[Reporting Service<br/>Go]
        PRED[Predictive Analytics<br/>Python]
        PERF[Performance Analytics]
    end
    
    subgraph "Data Layer"
        NEO4J[(Neo4j<br/>Graph DB)]
        POSTGRES[(PostgreSQL<br/>Relational)]
        ELASTIC[(Elasticsearch<br/>Search)]
        INFLUX[(InfluxDB<br/>Time-series)]
        FEATURE[Feature Store<br/>Redis/Feast]
        REGISTRY[Model Registry<br/>MLflow]
    end
    
    subgraph "External Systems"
        EXT_API[External APIs<br/>Credit/Vehicle/Medical]
        SOCIAL[Social Media APIs]
        REGULATORY[Regulatory Portals]
    end
    
    API --> CP
    CP --> KAFKA
    CP --> DOC
    DOC --> KAFKA
    
    KAFKA --> FS
    KAFKA --> GA
    KAFKA --> IM
    
    FS --> ML
    FS --> FEATURE
    FS --> RE
    FS --> AS
    
    GA --> NEO4J
    GA --> AS
    
    ML --> REGISTRY
    
    AS --> IM
    IM --> SS
    IM --> COLLAB
    
    SS --> ELASTIC
    SS --> NEO4J
    
    RS --> INFLUX
    RS --> POSTGRES
    
    PRED --> POSTGRES
    PRED --> NEO4J
    
    CP --> EXT_API
    SS --> SOCIAL
    RS --> REGULATORY
    
    FS --> POSTGRES
    GA --> POSTGRES
    IM --> POSTGRES
```

### Microservices Architecture

#### 1. Claim Processor (Go)
**Responsibilities:**
- Claim ingestion and validation
- Schema validation and data quality checks
- Entity resolution and deduplication
- External data enrichment
- Document processing coordination
- Multi-tenant data routing

**Technology Choices:**
- **Language**: Go for high-performance concurrent processing
- **Framework**: Gin for REST API, gRPC for inter-service communication
- **Validation**: go-playground/validator for schema validation
- **Concurrency**: Worker pools for parallel external API calls

**Key Design Decisions:**
- Asynchronous external API calls with 2-second timeout per source
- Circuit breaker pattern for external API failures (3 failures trigger open circuit)
- Entity resolution using Jaro-Winkler similarity with 95% threshold
- Tenant ID propagated in all Kafka message headers

#### 2. Fraud Scorer (Python)
**Responsibilities:**
- Real-time fraud risk scoring
- Feature retrieval from Feature Store
- ML model orchestration
- Rule engine integration
- Score aggregation and weighting
- Fallback to rule-based scoring

**Technology Choices:**
- **Language**: Python for ML ecosystem integration
- **Framework**: FastAPI for async request handling
- **ML Libraries**: scikit-learn, XGBoost, TensorFlow
- **Caching**: Redis for feature caching

**Key Design Decisions:**
- Ensemble scoring: 60% ML models, 30% rules, 10% graph signals
- Feature cache with 5-minute TTL to balance freshness and performance
- Graceful degradation: rule-based scoring when ML service unavailable
- Async feature retrieval with 100ms timeout

#### 3. Graph Analyzer (Python)
**Responsibilities:**
- Graph database updates
- Community detection (fraud rings)
- Centrality analysis
- Path analysis and relationship tracing
- Temporal graph analysis
- Provider network analysis

**Technology Choices:**
- **Language**: Python for graph algorithm libraries
- **Graph DB**: Neo4j with Cypher queries
- **Algorithms**: NetworkX, graph-tool for advanced analytics
- **Driver**: neo4j-python-driver with connection pooling

**Key Design Decisions:**
- Incremental graph updates: only add/update changed entities
- Community detection using Louvain algorithm with modularity optimization
- Batch processing for expensive graph queries (run every 15 minutes)
- Graph partitioning by tenant for multi-tenant isolation
- Temporal edges with timestamp properties for time-based analysis

#### 4. ML Inference Service (Python)
**Responsibilities:**
- Model serving and prediction
- Model version management
- A/B testing support
- SHAP-based explainability
- Model performance monitoring
- Drift detection

**Technology Choices:**
- **Language**: Python with ONNX Runtime for cross-framework support
- **Serving**: TorchServe or TensorFlow Serving
- **Explainability**: SHAP library for feature importance
- **Monitoring**: Prometheus metrics for latency and accuracy

**Key Design Decisions:**
- ONNX format for model interoperability (TensorFlow, PyTorch, XGBoost)
- Model versioning: semantic versioning (major.minor.patch)
- A/B testing: traffic splitting at Fraud Scorer level
- Explainability computed on-demand with caching for repeated requests
- Model warm-up: pre-load models and run dummy predictions on startup

#### 5. Investigation Management Service (Java)
**Responsibilities:**
- Case creation and lifecycle management
- Workflow automation (Camunda)
- Evidence collection and attachment
- Investigator assignment and workload balancing
- Collaboration features
- Audit trail maintenance

**Technology Choices:**
- **Language**: Java for enterprise workflow integration
- **Framework**: Spring Boot with Spring Data JPA
- **Workflow**: Camunda BPM for investigation workflows
- **Database**: PostgreSQL with optimistic locking
- **Real-time**: WebSocket for collaboration features

**Key Design Decisions:**
- BPMN workflows for investigation processes (intake, analysis, decision, closure)
- Optimistic locking with version numbers to prevent concurrent update conflicts
- Event sourcing for complete audit trail (all state changes recorded)
- Workload balancing: round-robin with investigator capacity checks
- Case prioritization: weighted scoring (fraud score 50%, financial impact 30%, age 20%)

#### 6. Alert Service (Go)
**Responsibilities:**
- Alert generation and prioritization
- Intelligent routing to investigators
- Deduplication and aggregation
- Escalation management
- Multi-channel notification (email, SMS, push)

**Technology Choices:**
- **Language**: Go for high-throughput alert processing
- **Queue**: Redis for alert queuing and deduplication
- **Notification**: Twilio for SMS, SendGrid for email
- **WebSocket**: gorilla/websocket for real-time alerts

**Key Design Decisions:**
- Alert deduplication: 1-hour window using claim similarity hash
- Priority levels: Critical (P0), High (P1), Medium (P2), Low (P3)
- Routing algorithm: skill-based routing with workload balancing
- Escalation: P0 alerts escalate after 15 minutes, P1 after 1 hour
- Rate limiting: max 10 alerts per investigator per hour to prevent fatigue

#### 7. Search Service (Go)
**Responsibilities:**
- Full-text search across claims and entities
- Similar claim detection
- Evidence collection
- Social media intelligence
- Geospatial search

**Technology Choices:**
- **Language**: Go for high-performance search aggregation
- **Search Engine**: Elasticsearch 8.x with vector search
- **Geospatial**: Elasticsearch geo queries
- **Social Media**: Official APIs (Twitter, Facebook, LinkedIn)

**Key Design Decisions:**
- Hybrid search: BM25 for text + vector embeddings for semantic similarity
- Claim embeddings: Sentence-BERT for semantic claim representation
- Geospatial indexing: geo_point type with bounding box queries
- Social media caching: 24-hour cache to respect rate limits
- Privacy controls: social media search only for high-risk cases with approval

#### 8. Reporting Service (Go)
**Responsibilities:**
- Fraud analytics dashboards
- Regulatory report generation
- Performance metrics
- Adjuster analytics
- Trend analysis

**Technology Choices:**
- **Language**: Go for efficient data aggregation
- **Time-series**: InfluxDB for metrics storage
- **Visualization**: Grafana for dashboards
- **Export**: PDF generation using wkhtmltopdf

**Key Design Decisions:**
- Pre-aggregated metrics: hourly rollups for fast dashboard queries
- Report templates: Jinja2-style templates for regulatory reports
- Scheduled reports: cron-based scheduling with 72-hour advance generation
- Data retention: raw metrics 90 days, hourly aggregates 2 years, daily aggregates 7 years
- Anonymization: PII redaction for regulatory reports using regex patterns

## Components and Interfaces

### API Contracts

#### Claim Submission API
```
POST /api/v1/claims
Content-Type: application/json
X-Tenant-ID: {tenant_id}

Request:
{
  "claim_id": "CLM-2024-001234",
  "policy_number": "POL-987654",
  "claim_type": "auto_collision",
  "claim_date": "2024-12-01T14:30:00Z",
  "claimant": {
    "id": "CLM-12345",
    "name": "John Doe",
    "dob": "1985-03-15",
    "ssn_last4": "1234",
    "address": {...},
    "phone": "+1-555-0100"
  },
  "incident": {
    "date": "2024-11-28T09:15:00Z",
    "location": {
      "lat": 37.7749,
      "lon": -122.4194,
      "address": "123 Main St, San Francisco, CA"
    },
    "description": "Rear-end collision at intersection"
  },
  "damages": {
    "vehicle_damage": 8500.00,
    "medical_expenses": 3200.00,
    "total_claimed": 11700.00
  },
  "providers": [
    {
      "type": "medical",
      "name": "Dr. Smith Medical Center",
      "npi": "1234567890"
    }
  ],
  "documents": [
    {
      "type": "police_report",
      "url": "s3://bucket/documents/police_report.pdf"
    }
  ]
}

Response (202 Accepted):
{
  "claim_id": "CLM-2024-001234",
  "status": "processing",
  "tracking_id": "TRK-abc123",
  "estimated_completion": "2024-12-01T14:30:05Z"
}
```

#### Fraud Score Retrieval API
```
GET /api/v1/fraud-score/{claim_id}
X-Tenant-ID: {tenant_id}

Response (200 OK):
{
  "claim_id": "CLM-2024-001234",
  "fraud_score": 78.5,
  "risk_level": "high",
  "confidence": 0.92,
  "contributing_factors": [
    {
      "factor": "claim_amount_outlier",
      "impact": 25.3,
      "description": "Claim amount is 3.2x peer group average"
    },
    {
      "factor": "provider_fraud_history",
      "impact": 18.7,
      "description": "Provider has 15% fraud rate in historical claims"
    },
    {
      "factor": "impossible_travel",
      "impact": 15.2,
      "description": "Claimant location inconsistent with incident location"
    }
  ],
  "model_version": "fraud-classifier-v2.3.1",
  "scored_at": "2024-12-01T14:30:02Z",
  "explanation": {
    "shap_values": {...},
    "counterfactuals": [...]
  }
}
```

#### Network Analysis API
```
POST /api/v1/network-analysis
X-Tenant-ID: {tenant_id}

Request:
{
  "entity_id": "CLM-12345",
  "entity_type": "claimant",
  "analysis_type": "fraud_ring_detection",
  "max_depth": 3,
  "min_confidence": 0.7
}

Response (200 OK):
{
  "analysis_id": "ANA-xyz789",
  "entity_id": "CLM-12345",
  "fraud_rings": [
    {
      "ring_id": "RING-001",
      "confidence": 0.89,
      "size": 12,
      "members": [
        {
          "entity_id": "CLM-12345",
          "entity_type": "claimant",
          "role": "central_node",
          "centrality_score": 0.78
        },
        {
          "entity_id": "PRV-67890",
          "entity_type": "provider",
          "role": "facilitator",
          "centrality_score": 0.65
        }
      ],
      "connections": [
        {
          "from": "CLM-12345",
          "to": "PRV-67890",
          "relationship": "treated_by",
          "frequency": 8,
          "first_seen": "2024-06-15",
          "last_seen": "2024-11-28"
        }
      ],
      "fraud_indicators": [
        "high_claim_frequency",
        "shared_addresses",
        "coordinated_timing"
      ]
    }
  ],
  "analyzed_at": "2024-12-01T14:30:08Z"
}
```

### Event Schemas (Kafka)

#### Claim Submitted Event
```
Topic: claims.submitted.{tenant_id}
Key: claim_id
Headers:
  - tenant_id: string
  - correlation_id: string
  - timestamp: int64

Value:
{
  "event_type": "claim_submitted",
  "event_id": "evt-abc123",
  "timestamp": "2024-12-01T14:30:00Z",
  "claim": {
    // Full claim payload as in API
  },
  "metadata": {
    "source": "web_portal",
    "user_id": "USR-12345",
    "ip_address": "192.168.1.100",
    "device_fingerprint": "fp-xyz789"
  }
}
```

#### Fraud Score Computed Event
```
Topic: fraud.scores.{tenant_id}
Key: claim_id

Value:
{
  "event_type": "fraud_score_computed",
  "event_id": "evt-def456",
  "timestamp": "2024-12-01T14:30:02Z",
  "claim_id": "CLM-2024-001234",
  "fraud_score": 78.5,
  "risk_level": "high",
  "model_version": "fraud-classifier-v2.3.1",
  "contributing_factors": [...],
  "requires_investigation": true
}
```

#### Investigation Created Event
```
Topic: investigations.created.{tenant_id}
Key: investigation_id

Value:
{
  "event_type": "investigation_created",
  "event_id": "evt-ghi789",
  "timestamp": "2024-12-01T14:30:10Z",
  "investigation_id": "INV-2024-5678",
  "claim_id": "CLM-2024-001234",
  "priority": "high",
  "assigned_to": "investigator-42",
  "reason": "high_fraud_score",
  "initial_evidence": [...]
}
```

### Inter-Service Communication

**Synchronous (gRPC):**
- Claim Processor → ML Inference: Feature validation
- Fraud Scorer → Feature Store: Feature retrieval
- Investigation Management → Search Service: Evidence collection

**Asynchronous (Kafka):**
- All fraud detection pipeline stages
- Event-driven investigation workflows
- Audit trail events

**Database Access Patterns:**
- **PostgreSQL**: Transactional data (claims, investigations, users)
- **Neo4j**: Graph queries (fraud rings, entity relationships)
- **Elasticsearch**: Full-text search and analytics
- **InfluxDB**: Time-series metrics and KPIs
- **Redis**: Caching and session management

## Data Models

### Core Domain Models

#### Claim Entity
```python
class Claim:
    claim_id: str  # Primary key
    tenant_id: str  # Multi-tenant isolation
    policy_number: str
    claim_type: ClaimType  # Enum: auto, property, medical, workers_comp
    claim_date: datetime
    status: ClaimStatus  # Enum: submitted, processing, investigating, approved, denied
    
    # Claimant information
    claimant_id: str  # Foreign key to Entity
    
    # Incident details
    incident_date: datetime
    incident_location: GeoPoint
    incident_description: str
    
    # Financial
    claimed_amount: Decimal
    approved_amount: Optional[Decimal]
    
    # Fraud detection
    fraud_score: Optional[float]
    risk_level: Optional[RiskLevel]  # Enum: low, medium, high, critical
    
    # Metadata
    created_at: datetime
    updated_at: datetime
    version: int  # Optimistic locking
```

#### Entity (Person/Organization)
```python
class Entity:
    entity_id: str  # Primary key
    tenant_id: str
    entity_type: EntityType  # Enum: claimant, provider, adjuster, attorney
    
    # Identity
    name: str
    dob: Optional[date]
    ssn_hash: Optional[str]  # Hashed for privacy
    tax_id: Optional[str]
    
    # Contact
    addresses: List[Address]
    phone_numbers: List[PhoneNumber]
    email_addresses: List[EmailAddress]
    
    # Verification
    identity_verified: bool
    verification_date: Optional[datetime]
    
    # Risk scoring
    entity_risk_score: Optional[float]
    fraud_history_count: int
    
    # Metadata
    created_at: datetime
    updated_at: datetime
```

#### Investigation Case
```python
class Investigation:
    investigation_id: str  # Primary key
    tenant_id: str
    claim_id: str  # Foreign key
    
    # Case details
    case_type: CaseType  # Enum: fraud_ring, individual_fraud, insider_fraud
    priority: Priority  # Enum: p0, p1, p2, p3
    status: InvestigationStatus  # Enum: open, in_progress, pending_review, closed
    
    # Assignment
    assigned_to: Optional[str]  # User ID
    assigned_at: Optional[datetime]
    
    # Workflow
    workflow_instance_id: str  # Camunda process instance
    current_task: Optional[str]
    
    # Evidence
    evidence_items: List[EvidenceItem]
    
    # Outcome
    determination: Optional[Determination]  # Enum: fraudulent, legitimate, inconclusive
    determination_date: Optional[datetime]
    determination_reason: Optional[str]
    
    # Financial impact
    estimated_fraud_amount: Optional[Decimal]
    recovered_amount: Optional[Decimal]
    
    # Metadata
    created_at: datetime
    updated_at: datetime
    closed_at: Optional[datetime]
    version: int
```

### Graph Data Model (Neo4j)

#### Node Types
```cypher
// Claimant Node
(:Claimant {
  entity_id: string,
  tenant_id: string,
  name: string,
  dob: date,
  risk_score: float,
  fraud_history_count: int
})

// Provider Node
(:Provider {
  entity_id: string,
  tenant_id: string,
  name: string,
  npi: string,
  license_status: string,
  specialty: string,
  fraud_rate: float
})

// Claim Node
(:Claim {
  claim_id: string,
  tenant_id: string,
  claim_date: datetime,
  claim_amount: float,
  fraud_score: float,
  risk_level: string
})

// Address Node
(:Address {
  address_id: string,
  street: string,
  city: string,
  state: string,
  zip: string,
  geo_point: point
})
```

#### Relationship Types
```cypher
// Claimant filed Claim
(:Claimant)-[:FILED {
  filed_date: datetime,
  claim_count: int
}]->(:Claim)

// Claimant treated by Provider
(:Claimant)-[:TREATED_BY {
  first_treatment: datetime,
  last_treatment: datetime,
  treatment_count: int,
  total_billed: float
}]->(:Provider)

// Claimant lives at Address
(:Claimant)-[:LIVES_AT {
  from_date: date,
  to_date: date,
  is_current: boolean
}]->(:Address)

// Claimants share Address (fraud indicator)
(:Claimant)-[:SHARES_ADDRESS {
  overlap_start: date,
  overlap_end: date
}]->(:Claimant)

// Provider located at Address
(:Provider)-[:LOCATED_AT {
  from_date: date,
  verified: boolean
}]->(:Address)

// Claims are similar (pattern matching)
(:Claim)-[:SIMILAR_TO {
  similarity_score: float,
  matching_features: list
}]->(:Claim)
```

### Feature Store Schema

```python
# Feature Groups
class ClaimantFeatures:
    entity_id: str
    
    # Historical features
    total_claims_count: int
    total_claimed_amount: float
    avg_claim_amount: float
    claims_last_30_days: int
    claims_last_90_days: int
    claims_last_365_days: int
    
    # Fraud indicators
    fraud_history_count: int
    fraud_rate: float
    suspicious_pattern_count: int
    
    # Network features
    provider_diversity: int  # Number of unique providers
    shared_address_count: int
    network_centrality: float
    
    # Temporal features
    days_since_last_claim: int
    claim_frequency_trend: float
    
    # Computed at
    feature_timestamp: datetime

class ProviderFeatures:
    entity_id: str
    
    # Volume features
    total_claims_processed: int
    total_amount_billed: float
    avg_claim_amount: float
    claims_last_30_days: int
    
    # Quality indicators
    fraud_rate: float
    denial_rate: float
    appeal_rate: float
    
    # Network features
    unique_claimants: int
    referral_network_size: int
    
    # Verification
    license_verified: bool
    address_verified: bool
    online_presence_score: float
    
    feature_timestamp: datetime

class ClaimFeatures:
    claim_id: str
    
    # Amount features
    claimed_amount: float
    peer_group_avg: float
    peer_group_percentile: float
    amount_zscore: float
    
    # Temporal features
    days_since_incident: int
    submission_hour: int
    submission_day_of_week: int
    
    # Geospatial features
    incident_distance_from_home: float
    incident_in_hotspot: bool
    impossible_travel_detected: bool
    
    # Document features
    document_count: int
    document_quality_score: float
    ocr_confidence: float
    
    # Behavioral features
    submission_device_fingerprint: str
    typing_speed_wpm: float
    mouse_movement_entropy: float
    bot_probability: float
    
    feature_timestamp: datetime
```

### Model Registry Schema (MLflow)

```python
class RegisteredModel:
    name: str  # e.g., "fraud-classifier"
    description: str
    tags: Dict[str, str]
    
class ModelVersion:
    name: str  # Model name
    version: int  # Semantic version
    creation_timestamp: datetime
    
    # Artifacts
    model_uri: str  # S3/GCS path to model file
    model_format: str  # "onnx", "tensorflow", "pytorch"
    
    # Training metadata
    training_dataset_id: str
    training_start_time: datetime
    training_end_time: datetime
    hyperparameters: Dict[str, Any]
    
    # Performance metrics
    metrics: Dict[str, float]  # accuracy, precision, recall, f1, auc_roc
    
    # Feature schema
    input_features: List[str]
    feature_importance: Dict[str, float]
    
    # Deployment
    stage: str  # "staging", "production", "archived"
    deployment_timestamp: Optional[datetime]
    
    # Monitoring
    prediction_count: int
    avg_latency_ms: float
    error_rate: float
```

## Data Models (continued)

### Time-Series Metrics Schema (InfluxDB)

```
Measurement: fraud_detection_metrics
Tags:
  - tenant_id: string
  - service: string (fraud_scorer, graph_analyzer, etc.)
  - model_version: string
  - risk_level: string (low, medium, high, critical)

Fields:
  - claims_processed: int
  - fraud_score_avg: float
  - fraud_score_p50: float
  - fraud_score_p95: float
  - fraud_score_p99: float
  - true_positives: int
  - false_positives: int
  - true_negatives: int
  - false_negatives: int
  - precision: float
  - recall: float
  - f1_score: float
  - processing_latency_ms: float
  - investigation_created: int
  - total_claimed_amount: float
  - estimated_fraud_amount: float

Timestamp: nanosecond precision

Measurement: service_performance
Tags:
  - tenant_id: string
  - service: string
  - endpoint: string
  - status_code: int

Fields:
  - request_count: int
  - latency_ms: float
  - error_count: int
  - cpu_usage_percent: float
  - memory_usage_mb: float
  - active_connections: int

Timestamp: nanosecond precision
```

### Elasticsearch Index Mappings

```json
{
  "claims_index": {
    "mappings": {
      "properties": {
        "claim_id": {"type": "keyword"},
        "tenant_id": {"type": "keyword"},
        "claim_type": {"type": "keyword"},
        "claim_date": {"type": "date"},
        "claimant_name": {
          "type": "text",
          "fields": {
            "keyword": {"type": "keyword"}
          }
        },
        "incident_description": {
          "type": "text",
          "analyzer": "english"
        },
        "incident_location": {"type": "geo_point"},
        "claimed_amount": {"type": "float"},
        "fraud_score": {"type": "float"},
        "risk_level": {"type": "keyword"},
        "providers": {
          "type": "nested",
          "properties": {
            "name": {"type": "text"},
            "npi": {"type": "keyword"}
          }
        },
        "claim_embedding": {
          "type": "dense_vector",
          "dims": 768,
          "index": true,
          "similarity": "cosine"
        },
        "created_at": {"type": "date"},
        "updated_at": {"type": "date"}
      }
    }
  }
}
```


## Error Handling

### Error Handling Strategy

The system implements a comprehensive error handling strategy with the following principles:

1. **Fail Fast for Invalid Input**: Reject invalid data immediately at ingestion with clear error messages
2. **Graceful Degradation**: Continue operating with reduced functionality when dependencies fail
3. **Circuit Breakers**: Prevent cascading failures by opening circuits after repeated failures
4. **Retry with Backoff**: Automatically retry transient failures with exponential backoff
5. **Dead Letter Queues**: Capture failed messages for manual review and reprocessing
6. **Comprehensive Logging**: Log all errors with context for debugging and monitoring

### Error Categories and Handling

#### 1. Validation Errors (4xx)
**Scenario**: Invalid claim data, missing required fields, schema violations

**Handling**:
- Return HTTP 400 Bad Request with detailed validation errors
- Do not publish to Kafka stream
- Log validation failure with claim data (sanitized)
- Increment validation_error metric

**Example**:
```json
{
  "error": "validation_error",
  "message": "Claim validation failed",
  "details": [
    {
      "field": "claimant.dob",
      "error": "date_in_future",
      "message": "Date of birth cannot be in the future"
    },
    {
      "field": "claimed_amount",
      "error": "exceeds_maximum",
      "message": "Claimed amount exceeds policy limit"
    }
  ],
  "claim_id": "CLM-2024-001234",
  "timestamp": "2024-12-01T14:30:00Z"
}
```

#### 2. External Service Failures
**Scenario**: Credit bureau API timeout, vehicle database unavailable

**Handling**:
- Implement circuit breaker (3 failures → open for 30 seconds)
- Continue processing with available data
- Flag claim as "incomplete_enrichment"
- Queue for retry with exponential backoff (1s, 2s, 4s, 8s, 16s, max 5 retries)
- Alert operations team if circuit remains open > 5 minutes

**Circuit Breaker States**:
```
CLOSED (normal) → OPEN (failing) → HALF_OPEN (testing) → CLOSED
- CLOSED: All requests pass through
- OPEN: All requests fail fast, no external calls
- HALF_OPEN: Single test request, if succeeds → CLOSED, if fails → OPEN
```

#### 3. ML Model Failures
**Scenario**: Model inference timeout, model server unavailable, prediction error

**Handling**:
- Fall back to rule-based scoring within 100ms
- Log degraded mode with model version and error
- Continue fraud detection with reduced accuracy
- Alert data science team
- Track fallback rate metric

**Fallback Rules**:
```python
def fallback_fraud_score(claim):
    score = 0
    
    # Rule 1: High claim amount
    if claim.amount > peer_group_avg * 3:
        score += 30
    
    # Rule 2: Provider fraud history
    if provider.fraud_rate > 0.15:
        score += 25
    
    # Rule 3: Rapid claim frequency
    if claimant.claims_last_30_days > 3:
        score += 20
    
    # Rule 4: Suspicious timing
    if days_since_incident > 90:
        score += 15
    
    # Rule 5: Shared address with known fraudster
    if has_shared_address_with_fraudster:
        score += 25
    
    return min(score, 100)
```

#### 4. Database Failures
**Scenario**: PostgreSQL connection lost, Neo4j cluster node failure

**Handling**:
- **PostgreSQL**: Automatic failover to read replica within 30 seconds
- **Neo4j**: Continue with remaining cluster nodes (degraded performance)
- Implement connection pooling with health checks
- Retry transient errors (deadlocks, connection timeouts) up to 3 times
- Use database transactions with proper isolation levels

**Transaction Retry Logic**:
```python
@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=1, max=10),
    retry=retry_if_exception_type((OperationalError, DeadlockDetected))
)
def save_claim_with_retry(claim):
    with transaction():
        claim.save()
```

#### 5. Kafka Stream Processing Errors
**Scenario**: Message deserialization failure, processing exception, consumer lag

**Handling**:
- **Deserialization Errors**: Send to dead letter topic `claims.dlq.{tenant_id}`
- **Processing Exceptions**: Retry 3 times, then send to DLQ
- **Consumer Lag**: Auto-scale consumers when lag > 1000 messages
- Maintain exactly-once semantics using Kafka transactions
- Monitor consumer group lag and alert if > 5000 messages

**Dead Letter Queue Processing**:
```python
# DLQ Consumer for manual review
def process_dlq_message(message):
    error_info = {
        "original_topic": message.headers["original_topic"],
        "error_type": message.headers["error_type"],
        "error_message": message.headers["error_message"],
        "retry_count": message.headers["retry_count"],
        "timestamp": message.timestamp
    }
    
    # Store in investigation system for manual review
    create_data_quality_incident(message.value, error_info)
    
    # Alert data quality team
    send_alert("dlq_message_received", error_info)
```

#### 6. Graph Query Timeouts
**Scenario**: Complex graph query exceeds 2-second timeout

**Handling**:
- Cancel query and return partial results
- Log slow query with Cypher statement
- Flag investigation for manual graph analysis
- Optimize query or add indexes based on slow query log
- Consider query result caching for expensive queries

#### 7. Feature Store Unavailability
**Scenario**: Redis cache miss, feature computation timeout

**Handling**:
- Compute features on-demand if cache miss (with 100ms timeout)
- Use stale features if computation fails (with staleness warning)
- Fall back to default feature values as last resort
- Log feature unavailability for monitoring
- Alert if feature availability < 99%

**Feature Fallback Hierarchy**:
```
1. Fresh features from cache (< 5 minutes old)
2. Stale features from cache (5-60 minutes old) with warning
3. Compute features on-demand (with timeout)
4. Default feature values (with high uncertainty flag)
```

#### 8. Investigation Workflow Errors
**Scenario**: Camunda workflow execution failure, task assignment error

**Handling**:
- Camunda incident handling: retry failed tasks automatically
- Manual intervention for persistent failures
- Workflow compensation: rollback completed tasks if needed
- Alert investigation manager for stuck workflows
- Maintain workflow audit trail for debugging

### Error Monitoring and Alerting

**Metrics to Monitor**:
- Error rate by service and error type
- Circuit breaker state changes
- Dead letter queue depth
- Feature availability percentage
- Model fallback rate
- Database failover events
- Consumer lag by topic

**Alert Thresholds**:
- Error rate > 1% for 5 minutes → P2 alert
- Error rate > 5% for 1 minute → P1 alert
- Circuit breaker open > 5 minutes → P1 alert
- DLQ depth > 100 messages → P2 alert
- Consumer lag > 5000 messages → P1 alert
- Model fallback rate > 10% → P2 alert
- Database failover → P0 alert (immediate)

### Error Recovery Procedures

**Automated Recovery**:
1. Service restart with exponential backoff
2. Database connection pool refresh
3. Kafka consumer rebalancing
4. Circuit breaker automatic reset
5. Feature cache warming

**Manual Recovery**:
1. DLQ message reprocessing after root cause fix
2. Stuck workflow manual completion
3. Data quality incident resolution
4. Model redeployment after failure
5. Database manual failover if automatic fails

## Testing Strategy

### Testing Pyramid

```
                    /\
                   /  \
                  / E2E \
                 /  Tests \
                /----------\
               /            \
              /  Integration \
             /     Tests      \
            /------------------\
           /                    \
          /    Unit Tests +      \
         /   Property-Based Tests \
        /--------------------------\
```

### 1. Unit Testing

**Scope**: Individual functions, classes, and modules in isolation

**Framework Selection**:
- **Go**: `testing` package + `testify` for assertions
- **Python**: `pytest` with `pytest-asyncio` for async code
- **Java**: JUnit 5 + Mockito

**Coverage Target**: 80% code coverage minimum

**Key Areas**:
- Validation logic (schema validation, business rules)
- Feature computation functions
- Fraud scoring algorithms
- Entity resolution logic
- Data transformation functions
- Error handling paths

**Example Unit Tests**:
```python
# Test fraud scoring logic
def test_fraud_score_high_claim_amount():
    claim = create_test_claim(amount=50000, peer_avg=10000)
    score = calculate_fraud_score(claim)
    assert score > 70, "High claim amount should increase fraud score"

def test_fraud_score_with_missing_features():
    claim = create_test_claim()
    features = {"claim_amount": 10000}  # Missing other features
    score = calculate_fraud_score_with_features(claim, features)
    assert score is not None, "Should handle missing features gracefully"
    assert 0 <= score <= 100, "Score should be in valid range"

# Test entity resolution
def test_entity_resolution_exact_match():
    entity1 = Entity(name="John Doe", dob="1985-03-15", ssn_last4="1234")
    entity2 = Entity(name="John Doe", dob="1985-03-15", ssn_last4="1234")
    similarity = calculate_entity_similarity(entity1, entity2)
    assert similarity > 0.95, "Exact match should have high similarity"

def test_entity_resolution_fuzzy_match():
    entity1 = Entity(name="John Doe", dob="1985-03-15")
    entity2 = Entity(name="Jon Doe", dob="1985-03-15")  # Typo in name
    similarity = calculate_entity_similarity(entity1, entity2)
    assert 0.85 < similarity < 0.95, "Fuzzy match should have moderate similarity"
```

### 2. Property-Based Testing

**Framework Selection**:
- **Python**: `hypothesis` library
- **Go**: `gopter` library
- **Java**: `jqwik` library

**Configuration**: Minimum 100 iterations per property test

**Property Test Tagging**: Each property-based test MUST include a comment with this format:
```python
# Feature: fraud-detection-system, Property X: <property description>
```

**Key Properties to Test**:
- Fraud score always between 0 and 100
- Entity resolution is symmetric and transitive
- Graph updates maintain referential integrity
- Feature computation is deterministic
- Serialization round-trips preserve data
- Tenant isolation prevents cross-tenant access

**Example Property Tests**:
```python
from hypothesis import given, strategies as st

# Feature: fraud-detection-system, Property 1: Fraud score bounds
@given(
    claim_amount=st.floats(min_value=0, max_value=1000000),
    peer_avg=st.floats(min_value=0, max_value=100000),
    provider_fraud_rate=st.floats(min_value=0, max_value=1)
)
def test_fraud_score_always_in_valid_range(claim_amount, peer_avg, provider_fraud_rate):
    """For any claim features, fraud score must be between 0 and 100"""
    claim = create_claim(amount=claim_amount)
    features = create_features(peer_avg=peer_avg, provider_fraud_rate=provider_fraud_rate)
    
    score = calculate_fraud_score(claim, features)
    
    assert 0 <= score <= 100, f"Fraud score {score} outside valid range [0, 100]"

# Feature: fraud-detection-system, Property 2: Entity resolution symmetry
@given(
    entity1=entity_strategy(),
    entity2=entity_strategy()
)
def test_entity_similarity_is_symmetric(entity1, entity2):
    """For any two entities, similarity(A, B) must equal similarity(B, A)"""
    similarity_ab = calculate_entity_similarity(entity1, entity2)
    similarity_ba = calculate_entity_similarity(entity2, entity1)
    
    assert abs(similarity_ab - similarity_ba) < 0.001, \
        f"Similarity not symmetric: {similarity_ab} != {similarity_ba}"

# Feature: fraud-detection-system, Property 3: Tenant isolation
@given(
    tenant1_id=st.text(min_size=1, max_size=50),
    tenant2_id=st.text(min_size=1, max_size=50).filter(lambda x: x != tenant1_id),
    claim_data=claim_strategy()
)
def test_tenant_isolation_in_queries(tenant1_id, tenant2_id, claim_data):
    """For any tenant, queries must never return data from other tenants"""
    # Create claim for tenant1
    claim = create_claim(tenant_id=tenant1_id, **claim_data)
    save_claim(claim)
    
    # Query as tenant2
    results = query_claims(tenant_id=tenant2_id)
    
    assert claim.claim_id not in [r.claim_id for r in results], \
        f"Tenant {tenant2_id} should not see tenant {tenant1_id}'s claims"

# Feature: fraud-detection-system, Property 4: Feature computation determinism
@given(
    claim=claim_strategy(),
    historical_data=historical_data_strategy()
)
def test_feature_computation_is_deterministic(claim, historical_data):
    """For any claim and historical data, computing features twice yields same results"""
    features1 = compute_features(claim, historical_data)
    features2 = compute_features(claim, historical_data)
    
    assert features1 == features2, \
        "Feature computation should be deterministic"

# Feature: fraud-detection-system, Property 5: Graph update integrity
@given(
    claim=claim_strategy(),
    entities=st.lists(entity_strategy(), min_size=1, max_size=10)
)
def test_graph_updates_maintain_referential_integrity(claim, entities):
    """For any claim and entities, graph updates must maintain all references"""
    # Update graph with claim and entities
    update_graph(claim, entities)
    
    # Verify all entities are reachable from claim
    for entity in entities:
        path = find_path_in_graph(claim.claim_id, entity.entity_id)
        assert path is not None, \
            f"Entity {entity.entity_id} not reachable from claim {claim.claim_id}"
```

### 3. Integration Testing

**Scope**: Test interactions between multiple services and external dependencies

**Test Environment**: Docker Compose with all services running locally

**Key Integration Tests**:
- End-to-end claim processing pipeline
- Kafka producer-consumer integration
- Database transaction handling
- Graph query performance
- External API integration with mocks
- Feature Store integration
- Model serving integration

**Example Integration Tests**:
```python
@pytest.mark.integration
async def test_claim_processing_pipeline():
    """Test complete claim flow from submission to fraud score"""
    # Submit claim
    claim_data = create_test_claim_data()
    response = await http_client.post("/api/v1/claims", json=claim_data)
    assert response.status_code == 202
    claim_id = response.json()["claim_id"]
    
    # Wait for fraud score (with timeout)
    fraud_score = await wait_for_fraud_score(claim_id, timeout=5.0)
    assert fraud_score is not None
    assert 0 <= fraud_score["fraud_score"] <= 100
    
    # Verify graph was updated
    graph_data = await query_graph(claim_id)
    assert graph_data["claim_id"] == claim_id
    assert len(graph_data["entities"]) > 0

@pytest.mark.integration
def test_multi_tenant_isolation():
    """Verify complete tenant isolation across all services"""
    tenant1_claim = create_claim(tenant_id="tenant1")
    tenant2_claim = create_claim(tenant_id="tenant2")
    
    # Verify database isolation
    tenant1_results = query_database(tenant_id="tenant1")
    assert tenant2_claim.claim_id not in [c.claim_id for c in tenant1_results]
    
    # Verify Kafka topic isolation
    tenant1_messages = consume_kafka_topic("claims.submitted.tenant1")
    assert all(m.headers["tenant_id"] == "tenant1" for m in tenant1_messages)
    
    # Verify graph isolation
    tenant1_graph = query_graph(tenant_id="tenant1")
    assert tenant2_claim.claim_id not in tenant1_graph.nodes
```

### 4. Performance Testing

**Tools**: 
- **Load Testing**: Locust or k6
- **Database**: pgbench for PostgreSQL, neo4j-benchmark
- **Profiling**: pprof (Go), cProfile (Python), JProfiler (Java)

**Test Scenarios**:
1. **Baseline Load**: 10,000 claims/hour sustained for 1 hour
2. **Peak Load**: 15,000 claims/hour (150% of baseline) for 30 minutes
3. **Spike Test**: Sudden increase from 5,000 to 15,000 claims/hour
4. **Soak Test**: 10,000 claims/hour sustained for 24 hours (memory leak detection)
5. **Stress Test**: Gradually increase load until system breaks

**Performance Assertions**:
```python
def test_fraud_scoring_latency():
    """Verify fraud scoring meets SLA under load"""
    results = load_test(
        scenario="fraud_scoring",
        rps=100,  # 100 requests per second
        duration=300  # 5 minutes
    )
    
    assert results.p50_latency < 200, "P50 latency should be < 200ms"
    assert results.p95_latency < 400, "P95 latency should be < 400ms"
    assert results.p99_latency < 500, "P99 latency should be < 500ms"
    assert results.error_rate < 0.01, "Error rate should be < 1%"

def test_graph_query_performance():
    """Verify graph queries meet SLA with large dataset"""
    # Populate graph with 10M nodes, 50M relationships
    populate_large_graph(nodes=10_000_000, relationships=50_000_000)
    
    # Test community detection
    start = time.time()
    fraud_rings = detect_fraud_rings(min_confidence=0.8)
    duration = time.time() - start
    
    assert duration < 5.0, f"Community detection took {duration}s, should be < 5s"
    assert len(fraud_rings) > 0, "Should detect fraud rings in test data"
```

### 5. End-to-End Testing

**Scope**: Test complete user workflows from UI to database

**Framework**: Playwright or Selenium for web UI, REST Assured for API

**Key E2E Scenarios**:
1. Submit claim → Receive fraud score → Create investigation → Close case
2. Investigator searches for similar claims → Reviews evidence → Makes determination
3. Analyst creates fraud rule → Rule triggers on new claim → Alert generated
4. Data scientist trains model → Deploys to staging → A/B test → Promotes to production

**Example E2E Test**:
```python
@pytest.mark.e2e
async def test_high_risk_claim_investigation_workflow():
    """Test complete workflow for high-risk claim"""
    # Step 1: Submit high-risk claim
    claim = create_high_risk_claim()
    claim_response = await submit_claim(claim)
    assert claim_response.status == "processing"
    
    # Step 2: Wait for fraud score
    fraud_score = await wait_for_fraud_score(claim.claim_id, timeout=10)
    assert fraud_score.risk_level == "high"
    
    # Step 3: Verify investigation created
    investigation = await wait_for_investigation(claim.claim_id, timeout=15)
    assert investigation.priority == "high"
    assert investigation.status == "open"
    
    # Step 4: Investigator reviews case
    evidence = await get_investigation_evidence(investigation.investigation_id)
    assert len(evidence) > 0
    
    # Step 5: Investigator makes determination
    determination = await make_determination(
        investigation.investigation_id,
        determination="fraudulent",
        reason="Staged accident with coordinated participants"
    )
    assert determination.status == "closed"
    
    # Step 6: Verify metrics updated
    metrics = await get_fraud_metrics()
    assert metrics.investigations_closed_today >= 1
```

### 6. Security Testing

**Areas to Test**:
- Authentication and authorization
- SQL injection prevention
- XSS prevention
- CSRF protection
- API rate limiting
- Data encryption (at rest and in transit)
- PII handling and anonymization
- Tenant isolation

**Tools**:
- OWASP ZAP for vulnerability scanning
- Burp Suite for penetration testing
- sqlmap for SQL injection testing

### 7. Chaos Engineering

**Purpose**: Validate system resilience under failure conditions

**Chaos Experiments**:
1. Kill random service instances
2. Introduce network latency (100-500ms)
3. Simulate database failover
4. Fill disk space to 95%
5. Inject CPU/memory pressure
6. Partition Kafka cluster
7. Corrupt messages in stream

**Tools**: Chaos Mesh, Gremlin, or custom chaos scripts

**Example Chaos Test**:
```python
@pytest.mark.chaos
def test_resilience_to_database_failure():
    """Verify system continues operating when database fails"""
    # Start normal load
    load_generator = start_load_test(rps=50)
    
    # Inject chaos: kill primary database
    chaos.kill_service("postgresql-primary")
    
    # System should failover within 30 seconds
    time.sleep(30)
    
    # Verify system still processing claims
    metrics = get_system_metrics()
    assert metrics.claims_processed_last_minute > 0
    assert metrics.error_rate < 0.05  # < 5% errors during failover
    
    # Verify no data loss
    assert metrics.kafka_consumer_lag < 100
```

### Test Data Management

**Synthetic Data Generation**:
- Use Faker library for realistic test data
- Generate diverse fraud patterns for training
- Create edge cases (null values, extreme values, boundary conditions)
- Maintain test data versioning

**Test Data Privacy**:
- Never use production data in tests
- Anonymize any real data used for testing
- Use synthetic SSNs, addresses, names

**Test Data Fixtures**:
```python
@pytest.fixture
def sample_claim():
    return Claim(
        claim_id="TEST-001",
        tenant_id="test-tenant",
        claim_type="auto_collision",
        claimed_amount=Decimal("12500.00"),
        claimant=create_test_claimant(),
        incident=create_test_incident()
    )

@pytest.fixture
def fraud_ring_graph():
    """Create a graph with known fraud ring for testing"""
    graph = create_test_graph()
    
    # Create fraud ring with 5 claimants, 2 providers
    claimants = [create_test_claimant() for _ in range(5)]
    providers = [create_test_provider() for _ in range(2)]
    
    # Connect them with suspicious patterns
    for claimant in claimants:
        for provider in providers:
            graph.add_relationship(claimant, provider, "TREATED_BY", frequency=3)
    
    return graph
```

### Continuous Testing

**CI/CD Pipeline**:
1. **On Pull Request**: Run unit tests + property tests (< 5 minutes)
2. **On Merge to Main**: Run integration tests (< 15 minutes)
3. **Nightly**: Run full test suite including E2E and performance tests
4. **Weekly**: Run chaos engineering tests and security scans

**Test Reporting**:
- Code coverage reports (Codecov)
- Test execution time trends
- Flaky test detection and quarantine
- Performance regression detection


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Fraud Score Bounds

*For any* claim with any feature values, the computed fraud risk score must be between 0 and 100 (inclusive).

**Validates: Requirements 2.1**

**Rationale**: Fraud scores are used throughout the system for decision-making. Invalid scores could cause incorrect prioritization, alert generation, or investigation creation. This property ensures the scoring function always produces valid output regardless of input.

### Property 2: Tenant Isolation in Queries

*For any* two different tenants, when querying claims, entities, or graph data for tenant A, the results must never include data belonging to tenant B.

**Validates: Requirements 21.1, 21.4**

**Rationale**: Multi-tenant isolation is critical for security and compliance. Cross-tenant data leakage would violate customer trust and regulatory requirements. This property must hold across all data stores (PostgreSQL, Neo4j, Elasticsearch, Kafka).

### Property 3: Entity Resolution Symmetry

*For any* two entities A and B, the similarity score between A and B must equal the similarity score between B and A.

**Validates: Requirements 5.1**

**Rationale**: Entity resolution is used to detect identity fraud and link related entities. Asymmetric similarity would lead to inconsistent entity linking and incorrect fraud detection.

### Property 4: Graph Update Referential Integrity

*For any* claim with associated entities, after updating the graph database, all entities referenced in the claim must be reachable from the claim node in the graph.

**Validates: Requirements 3.1**

**Rationale**: The graph is used for fraud ring detection and relationship analysis. Broken references would prevent detection of connected fraud schemes and lead to incomplete investigations.

### Property 5: Duplicate Claim Rejection

*For any* claim that has already been submitted, attempting to submit the same claim again (same claim_id) must result in rejection.

**Validates: Requirements 1.5**

**Rationale**: Duplicate claims could lead to double payments, inflated fraud statistics, and wasted investigation resources. Deduplication must be reliable across all claim submissions.

### Property 6: Validation Error Completeness

*For any* invalid claim, the validation error response must contain all validation failures, not just the first failure encountered.

**Validates: Requirements 1.4**

**Rationale**: Complete error reporting allows claim submitters to fix all issues at once rather than iteratively discovering errors. This improves user experience and reduces support burden.

### Property 7: Feature Imputation Consistency

*For any* feature with missing values, applying the configured imputation strategy twice must yield the same result.

**Validates: Requirements 10.5**

**Rationale**: Inconsistent imputation would lead to different fraud scores for the same claim, undermining model reliability and explainability.

### Property 8: Alert Deduplication

*For any* set of similar alerts generated within a 1-hour window, only one alert should be created for each unique fraud pattern.

**Validates: Requirements 7.5**

**Rationale**: Duplicate alerts cause alert fatigue, waste investigator time, and reduce the effectiveness of the alert system. Deduplication must work reliably under high alert volumes.

### Property 9: Exactly-Once Event Processing

*For any* claim event published to Kafka, the event must be processed exactly once by each consumer, never zero times or multiple times.

**Validates: Requirements 13.1**

**Rationale**: Processing events zero times means missed fraud detection. Processing multiple times could create duplicate investigations, inflated metrics, and wasted resources.

### Property 10: Event Ordering Within Partition

*For any* sequence of claim events in the same Kafka partition, events must be processed in timestamp order.

**Validates: Requirements 13.4**

**Rationale**: Out-of-order processing could lead to incorrect fraud scores (using stale features), race conditions in graph updates, and inconsistent investigation timelines.

### Property 11: Optimistic Locking Prevents Conflicts

*For any* investigation case, when two investigators attempt concurrent updates, exactly one update must succeed and the other must fail with a conflict error.

**Validates: Requirements 6.3**

**Rationale**: Concurrent updates without conflict detection could lead to lost updates, inconsistent case state, and corrupted investigation data.

### Property 12: PII Encryption at Rest

*For any* personally identifiable information stored in the database, the data must be encrypted using AES-256 encryption.

**Validates: Requirements 15.1**

**Rationale**: Unencrypted PII violates privacy regulations (GDPR, CCPA) and exposes sensitive data to unauthorized access. Encryption must be applied consistently to all PII fields.

### Property 13: SHAP Explainability Completeness

*For any* fraud prediction, SHAP values must be computed for the top 10 contributing features and included in the response.

**Validates: Requirements 16.1**

**Rationale**: Explainability is required for investigators to understand and trust fraud predictions. Missing explanations would prevent effective investigation and regulatory compliance.

### Property 14: Feedback Recording Completeness

*For any* investigator feedback on a fraud prediction, the system must record the feedback with timestamp, investigator identity, and determination.

**Validates: Requirements 19.1**

**Rationale**: Complete feedback data is essential for model retraining and accuracy improvement. Missing metadata would prevent proper model evaluation and drift detection.

### Property 15: Model Drift Alert Triggering

*For any* deployed model, when prediction accuracy degrades by more than 5 percent, an alert must be triggered to the data science team.

**Validates: Requirements 19.5**

**Rationale**: Undetected model drift leads to degraded fraud detection accuracy and increased false positives/negatives. Timely alerts enable proactive model retraining.

### Property 16: Model Version Backward Compatibility

*For any* feature store update, existing deployed models must continue to function without errors.

**Validates: Requirements 10.3**

**Rationale**: Breaking changes to features would cause model serving failures, halting fraud detection. Backward compatibility ensures continuous operation during feature evolution.

### Property 17: Rule Score Aggregation Correctness

*For any* claim where multiple fraud detection rules trigger, the aggregated score must be computed using the configured combination strategy (e.g., weighted sum, max, average).

**Validates: Requirements 12.5, 27.3**

**Rationale**: Incorrect aggregation could lead to under-scoring or over-scoring fraud risk, affecting investigation prioritization and resource allocation.

### Property 18: Impossible Travel Detection

*For any* claim with related events at different locations, if the travel time between events is physically impossible, the claim must be flagged with an impossible travel indicator.

**Validates: Requirements 23.1**

**Rationale**: Impossible travel is a strong fraud indicator. Missing this detection would allow obvious fraud schemes to evade detection.

### Property 19: Bot Behavior Detection

*For any* claim submission with behavioral biometrics indicating bot-like patterns (superhuman typing speed, absent mouse movements), the fraud risk score must be increased.

**Validates: Requirements 24.3**

**Rationale**: Automated bot submissions often indicate fraud rings submitting high volumes of fraudulent claims. Detection prevents automated fraud attacks.

### Property 20: Peer Group Outlier Scoring

*For any* claim that exceeds the 95th percentile of its peer group for claim amount, the fraud risk score must be increased by the configured outlier weight.

**Validates: Requirements 26.3**

**Rationale**: Statistical outliers are fraud indicators. Consistent outlier detection ensures unusual claims receive appropriate scrutiny.

### Property 21: Rule Version Rollback

*For any* fraud detection rule, after updating to a new version, rolling back to the previous version must restore the exact previous rule logic.

**Validates: Requirements 27.5**

**Rationale**: Rule updates may introduce errors or excessive false positives. Reliable rollback enables quick recovery from problematic rule changes.

### Property 22: Temporal Anomaly Detection

*For any* claim timeline with pre-dated documents or impossible event sequences, the anomalies must be highlighted in the timeline visualization.

**Validates: Requirements 28.2**

**Rationale**: Temporal anomalies indicate document forgery or coordinated fraud. Detection helps investigators identify suspicious timing patterns.

### Property 23: Payment Structuring Detection

*For any* sequence of payments from the same entity where multiple payments are just below reporting thresholds, the pattern must be flagged as potential structuring.

**Validates: Requirements 30.2**

**Rationale**: Payment structuring is a money laundering technique. Detection prevents fraudsters from evading reporting requirements through structured payments.

### Property 24: Task Locking Prevents Concurrent Assignment

*For any* investigation task, when two investigators attempt to claim the task concurrently, exactly one claim must succeed and the other must fail.

**Validates: Requirements 31.4**

**Rationale**: Concurrent task assignment leads to duplicate work, investigator confusion, and wasted resources. Locking ensures clear task ownership.

### Property 25: Offline Sync Completeness

*For any* changes made in the mobile app while offline, when connectivity is restored, all changes must be synchronized to the server without data loss.

**Validates: Requirements 32.4**

**Rationale**: Lost offline changes would result in missing evidence, incomplete investigations, and investigator frustration. Complete sync is essential for mobile workflows.

### Property 26: Evidence Hash Integrity

*For any* evidence document, the cryptographic hash computed at collection time must match the hash when the evidence is accessed later.

**Validates: Requirements 34.1, 34.3**

**Rationale**: Hash mismatches indicate evidence tampering, which would invalidate legal proceedings and regulatory audits. Integrity verification is critical for chain of custody.

### Property 27: Collusion Detection in Graphs

*For any* adjuster with suspicious relationships to claimants or providers (high frequency, unusual patterns), the graph analyzer must identify the relationships as potential collusion.

**Validates: Requirements 37.3**

**Rationale**: Insider fraud through adjuster collusion causes significant financial losses. Detection enables investigation of internal fraud schemes.

### Property 28: Rate Limiting Enforcement

*For any* IP address making more than 100 API requests per minute, subsequent requests must be rate limited and return HTTP 429 status codes.

**Validates: Requirements 38.1**

**Rationale**: Uncontrolled API access enables denial of service attacks and credential stuffing. Rate limiting protects system availability and security.

### Property 29: Data Quality Cleansing

*For any* claim data with detectable quality issues, the system must attempt automated correction using configured cleansing rules.

**Validates: Requirements 39.2**

**Rationale**: Poor data quality degrades fraud detection accuracy. Automated cleansing improves model input quality and reduces manual data correction effort.

### Property 30: Model Fairness Metrics

*For any* deployed fraud detection model, disparate impact metrics must be computed across protected classes to detect potential bias.

**Validates: Requirements 40.2**

**Rationale**: Biased models violate fair lending laws and anti-discrimination regulations. Fairness monitoring ensures regulatory compliance and ethical AI use.

