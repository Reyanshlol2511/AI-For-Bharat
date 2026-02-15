# Design: Multi-Modal Transit Engine

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     User Interface Layer                     │
│  (Mobile App: Marathi/Hindi/English Voice + Visual)         │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│                  AI Orchestration Layer                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ LLM Agent    │  │ Guardrail    │  │ Formal Logic │     │
│  │ (Reasoning)  │  │ Filter       │  │ Validator    │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│                   Core Services Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Route Engine │  │ Delay        │  │ Verification │     │
│  │              │  │ Predictor    │  │ Service      │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Ticketing    │  │ Dead         │  │ Community    │     │
│  │ Integration  │  │ Reckoning    │  │ Reports      │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│                    Data Layer                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Graph DB     │  │ Time-Series  │  │ Knowledge    │     │
│  │ (Neo4j)      │  │ DB           │  │ Base         │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└───────────────────────┬─────────────────────────────────────┘
                        │
┌───────────────────────▼─────────────────────────────────────┐
│              External Integration Layer                      │
│  Transit APIs │ Mumbai-One │ GPS Streams │ Voice/Vision    │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Component Descriptions

#### AI Orchestration Layer
- **LLM Agent**: Agentic reasoning for complex multi-modal planning
- **Guardrail Filter**: Contextual grounding to prevent hallucinations
- **Formal Logic Validator**: Automated reasoning to block impossible routes

#### Core Services
- **Route Engine**: Graph-based pathfinding with dynamic weights
- **Delay Predictor**: Time-series forecasting for "Ghost Delays"
- **Verification Service**: Autonomous conflict resolution
- **Ticketing Integration**: Mumbai-One API wrapper
- **Dead Reckoning**: Sensor-based position estimation
- **Community Reports**: User-generated live updates with validation

## 2. Data Architecture

### 2.1 Graph Database Schema (Neo4j)

**Nodes:**
```
Station {
  id: string
  name: string
  type: enum [TRAIN, METRO, BUS_STOP, FERRY]
  coordinates: {lat, lon}
  operator: string
  lines: string[]
  facilities: string[]
}

Transfer {
  id: string
  from_station: string
  to_station: string
  walking_time: int (seconds)
  accessibility: boolean
}
```

**Edges:**
```
ROUTE {
  operator: string
  line: string
  direction: string
  schedule: [{departure_time, arrival_time}]
  frequency: int (minutes)
  fare: float
  service_type: enum [BUDGET, PREMIUM]
  live_delay: int (seconds)
  predicted_delay: int (seconds)
  confidence: float
}

TRANSFER_LINK {
  walking_distance: int (meters)
  walking_time: int (seconds)
  accessibility_score: float
}
```

### 2.2 Time-Series Database

**Delay History:**
```
{
  timestamp: datetime
  route_id: string
  station_id: string
  actual_delay: int (seconds)
  reported_delay: int (seconds)
  weather: string
  day_of_week: int
  is_holiday: boolean
}
```

**GPS Telemetry:**
```
{
  timestamp: datetime
  vehicle_id: string
  operator: string
  route: string
  coordinates: {lat, lon}
  speed: float
  occupancy: enum [LOW, MEDIUM, HIGH]
}
```

### 2.3 Knowledge Base

**Verified Facts:**
```
{
  fact_id: string
  type: enum [ROUTE, SCHEDULE, FARE, CLOSURE]
  content: object
  sources: [string]
  confidence: float
  last_verified: datetime
  expiry: datetime
}
```

## 3. Core Algorithms

### 3.1 Multi-Modal Routing Algorithm

**Modified Dijkstra with Time-Dependent Weights:**

```
function findRoute(origin, destination, preferences):
  graph = loadGraphWithLiveData()
  
  // Apply user preferences
  if preferences.mode == BUDGET:
    prioritize(graph, fare_weight=0.7, time_weight=0.3)
  else if preferences.mode == PREMIUM:
    prioritize(graph, fare_weight=0.3, time_weight=0.7)
  
  // Add predicted delays to edge weights
  for edge in graph.edges:
    edge.weight += getPredictedDelay(edge)
  
  // Run pathfinding
  paths = dijkstra(graph, origin, destination, max_transfers=3)
  
  // Validate with formal logic
  valid_paths = []
  for path in paths:
    if validatePhysicalFeasibility(path):
      valid_paths.append(path)
  
  return valid_paths
```

### 3.2 Delay Prediction Model

**Time-Series Forecasting with Pattern Recognition:**

