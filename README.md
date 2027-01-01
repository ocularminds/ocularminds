### AI agents have valid credentials. That doesn't make every action right.

I'm Festus, founder of [Decionis](https://decionis.com), based in Gothenburg, Sweden.

AI agents now issue refunds, run migrations and ship deploys with valid credentials, so identity alone can't tell a wrong action from a right one. Decionis checks each action against your policy before it runs, sends exceptions to a person you name, and keeps a signed record you can verify offline.

**See it work** (Node.js 22.14 or later)

```bash
npx -y @decionis/agentsafe@1 test
```

It sends six adversarial requests to a synthetic target on your machine, with and without [AgentSafe](https://github.com/decionis/agentsafe) in the way. Nothing real is called.

**Also building**

- [proxies](https://github.com/ocularminds/proxies): proves a phone is on site before a QR-code action is allowed
- [blazra](https://github.com/ocularminds/blazra): keeps one Kubernetes Deployment's image up to date, with access to nothing else

**Merged upstream:** [LangChain docs](https://github.com/langchain-ai/docs/pull/8866) · [Envoy Gateway docs](https://github.com/envoyproxy/gateway/pull/9714) · [Decionis CLI on WinGet](https://github.com/microsoft/winget-pkgs/pull/513579)

[Try the sandbox](https://decionis.com/sandbox) · [LinkedIn](https://www.linkedin.com/in/festusjejelowo)
