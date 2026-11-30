# Assignment 4 Hard — Git and Git MCP

This assignment uses a Playwright JavaScript test as the basis for practicing Git workflows. The test signs in to EventHub, books event tickets, verifies the booking, and cancels it.

## Where to review the work

| Evidence | What it contains |
| --- | --- |
| [Assignment notes](assignment-notes.md) | Commit history, conflict resolutions and test results, Copilot prompts and MCP tool calls, and cherry-pick verification |
| [Workflow comparison](comparison.md) | Concrete differences between doing the Git work manually and directing Copilot through MCP |
| [Booking test](tests/AIAssignment4.spec.js) | The Playwright test used for the exercises |
| [Part A cherry-pick branch](https://github.com/sarfarazkalyani/RSA_AI_Assignment_4/tree/practice/cherry-pick) | Commit `f359a93`, which applies the default ticket-count check to the earlier booking test |

## What I did

**Part A — Manual Git.** I committed changes, then created and resolved three conflicts: two edits to the same test title, a file deletion versus an edit, and overlapping changes in the ticket-count block. I cherry-picked the default ticket-count assertion onto a separate branch.

**Part B — Git MCP.** I repeated the scenarios in a separate repository, `AIAssignment_4_MCP`, by giving GitHub Copilot natural-language instructions in VS Code. Copilot used the `localGit` MCP server for Git operations. The Part B prompts, tool actions, commit hashes, and verification are recorded in the assignment notes on `main`.

## Run the booking test

Install the project dependencies with `npm ci` and the Playwright browsers with `npx playwright install`. Set `EVENTHUB_EMAIL` and `EVENTHUB_PASSWORD` in your terminal using an EventHub test account, then run `npx playwright test tests/AIAssignment4.spec.js` from that same terminal.
