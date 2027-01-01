### Valid credentials don't make every agent action safe.

I'm Festus, founder of [Decionis](https://decionis.com): **action authorization infrastructure for AI agents**. I'm based in Gothenburg, Sweden.

Even with valid credentials, manual approvals and unwritten rules caused major banking delays and risky automated transactions before AI agents existed. Today, autonomous systems process refunds, migrate schemas, and deploy code, making those exact control gaps far more dangerous.

AI agents now issue refunds, run migrations and ship deploys, so the same gaps matter more. Decionis closes them in three ways:

- **Your policy decides the routine.** It's written down and checked before each action runs.
- **A person you name decides the exceptions.** They see the few that need judgment, not every request.
- **Every decision leaves a signed record.** Anyone can verify it offline, before there's an incident to explain.

Built for platform engineers deploying autonomous workflows and security leaders signing off on them.

#### See it work

```bash
npx -y @decionis/agentsafe@1 test
```

Six adversarial requests go to a synthetic target on your machine. Without [AgentSafe](https://github.com/decionis/agentsafe), all six get through. With it enforcing, none do. Nothing real is called. Needs Node.js 22.14 or later.

No Node? [Inspect a signed decision in the sandbox](https://decionis.com/sandbox).

#### Available through

[LangChain docs](https://github.com/langchain-ai/docs/pull/8866) · [Envoy Gateway docs](https://github.com/envoyproxy/gateway/pull/9714) · [WinGet](https://github.com/microsoft/winget-pkgs/pull/513579)

Stuck on sign-offs or approval queues? [Message me on LinkedIn](https://www.linkedin.com/in/festusjejelowo).
