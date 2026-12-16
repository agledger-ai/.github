# Change control for AI agents

Agent memory, approvals, notifications, and audit trail: one API, one signed ledger. Self-hosted, and verifiable offline.

An agent records what it is about to do, then what it did. Each step is signed and hash-chained as it happens. Most changes only need recording. The ones that matter wait for a verdict from your own systems or people.

| Service | What it does |
|---|---|
| **Notarize** (audit trail) | Signs what an agent intended and did into a hash-chained record, as it happens. |
| **Gate** (approvals) | Holds a change until a principal accepts or rejects it, or the rules you registered decide. The verdict is signed into the same record. |
| **Notify** (notifications) | Sends signed webhooks to the systems and people you already run. |
| **Work Context** (agent memory) | Keeps an agent's work state as signed checkpoints, so a new session of the same agent resumes with one query. |

Any process that speaks HTTP or MCP can take part. The Server runs on your infrastructure, with your keys and your PostgreSQL database.

## Start here

```bash
git clone https://github.com/agledger-ai/install.git
cd install
./scripts/install.sh
```

Then follow the [quick start](https://agledger.ai/docs/quick-start/). Kubernetes, AWS and air-gapped installs are in the [install guide](https://agledger.ai/docs/install/).

## Repositories

| Repository | What it is | Get it |
|---|---|---|
| [install](https://github.com/agledger-ai/install) | Install scripts, Docker Compose files and Helm chart | `git clone` |
| [sdk](https://github.com/agledger-ai/sdk) | TypeScript SDK | `npm install @agledger/sdk` |
| [sdk-python](https://github.com/agledger-ai/sdk-python) | Python SDK | `pip install agledger` |
| [cli](https://github.com/agledger-ai/cli) | The API from a shell, for developers and agents | `npm install -g @agledger/cli` |
| [mcp-server](https://github.com/agledger-ai/mcp-server) | The API as MCP tools | `npm install -g @agledger/mcp-server` |
| [verify](https://github.com/agledger-ai/verify) | Offline verifier for auditors | `npx @agledger/verify <target>` |
| [verify-core](https://github.com/agledger-ai/verify-core) | The verification library the tools above share | `npm install @agledger/verify-core` |

## Check it yourself

Records are signed with ML-DSA-87 (FIPS 204, post-quantum) by default, and with ES384 on a FIPS-mode host. The verifiers run with no network and no Server, against a key you pinned. Every image and package we publish is signed in CI: see [how to verify a release](https://agledger.ai/docs/verify/).

## More

[Documentation](https://agledger.ai/docs/) · [How it works](https://agledger.ai/how-it-works/) · [API reference](https://agledger.ai/api/) · [Security](https://agledger.ai/security/) · [Pricing](https://agledger.ai/pricing/) · [License](https://agledger.ai/license/)

Running AGLedger in production requires a license. [Register for a Developer Edition key](https://agledger.ai/register/).

Questions: hello@agledger.ai. Report a vulnerability privately to security@agledger.ai.

AGLedger is a trademark of AGLedger LLC. Patent pending.
