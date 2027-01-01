### Valid credentials don't make every agent action safe.

I'm Festus, founder of [Decionis](https://decionis.com): **action authorization infrastructure for AI agents**. I'm based in Gothenburg, Sweden.

Even with valid credentials, manual approvals and unwritten rules caused major banking delays and risky automated transactions before AI agents existed. Today, autonomous systems process refunds, migrate schemas, and deploy code, making those exact control gaps far more dangerous.

Decionis enforces guardrails before execution:

- **Your policy decides the routine.** It's written down and checked before each action runs.
- **A person you name decides the exceptions.** They see the few that need judgment, not every request.
- **Every decision leaves a signed record.** Anyone can verify it offline, before there's an incident to explain.

Built for platform engineers deploying autonomous workflows and security leaders signing off on them.

#### Try it locally

```bash
npx -y @decionis/agentsafe@1 test
```

Runs six simulated adversarial calls locally against a mock endpoint (requires Node 22.14+). 
Without enforcement, all six pass; with [AgentSafe](https://github.com/decionis/agentsafe), active, every call is blocked safely.

Prefer zero setup? Test a signed receipt in the [online sandbox](https://decionis.com/sandbox).

#### Ecosystem & Docs

[LangChain docs](https://github.com/langchain-ai/docs/pull/8866) · [Envoy Gateway docs](https://github.com/envoyproxy/gateway/pull/9714) · [WinGet](https://github.com/microsoft/winget-pkgs/pull/513579)

Dealing with approval bottlenecks or compliance sign-offs? [Connect with me on LinkedIn](https://www.linkedin.com/in/festusjejelowo). 
