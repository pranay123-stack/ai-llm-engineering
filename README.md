# AI & LLM Engineering

LLM-backed services, agentic payment rails, and applied machine learning inside trading
systems.

**A note on scope, up front:** most of my work is execution systems, not AI. What is
published here is one production-shaped LLM service plus applied ML embedded in trading
research. I'd rather scope this honestly than pad it.

---

## Featured

### Aura Card — LLM service behind a paid MCP endpoint
A pay-per-call Agent Service Provider: an MCP server that generates a personalised card
from a reading, settled in real USDT on X Layer.

**What I built**
- A real `McpServer` on `@modelcontextprotocol/sdk` with zod schemas on **both** input and output
- An LLM pipeline over the Anthropic and OpenAI SDKs with a hand-written JSON output
  schema, the model's response **re-validated with zod** before it is trusted
- An explicit prompt-injection and safety gate on the reading pipeline
- A procedural fallback engine for when the image model fails, so the service degrades
  instead of erroring
- HTTP 402 → EIP-3009 gasless settlement via the OKX facilitator

**Honest limits:** ~92 KB of TypeScript across 17 files, and **no automated test suite**.
Of its 166 files, ~130 are vendored third-party OKX skill documents I did not write.

**Tech:** TypeScript, MCP, Anthropic SDK, OpenAI SDK, zod, x402, EIP-3009

[View repository →](https://github.com/pranay123-stack/aura-card-asp)

---

## Applied ML inside trading systems

These aren't AI projects — they're trading projects with real ML components, listed so the
work is findable.

| Where | What it does |
|---|---|
| [Smarkets Sports Quant](https://github.com/pranay123-stack/Smarkets_Sports_Quant_Trading) — see [Algorithmic Sports Betting](https://github.com/pranay123-stack/algorithmic-sports-betting) | The only trained models in my public work: a scikit-learn RandomForest with a committed `model.pkl`, a Keras LSTM, and a hand-rolled PPO actor-critic. **Caveat: the repository does not currently run.** |
| [Crypto Trading Strategies](https://github.com/pranay123-stack/crypto-trading-strategies) → `prediction-market-arbitrage-bot` | Sentence-transformer embeddings matching the same real-world event across Kalshi and Polymarket — genuine NLP, solving a real matching problem |

---

## Autonomous agents (no LLM)

### Guardian — event-triggered onchain agent
Reacts in the same block a lending position turns risky. Verified by a **real unattended
rescue transaction** on Sepolia (block 11380354, status 1) plus x402 settlement in real
USDC on Base mainnet.

**Stated plainly:** this contains no LLM, no model and no prompt. It is autonomous
automation, and belongs here only if "agent" is read as event-driven automation rather
than as AI.

[View repository →](https://github.com/pranay123-stack/guardian-keeperhub) ·
also in [Onchain Protocol Engineering](https://github.com/pranay123-stack/onchain-protocol-engineering)

---

## Design Specifications *(not implemented)*

| Specification | Scope |
|---|---|
| [crypto-investment-management-portfolio-ai-system](https://github.com/pranay123-stack/crypto-investment-management-portfolio-ai-system) | LSTM/Transformer price prediction, RL portfolio optimisation, sentiment analysis, auto-rebalancing |

This is an architecture document with **no source code**. Also listed under
[Investment Management](https://github.com/pranay123-stack/investment-management).

---

## Not yet published

Two substantial LLM applications are built but not public — a WhatsApp assistant
(372 source files, 744 test files) and an industrial sales-intelligence agent (548 source
files, 803 test files), both on the OpenAI and Anthropic SDKs. They originate from client
engagements and stay unpublished until their rights position is settled. They are, by
volume and test coverage, the strongest AI work I have written.
