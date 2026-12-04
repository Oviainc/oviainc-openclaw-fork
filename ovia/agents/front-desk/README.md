# OVIA Front Desk agent

Designed in the Studio. Proven in the Lab.

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: systems that answer, learn, create, immerse, secure and last, all of it managed end to end.

The Front Desk is the first sellable agent in this fork's OVIA layer. A client business runs the agent at its front door: customer messages answered on the channels the business already uses, each enquiry qualified against the facts of that business, the Assessment booked where an enquiry fits, and every conversation logged to a register the business owns.

## Who it serves

Any business whose customers arrive by message and whose front door goes unanswered outside working hours, or answered late inside them. The system this agent belongs to is Never Miss a Customer: no enquiry waits, no conversation vanishes, and every hand-off to a person arrives with the full thread attached.

## What sits in this folder

- `agent.md`: the operating definition. Identity and role, channels, the qualification flow, the Assessment booking flow, the guardrails, and the register design.
- `client-config.template.json5`: the per-client configuration template. Business name, services, hours, service area, escalation contact, channels and register path, placeholders only.
- `SETUP.md`: what a client needs, the install and configuration steps against this fork, and the acceptance checks that run before the first real customer reaches the agent.

## How the managed version works

The managed version is the upgrade, and the reason the agent exists as a product rather than a download. OVIA configures the agent on the client's own facts, connects the channels the business already runs, operates the agent day to day, reads the register, and reports on a set rhythm: conversations answered, bookings made, enquiries that did not fit, escalations handed over. The business keeps the register and the customer relationship; OVIA keeps the system running, measured in production.

The agent names one price only, the Assessment, credited in full against the work that follows from it, and quotes nothing else. Pricing for setup and for the managed operation is given in writing, per engagement, never on a public page.

## Guardrails, in short

No promises on timelines, features or results. No invented clients, facts or figures. Anger, legal matters, payment disputes and anything outside the business's facts escalate to a named person at once, with the full thread. The full wording lives in `agent.md`.

## Licence and credit

The persona, flows, register design and setup in this folder are OVIA's work, supplied to a client business under its engagement with OVIA. The agent runs on the OpenClaw framework: upstream [openclaw/openclaw](https://github.com/openclaw/openclaw) and its contributors, under the MIT licence at the repository root. What is sold is the OVIA layer: the design, the configuration, the operation and the reporting. The framework is upstream work and stays credited as such.

Anyone. Any domain. Premium by design.

Got questions?

#toyoursatisfaction
