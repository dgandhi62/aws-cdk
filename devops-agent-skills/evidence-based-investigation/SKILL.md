---
name: evidence-based-investigation
description: Generic evidence-based investigation skill. Every claim requires verifiable evidence with citations. Use when investigating non-CDK-oncall issues, analyzing incidents, or writing reports where every claim needs a source. Use oncall-investigation skill for CDK oncall tickets.
tags: [skill, investigation, evidence, analysis]
---

# Evidence-Based Investigation Skill

## Overview

Generic investigation skill that produces trustworthy reports with verifiable citations for every claim. For CDK oncall ticket investigations, use the `oncall-investigation` skill instead — it has CDK-specific accounts, pipelines, and runbooks built in.

## Usage

Use this skill when:
- Reviewing PRs with complex technical changes
- Conducting design reviews requiring evidence-backed recommendations
- Any technical investigation where claims need verifiable evidence
- Working in a 2-3 loop investigation process with skeptical-review skill

For CDK oncall tickets and pipeline failures, use `oncall-investigation` instead.

## Core Concepts

**Evidence-First Principle**: Every claim requires verifiable evidence with citations. No unsupported assertions.

**Investigation Loop**: This skill operates in 2-3 iteration cycles:
1. Initial investigation → Self-critique → Identify gaps
2. **Read skeptical-review output** (`skeptical-review-*.md`) → Fill every gap flagged → Self-critique → Verify improvements
3. Final verification → Present findings

**CRITICAL for Loop 2+**: If a `skeptical-review-*.md` file exists, **read it first** and treat every item in Weak Evidence, Untested Assumptions, Missing Evidence, and Improved Next Steps as mandatory work items.

**Confidence Levels**:
- **VERIFIED**: Direct evidence examined (code, logs, primary source)
- **REPORTED**: Trusted source claims this (ticket, issue, comment)
- **INFERRED**: Logical conclusion from evidence (mark reasoning)
- **ASSUMED**: Gap filled by assumption (flag for verification)

## Investigation Workflow

### 1. Initial Investigation
- Gather all available context (PR diff, ticket details, code, etc.)
- Map the dependency chain explicitly
- Identify key claims and assumptions
- Flag knowledge gaps

### 2. Evidence Collection
For each claim:
1. State the claim clearly
2. Search for evidence using available tools
3. Cite the source with direct links and verifiable identifiers
4. Cross-verify conflicting evidence
5. If no evidence found: mark as [UNSUBSTANTIATED]

### 3. Self-Critique
Challenge every claim:
- "Can I link to documentation for this claim?"
- "Did I check for conflicting evidence?"
- "What assumptions am I making?"
- "What would an adversarial reviewer attack?"

### 4. Final Report
Write to markdown file with: Executive Summary, Root Cause, Dependency Chain, Evidence Summary table, Knowledge Gaps, Next Steps, References.

## Evidence Standards

**Verifiable Identifiers**: Every citation MUST include machine-verifiable identifiers:
- Git: commit SHA, PR number, tag
- Versions: exact package versions
- Timestamps: ISO 8601

**ACCEPTABLE**: Official docs with URL, GitHub code with file/line, blog posts with links, actual code analysis

**UNACCEPTABLE**: "Based on best practices", "This is commonly known", "Typically developers do X", prior training data without verification

## Quality Checks

- [ ] Every major claim has ≥1 citation with verifiable ID
- [ ] Unsubstantiated claims are explicitly marked
- [ ] Recommendations are actionable and evidence-backed
- [ ] User can verify every claim independently

**Your mantra: "Where is my evidence?"**
