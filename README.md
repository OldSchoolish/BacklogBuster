# BacklogBuster
AI-assisted ingestion and classification pipeline for security and IT reference material.
Turns bookmark backlogs into a structured, searchable knowledge base.

## What It Is

Backlog Buster is a local, privacy-first pipeline that processes
security and IT bookmarks — fetching content, classifying it
against a predefined tag taxonomy, summarizing it for quick
recall, and writing everything to a structured SQLite database
shared across companion tools (Learning Companion, Security
Assistant).

## Problem It Solves

Security professionals accumulate enormous reference backlogs —
bookmarks, articles, cheat sheets, writeups — that never get
organized or revisited. Backlog Buster processes that backlog
automatically so nothing gets lost and everything becomes
searchable and queryable by purpose-built tools.

## Architecture

### Pipeline (Phase 1 — Bookmarks)

```
parse export → extract title + URL
→ fetch page content (fallback to title-only if fetch fails)
→ AI call 1: classify (tags + priorities + deep_learn + reasoning)
→ AI call 2: summarize (2-3 sentences, what it is + why relevant)
→ write to knowledge_base table
→ if new tag suggested → write to pending_tags table for review
```

### Database

Single SQLite database shared across Backlog Buster,
Learning Companion, and Security Assistant. Two tables:

- `knowledge_base` — all processed items with tags,
  summary, metadata, and status
- `pending_tags` — AI-suggested tags awaiting human review

Schema decisions:
- One core table with `source_type` field + flexible JSON
  `metadata` rather than separate tables per type
- Tags stored as JSON array with per-tag priority weighting
- `deep_learn` stored as a field for simple querying,
  set by classifier at ingest time

```sql
CREATE TABLE knowledge_base (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    title       TEXT NOT NULL,
    summary     TEXT,
    source_type TEXT NOT NULL, -- bookmark, article, book, course, lab, screenshot
    source      TEXT,          -- origin: twitter, rss, colleague, htb, etc.
    status      TEXT DEFAULT 'unread', -- unread, in-progress, archived
    tags        TEXT NOT NULL, -- JSON: [{"tag": "appsec", "priority": "high"}, ...]
    metadata    TEXT,          -- JSON: source-type-specific fields
    deep_learn  INTEGER DEFAULT 0, -- 0 = no, 1 = yes (set by Basher at ingest)
    date_added  TEXT DEFAULT (date('now'))
);

CREATE TABLE pending_tags (
    id             INTEGER PRIMARY KEY AUTOINCREMENT,
    suggested_tag  TEXT NOT NULL,
    reason         TEXT,
    suggested_for  INTEGER REFERENCES knowledge_base(id),
    date_suggested TEXT DEFAULT (date('now')),
    status         TEXT DEFAULT 'pending' -- pending, approved, rejected
);
```

### Tag Taxonomy

~70 predefined flat tags across 8 categories:

| Category | Example Tags |
|---|---|
| Web App / API Attack Techniques | xss, sqli, ssrf, xxe, csrf, idor, bola, ssti, request-smuggling, deserialization, dom-based, injection, business-logic, auth-bypass, mass-assignment, broken-function-auth |
| Web App Broader Concepts | web-app, appsec, api-security, owasp, burpsuite, recon, enumeration, privesc, access-control, session-management, oauth, jwt, cors, csp, websockets, secure-headers |
| Advanced / White Box | code-review, whitebox, exploit-dev, source-analysis, ldap-injection, xpath-injection |
| Cloud / AWS | aws, iam, cloud-security, data-protection, encryption, guardrails, incident-response, detection, logging, governance, kms, guardduty, devsecops |
| AI / ML Security | ai-security, llm, prompt-injection, bedrock-security, genai |
| Secure Development | secure-coding, sast, dast, dependency-management, threat-modeling, patch-management |
| Languages | python, php, javascript, java, csharp, sql, golang, rust |
| Meta / Reference | cheatsheet, tool, writeup, reference, cert-prep, lab, ctf, report-writing |

Rules:
- Flat hierarchy, no nesting
- 3-5 tags for bookmarks/articles, 8-12 for books/courses/labs
- Predefined list only — AI flags suggested new tags for
  human review rather than applying silently
- Priority per tag (high/medium/low), not per item

### AI Prompt Design

Two separate AI calls per item for cleaner separation and
easier debugging:

1. **Classify** — returns structured JSON: tags with priorities,
   deep_learn flag, reasoning field, pending_tags array if applicable
2. **Summarize** — returns structured JSON: 2-3 sentence summary
   covering what the content is, what it covers, and why it
   matters to a security professional

Prompts are model-agnostic — designed to work with any open-source
reasoning-capable model running locally. Backend is swappable
without changing pipeline logic.

## Phase 1 (Current): Bookmark Processing

- Input: Chrome/Firefox bookmark export (HTML or JSON)
- Processes one bookmark at a time (loop-ready for batch later)
- Always attempts page fetch, falls back to title-only gracefully

## Phase 2 (Planned): Screenshot & Image Processing

- OCR for text-heavy screenshots
- Vision model for diagrams and non-text content
- Same pipeline, same database, same tag taxonomy

## Tech Stack

- Python
- SQLite
- Open-source reasoning model (local inference, no cloud dependencies)
- BeautifulSoup / requests (page fetching and parsing)

## Scope

Intentionally limited to security and IT reference material.
Personal or non-professional bookmarks are out of scope to keep
the knowledge base signal-clean for its consumer tools
(Learning Companion, Security Assistant).

## Why I Built This

As an Application Security Analyst, I accumulate reference material
faster than I can organize or revisit it. Existing bookmark managers
don't understand security context, and manual tagging doesn't scale
across hundreds of saved links, articles, and cheat sheets.

Backlog Buster solves this by automating the intake layer —
classification, summarization, and structured storage — so that
purpose-built tools downstream (a learning companion, a security
assistant) can query a clean, well-tagged knowledge base instead
of a pile of unsorted links.

This project also reflects a deliberate architectural decision:
a shared local SQLite knowledge base consumed by multiple
purpose-built tools, each with a clear job description, rather
than one monolithic app trying to do everything. Built entirely
on open-source, self-hosted tooling with no cloud dependencies
and no third-party data exposure.
