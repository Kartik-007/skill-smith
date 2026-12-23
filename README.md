# Skill Smith

**An AI agent that learns to pack boxes with a robot arm, and keeps a change to itself only if a test shows it helps.**

![Side by side in simulation: the first version damages all three items, the improved version packs all three safely](docs/media/packing.gif)

*The same order and the same model, in simulation. Left: the first version. Right: after two changes the test let through. Red and purple mark damaged items.*

🏅 [Finalist, top 6 of 92 projects](https://cerebralvalley.ai/e/mongodb-sftw-hackathon/hackathon/gallery/15) at MongoDB's Harness Engineering & Model Wrangling Hackathon, SF Tech Week, October 11, 2026. It was entered as "Muscle Memory".

## Why

It's easy to change an agent's prompt or settings and believe it got better. Skill Smith makes every change prove it. The AI model stays the same throughout; only the setup around it changes, such as its rules, tools and memory.

## How it works

```mermaid
flowchart LR
  A[Claude Haiku writes<br/>a packing program] --> B[Robot arm runs it<br/>in simulation]
  B --> C[Referee grades each item<br/>plain code, hidden physics]
  C --> D[Lessons and working<br/>programs go to memory]
  D --> A
  C --> E[Claude Sonnet proposes<br/>one change]
  E --> F{Better in a<br/>paired test?}
  F -->|yes| G[Keep it]
  F -->|no| H[Undo it]
  G --> A
```

A change is kept only if it clearly helps on training orders, doesn't hurt on held-out orders, doesn't make any one kind of failure clearly worse, and stays within time and cost limits. The agent can't see the hidden weights and crush limits the referee uses.

A "skill" here is a packing program that worked and was saved. It is not an Anthropic Agent Skill.

## Results

| | First version | After two kept changes |
|---|---|---|
| Training orders | 29.2% | 95.8% |
| Held-out orders | 75.0% | 88.9% |
| **Final test, products never seen before** | **77.8%** (14 of 18) | **100%** (18 of 18) |

*Share of items packed undamaged. Full run: [DEMO.md](DEMO.md).*

- **Both kept changes were about memory:** reuse three programs that worked, and read two past lessons.
- **The test turned down six other ideas in that run.** More lessons made the robot crush more items.
- **A stronger model wasn't the answer.** It cost 16.7 times as much per order and did worse on held-out orders (72.2%).

It also survives a crash: kill the worker in the middle of an order, restart it, and it carries on from the same physics state.

## Limits

- The final test is small: three orders of three items, each run twice. Treat 100% as a good sign, not proof.
- It is a simulation. Weights and crush limits are estimates.
- The held-out orders were used to judge every change, so the final test is the cleaner number.
- After two changes this task was nearly solved, so later ideas had little room to help.

## Run it

You need [uv](https://docs.astral.sh/uv/), Node, and keys for MongoDB Atlas, OpenRouter, Voyage AI and Raindrop.

```bash
git clone https://github.com/Kartik-007/skill-smith.git
cd skill-smith
cp .env.example .env.local                      # add your keys
cd core && ./scripts/fetch_assets.sh && uv sync
uv run skillsmith seed --reset                  # products, orders, hidden physics
uv run skillsmith evolve --generations 8 --workers 8
uv run skillsmith final-exam                    # first version against the best
```

[Architecture, crash recovery and every command](docs/ARCHITECTURE.md)

## Built with

Python, MuJoCo, Claude Haiku and Sonnet (through OpenRouter), MongoDB Atlas, Voyage AI, Raindrop, and Next.js for the demo screen. Snack models are from Google Scanned Objects and the arm is from MuJoCo Menagerie; [full credits](docs/ARCHITECTURE.md#credits).
