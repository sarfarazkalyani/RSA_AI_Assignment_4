# Part A vs. Part B — Comparison

## Triggering the test-title conflict

In Part A, I ran Git commands myself and used VS Code’s Merge Editor to resolve conflicts. In Part B, I gave GitHub Copilot plain-English instructions and checked its tool trace to confirm that it used `localGit` for Git operations. For the test-title conflict, my manual pull used the local repository as its source. Copilot’s MCP pull failed because no `origin` remote was configured, so it used the MCP merge tool to reproduce the same conflict.

## Resolving the ticket-count conflict

I made the same resolution decision in both parts of the ticket-count conflict. I kept the two separate clicks because the assertion between them verifies that the count reaches **2** after the first click. In Part A, I staged and committed the resolution myself. In Part B, Copilot staged and committed it through `localGit`. I ran Playwright after both resolutions, and the test passed in both cases.

## Cherry-picking the default ticket-count check

In Part A, the cherry-pick created commit `f359a93` in one step. In Part B, the MCP cherry-pick applied the change, but signing was unavailable, so Copilot used a separate MCP commit call to record the staged change as `03b4903`. Copilot verified that the commit added only the starting 1-ticket assertion and that `main` still pointed to `e8bebf7`. I reran the booking test on the destination branch, and it passed.
