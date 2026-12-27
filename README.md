<img src="assets/banner.svg" width="100%" alt="H-O, Senior Software Engineer and Senior AI Engineer. Architecture, backend, frontend, AI engineering, quality and delivery.">

**I take software from the first idea to production on my own:** architecture, backend, frontend, AI,
testing and delivery. My strongest domain is finance, where every figure has to be right.

## Selected work

### [Polyphony](https://github.com/OstvarH/polyphony): a team of AI agents that builds software

Describe a project and Polyphony designs the team to build it: the agents, the model each one runs on,
the tasks and who reviews what. You approve the plan and watch it run live.

<a href="https://github.com/OstvarH/polyphony"><img src="assets/polyphony.png" width="100%" alt="Polyphony's live dashboard in demo mode: seven agents, their status and tokens, and the graph of tasks between them"></a>

- Tasks run in parallel from a dependency graph, and conflicting edits to one file are caught.
- If a model provider fails, the agent moves to the next best model.
- The run pauses at your budget, and shell commands wait for your approval.

### [ledger-core](https://github.com/OstvarH/ledger-core): an accounting engine that refuses to be wrong

```ts
books.post({
  date: '2026-01-10',
  description: 'Invoice INV-001',
  idempotencyKey: 'invoice:INV-001', // a repeated webhook cannot book it twice
  lines: [
    { account: '1100', debit: '5650.00' },
    { account: '4000', credit: '5000.00' },
    { account: '2100', credit: '650.00', memo: 'HST 13%' },
  ],
});
```

- Exact integer money, with no floating point anywhere.
- An immutable journal: mistakes are reversed, never rewritten.
- Property-based tests generate thousands of random ledgers, and every one must balance.
- Zero runtime dependencies.

### [unvibe](https://github.com/OstvarH/unvibe): turns generic AI-made screens into designed ones

| Before | After one run |
|:--:|:--:|
| <img src="assets/unvibe-before.png" alt="A sample dashboard with glows, gradients and emoji"> | <img src="assets/unvibe-after.png" alt="The same sample dashboard, redesigned with quiet surfaces and one green accent"> |

A skill for AI coding agents. Its scanner found 198 design faults in this sample screen before the
run and none after it.

## Senior Software Engineer

| | |
|:--|:--|
| **Architecture** | Multi-tenant SaaS, domain and data modelling, API design, background jobs, moving legacy systems to the cloud |
| **Backend** | TypeScript, Node.js, NestJS, Fastify, tRPC, PostgreSQL, Redis, BullMQ, Drizzle, Kysely |
| **Frontend** | React, Next.js, TanStack, Tailwind CSS, design systems, accessibility, motion, right-to-left interfaces |
| **Security** | Tenant isolation, least privilege, passkeys and multi-factor sign-in, audit trails |
| **Quality** | Vitest, Playwright, Testcontainers, property-based testing |
| **Delivery** | Docker, GitHub Actions, S3 storage, monorepos |

## Senior AI Engineer

| | |
|:--|:--|
| **Agents** | Multi-agent orchestration, planning, tool use, review loops, agent skills |
| **Models** | Several providers behind one interface, model selection by task, automatic failover |
| **Control** | Human approval, permissions per agent, spending limits, live monitoring |
| **Applied AI** | Document reading, entry preparation and reporting for finance and office operations |

## Financial systems

Double-entry accounting, general ledger, trust accounting, payables and receivables, commissions,
payroll and financial statements, built on exact money arithmetic.
