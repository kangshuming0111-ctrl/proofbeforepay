# ProofBeforePay

A restaurant orders a bilingual website with an AUD 18 dish. The developer delivers a menu that displays AUD 28. Both prices appear in the HTML, so searching for “18” misses the mistake. ProofBeforePay gives the buyer and seller a shared place to compare the agreed price with the delivered page, request a correction and record which version the buyer accepts.

**[Try the restaurant demo](https://briefpay-kang-lab.blueheron8.chatgpt.site/demo)**. The example runs checks in your browser without an account. You can inspect the original requirement, the visible price and the corrected delivery. The bilingual [hosted workbench](https://briefpay-kang-lab.blueheron8.chatgpt.site/) is open to browse. Saving projects and accessing private records require an authorized account.

## How it works

1. The buyer describes a website. DeepSeek can propose checks for details such as prices and contact information, with a quotation from the original request. The buyer edits and confirms the checklist.
2. The seller uploads a version of the website (HTML, CSS and local images). The buyer can inspect the rendered page, review findings against the source files and request changes against that version.
3. When the buyer accepts a revision, the app saves the delivery and evidence that informed that decision. The buyer separately approves a PayPal Sandbox payment against the accepted version, with distinct authorization and capture steps. The merchant receives virtual test funds.

The workspace uses TypeScript and React on Cloudflare Workers, with D1 for project state. The [acceptance code](lib/acceptance-evidence.ts) preserves the evidence available at the time of a decision, even if someone runs another check later.

## Three cases worth inspecting

| Question | What happened | Evidence |
| --- | --- | --- |
| What if the model sees only part of a file? | In a 19-case synthetic evaluation, the correct opening hours appeared beyond the input limit. DeepSeek recommended a change. A coverage check now returns “insufficient evidence” in that case. A targeted retest records the result. | [Baseline, failure and retest](docs/EVALUATION-2026-11-02.md#two-issues-found-and-their-follow-up) |
| Can a booking appear successful without being saved? | A controlled test service returned HTTP 201 when creating a booking. A separate request for the returned receipt got a 404. The corrected fixture passed all eight steps of the booking protocol. | [Recorded observations](docs/BOOKING-HTTP-VERIFICATION.md#actual-controlled-observations) · [SQLite regression test](tests/booking-lab.test.mjs) |
| Is approval tied to the right delivery? | One developer operated two authenticated accounts through revision and acceptance, then authorized and captured AUD 1 in PayPal Sandbox. Both accounts showed the receipt for the accepted version after refresh. | [Two-account verification record](docs/IMPLEMENTATION-2026-11-02.md) |

## Run locally

With Node.js 24 and npm installed, run this from the repository root on macOS, Linux or WSL2. The first run needs access to the npm registry.

```sh
node scripts/judge-demo.mjs
```

Open the local sign-in URL printed by the helper. It builds an isolated workspace with a fresh local D1 database and a fixed development identity. You can play both roles, revise a delivery and complete a simulated payment. The helper uses local rules and makes no calls to DeepSeek or PayPal. Press Ctrl+C to stop it.

For a quick check with just Node.js, run `node --test tests/booking-lab.test.mjs`. This suite exercises the HTTP handlers against SQLite, including independent readback, duplicate requests and persistence after reopening the database. For the full test suite, manual setup, native Windows instructions or optional live integrations, see [Local development](docs/LOCAL-DEVELOPMENT.md).

## Project and credits

Shuming Kang built ProofBeforePay for the PayPal AI Hackathon. The implementation was largely generated with Codex from his written specifications; he set the acceptance rules, chose the evidence model and ran the end-to-end sandbox verification himself. [How the work was divided](docs/AI-WORKFLOW.md) · [project story](docs/PROJECT-STORY.md) · [contributor guide](AGENTS.md).

The [November release notes](docs/RELEASE-NOTES-2026-11.md) preserve the feature history, evaluation records and competition materials. [MIT License](LICENSE).
