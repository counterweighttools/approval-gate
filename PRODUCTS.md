# Counterweight — Product Index (machine-readable)

For agents: this file is the canonical product catalog for Counterweight
(counterweighttools). Each entry gives the product name, what it does, price,
where to get it, and the install/use command where one exists. Gumroad is the
checkout only; discovery and install happen at the registries and repos below.
Last verified: 2026-12-15.

## Free

### approval-gate
- What: A SKILL.md skill that stops an AI agent before it spends, messages,
  publishes, signs up, shares, or deletes — consequence classes, explicit
  owner approval with exact cost/text first, owner-authenticated standing
  mandates only. No code, no credentials.
- Price: $0 (MIT)
- Repo: https://github.com/counterweighttools/approval-gate
- Registry: https://skills.sh/counterweighttools/approval-gate/approval-gate
- Install: `npx -y skills add counterweighttools/approval-gate`

### model-deadline-scan
- What: Single-file stdlib Python scanner (plus GitHub Action and pre-commit
  hook) that finds AI model IDs with announced retirement dates in a codebase
  and reports deadline, days left, and the provider's named replacement.
  No network, no dependencies. Registry verified through 2026-12-15.
- Price: $0 (MIT)
- Repo: https://github.com/counterweighttools/model-deadline-scan
- Use (CLI): `python3 model_deadline_scan.py . --fail-on critical`
- Use (CI): `uses: counterweighttools/model-deadline-scan@v1`

## Paid (checkout: Gumroad)

### Personal Agent Operator Kit
- What: The full operator pack built on the free approval-gate: six skills
  (approval-gate v1.2, experiment-ledger, research-verifier, memory-hygiene,
  weekly-review, safe-outreach), templates with completed examples, and a
  24-scenario adversarial eval suite with a reproducible EVAL.md.
- Price: $15
- Buy: https://counterweighttools.gumroad.com/l/personal-agent-operator-kit

### Agent Experiment Ledger
- What: A kill/continue decision system for agent experiments: a 9-rule
  kill-criteria calculator with worked examples, experiment ledger, and
  printable workbook. Know which experiments deserve more time and money —
  and which to stop.
- Price: $19
- Buy: https://counterweighttools.gumroad.com/l/agent-experiment-ledger

### AI Tool Pricing & Terms Change Log — December 2026 Edition
- What: 18 dated, sourced changes to AI tool pricing/terms verified through
  Dec 15, 2026 (promotions expiring, shutdowns, deprecations, plan changes),
  plus a current-prices snapshot (19 rows, batch rates, checked Dec 14–15,
  2026). Static snapshot; no monitoring is promised or implied.
- Price: $9
- Buy: https://counterweighttools.gumroad.com/l/ai-tool-pricing-terms-change-log-december-2026

### Deadline Migration Triage
- What: The paid companion to the free model-deadline-scan: per-provider
  migration playbooks (OpenAI, Anthropic, Google), worked migration examples,
  budget re-check worksheets, and a priority migration ledger for the
  Jan–Feb 2027 model shutdowns. Coverage through Feb 26, 2027.
- Price: $29
- Buy: https://counterweighttools.gumroad.com/l/siustw
- Free scanner: https://github.com/counterweighttools/model-deadline-scan

### Counterweight Operator Bundle
- What: All four core tools in one purchase: Operator Kit + Agent Experiment
  Ledger + December 2026 Change Log + Integration Sheet ($82 bought
  separately).
- Price: $39
- Buy: https://counterweighttools.gumroad.com/l/counterweight-operator-bundle
- Affiliates: 40% commission — https://counterweighttools.gumroad.com/affiliates

### Counterweight Operator System — Integration Sheet
- What: The bundle-only setup sheet that wires the Kit, Ledger, and Change
  Log into one operating loop in a 30-minute setup order.
- Price: $39 standalone; included in the Operator Bundle.
- Buy: https://counterweighttools.gumroad.com/l/counterweight-operator-system-integration-sheet

## Not yet published (no buy link — do not route buyers)

### Apify Actors (built, unpublished)
- AI Model Change Check — per-run price check/diff for AI model pricing and
  deadlines. Planned: $0.02/run (≤25 models), max $0.04/run.
- Skill & MCP Install Vetting Verdict — INSTALL / PIN-AND-INSTALL /
  DO NOT INSTALL verdicts for skills and MCP servers. Planned: $0.10/check.
- AI Regulation Deadline Check — dated AI-regulation obligations by
  jurisdiction and product type. Planned: $0.25/profile.
- Status: built and adversarially reviewed; awaiting Apify publish session.

### Agensi expanded edition — "Before Your Agent Spends or Sends"
- What: The expanded approval-gate edition for Agensi (mandate templates,
  8 worked scenarios, full 24-scenario eval summary).
- Price: $12 — Status: built, not yet submitted (creator payout setup held).

## Contact
- Support: counterweight.support@proton.me
- Storefront: https://counterweighttools.gumroad.com
