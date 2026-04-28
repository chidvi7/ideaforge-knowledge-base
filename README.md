# IdeaForge Knowledge Base

This repository contains the curated knowledge base used by **IdeaForge** — an AI-powered business idea validation tool built by Chidvilas Mandavilli.

## What is this?

IdeaForge uses a **Retrieval-Augmented Generation (RAG)** pipeline to ground its business analysis in real frameworks, market data, and research — not just the AI model's pretrained knowledge.

When a user submits a business idea, IdeaForge:
1. Fetches these documents live from this repository
2. Chunks and scores each document for relevance to the user's query
3. Retrieves the most relevant passages
4. Injects them as grounded context into the AI prompt
5. Cites which document each insight came from

This ensures every analysis is traceable, grounded, and based on real frameworks — not hallucinated general knowledge.

---

## Document Index

| # | File | Category | Description |
|---|------|----------|-------------|
| 01 | `01-yc-startup-evaluation-framework.txt` | Framework | Y Combinator's criteria for evaluating startups |
| 02 | `02-india-startup-ecosystem-2024.txt` | Market Data | India startup landscape, funding trends, and sector insights |
| 03 | `03-startup-failure-reasons-cb-insights.txt` | Research | Top reasons startups fail — CB Insights analysis |
| 04 | `04-market-sizing-methodology.txt` | Framework | TAM, SAM, SOM calculation methodology |
| 05 | `05-lean-startup-validation-checklist.txt` | Framework | Step-by-step lean validation before building |
| 06 | `06-india-consumer-behavior-report.txt` | Market Data | Indian consumer spending patterns and digital behavior |
| 07 | `07-b2b-vs-b2c-go-to-market.txt` | Framework | GTM strategy differences for B2B vs B2C |
| 08 | `08-unit-economics-fundamentals.txt` | Framework | CAC, LTV, payback period benchmarks and calculations |
| 09 | `09-competitive-moat-frameworks.txt` | Framework | Types of moats and how to build defensibility |
| 10 | `10-fundraising-readiness-checklist.txt` | Framework | What investors look for before writing a check |
| 11 | `11-product-market-fit-indicators.txt` | Framework | How to measure and identify PMF |
| 12 | `12-india-regulatory-environment.txt` | Market Data | Key regulations affecting Indian startups by sector |
| 13 | `13-pricing-strategy-frameworks.txt` | Framework | Pricing models, psychology, and strategy |
| 14 | `14-team-composition-early-stage.txt` | Framework | Ideal founding team structure and hiring sequence |
| 15 | `15-technology-stack-decision-framework.txt` | Framework | How to choose the right tech stack for your startup |

---

## How RAG Works in IdeaForge

```
User Input (idea description)
        ↓
Dynamic AI Conversation (3-5 follow-up questions)
        ↓
Query Formation
        ↓
Document Fetch (live from this GitHub repo)
        ↓
Chunk Scoring (cosine similarity on keywords)
        ↓
Top Chunks Retrieved
        ↓
Injected into Claude Prompt as grounded context
        ↓
SWOT Analysis + Insights (cited with 📄 source tags)
        ↓
Post-analysis Chatbot (context-aware, RAG-enabled)
```

---

## Built By

**Chidvilas Mandavilli**  
SAP Consultant → AI Engineer  
[LinkedIn](https://www.linkedin.com/in/chidvilas-mandavilli-8444531b6/)

---

*Last updated: April 2026*
