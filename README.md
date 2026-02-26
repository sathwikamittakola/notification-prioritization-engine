# Notification Prioritization Engine
A scalable and explainable system for intelligent notification classification (Now / Later / Never).
**AI-Native System Design – Cyepro Round 1 Solution**
## 1️⃣ Problem Understanding
Modern digital products generate high volumes of notifications from multiple services such as messages, reminders, promotions, alerts, and system events. Without intelligent prioritization, this leads to poor user experience and notification fatigue.
However, users often experience:
Too many notifications (alert fatigue)
Duplicate or near-duplicate messages
Low-value notifications at bad times
Important notifications being delayed or missed
The goal is to design a Notification Prioritization Engine that decides, for each incoming event, whether it should be:
✅ Now – Sent immediately
⏳ Later – Deferred / Scheduled
❌ Never – Suppressed
The system must be scalable, explainable, configurable, and fault-tolerant.
## 2️⃣ High-Level Architecture
🔹 Architecture Overview
'''
Event Source
     ↓
Ingestion API
     ↓
Pre-Processing Layer
     ↓
Duplicate Detection Service
     ↓
Rule Engine (Configurable)
     ↓
AI Scoring Service (Optional)
     ↓
Alert Fatigue Manager
     ↓
Decision Engine (Now / Later / Never)
     ↓
 ┌───────────────┬───────────────┐
 │ Send Now      │ Schedule Later│
 │ Notification  │ (Deferred Q)  │
 └───────────────┴───────────────┘
     ↓
Audit & Logging Layer
     ↓
Monitoring & Metrics
'''
🔹 Core Components
1. Ingestion API
Receives notification events in real time (thousands per minute).
2. Pre-Processing Layer
Validates schema, normalizes data, generates dedupe hash.
3. Duplicate Detection Service
Handles:
Exact duplicates
Near-duplicate detection
4. Rule Engine
Supports human-configurable business rules without redeployment.
5. AI Scoring Service
Assigns priority score based on:
Event type
User behavior
Time of day
Channel
Historical engagement
6. Alert Fatigue Manager
Prevents over-notifying users using cooldowns and caps.
7. Decision Engine
Final classification into:
NOW
LATER
NEVER
8. Scheduler Queue
Stores deferred notifications.
9. Notification Dispatcher
Sends push/email/SMS/in-app messages.
10. Audit Logger
Stores explanation for every decision.
## 3️⃣ Decision Logic (Now / Later / Never)
### Step 1: Expiry Check
If:

expires_at < current_time
→ Decision: ❌ NEVER
Reason: Notification is no longer relevant.
### Step 2: Exact Duplicate Check
Generate dedupe hash using:

user_id + event_type + message + 5-minute window
If found in cache → ❌ NEVER
### Step 3: Near-Duplicate Check
Use:
Text similarity (cosine similarity)
Embeddings
90% similarity threshold
If near-duplicate within short window → ⏳ LATER or ❌ NEVER (based on priority).
### Step 4: Base Priority Score
Weighted score (0–100):
Factor
Weight
Event type urgency
30
Priority hint
20
User engagement history
15
Time sensitivity
15
Channel importance
10
Recent frequency penalty
-20
### Step 5: Alert Fatigue Check
If user received:
More than 10 notifications in last hour
More than 50 notifications per day
Then:
Low priority → ❌ NEVER
Medium priority → ⏳ LATER
High priority → ✅ NOW
### Step 6: Final Classification
Score Range
Decision
80 – 100
NOW
40 – 79
LATER
< 40
NEVER
## 4️⃣ Minimal Data Model
1. NotificationEvent
event_id
user_id
event_type
message
source
timestamp
expires_at
channel
dedupe_hash
2. UserNotificationHistory
user_id
notifications_last_hour
notifications_today
last_notification_time
engagement_score
3. DeferredQueue
event_id
scheduled_time
defer_reason
retry_count
4. SuppressionLog
event_id
suppression_reason
timestamp
5. AuditLog
event_id
final_decision
priority_score
rule_triggered
explanation_text
timestamp
## 5️⃣ API / Service Interfaces
1. POST /notifications/evaluate
Input: Notification Event JSON
Output:
JSON
Copy code
{
  "decision": "NOW",
  "score": 87,
  "reason": "High urgency and low fatigue"
}
2. GET /notifications/history/{user_id}
Returns recent notification statistics.
3. POST /rules/update
Allows updating:
Cooldown limits
Priority weights
Quiet hours
Without redeploying code.
4. GET /audit/{event_id}
Returns explanation for decision.
## 6️⃣ Duplicate Prevention Strategy
Exact Duplicates
Generate deterministic hash
Store in Redis for 5 minutes
O(1) lookup for high volume
Near-Duplicates
Convert message into embedding vector
Use cosine similarity
If similarity > 0.90 → suppress or merge
Optional: Batch similar notifications into one summary message.
## 7️⃣ Alert Fatigue Strategy
To reduce overload:
1. Cooldown Period
Minimum 2-minute gap between notifications.
2. Hourly Cap
Maximum 10 per hour.
3. Daily Cap
Maximum 50 per day.
4. Quiet Hours (10 PM – 7 AM)
Only critical alerts allowed.
5. Digest Mode
Low-priority promotions grouped into:
Daily summary
Weekly summary
## 8️⃣ Fallback Strategy
If AI scoring service fails:
Switch to rule-based scoring only
High priority_hint → NOW
Low priority → LATER (not NEVER)
Store events in retry queue
If cache fails:
Default to conservative sending
Avoid suppressing critical alerts
Important notifications are never silently dropped.
## 9️⃣ Metrics & Monitoring
Track:
Decision distribution (Now/Later/Never ratio)
Duplicate rate
Suppression rate
Deferred queue size
Delivery success rate
User engagement rate
System latency
Failure rate
AI service timeout rate
Monitoring tools:
Prometheus
Grafana
CloudWatch
## 🔟 Trade-offs
Trade-off
Decision
AI accuracy vs latency
Lightweight model for real-time
Aggressive suppression vs missing alerts
Conservative for high-priority
Storage cost vs personalization
Limited rolling history
Real-time vs batch
Hybrid approach
## 1️⃣1️⃣ Explainability & Auditability
Every decision logs:
Final classification
Score
Triggered rule
Fatigue stats
Duplicate match info
AI confidence score
Ensures transparency and debugging capability.
## 1️⃣2️⃣ Scalability Considerations
Stateless API layer (horizontal scaling)
Redis for fast dedupe
Kafka for event streaming
Async workers for scheduling
Partition by user_id for load distribution
## 1️⃣3️⃣ Edge Case Handling
Missing dedupe_key → fallback to hash generation
Simultaneous multi-service events → priority resolution
Expired notifications in queue → auto cleanup
Network failure → retry with exponential backoff
## Conclusion
This Notification Prioritization Engine balances user experience, system reliability, and business goals through a hybrid rule-based and AI-assisted decision framework.
The design ensures:
- Important notifications are never silently lost
- Low-value noise is intelligently reduced
- Decisions are explainable and auditable
- The system remains scalable under high load
The architecture supports real-time processing, configurability, and safe fallbacks, making it production-ready in high-volume environments.
🤖 AI Assistance Disclosure
This solution structure was prepared using AI tools for drafting guidance.
All architectural decisions, scoring logic, and refinements were manually reviewed and structured.
