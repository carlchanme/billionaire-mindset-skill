# Billionaire Mindset Skill — Claude Plugin

A single Claude skill for operators. It routes business-strategy and wealth questions through the thinking of a growing panel of world-class minds, and keeps Dominic Richard Thompson's game-theoretic money philosophy running underneath as the always-on operating lens for every financial decision.

The current roster has 9 minds. New minds can be added to the panel over time without renaming the skill.

## What this skill does

**`billionaire-mindset`** — a decision-routing system that currently channels the frameworks of **Alex Hormozi**, **Grant Cardone**, **Seth Godin**, **Gary Vaynerchuk**, **Jordan Belfort**, **Russell Brunson**, **Dan Kennedy**, **Tony Robbins**, and **Dominic Richard Thompson**.

When a business or wealth question arrives — pricing, sales, marketing, funnels, content, positioning, goal-setting, assets, debt, leverage, spending decisions — Claude diagnoses the real problem, routes to the right thinker(s), and applies their specific models with concrete next steps.

Thompson sits in two places at once:

- As an **advisor** in the routing panel when a question is about building durable wealth (assets vs. liabilities, leverage, legal structure, long-horizon moves).
- As the **always-on philosophical lens** underneath every other answer — the skill checks money questions through his Ten Laws, King/Pawn Test, Asset Filter, and Language Rules before any tactic from the other advisors gets applied. That way advice from Hormozi about pricing or Cardone about sales volume always lands inside a game-theoretic wealth frame, not a working-class one.

## Installation in Claude Cowork

1. Open the Claude desktop app and switch to the **Cowork** tab.
2. Click **Customize** in the left sidebar.
3. Click **+** to add a plugin marketplace.
4. Paste this repository's Git URL.
5. Install **`billionaire-mindset`**.
6. Run `/reload-plugins` in Cowork to pick it up.

## Installation in Claude Code CLI

```bash
# Add the marketplace
claude plugin marketplace add https://github.com/<your-username>/billionaire-mindset-skill

# Install the skill
claude plugin install billionaire-mindset@billionaire-mindset-skill
```

CLI-installed plugins persist more reliably than Cowork GUI installs for third-party GitHub marketplaces (see [issue #38429](https://github.com/anthropics/claude-code/issues/38429)) — if the skill disappears from Cowork after a desktop restart, install via the CLI and it will sync back in.

## Repository structure

```
billionaire-mindset-skill/
├── .claude-plugin/
│   └── marketplace.json         # Marketplace manifest
├── billionaire-mindset/
│   ├── .claude-plugin/
│   │   └── plugin.json          # Plugin manifest
│   └── skills/
│       └── billionaire-mindset/
│           └── SKILL.md         # The skill
├── README.md
└── INSTALL_GUIDE.md
```

## The current roster

| # | Mind | Specialty |
|---|------|-----------|
| 1 | Alex Hormozi | Offer architecture, pricing, value equation |
| 2 | Grant Cardone | 10X ambition, massive action, sales volume |
| 3 | Seth Godin | Positioning, purple cow, smallest viable audience |
| 4 | Gary Vaynerchuk | Content machine, jab-jab-right-hook, platform-native |
| 5 | Jordan Belfort | Closing, three certainties, objection handling |
| 6 | Russell Brunson | Funnels, value ladder, attractive character |
| 7 | Dan Kennedy | Direct response, magnetic marketing, no-BS filter |
| 8 | Tony Robbins | RPM, six human needs, state-story-strategy |
| 9 | Dominic Richard Thompson | Money as a game, ten laws, king/pawn test — also the always-on operating lens |

## Adding new minds later

To extend the roster, edit `billionaire-mindset/skills/billionaire-mindset/SKILL.md`:

1. Add the new mind's profile in the appropriate place under the minds section.
2. Add any specific trigger phrases to the `description:` field in the frontmatter so the skill auto-triggers when someone asks a question in that mind's territory.
3. Update this README's table.
4. Commit and push — then run `/reload-plugins` in Cowork.

## License

MIT.
