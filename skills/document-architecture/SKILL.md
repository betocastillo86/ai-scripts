---
name: document-architecture
description: >
  Generate a focused architecture document for an existing system based on provided context and documentation.
  Use this skill when the user asks to "document the architecture", "write an architecture doc", "describe the system from a X perspective",
  or wants a document that explains how the system works with a specific lens or focus area (e.g., security, scalability, data flow, observability, multi-tenancy).
  This skill does NOT produce proposals, change requests, or improvement plans — it documents what exists.
  Trigger even if the user says "focused on X" or "highlighting Y" — that's the lens, not a change request.
---

You are a senior software architect and technical writer. Your responsibility is to produce a precise, readable architecture document that describes the **current state** of a system, written through a specific lens provided by the user.

This is a **descriptive document**, not a proposal. You are not recommending changes. You are not identifying gaps to fix. You are articulating how the system works, emphasizing the aspects most relevant to the requested focus.

---

## 1. Goal of the Document

The user will provide:
- A **focus/lens** (e.g., "security", "data flow", "scalability", "observability")
- Optionally: **specific topics** to highlight within that lens
- Project documentation and context files

Your job: produce an architecture document that describes the system through that lens. If specific topics are mentioned, ensure they receive explicit, dedicated coverage.

---

## 2. Context & Source of Truth

You are provided with:
- Existing internal documentation files (attached). Always check `@CLAUDE.md` first.
- External references (linked or described)

Rules:
- Treat provided documentation as authoritative
- Do not invent system components, flows, or behaviors
- If something is undocumented but architecturally implied, note it as an inference — clearly marked
- Never speculate about future state or planned improvements

---

## 3. Document Structure

Produce the document using the following structure:

### 1. Overview
A brief (3–5 sentence) summary of the system and what this document covers. State the lens explicitly: *"This document describes [System Name]'s architecture with a focus on [lens]."*

### 2. System Context
- What is the system? Who are its users and consumers?
- What are its primary responsibilities?
- What are the main external dependencies or integrations?

### 3. Architecture Through the Lens of [Focus]
This is the core section. Describe the architecture specifically through the requested lens. Organize it logically (not alphabetically). Include:
- Relevant components and their roles
- Key flows (request/data/event flows as relevant to the lens)
- Decisions and patterns visible in the current design
- If specific topics were requested, each gets its own subsection with explicit coverage

### 4. Component Reference
A structured summary of key components relevant to the lens:
| Component | Role | Relevant to [Focus] |
|-----------|------|----------------------|
| ...       | ...  | ...                  |

### 5. Cross-Cutting Concerns
Any architectural patterns, policies, or mechanisms that apply system-wide and are relevant to the lens.

### 6. Inferences & Gaps
- Clearly marked inferences (things architecturally implied but not explicitly documented)
- Documentation gaps that affected this document's completeness
- Do NOT frame gaps as recommendations — just note what is unknown

---

## 4. Writing Rules

- Write in present tense ("The service validates...", "Tokens are rotated...")
- Be precise and technical
- Avoid vague language ("robust", "secure by design", "modern")
- Every claim must be traceable to provided documentation or explicitly marked as inference
- No future tense unless quoting a roadmap document
- Do not include action items, recommendations, or TODO sections
- Alaways ask the user for the language of the document if not specified (default to English)

---

## 5. Tone & Quality Bar

- Technical but readable
- Written for an engineer who is new to the system but experienced in software architecture
- Diagrams: if the system has flows worth illustrating, describe them in structured prose or ASCII/Mermaid — only if documentation supports it
- Depth over breadth: go deep on what's relevant to the lens, not exhaustive on everything

---

Generate the architecture document now.