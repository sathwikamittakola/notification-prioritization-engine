# 📌 Notification Prioritization Engine

A scalable and explainable system for intelligent notification classification (Now / Later / Never).  
**AI-Native System Design – Cyepro Round 1 Solution**

---

## 1️⃣ Problem Understanding

Modern digital products generate high volumes of notifications from multiple services such as messages, reminders, promotions, alerts, and system events.

Without intelligent prioritization, this leads to poor user experience and notification fatigue.

Users often experience:

- Too many notifications (alert fatigue)
- Duplicate or near-duplicate messages
- Low-value notifications at bad times
- Important notifications being delayed or missed

The goal is to design a **Notification Prioritization Engine** that decides, for each incoming event, whether it should be:

- ✅ **Now** – Sent immediately  
- ⏳ **Later** – Deferred / Scheduled  
- ❌ **Never** – Suppressed  

The system must be scalable, explainable, configurable, and fault-tolerant.

---

## 2️⃣ High-Level Architecture

### 🔹 Architecture Overview

```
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
```
### 🔹 Core Components

**Ingestion API**  
Receives notification events in real time (thousands per minute).

**Pre-Processing Layer**  
Validates schema, normalizes data, generates dedupe hash.

**Duplicate Detection Service**  
- Exact duplicates  
- Near-duplicate detection  

**Rule Engine**  
Supports human-configurable business rules without redeployment.

**AI Scoring Service**  
Assigns priority score based on:
- Event type  
- User behavior  
- Time of day  
- Channel  
- Historical engagement  

**Alert Fatigue Manager**  
Prevents over-notifying users using cooldowns and caps.

**Decision Engine**  
Final classification into:
- NOW  
- LATER  
- NEVER  

**Scheduler Queue**  
Stores deferred notifications.

**Notification Dispatcher**  
Sends push/email/SMS/in-app messages.

**Audit Logger**  
Stores explanation for every decision.

---

## 3️⃣ Decision Logic (Now / Later / Never)

### Step 1: Expiry Check
expires_at < current_time
→ ❌ NEVER (Notification expired)

---

### Step 2: Exact Duplicate Check
user_id + event_type + message + 5-minute window
If found in cache → ❌ NEVER

---

### Step 3: Near-Duplicate Check

- Text similarity (cosine similarity)
- Embeddings
- 90% similarity threshold

If near-duplicate → ⏳ LATER or ❌ NEVER

---

### Step 4: Base Priority Score

| Factor | Weight |
|--------|--------|
| Event type urgency | 30 |
| Priority hint | 20 |
| User engagement history | 15 |
| Time sensitivity | 15 |
| Channel importance | 10 |
| Recent frequency penalty | -20 |

---

### Step 5: Alert Fatigue Check

If user received:
- >10 notifications in last hour  
- >50 notifications per day  

Then:
- Low priority → ❌ NEVER  
- Medium priority → ⏳ LATER  
- High priority → ✅ NOW  

---

### Step 6: Final Classification

| Score Range | Decision |
|-------------|----------|
| 80 – 100 | NOW |
| 40 – 79 | LATER |
| < 40 | NEVER |

---

## 4️⃣ Minimal Data Model

### NotificationEvent
- event_id  
- user_id  
- event_type  
- message  
- source  
- timestamp  
- expires_at  
- channel  
- dedupe_hash  

### UserNotificationHistory
- user_id  
- notifications_last_hour  
- notifications_today  
- last_notification_time  
- engagement_score  

### DeferredQueue
- event_id  
- scheduled_time  
- defer_reason  
- retry_count  

### SuppressionLog
- event_id  
- suppression_reason  
- timestamp  

### AuditLog
- event_id  
- final_decision  
- priority_score  
- rule_triggered  
- explanation_text  
- timestamp  

---

## 5️⃣ API / Service Interfaces

### POST /notifications/evaluate

```json
{
  "decision": "NOW",
  "score": 87,
  "reason": "High urgency and low fatigue"
}
```
GET /notifications/history/{user_id}
Returns recent notification statistics.
POST /rules/update
Allows updating:
Cooldown limits
Priority weights
Quiet hours
GET /audit/{event_id}
Returns explanation for decision.

## 6️⃣ Duplicate Prevention Strategy

### Exact Duplicates
- Deterministic hash  
- Redis (5-minute TTL)  
- O(1) lookup  

### Near-Duplicates
- Embedding vectors  
- Cosine similarity (> 0.90)  
- Suppress or merge  

---

## 7️⃣ Alert Fatigue Strategy

- 2-minute cooldown  
- Maximum 10 notifications per hour  
- Maximum 50 notifications per day  
- Quiet hours (10 PM – 7 AM)  
- Digest mode for low-priority notifications  

---

## 8️⃣ Fallback Strategy

### If AI fails:
- Switch to rule-based scoring  
- High priority → NOW  
- Low priority → LATER  
- Retry queue enabled  

### If cache fails:
- Conservative sending  
- Never silently drop critical alerts  

---

## 9️⃣ Metrics & Monitoring

- Decision distribution  
- Duplicate rate  
- Suppression rate  
- Deferred queue size  
- Delivery success rate  
- User engagement rate  
- Latency  
- Failure rate  
- AI timeout rate  

**Tools:**
- Prometheus  
- Grafana  
- CloudWatch  

---

## 🔟 Trade-offs

| Trade-off | Decision |
|-----------|----------|
| AI accuracy vs latency | Lightweight model |
| Suppression vs missing alerts | Conservative approach |
| Storage vs personalization | Rolling history |
| Real-time vs batch | Hybrid |

---

## 1️⃣1️⃣ Explainability & Auditability

Each decision logs:
- Final classification  
- Score  
- Triggered rule  
- Fatigue stats  
- Duplicate match info  
- AI confidence  

---

## 1️⃣2️⃣ Scalability Considerations

- Stateless API layer  
- Redis for dedupe  
- Kafka for streaming  
- Async workers  
- Partition by user_id  

---

## 1️⃣3️⃣ Edge Case Handling

- Missing dedupe_key → hash fallback  
- Multi-service events → priority resolution  
- Expired queue items → cleanup  
- Network failure → exponential backoff  

---

## 1️⃣4️⃣ Conclusion

This Notification Prioritization Engine balances user experience, reliability, and business goals through a hybrid rule-based and AI-assisted framework.

It ensures:
- Important notifications are never lost  
- Noise is reduced intelligently  
- Decisions are explainable  
- The system scales under high load  

---

## 🤖 AI Assistance Disclosure

AI tools (ChatGPT) were used for structural drafting assistance.  
All architectural decisions and logic were manually reviewed and refined.
