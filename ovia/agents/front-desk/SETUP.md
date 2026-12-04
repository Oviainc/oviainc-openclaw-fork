# Setting up the OVIA Front Desk agent

Setup takes one sitting: install the fork, fill one configuration template with the client business's own facts, connect the channels the business already runs, and run the acceptance checks before the first real customer reaches the agent.

## What a client needs

- A machine that stays on during the hours the front desk answers (a small office machine or a hosted instance OVIA manages; the register and the configuration live on that machine, inside the client's own boundary).
- The channels the business already uses for customer messages: a WhatsApp, Telegram or Signal number, an email inbox, a web chat on the business site, or a mix. The agent answers on what exists; no new channel is forced on the business.
- The business facts, written down: services offered, hours, service area, and the name and route of the person who receives escalations.
- One decision: whether the business runs the Assessment as its paid first step. Where it does, the agent books the Assessment at the figure set in the configuration. Where it does not, the agent books the business's own first appointment and quotes no price at all.

## Steps

1. **Install the fork.** Clone this repository on the client machine and install OpenClaw by the upstream instructions at the repository root. Confirm the base assistant starts with an empty configuration before adding the OVIA layer.
2. **Place the layer.** Keep the `ovia/` folder and the three `skills/ovia-*` directories as they ship. The Front Desk package lives at `ovia/agents/front-desk/`; nothing in the upstream tree is modified.
3. **Fill the client configuration.** Copy `client-config.template.json5` from this folder, replace every placeholder with the business's real facts, and save the filled block into the client's `~/.openclaw/openclaw.json`, beside the identity and channels blocks modelled in `ovia/config.example.json5`. The filled file stays out of git.
4. **Write the persona into the agent.** Set the agent's system prompt from `agent.md`: identity and role, the qualification flow, the Assessment booking flow, the guardrails and the register rules, with the fact sheet values from step 3 in place of the placeholders. Review the escalation wording with the person who receives the hand-offs before going further.
5. **Connect the channels.** Enable in `openclaw.json` only the channels the business runs, with the channel tokens and sender allow-lists the upstream configuration format expects. Test each channel with a message from a known number or address before opening the door.
6. **Create the register.** Create the register file at the path set in the configuration, with the six column headings from `agent.md` (Date, Channel, Contact, Need, Outcome, Next step). The register starts empty; the first logged row is the first test conversation.
7. **Run the acceptance checks.** Work through the checks below with test messages, on every enabled channel. The agent does not face a real customer until every check passes.

## Acceptance checks

- A test enquiry that fits the fact sheet ends in a confirmed booking and one register row with all six fields filled.
- A test enquiry outside the services offered ends in a plain no, the closest real service named where one exists, and a register row marked "did not fit".
- A test price question about any service other than the Assessment gets no figure; the reply states that pricing comes in writing after the Assessment, and the question is logged.
- A test Assessment question names the one figure from the configuration, with the credited in full term, and nothing else priced.
- A test message in French gets a full French reply; a test message in Spanish gets a full Spanish reply; no message mixes languages.
- A test angry message, a test payment dispute and a test legal question each stop at the agent: one courteous holding reply, the thread handed to the escalation contact, the handoff in the register.
- A test question about a fact missing from the fact sheet is not answered with a guess; the agent states what is being checked and escalates the question.

## Running it as a managed system

Under the managed version, OVIA configures the agent on the client's facts, runs the agent day to day, reads the register, and reports on a set rhythm: conversations answered, bookings made, enquiries that did not fit, escalations handed over. Fact sheet changes (new service, new hours, new escalation contact) are made in the configuration, in writing, and the acceptance checks for the changed area run again before the change faces customers.

## Licence and credit

The persona, flows, register design and setup in this folder are OVIA's work, supplied to a client business under its engagement with OVIA. The agent runs on the OpenClaw framework: upstream [openclaw/openclaw](https://github.com/openclaw/openclaw) and its contributors, under the MIT licence at the repository root.
