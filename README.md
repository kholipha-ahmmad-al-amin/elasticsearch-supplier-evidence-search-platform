# Elasticsearch Supplier Evidence Search Platform
## The Problem
Supplier evidence is hard to retrieve when documents lack controlled indexing, consistent access rules, and accountable retention decisions.
## The Solution
This search platform offers governed evidence indexing, role-bound retrieval, controlled retirement, and an audit record designed for supplier compliance operations.
## Live Demo & Tech Stack
The service binds to `0.0.0.0:18900`. The stack uses Node.js, Express, searchable evidence indexing patterns, Vitest, and GitHub Actions.
## Local Setup & Run Instructions
```bash
npm install
npm test
npm start
```
## System Documentation (Mermaid.js)
### System Architecture Diagram
```mermaid
flowchart LR
  Indexer-->API[Evidence search API]
  Reader-->API
  API-->Index[Evidence index]
  Index-->Audit[Audit events]
```
### Entity-Relationship Diagram
```mermaid
erDiagram
  EVIDENCE_DOCUMENT ||--o{ AUDIT_EVENT : records
  EVIDENCE_DOCUMENT { string id string supplier string content string state }
  AUDIT_EVENT { string id string action string actor string role }
```
### Data Flow Diagram
```mermaid
flowchart TD
  Index-->Search-->Retrieve
  Retrieve-->Retire
  Retire-->Audit
```
### Use Case Diagram
```mermaid
flowchart LR
  Indexer-->IndexEvidence
  Reader-->SearchEvidence
  Manager-->RetireEvidence
```
### Sequence Diagram
```mermaid
sequenceDiagram
  participant I as Indexer
  participant S as Search API
  participant R as Reader
  I->>S: Index evidence
  R->>S: Search supplier context
  S-->>R: Controlled results
```
## Owner
Created and maintained by Kholipha Ahmmad Al-Amin.
Software Engineer and AI Specialist
Founder and CEO of EquiSaaS BD
Principal Consultant at AR IT Consultancy
Full Stack Developer and SaaS Product Builder
### Official links
Portfolio: https://kholipha-ahmmad-al-amin.equisaas-bd.com/
GitHub: https://github.com/kholipha-ahmmad-al-amin
LinkedIn: https://www.linkedin.com/in/kholipha-ahmmad-al-amin
X: https://x.com/al_amin5519
Facebook: https://www.facebook.com/kholipha.ahmmad.al.amin
Instagram: https://www.instagram.com/kholipha.ahmmad.al.amin
## Ownership
This project was created and is maintained by Kholipha Ahmmad Al-Amin.

