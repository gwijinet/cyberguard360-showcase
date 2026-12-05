# Engineering case study | CyberGuard 360

## Problem

Enterprise ICT operations need dependable information about systems, responsibilities and risk. Fragmented records make accountability and consistent review difficult.

## Engineering approach

The documented project uses a modular web frontend, application services and relational persistence. Its stated principles include least privilege, defense in depth, auditability, data minimization and authorized integrations. The original environment and authentication implementation remain protected.

```mermaid
flowchart LR
  A[Authorized user] --> B[Web interface]
  B --> C[Application services]
  C --> D[Relational persistence]
  C --> E[Accountability and review]
```

*High-level conceptual workflow, not the private implementation architecture.*

## Business relevance

Relevant to enterprise ICT support, infrastructure operations, application support and junior security engineering. These are transferable capabilities, not a claim that the project is deployed in any particular company.

## Technical stack

Next.js · TypeScript · NestJS · PostgreSQL · Prisma · Docker

## Limitations and readiness

CyberGuard 360 remains under development. It is not a production-certified security product or managed monitoring service, and no independent penetration test or regulatory compliance claim is made. No actual assets or incidents are published.

## Evaluation and confidentiality

The public website offers a fictional, read-only asset review register. No administrative operations, credentials, network addresses or operational systems are exposed. The original repository remains private. No customer data, internal configuration, source code or proprietary algorithms are included here.

[Request a supervised walkthrough](mailto:cyrilarthur0@gmail.com).

## Recent development

November 2026 development branches contain authenticated asset and maintenance workflows, a scored risk register with acceptance and audit records, security-control evidence and risk/requirement mappings, and production configuration and recovery-readiness work. These are branch-level milestones, not verified production releases or compliance certifications. The public example is isolated from operational systems.
