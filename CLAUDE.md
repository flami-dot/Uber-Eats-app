# Rules for Claude Code

## GitHub Actions allowance exhausted until 2027-01-01 (founder's rule, 2026-12-16)

- The account's GitHub Actions allowance is used up until 1 January 2027 and the founder will not buy minutes. A workflow that does not start, or fails for that reason alone, is not a code failure: do not try to fix it, do not re-run it in a loop, and do not report it as red CI.
- Continue development normally. Run tests, checks and builds directly in the session and give their results in the end-of-task report. When CI cannot run, green tests in the session are the evidence for a pull request.
- When a step would need GitHub Actions, look for a free alternative that runs in the session. Never introduce a paid service.
- Never bypass an essential security check or remove a safeguard to get around this: do not delete or disable workflows, and do not move secrets out of GitHub repository secrets into a session.
- Tell the founder only when this limit truly blocks progress (for example a deployment that only a workflow can do): one plain line, with what is blocked and until when.
- This section expires on 2027-01-01: remove it in the first task after that date.
