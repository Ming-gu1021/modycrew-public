<p align="center">
  <img src="assets/mody-logo.jpg" width="160" alt="Mody logo">
  &nbsp;&nbsp;
  <img src="assets/modycrew-logo.png" width="80" alt="ModyCrew logo">
</p>

<h1 align="center">ModyCrew</h1>
<p align="center"><strong>From everyday tasks to company work, with your AI crew.</strong><br>An AI work app by the Mody team</p>
<p align="center"><a href="README.ko.md">한국어</a></p>

ModyCrew is a desktop app built in Korea for working with **AI teammates who come with instructions for their jobs**. Hire a specialist to draft customer replies, prepare documents, design a screen or review code. A role defines the work. A model supplies the AI behind it. You can try several roles with one model.

[Download the app](https://mody.ai.kr/modycrew#desktop-downloads) · [Build from source](docs/GETTING_STARTED.md) · [한국어 역할 안내](README.ko.md)

## Give your crew a first task

1. Connect an AI account. Model availability and usage limits depend on the account.
2. Ask the personal coordinator in chat, or open the crew screen, check the specialist’s scope and connections, and select **고용하기** (Hire).
3. Pick an example below and add the source material and desired format. Connect mail or calendar separately if the task requires access.
4. Review the result and its supporting evidence. Check the recipient or event details before approving an email or calendar action.

> **Try this without connecting a mailbox**  
> Turn these meeting notes into a table with an owner, action and due date. Mark missing details as “TBD.” Mina will review the quote by Friday. We’ll assign the English announcement at the next meeting.

## Choose a teammate

These are the coordinator and 18 specialist roles in Windows 0.2.181. The public source snapshot, 0.2.159, differs in some roles and menus, including video production. Choose English, Korean, Japanese or Simplified Chinese in the Windows installer, on the sign-in screen or in Settings. Core controls are localized. Some tools and detailed instructions still use Korean.

| Role | What they do | Example request |
| --- | --- | --- |
| **Personal coordinator** | Organizes requests and identifies who should take each one. | Group this week’s tasks by owner and deadline. |
| **Email & support** | Checks commitments and prepares customer replies. | Draft a reply using our return policy. |
| **Documents** | Turns notes and source material into reports. | Separate decisions from open questions in these notes. |
| **Research & data** | Compares evidence and checks patterns in data. | Compare sample sizes and response rates across two surveys. |
| **Project coordination** | Maps dependencies and schedule risks. | Find launch blockers and propose a sequence to resolve them. |
| **B2B discovery** | Identifies prospects and reasons to reach out. | Which companies should we interview first, and why? |
| **B2B sales** | Checks quotes against proposal terms. | Compare volume pricing and flag missing terms. |
| **Consumer growth** | Investigates drop-off across signup and purchase steps. | Use these signup figures to design a retention experiment. |
| **Marketing strategy** | Compares audiences, channels and campaign performance. | Allocate this budget and define success measures. |
| **Content & PR** | Adapts copy for specific audiences and channels. | Rewrite this announcement for a newsletter and social media. |
| **Product planning** | Defines user needs and release scope. | Sort these ten requests into launch and follow-up work. |
| **Design** | Reviews layouts and interaction problems. | Improve the error messages and button layout on this checkout. |
| **Software development** | Analyzes code and proposes changes and tests. | Fix duplicate orders in this function and add a regression test. |
| **Video production** | Breaks a script into shots and captions. | Plan shots and captions for a 30-second product demo. |
| **Finance & tax** | Reconciles expense records with supporting documents. | Identify expenses with missing receipts. |
| **Securities research** | Separates reported figures from assumptions. | Compare drivers and uncertainties across two quarterly reports. |
| **Contract review** | Flags changes and clauses that need attention. | Compare termination terms and notice periods. |
| **People operations** | Prepares hiring and onboarding materials. | Build a first-week checklist for new hires. |
| **Procurement & inventory** | Checks stock, quantities and delivery schedules. | Calculate reorder quantities after incoming shipments. |

**For company work**, give the crew your terminology, template, time zone and approval requirements. For example, “Reply in English and show delivery times in both Seoul and London.” You can also copy an existing role to create a custom teammate. Have the responsible person verify finance, contract and investment research against the original records.

## Adapt a role and schedule work

Open the teammate’s role editor. Add one work preference per line, such as “Use our customer’s time zone and include the order number in the first line.” You can load the previous or original settings, review them and save. Cancel leaves the saved role unchanged.

In Tasks, choose a teammate and set a start time. Run once, daily or weekly. A personal assignment uses the current role and relevant Mody Library instructions each time. If you remove the teammate, the task stops. Reopen the app to run a missed task once. Sending mail and adding events still require your approval.

## Working with multiple AI models

- **Cross-review skill**. With two or more supported runtimes ready, each writes an independent answer. They review anonymized drafts and a lead summarizes the conclusion and remaining disagreements. With one runtime, a single model considers several perspectives.
- **Software development**. Provide reproduction steps, the scope of the change and the tests it must pass. Editing files requires a working development runtime and permission for the target folder. Check the execution record to see which tests actually ran.

### Assign roles to models in chat

In the 0.2.181 desktop download, **답변 모델 → 여러 AI에 함께 맡기기** lets you choose two or three models. For example, ask the first to write order-processing code, the second to test duplicate submissions and the third to review the checkout screen.

The models draft in parallel, exchange reviews and send their findings to the first model for synthesis. The selected models receive your input and share their results. Two models use up to five calls and three use up to seven. Account limits and charges may apply. This step produces drafts without editing files or sending mail.

## Run from source

[Development setup](docs/GETTING_STARTED.md) · [Contributing](CONTRIBUTING.md)

| Folder | Contents |
| --- | --- |
| `apps/modycrew-web` | Chat and work screens built with Next.js |
| `apps/modycrew-desktop` | Electron layer for files, tools and desktop integration |
| `packages/domain` | Work processing and AI integration logic |

## Download

[ModyCrew website and downloads (Korean)](https://mody.ai.kr/modycrew#desktop-downloads) · [macOS and Linux previews](https://github.com/Ming-gu1021/modycrew-downloads)

## About the team

The **Mody team** builds ModyCrew so that anyone can use AI easily in daily life and at work, without complicated setup.

[Mody website](https://mody.ai.kr)

---

The code is released under the [Apache License 2.0](LICENSE). Notices for third-party components are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The Mody and ModyCrew names and logos remain trademarks of Mody; see [BRANDING.md](BRANDING.md).
