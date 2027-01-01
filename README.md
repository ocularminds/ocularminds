### AI agents have valid credentials. That doesn't make every action right.

I'm Festus, founder of [Decionis](https://decionis.com): **action authorization infrastructure for AI agents**. I'm based in Gothenburg, Sweden.

I saw this problem in banking before AI agents. Insiders and vendors used valid credentials to automate transactions at the wrong time, from the wrong place. Bulk salary payments stalled, or were approved and rejected in batches, because approvers were worn out. Go-lives slipped by months because a compliance officer wasn't confident enough to sign. The policy lived in people's heads, and audit logs were only asked for after something went wrong.

AI agents now issue refunds, run migrations and ship deploys, so the same gaps matter more. Decionis closes them in three ways:

- **Your policy decides the routine.** It's written down and checked before each action runs.
- **A person you name decides the exceptions.** They see the few that need judgment, not every request.
- **Every decision leaves a signed record.** Anyone can verify it offline, before there's an incident to explain.

It's for platform teams shipping AI agents, and the risk teams who sign off on them.

#### See it work

```bash
npx -y @decionis/agentsafe@1 test
```

Six adversarial requests go to a synthetic target on your machine. Without [AgentSafe](https://github.com/decionis/agentsafe), all six get through. With it enforcing, none do. Nothing real is called. Needs Node.js 22.14 or later.

No Node? [Inspect a signed decision in the sandbox](https://decionis.com/sandbox).

#### Available through

[LangChain docs](https://github.com/langchain-ai/docs/pull/8866) · [Envoy Gateway docs](https://github.com/envoyproxy/gateway/pull/9714) · [WinGet](https://github.com/microsoft/winget-pkgs/pull/513579)

Stuck on sign-offs or approval queues? [Message me on LinkedIn](https://www.linkedin.com/in/festusjejelowo).
