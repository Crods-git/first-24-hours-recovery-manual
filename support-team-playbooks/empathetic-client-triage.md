
# 🤝 Empathetic Client & End-User Incident Triage
**Audience:** Customer Support, Trust & Safety, and Tier-1/Tier-2 Security Operations  
**Core Principle:** *A compromised user is part of your extended security footprint—not an inconvenience to close out of a queue.*

---

## Why "Just Factory Reset It" Fails Everyone
When a user reports suspicious activity on a personal device or account connected to our services, defaulting to *"wipe your device"* or *"that's outside our scope"* creates three problems:
1. **It alienates people in crisis:** Victims of account takeovers are often stressed and overwhelmed. Dismissive scripts erode brand trust immediately.
2. **It destroys early threat intelligence:** Before wiping a device or closing a ticket, basic artifact collection (phishing headers, suspicious OAuth app names, unauthorized login IPs) can reveal patterns targeting other customers.
3. **It leaves the ecosystem exposed:** If a customer's session tokens or email remain compromised, attackers can use that trusted relationship to pivot toward your platform or other users.

---

## The 4-Step Empathetic Triage Framework

### 1. Acknowledge & De-Escalate (Empathy First)
Never imply the user was careless or at fault. Even experienced professionals get targeted by sophisticated social engineering.
* **Avoid saying:** *"You must have clicked a bad link"* or *"We don't support personal devices, just reinstall your OS."*
* **Say instead:** *"I understand how stressful this is. Let's take this step-by-step together to secure your account first, and then we'll look at what happened."*

### 2. Stabilize the Account Footprint (Containment)
Before discussing device resets, lock down the user's connection to your service:
* **Revoke active sessions & API tokens** on the backend immediately.
* **Verify recovery channels:** Confirm that the email address and phone number on file were not silently altered by an attacker.
* **Guide MFA hardening:** Walk them through replacing SMS 2FA with an authenticator app or hardware security key.

### 3. Capture High-Value Indicators (Before Cleanup)
Ask the user for specific, low-friction evidence that helps your detection engineering team spot broader campaigns:
* **Suspicious emails or messages:** Request the full email headers or exact sender domains if a lure was involved.
* **Timeline of anomalies:** Ask when they first noticed unexpected password resets, unfamiliar login alerts, or strange account changes.
* **Connected integrations:** Note any unfamiliar third-party apps or browser extensions they recently authorized.

### 4. Provide a Clear Path Forward (Empowerment)
If a local device compromise is suspected, give the user a clear, plain-language checklist rather than leaving them to guess:
* Point them to the **First 24 Hours Recovery Manual** so they know the exact order of operations (clean device -> primary email -> financial accounts -> local device remediation).
* Explain *why* each step matters in simple terms so they feel back in control.

---

## Key Takeaway for Security Leaders
Every external user report is a potential window into how attackers are targeting your ecosystem. **Empathy + Structured Triage = Better Customer Retention and Stronger Threat Intelligence.**
