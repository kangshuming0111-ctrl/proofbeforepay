# Working on ProofBeforePay

Start with the [local setup](docs/LOCAL-DEVELOPMENT.md) and the [code map](.agents/skills/proofbeforepay-delivery/references/code-map.md). The [delivery guide](.agents/skills/proofbeforepay-delivery/SKILL.md) describes requirements, revisions, acceptance and settlement testing.

- Keep buyer and seller permissions separate. Bind acceptance and payment consent to the delivery version that the buyer reviewed.
- Label rule checks, recorded examples, live model results and simulated payments in the interface.
- For a workflow change, run a focused test that exercises the buyer or seller action and its saved result. Use the full test suite before release. Deploy through the existing Sites workflow when the change requires publication.
- Share relevant code and synthetic fixtures for review. Keep credentials, customer documents and private runtime data out of review exports.

## Review records

Codex assisted with implementation, tests and documentation. The local DeepSeek Harness supplied an additional review of selected changes. Review findings and their disposition are stored in [docs/collaboration](docs/collaboration/). For competition improvement cycles, apply the [comparison protocol](docs/CHAMPION-CYCLE-PROTOCOL.md) before selecting a change and after validation, and record the reference project, award, implementation and outstanding gaps in the [cycle template](docs/collaboration/CHAMPION-CYCLE-TEMPLATE.md).
