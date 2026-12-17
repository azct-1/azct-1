### Hi, I'm Alex Turner. I build AI agents, automations and small apps that take repetitive work off people's plates.

My background is in healthcare operations, where I learned how work really moves between people, forms and documents. Now I build the tools that move it for them: an AI agent you text that files your notes and refuses unsafe requests, a report that rebuilds itself every week from public filings, a training app that grades every step, and a Teams agent design that keeps a team's instructions current.

## Projects

Every project with a demo opens in your browser. No sign-in, nothing to install.

| Project | What it does | Try it | Built with |
|---|---|---|---|
| [**tether**](https://github.com/azct-1/tether) | AI notes agent you text, tailored with one settings file. Guardrails (no deleting, no secrets, spending caps) live in code, not the prompt. | [Demo](https://azct-1.github.io/tether/demo/) | JavaScript, Cloudflare Workers, Claude API |
| [**congress-trade-tracker**](https://github.com/azct-1/congress-trade-tracker) | Downloads U.S. House stock-trade disclosures, parses the PDF filings, and publishes a report that updates itself every Monday. | [Live report](https://azct-1.github.io/congress-trade-tracker/) | Python, pdfplumber, GitHub Actions |
| [**pourfect**](https://github.com/azct-1/pourfect) | Offline cocktail study app with flash cards and a drink builder that grades every step. | [Demo](https://azct-1.github.io/pourfect/) | JavaScript, Playwright, pytest |
| [**my-sme**](https://github.com/azct-1/my-sme) | Design proposal for a Microsoft Teams agent that answers process questions and turns feedback into reviewed document updates. Not built yet. | [Prototype](https://azct-1.github.io/my-sme/prototype/) | Copilot Studio, SharePoint |

## How I work

- **Tested.** Every code project runs its tests automatically on each push with GitHub Actions, including tests that check each demo does what its instructions say.
- **Debugging logs.** Each README records real bugs: the symptom, the cause, the fix, and the test that keeps it fixed.
- **Security first.** No secrets in code, safe file parsing, pinned dependencies, and guardrails that can't be switched off by a setting.
- **Built with AI, reviewed by me.** I use Claude as a coding partner and check every change with tests before it ships.
