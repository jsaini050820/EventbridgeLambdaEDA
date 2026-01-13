# EventbridgeLambdaEDA
Build a No-Code Business Workflow with AWS EventBridge + AWS Lambda
# 🧩 No-Code Business Workflow Engine with AWS EventBridge & Lambda

Learn how to build a **no-code business workflow engine** using **Amazon EventBridge** and **AWS Lambda**.  
This project demonstrates how to route business events dynamically — **without changing application code**.

Perfect for beginners who want to understand **serverless event choreography** and build scalable cloud-native systems.

---

## 🎯 What You Will Learn

- Route business events to different Lambda functions  
- Apply business rules without touching application code  
- Implement true **Event-Driven Architecture (EDA)**  
- Test all triggers and view real-time logs  
- Understand modern **event choreography**


**Key Idea:**  
Your application emits events once.  
**EventBridge rules decide** which Lambda functions react.

---

## 🧠 Features

- Fully serverless (no infrastructure to manage)
- No-code workflow changes using EventBridge rules
- Dynamic event routing with custom JSON patterns
- Centralized logging via CloudWatch
- Beginner-friendly example of event choreography

---

## 🧰 Tech Stack

- **AWS EventBridge**
- **AWS Lambda**
- **CloudWatch Logs**
- **AWS CLI**
- **Python 3.10**

---

## 🛠 Setup Instructions

### 1️⃣ Create Lambda Functions

Create three Lambda functions:

| Function Name     | Runtime     | Purpose |
|------------------|------------|---------|
| email-handler    | Python 3.10 | Logs all orders |
| billing-handler  | Python 3.10 | Logs high-value orders |
| audit-handler    | Python 3.10 | Logs international orders |

**Lambda code (same for all):**

```python
import json

def lambda_handler(event, context):
    print("EVENT RECEIVED:")
    print(json.dumps(event, indent=2))
    return {"status": "ok"}


****Create Event Bus****

AWS Console → EventBridge → Event buses → Create event bus

Name: business-bus

Type: Custom

** Create EventBridge Rules**
Rule 1 — All Orders → Email Lambda

Name: all-orders-email

{
  "source": ["app.orders"],
  "detail-type": ["OrderPlaced"]
}

Target: email-rule


Rule 2 — High Value Orders → Billing Lambda

Name: high-value-orders-billing

{
  "source": ["app.orders"],
  "detail-type": ["OrderPlaced"],
  "detail": {
    "amount": [{ "numeric": [">", 200] }]
  }
}


Target: billing-handler

Rule 3 — International Orders → Audit Lambda

Name: international-orders-audit

{
  "source": ["app.orders"],
  "detail-type": ["OrderPlaced"],
  "detail": {
    "country": [{ "anything-but": "US" }]
  }
}
Target: audit-handler

******** **Testing with AWS CLI**********
Test 1 — All Orders (only Email fires)
aws events put-events --entries '[
  {
    "EventBusName": "business-bus",
    "Source": "app.orders",
    "DetailType": "OrderPlaced",
    "Detail": "{\"orderId\":\"A100\",\"amount\":100,\"country\":\"US\"}"
  }
]'


Expected:

email-handler ✅

billing-handler ❌

audit-handler ❌

Test 2 — High Value Order (Email + Billing)
aws events put-events --entries '[
  {
    "EventBusName": "business-bus",
    "Source": "app.orders",
    "DetailType": "OrderPlaced",
    "Detail": "{\"orderId\":\"A101\",\"amount\":250,\"country\":\"US\"}"
  }
]'


Expected:

email-handler ✅

billing-handler ✅

audit-handler ❌

Test 3 — International Order (Email + Audit)
aws events put-events --entries '[
  {
    "EventBusName": "business-bus",
    "Source": "app.orders",
    "DetailType": "OrderPlaced",
    "Detail": "{\"orderId\":\"A102\",\"amount\":150,\"country\":\"FR\"}"
  }
]'


Expected:

email-handler ✅

billing-handler ❌

audit-handler ✅

Test 4 — High Value International Order (All fire)
aws events put-events --entries '[
  {
    "EventBusName": "business-bus",
    "Source": "app.orders",
    "DetailType": "OrderPlaced",
    "Detail": "{\"orderId\":\"A103\",\"amount\":500,\"country\":\"FR\"}"
  }
]'


Expected:

email-handler ✅

billing-handler ✅

audit-handler ✅

Check logs in CloudWatch → Log Groups → /aws/lambda/<function-name>