```
function predictDelay(route_id, station_id, timestamp):
  // Fetch historical data
  history = getDelayHistory(route_id, station_id, 
                            lookback_days=90)
  
  // Extract features
  features = {
    hour_of_day: timestamp.hour,
    day_of_week: timestamp.weekday,
    is_holiday: checkHoliday(timestamp),
    weather: getCurrentWeather(),
    recent_delays: getRecentDelays(route_id, hours=2)
  }
  
  // Pattern matching
  similar_patterns = findSimilarPatterns(history, features)
  
  // Forecast
  predicted_delay = weightedAverage(similar_patterns)
  confidence = calculateConfidence(similar_patterns)
  
  return {delay: predicted_delay, confidence: confidence}
```

### 3.3 Verification Logic

**Conflict Resolution with Autonomous Checks:**

```
function verifyRoute(route_data, sources):
  conflicts = detectConflicts(sources)
  
  if conflicts.isEmpty():
    return {verified: true, trust_score: 1.0}
  
  // Autonomous verification
  for conflict in conflicts:
    if conflict.severity == HIGH:
      // Trigger voice call or digital query
      verification_result = autonomousCheck(conflict)
      
      if verification_result.success:
        updateKnowledgeBase(conflict, verification_result)
      else:
        // Block unverified data
        return {verified: false, trust_score: 0.0}
  
  // Calculate trust score
  trust_score = calculateTrust(sources, verification_results)
  
  if trust_score < MINIMUM_TRUST_THRESHOLD:
    return {verified: false, trust_score: trust_score}
  
  return {verified: true, trust_score: trust_score}
```

### 3.4 Dead Reckoning Algorithm

**Sensor Fusion for Underground Navigation:**

```
function trackUndergroundPosition(last_gps, sensor_data):
  position = last_gps
  
  for reading in sensor_data:
    // Accelerometer integration
    velocity = integrateAcceleration(reading.accel)
    
    // Gyroscope for direction
    heading = updateHeading(reading.gyro)
    
    // Compass correction
    heading = correctWithCompass(heading, reading.compass)
    
    // Update position
    position = updatePosition(position, velocity, heading)
    
    // Snap to rail line
    position = snapToNearestTrack(position, metro_line)
  
  return position
```

## 4. Zero-Hallucination Implementation

### 4.1 Formal Logic Validator

**Rules Engine:**
```
RULE: Physical Continuity
  IF route suggests station_A -> station_B
  THEN must_exist(edge(station_A, station_B))

RULE: Temporal Feasibility
  IF arrival_time(station_A) = T1
  AND departure_time(station_B) = T2
  THEN T2 >= T1 + transfer_time(station_A, station_B)

RULE: Operator Validity
  IF route includes line_X
  THEN line_X must_be_in verified_operators

RULE: Geographic Sanity
  IF distance(station_A, station_B) = D
  AND travel_time = T
  THEN speed = D/T must_be <= max_transit_speed
```

### 4.2 Guardrail Filter

**Pre-Response Validation:**
```
function applyGuardrails(llm_output):
  // Extract route claims
  claims = extractClaims(llm_output)
  
  // Verify against Knowledge Base
  for claim in claims:
    if not verifyInKnowledgeBase(claim):
      // Block hallucination
      return {blocked: true, reason: "Unverified claim"}
  
  // Check formal logic rules
  if not validateWithRules(claims):
    return {blocked: true, reason: "Logic violation"}
  
  // Add source citations
  output_with_sources = addSourceCitations(llm_output, claims)
  
  return {blocked: false, output: output_with_sources}
```

## 5. Integration Specifications

### 5.1 Mumbai-One API Integration

**Ticket Generation Flow:**
```
1. User confirms route
2. System calculates total fare across all operators
3. Request ticket from Mumbai-One API:
   POST /api/v1/tickets/generate
   {
     "journey_legs": [
       {"operator": "METRO", "line": "BLUE", "from": "...", "to": "..."},
       {"operator": "BEST", "route": "...", "from": "...", "to": "..."}
     ],
     "payment_method": "UPI",
     "upi_id": "user@bank"
   }
4. Receive unified QR code
5. Display to user with validity period
```

### 5.2 Transit Operator APIs

**Data Sources:**
- Local Trains: Indian Railways API (NTES)
- Metro: Mumbai Metro One API, MMRDA feeds
- BEST: BEST Undertaking real-time API
- Chalo: Chalo GPS API
- Cityflo: Cityflo schedule API
- Ferries: Mumbai Port Trust schedules

**Polling Strategy:**
- High-frequency routes: 30-second polling
- Low-frequency routes: 5-minute polling
- Static schedules: Daily refresh

## 6. Tech Stack

