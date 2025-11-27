🎙️ Day-6-of-Murf-Falcon-AI

🛡️ Fraud Alert Voice Agent (Banking Demo)

Welcome to **Day 6** of the **10 Days of Voice Agents 2025** 🚀!
Today’s mission: Build a **Fraud Alert Voice Agent** for a fictional bank that identifies suspicious transactions, verifies the customer safely, and updates case status — all through a natural voice conversation.

This is one of the most *realistic* workflows in the challenge so far, involving database lookup, verification, branching flow, and state updates.

---

✅ **Day 6 Objective**

Build a real-time fraud detection caller that:

✅ Reads a fraud case from a mock database
✅ Verifies customer identity safely — without sensitive info
✅ Describes the suspicious transaction
✅ Asks whether the customer made this transaction
✅ Branches into *Safe* vs *Fraudulent* flow
✅ Updates the fraud case JSON entry
✅ Ends the call with proper confirmation

Everything works **inside the browser using your existing LiveKit voice UI** (telephony optional).

---

🗄️ **Fraud Case Database**

Fraud cases are stored as simple JSON entries:

📍 Path:

```
shared-data/day6_fraud_cases.json
```

Example entry:

```json
{
  "userName": "John Doe",
  "securityIdentifier": "12345",
  "cardEnding": "4242",
  "transactionName": "ABC Industry",
  "transactionAmount": "₹7,899",
  "transactionTime": "2025-01-26 14:32",
  "transactionCategory": "e-commerce",
  "transactionLocation": "Mumbai",
  "transactionSource": "alibaba.com",
  "verificationQuestion": "What is your favorite color?",
  "verificationAnswer": "blue",
  "status": "pending_review",
  "notes": ""
}
```

---

🎭 **Persona — Fraud Detection Officer (Fictional Bank)**

Your agent should sound:

🛡️ Calm
👔 Professional
🤝 Reassuring
🗣️ Clear and slow-paced

It must:

* Introduce itself as the bank’s fraud department
* Explain that it is contacting the user about a suspicious transaction
* NEVER ask for sensitive details like PIN, CVV, full card number, passwords
* Use *only* non-sensitive verification fields (from database)

Example tone:

> “This is a fraud alert call from NovaTrust Bank. Before we proceed, I need to verify one simple detail to ensure I’m speaking with the right customer.”

---

🔁 **Conversation Flow (MVP)**

**1️⃣ Start of Call**

* Agent introduces itself
* Asks for username
* Loads fraud case matching username

---

**2️⃣ Verification**

Use the database’s simple question:

> “For verification, may I ask — what is your favorite color?”

If answer matches:

✅ Continue

If wrong:

❌ Respond politely and end the call
❌ Mark status as `verification_failed`

---

**3️⃣ Explain Transaction**

Agent reads details:

* Merchant
* Amount
* Card ending
* Time & category
* Source website

Example:

> “We noticed a ₹7,899 purchase at ABC Industry from alibaba.com using your card ending with 4242. Did you make this transaction?”

---

**4️⃣ Ask: Was This You?**

If **Yes → mark case safe**

```json
"status": "confirmed_safe",
"notes": "Customer confirmed the transaction."
```

If **No → mark case fraudulent**

```json
"status": "confirmed_fraud",
"notes": "Customer denied the transaction. Card blocked and dispute initiated (simulated)."
```

---

**5️⃣ End-of-Call Summary**

Agent should summarise:

* The action taken
* What the customer confirmed
* Reassurance that the bank will follow up

---

💾 **Data Persistence**

Updated fraud cases are written back to:

```
shared-data/day6_fraud_cases.json
```

All updates include:

* New `status`
* `notes`
* Timestamp (optional)

---

🧠 **Backend Changes**

Changes inside:

```
backend/src/agent.py
```

Added:

✅ Fraud case loader
➡️ `load_fraud_case()`
➡️ `save_fraud_case()`

✅ Fraud persona system prompt
➡️ Professional banking tone

✅ State variables
➡️ username
➡️ isVerified
➡️ fraudCase

✅ Branching logic
➡️ Verified vs Not Verified
➡️ Safe vs Fraudulent

---

📡 Voice Pipeline

User 🎤 → **Deepgram STT** → **Gemini reasoning** → **Murf Falcon TTS** → 🔊
Silero VAD handles turn-taking.

All fully real-time.

---

🔧 Suggested Implementation Steps

1️⃣ Create fraud_cases.json
2️⃣ Add loader + save helpers
3️⃣ Add fraud persona prompt
4️⃣ Add verification logic
5️⃣ Describe suspicious transaction
6️⃣ Ask "Was this you?"
7️⃣ Update case in database
8️⃣ Test safe-path
9️⃣ Test fraud-path

---

🧪 **How to Test**

Test Scenario (Safe)

User:

> “My name is John.”
> “Blue.” (correct answer)
> “Yes, that was me.”

Agent should:
✔ Mark case safe
✔ Summarize
✔ Save JSON

Test Scenario (Fraudulent)

User:

> “No, I didn’t make that transaction.”

Agent should:
✔ Mark case fraudulent
✔ Give next-step guidance
✔ Save JSON

Test Verification Failure

User:

> “Green.” (wrong answer)

Agent should:
✔ End call
✔ Set status to `verification_failed`

---

🚀 **Day 6 of #10DaysofAIVoiceAgents — I Built a Fraud Alert Agent!**

🎯 My agent can now:
✔ Load fraud cases from a database
✔ Verify customer identity safely
✔ Describe suspicious transactions
✔ Ask for confirmation
✔ Mark them safe or fraudulent
✔ Persist updated case data

---

#MurfAI #VoiceAI #LiveKit #Gemini #AIAgents
#FraudDetection #BankingAI #BuildInPublic #TTS #STT #GenAI
