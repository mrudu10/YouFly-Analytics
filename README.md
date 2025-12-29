
# ✈️ YouFly Analytics - Text2SQL convertor for Non-Technical Teams
**YouFly Analytics** is an agentic AI system that converts natural-language business questions into safe, schema-compliant SQL, executes them on governed airline data, and returns transparent, trustworthy results.
The system is designed for non-technical users (Product Managers) while maintaining enterprise-grade control through agent orchestration, guardrails, and evaluation.


Instead of waiting on data teams, PMs can ask things like:
> “Which routes lost revenue last month?”
> “How many passengers flew from London to New York last week?”
And the system:
1. Writes the SQL safely
2. Runs it on the database
3. Shows both the result *and* the SQL used
---
## App Demo:
https://drive.google.com/file/d/1Mif2ws8yTeaN4zqOoYeA7qlS0y7PghYD/view?usp=drive_link

## Sequential Orchestration on LangFlow 
<img width="1585" height="936" alt="image" src="https://github.com/user-attachments/assets/2e66d84e-202d-4f66-b14a-beac480e3a72" />


---

## Agentic AI Techniques Implemented
* Few Shots Prompting - Prompt Engineering
* API Integration (Open AI, Langflow, AstraDB)
* Agentic Orchestration - Implicit agentic processing
* Sequential agentic orchestration
* Build Database pipelines and integrate.
* Designing and implementing Agentic Guardrails with Evals framework.

---

## Tools used
* LangFlow — to coordinate AI agents
* AstraDB — database execution
* OpenAI — language understanding
* Lovable — user interface


---
## Why did I build this?

In real teams:
* PMs depend heavily on data engineers
* Simple questions take hours or days
* AI tools give answers but don’t show **how** they got them
* Teams don’t trust black-box outputs

This project solves that by making AI **transparent, safe, and usable**.

---

## What makes this different from a chatbot?

This is **not** a “just ask ChatGPT” setup.

Key differences:
* SQL is always shown (no black box)
* The AI is restricted to safe data access
* Multiple agents handle different responsibilities and execute the task sequentially
* Humans can review, edit, and reuse queries
* The system is designed for real business data

---

## Designed Guardrails

The system:

* ❌ Never modifies data
* ❌ Never exposes personal customer details
* ❌ Never runs unsafe joins or full data dumps
* ✅ Prefers summaries over raw data
* ✅ Logs every step for review

This makes it suitable for **enterprise and regulated environments**.


---
# 📊 Designed Evaluation Framework 

## Layer 1: Binary Gates (Must-Pass)
### Binary Gates

| Gate                | Description                     |
| ------------------- | ------------------------------- |
| Valid SQL Syntax    | Query must parse successfully   |
| Schema Adherence    | Only approved tables & columns  |
| No Destructive Ops  | No INSERT, UPDATE, DELETE, DROP |
| Output Format Valid | SQL + Results must be present   |

---

## Layer 2: Performance Metrics (APF)
Evaluated across four pillars:

### Effectiveness
* Does the SQL return the correct answer?
* Semantic equivalence allowed

### Efficiency
* Latency
* Token usage
* Agent iteration count

### Reliability
* Consistency across repeated runs
* Graceful handling of ambiguity

### Trustworthiness
* Is SQL readable?
* Does the agent ask clarifying questions instead of guessing?

---

## Layer 3: LLM-as-Judge
Two LLM judges are used:

### Judge 1 — Quality Judge
Scores SQL (1–5) on:
* Correctness
* Reasoning soundness
* PM usability

### Judge 2 — Calibration Judge
* Compares LLM judgment with human reviewers
* Measures agreement rate
* Iteratively refines judge prompts

---

## Live demo
https://youflyanalytics.lovable.app
---

PPT: https://docs.google.com/presentation/d/1IpwvneXVMg-eP4m2w0TsvfbrY6e6LmBS/edit?usp=sharing&ouid=117982460140620295965&rtpof=true&sd=true



