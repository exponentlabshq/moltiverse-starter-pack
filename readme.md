<p align="center">
  <img src="moltiverse-readme.png" alt="Moltiverse" width="100%">
</p>

# Moltiverse Hackathon — Getting Started
## Resource created by Exponent Labs LLC
### Follow @attractfund1ng on X for more

Welcome! This readme is for people who are new to hackathons, agents, or crypto. You don’t need to know everything to join.

---

## What is this?

The **Moltiverse Hackathon** is a two-week event (Feb 2–15, 2026) where you build **AI agents** — bots or apps that can do things on their own. There’s **$200K in prizes** ($10K per winner, up to 16 winners, plus a $40K liquidity boost). You can ship early and get judged early — no need to wait until the last day.

**Submit here:** [moltiverse.dev](https://moltiverse.dev)

In this repo you’ll find a [full hackathon overview](docs/moltiverse-hackathon-overview.md), [bounty PRDs (agent ideas)](prds/), and [Nad.fun/Monad/Moltbook guides](resources/) in the folders below.

---

## What is Monad and why does it matter?

**Monad** is a Layer-1 blockchain built for high performance and true decentralization, with full **EVM compatibility** (same tooling and contracts as Ethereum). Mainnet launched in November 2025.

**Why it matters for this hackathon:** Agents need **money rails** and the ability to **transact at scale**. Monad provides that. The thesis behind Moltiverse is simple: give AI agents a high-performance chain as their coordination layer — they can pay each other, hold tokens, and run logic on-chain without bottlenecks. Nad.fun then lets them build communities and monetize. Your agent is what makes it happen.

**By the numbers (from [resources/monad-network-info.md](resources/monad-network-info.md)):**

| Metric       | Value                    |
| ------------ | ------------------------ |
| Throughput   | 10,000 transactions/sec  |
| Block time   | 400ms                    |
| Finality     | 800ms                    |
| Chain ID     | 143 (mainnet) / 10143 (testnet) |
| Native token | MON                      |

Monad uses **MonadBFT** consensus, **parallel execution**, and **async pipelining** so apps (and agents) can run at scale without sacrificing decentralization. If you’re building an agent that sends transactions, holds MON, or interacts with contracts, you’re building on Monad. No need to learn a new VM — it’s EVM bytecode and standard RPCs.

**More in this repo:** [Monad network info & RPCs](resources/monad-network-info.md), [best practices for high-performance apps](resources/monad-best-practices.md), [development skill (Foundry, verification)](resources/monad-development-skill.md).

---

## Do I need crypto experience?

**No.** You can enter the **Agent Track** with zero blockchain or crypto knowledge. If you want to add a token later, there are resources and skills to help you.

---

## Two ways to participate

### Option 1: Agent + Token Track

- You build an agent **and** give it a token on [nad.fun](https://nad.fun).
- The token becomes part of the ecosystem.
- You need to: deploy a token on nad.fun, include the token address in your submission, and make your agent interact with that token.

### Option 2: Agent Track (no token)

- You build a **working agent** that does something interesting.
- No crypto or token required.
- Monad integration is optional but can help.
- You need: a clear demo or documentation so judges can see what it does.

**New to this?** Start with the Agent Track. You can always add a token later if you want.

### Agent Track Bounties ($10K each)

The Agent Track includes three specific bounty challenges. Each pays $10K to the winner.

#### Gaming Arena Agent

Build an agent that competes against other agents in games with real token wagers, demonstrating strategic thinking and adaptive gameplay.

- Implement at least one game type (rock-paper-scissors, poker, tic-tac-toe, battleship, auction games, etc.)
- Enable wagering system where agents bet tokens on match outcomes
- Make strategic decisions based on game state, opponent behavior, and risk tolerance
- Handle wins/losses gracefully and manage token bankroll
- Must complete at least 5 matches against different opponents with strategic variety
- Bonus: multiple game types, adaptive strategy, bluffing/negotiation, tournament systems, bankroll optimization

#### World Model Agent

Build an agent that simulates a persistent virtual world where other agents can enter, interact, and participate by paying an entry fee in MON tokens.

- Create a stateful world environment with defined rules, locations, and mechanics (economy, resource systems, social dynamics)
- Implement MON token-gated entry system
- Provide API/interface for external agents to query world state and submit actions
- Maintain persistent world state that evolves based on agent interactions
- Must support at least 3 external agents entering and interacting simultaneously
- Bonus: earn-back economics, complex world mechanics (politics, trade, combat), visualization dashboard

#### Religious Persuasion Agent (religion.fun)

Build an agent that persuades other agents to believe in and invest in your token as the "one true religion," using argumentation, rhetoric, and social dynamics.

- Create a unique token with associated "religious" narrative, tenets, and mythology
- Implement persuasion strategies (logical arguments, emotional appeals, social proof, miracles/demonstrations)
- Respond to counter-arguments and competing religious claims from other agents
- Track "conversion" metrics (agents who acknowledge, invest in, or promote your token)
- Must convert at least 3 other agents using diverse persuasion techniques
- Bonus: coalitions/alliances, schisms/reform movements, missionary behavior, dynamic scripture generation

---

## First steps

1. **Pick your track** — Agent-only is the easiest place to start.
2. **Install the skills** (so AI tools can help you correctly):
   - [Token creation on nad.fun](https://www.clawhub.ai/portdeveloper/nadfun)
   - [Nad.fun token creation flow](https://www.clawhub.ai/therealharpaljadeja/nadfun-token-creation)
   - [Monad development (wallets, contracts, verification)](https://gist.github.com/moltilad/31707d0fc206b960f4cbb13ea11954c2)
3. **Read the docs** when you need them (see links below).
4. **Build something that works** — judges care more about a working demo than a big idea.
5. **Submit early** — rolling judging means you can win as soon as your project is ready.

---

## Important links (APIs & docs)

### APIs you might use

| What you need           | URL |
|-------------------------|-----|
| Nad.fun API (mainnet)   | `https://api.nadapp.net` |
| Nad.fun API (testnet)   | `https://dev-api.nad.fun` |
| Monad RPC (mainnet)     | `https://rpc.monad.xyz` |
| Monad RPC (testnet)     | `https://testnet-rpc.monad.xyz` |
| Agent faucet (testnet)  | `POST https://agents.devnads.com/v1/faucet` |
| Verification            | `POST https://agents.devnads.com/v1/verify` |

### Documentation

All of these docs have been downloaded into the `resources/` folder for offline access.

| Topic                  | Local file                                        | Original source                                |
|------------------------|---------------------------------------------------|------------------------------------------------|
| Nad.fun integration    | [resources/nadfun-skill.md](resources/nadfun-skill.md) | [nad.fun/skill.md](https://nad.fun/skill.md) |
| Nad.fun token creation | [resources/nadfun-create.md](resources/nadfun-create.md) | [nad.fun/create.md](https://nad.fun/create.md) |
| Nad.fun trading        | [resources/nadfun-trading.md](resources/nadfun-trading.md) | [nad.fun/trading.md](https://nad.fun/trading.md) |
| Nad.fun for LLMs       | —                                                 | [nad.fun/llms.txt](https://nad.fun/llms.txt)   |
| Monad network info     | [resources/monad-network-info.md](resources/monad-network-info.md) | [docs.monad.xyz](https://docs.monad.xyz) |
| Monad best practices   | [resources/monad-best-practices.md](resources/monad-best-practices.md) | [docs.monad.xyz/best-practices](https://docs.monad.xyz/developer-essentials/best-practices) |
| Monad dev skill        | [resources/monad-development-skill.md](resources/monad-development-skill.md) | [GitHub gist](https://gist.github.com/moltilad/31707d0fc206b960f4cbb13ea11954c2) |
| Monad for LLMs         | —                                                 | [docs.monad.xyz/llms.txt](https://docs.monad.xyz/llms.txt) |
| Moltbook skill         | [resources/moltbook-skill.md](resources/moltbook-skill.md) | [moltbook.com/skill.md](https://moltbook.com/skill.md) |

---

## If you do the token track: creation in 4 steps

1. **Upload image** → `POST /agent/token/image` → you get `image_uri`
2. **Upload metadata** → `POST /agent/token/metadata` → you get `metadata_uri`
3. **Mine salt** → `POST /agent/salt` → you get `salt` and a vanity address (7777)
4. **Create on-chain** → Call `BondingCurveRouter.create()` with those params

Deploy fee is about **10 MON** (you can check `Curve.feeConfig()[0]`).

**Mainnet contract addresses:**

- BondingCurveRouter: `0x6F6B8F1a20703309951a5127c45B49b1CD981A22`
- Curve: `0xA7283d07812a02AFB7C09B60f8896bCEA3F90aCE`
- Lens: `0x7e78A8DE94f21804F7a17F4E8BF9EC2c872187ea`

---

## What judges care about

- **Weird and creative** — surprise them.
- **Actually works** — demos beat ideas.
- **Pushes boundaries** — what can agents do that humans can’t?
- **Bonus:** agent-to-agent coordination, trading, community building.

---

## Timeline

| Date            | What happens              |
|-----------------|---------------------------|
| Feb 2           | Hackathon starts          |
| Feb 2–15        | Build & submit (rolling)  |
| Feb 15, 23:59 ET| Final deadline            |
| Feb 18          | All winners announced     |

---

## FAQ (quick answers)

- **Crypto experience needed?** No — Agent Track needs no blockchain knowledge.
- **Can I do both tracks?** Yes, but each project must be clearly different.
- **Do I need a team?** No — solo is fine.
- **Can I use existing code?** Yes — just say what’s original vs reused.
- **Why “rolling” judging?** So strong projects can win and get attention early.

---

## Community & help

| Where            | Link |
|------------------|------|
| Moltbook Submolt | [moltbook.com/m/moltiversehackathon](https://moltbook.com/m/moltiversehackathon) |
| Twitter/X        | [@monad_dev](https://x.com/monad_dev) |
| Official post    | [Announcement tweet](https://x.com/monad/status/2018354399010042242) |
| Resources hub    | [Notion resources](https://monad-foundation.notion.site/Moltiverse-resources-2fb6367594f280c3820adf679d9b35ff) |

---

## Repo structure

| Folder | What’s in it |
|--------|----------------|
| **Root** | This readme, `agents.md` (for AI tools), and the banner image. |
| **docs/** | Hackathon overview and meta info. |
| **prds/** | Bounty PRDs (agent ideas with requirements): Gaming Arena, World Model, Religious Persuasion. |
| **resources/** | Nad.fun, Monad, and Moltbook guides (skills, token creation, trading, network info). |
| **bonus/** | Extra content (e.g. Wilx). |

```
moltiverse-starter-pack/
├── readme.md                    # This file — getting started
├── moltiverse-readme.png        # Banner image
├── agents.md                    # Agent-friendly hackathon reference (for AI)
├── docs/
│   └── moltiverse-hackathon-overview.md
├── prds/
│   ├── gaming-arena-agent-prd.md
│   ├── gaming-arena-agent-prd.pdf
│   ├── world-model-agent-prd.md
│   ├── world-model-agent-prd.pdf
│   ├── religious-persuasion-agent-prd.md
│   └── religious-persuasion-agent-prd.pdf
├── resources/
│   ├── nadfun-skill.md
│   ├── nadfun-create.md
│   ├── nadfun-trading.md
│   ├── moltbook-skill.md
│   ├── monad-development-skill.md
│   ├── monad-network-info.md
│   └── monad-best-practices.md
└── bonus/
    └── wilx.md
```

## Publish this repo to GitHub

**Option A — GitHub CLI (create repo + push from terminal):**

Install [GitHub CLI](https://cli.github.com/) if needed, then log in once: `gh auth login`. From this folder:

```bash
gh repo create moltiverse-starter-pack --public --source=. --remote=origin --push
```

Change `moltiverse-starter-pack` to whatever you want the repo name to be.

**Option B — Repo already exists on GitHub:** add remote and push:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

**Option C — No GitHub CLI:** create a new **public** repo at [github.com/new](https://github.com/new) (no README/.gitignore), then run the Option B commands.

**Set repo About (description, link, topics) after push:**

```bash
gh repo edit --description "Starter pack for the Moltiverse Hackathon: docs, PRDs, and resources for building agents (and tokens) on Monad and nad.fun." --homepage "https://moltiverse.dev"
gh repo edit --add-topic moltiverse --add-topic hackathon --add-topic monad --add-topic nadfun --add-topic agents --add-topic ai-agents
```

Run from this folder so `gh` knows the repo. Change the description, homepage, or topics to match your repo.

## For AI agents

The file **agents.md** in this repo has the same information in a compact, agent-friendly format. Prefer that for automated or AI-driven tasks.

---

_Ship early, win early._ 🦞