### 6.1 Backend
- **Language**: Python 3.11+
- **LLM Framework**: LangChain / LlamaIndex for agentic reasoning
- **Graph Database**: Neo4j 5.x
- **Time-Series DB**: InfluxDB / TimescaleDB
- **Cache**: Redis for live data
- **Message Queue**: Apache Kafka for GPS stream ingestion

### 6.2 AI/ML
- **LLM**: GPT-4 / Claude / Gemini with function calling
- **Guardrails**: NeMo Guardrails / Guardrails AI
- **Forecasting**: Prophet / LSTM for delay prediction
- **Logic Engine**: Prolog / Answer Set Programming (Clingo)

### 6.3 Mobile App
- **Framework**: React Native / Flutter
- **Voice**: Google Speech-to-Text API (multilingual)
- **Vision**: Google Vision API for platform indicator OCR
- **Sensors**: Native accelerometer/gyroscope APIs
- **Maps**: Mapbox / Google Maps

### 6.4 Infrastructure
- **Cloud**: AWS / Google Cloud
- **Container Orchestration**: Kubernetes
- **API Gateway**: Kong / AWS API Gateway
- **Monitoring**: Prometheus + Grafana

## 7. Correctness Properties

### 7.1 Route Validity Properties
**Property 1.1**: All suggested routes must consist of valid station-to-station connections that exist in the graph database.

**Property 1.2**: Transfer times between stations must be physically achievable (walking speed ≤ 5 km/h).

**Property 1.3**: Total journey time must equal sum of individual leg times plus transfer times.

### 7.2 Temporal Consistency Properties
**Property 2.1**: For any route, arrival time at station N must be ≥ departure time from station N-1 plus travel time.

**Property 2.2**: Transfer connections must allow sufficient time (minimum 3 minutes) between arrival and departure.

**Property 2.3**: Predicted delays must not result in negative travel times.

### 7.3 Data Integrity Properties
**Property 3.1**: All route recommendations must cite at least one verified source.

**Property 3.2**: Trust scores must be in range [0.0, 1.0] and calculated from weighted source reliability.

**Property 3.3**: Community reports must be validated by at least 2 independent sources before affecting routing.

### 7.4 Fare Calculation Properties
**Property 4.1**: Total fare must equal sum of individual operator fares (no double-charging).

**Property 4.2**: Budget routes must have lower or equal fare compared to premium routes for same origin-destination.

**Property 4.3**: Generated tickets must be valid for all journey legs.

### 7.5 Offline Navigation Properties
**Property 5.1**: Dead reckoning position error must be ≤ 50 meters when GPS is restored.

**Property 5.2**: Station alerts must trigger within 200 meters of destination station.

**Property 5.3**: Sensor fusion must handle missing sensor data gracefully (fallback to last known position).

## 8. Testing Strategy

### 8.1 Property-Based Testing
- Use Hypothesis (Python) for property validation
- Generate random routes and verify all correctness properties
- Test edge cases: rush hour, service disruptions, multiple transfers

### 8.2 Integration Testing
- Mock external APIs with realistic delay patterns
- Test Mumbai-One ticket generation flow
- Validate GPS stream processing under load

### 8.3 User Acceptance Testing
- Beta test with 100 Mumbai commuters
- Collect feedback on route accuracy and delay predictions
- Measure Karma Credit engagement

## 9. Security & Privacy

### 9.1 Data Protection
- Encrypt user travel history at rest (AES-256)
- Anonymize location data for analytics
- GDPR-compliant data retention (90 days)

### 9.2 Payment Security
- PCI-DSS compliance for payment handling
- UPI integration via certified payment gateway
- No storage of payment credentials

### 9.3 API Security
- OAuth 2.0 for external API authentication
- Rate limiting (100 requests/minute per user)
- API key rotation every 90 days

## 10. Scalability Considerations

### 10.1 Horizontal Scaling
- Stateless API servers (scale to 50+ instances)
- Read replicas for graph database
- Kafka partitioning for GPS streams

### 10.2 Caching Strategy
- Redis cache for frequent routes (TTL: 5 minutes)
- CDN for static schedule data
- Client-side caching for offline mode

### 10.3 Database Optimization
- Graph database indexing on station IDs and coordinates
- Time-series data partitioning by month
- Archive historical data older than 2 years

## 11. Monitoring & Observability

### 11.1 Key Metrics
- Route calculation latency (p95, p99)
- Delay prediction accuracy (MAE, RMSE)
- API availability per operator
- User satisfaction score (app ratings)

### 11.2 Alerting
- Alert if route calculation > 5 seconds
- Alert if external API downtime > 5 minutes
- Alert if prediction accuracy drops below 75%

### 11.3 Logging
- Structured logging (JSON format)
- Log all verification attempts and results
- Audit trail for ticket generation
