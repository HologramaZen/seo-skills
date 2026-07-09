---
name: seo-flow
description: "FLOW framework integration: Find → Leverage → Optimize → Win + Local. 41 evidence-led AI prompts for SEO workflows. CC BY 4.0. Use when user says FLOW framework, content workflow, SEO process, or prompt library."
user-invocable: true
argument-hint: "[stage] [url|topic]"
license: CC BY 4.0
metadata:
  author: Florian Schmitz (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# FLOW Framework Integration (OpenClaw Adaptation)

## Overview

FLOW = **F**ind → **L**everage → **O**ptimize → **W**in (+ **L**ocal)

41 evidence-led prompts across 5 stages for systematic SEO content workflows.

## Stages

### 1. FIND — Discover Opportunities
- Keyword gap analysis prompts
- Competitor content audit prompts
- SERP feature opportunity prompts
- Topic cluster mapping prompts
- Local intent discovery prompts

### 2. LEVERAGE — Build Authority
- Linkable asset ideation prompts
- Digital PR angle prompts
- Partnership/outreach prompts
- Brand mention conversion prompts
- Review generation prompts

### 3. OPTIMIZE — Improve Existing
- E-E-A-T enhancement prompts
- Content refresh prompts
- Technical fix prioritization prompts
- Schema implementation prompts
- Internal linking optimization prompts

### 4. WIN — Convert & Close
- BOFU content prompts (comparison, alternative, pricing)
- CRO-focused content prompts
- Case study extraction prompts
- Sales enablement content prompts
- Local landing page prompts

### 5. LOCAL — Geographic Dominance
- GBP optimization prompts
- Location page content prompts
- Citation building prompts
- Review response prompts
- Geo-grid rank tracking prompts

## Usage

### `/seo flow find <topic>`
Run FIND stage prompts for topic/keyword

### `/seo flow leverage <url|topic>`
Run LEVERAGE stage prompts

### `/seo flow optimize <url>`
Run OPTIMIZE stage prompts for existing page

### `/seo flow win <url|topic>`
Run WIN stage prompts for conversion content

### `/seo flow local <url>`
Run LOCAL stage prompts for local SEO

### `/seo flow all <url|topic>`
Run full FLOW cycle

## Output

Each prompt returns:
- Structured output (markdown/JSON)
- Evidence source cited
- Falsifiability check
- Next action recommendation

## Reference

Full prompt library: `assets/flow-prompts.md` (41 prompts with examples)

## OpenClaw Adaptation Notes

- Prompts executed via LLM with context
- Results saved to workspace
- Integrated with audit workflow
- CC BY 4.0 — freely adaptable