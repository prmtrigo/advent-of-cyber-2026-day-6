# Day 06 — Large Language Models (LLMs) in Offensive & Defensive Security

## 📌 Overview & Scenario
Analyzing how attackers generated hundreds of hyper-personalized phishing lures at scale against Wareville residents, McSkidy investigated the mechanics behind Large Language Models (LLMs). Stepping into the SOC workflow, the objective of this challenge is to understand transformer-based next-token prediction, recognize AI hallucinations, and leverage SOC AI assistants (**ELF** and **AIDE**) to triage phishing emails and conduct multi-stage defensive security research for Wareville Harbour.

## 🛠️ Tools & Concepts Used
* **Tools:** ELF (Everyday Language Friend), AIDE (AI Investigation and Detection Engine)
* **Concepts:** Large Language Models (LLMs), Transformer Architecture, Next-Token Prediction, AI Hallucinations, AI-Assisted Phishing Triage, Typosquatting Detection, Multi-Stage Security Prompting

---

## 🔍 Investigation & Walkthrough

### Step 1: Understanding LLM Mechanics with ELF
Explored how modern transformer-based models process input context simultaneously and generate output via **next-token prediction**—iteratively selecting the most probable next token (`one token at a time`) without genuine comprehension. Also identified **hallucination** as the failure mode where an LLM generates confident, plausible-sounding output that is factually incorrect.

### Step 2: AI-Assisted Phishing Analysis with AIDE
Primed **AIDE** to act as a phishing triage assistant and submitted the Wareville holiday lure (`From: townhall@warevile.thm` to `sarah@wareville.thm`):
* **Sender Spoofing / Typosquatting:** Identified the missing `l` in `@warevile.thm` (impersonating `@wareville.thm`), a classic **typosquatting** technique used to mimic trusted internal domains.
* **Malicious Call-to-Action URL:** Flagged the unverified external link `https://tbfc-holiday-2026.thm/confirm` embedded in the urgency-driven offer.

### Step 3: Multi-Stage Defensive Research for Wareville Harbour
Used structured, iterative prompting with **AIDE** rather than relying on a single broad query:
1. Queried the operational overview of **Wareville Harbour** to establish baseline context.
2. Identified critical harbour services requiring priority protection.
3. Investigated attacker exploitation paths and drilled down into securing the **lighthouse sensor**, uncovering the defensive flag: `THM{lighthouse_secured!}`.

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| What does an LLM predict at each step to generate its output? | `next token` |
| What do we call it when an LLM produces something that sounds correct but is actually wrong? | `hallucination` |
| Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it? | `one token at a time` |
| What suspicious URL did AIDE highlight in the email? | `https://tbfc-holiday-2026.thm/confirm` |
| What attack has been used to make the sender look trusted? | `Typosquatting` |
| What flag did you get after learning how to secure the lighthouse sensor? | `THM{lighthouse_secured!}` |