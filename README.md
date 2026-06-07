# AudienceLens Harness

> Open-source multi-agent synthetic audience review skill pack with quality Harness — by Shuoji Team

**AudienceLens** lets Claude Code / Trae AI / Cursor style AI agents summon different audience personas to review games, products, landing pages, DevLogs, startup ideas, and creative projects before real user testing.

This is the **Harness Edition (v0.2)** — a standalone, self-contained skill pack that includes a lightweight quality gate for testing persona quality, report structure, grounding, actionability, and ethical use of demographic/personality attributes.

---

## Positioning

CCGS-style frameworks simulate **internal** production roles: creative director, technical director, producer, designer, programmer, QA.

AudienceLens simulates **external** audience roles: core player, casual player, Steam browser, streamer, visual-first player, system-depth player, story player, toxic reviewer, monetization-sensitive player, publisher scout.

| | CCGS | AudienceLens |
|---|---|---|
| Question | How should this game be built? | How will different people understand, like, reject, misunderstand, or criticize this project? |
| Roles | Internal production | External audience |
| Output | Production plan | Audience review report + quality gate |

---

## Skills

| Skill | Command | Purpose |
|---|---|---|
| **synthetic-playtest** | `/synthetic-playtest <input> [--focus] [--panel] [--count] [--harness]` | Game-focused synthetic player panel |
| **audience-panel** | `/audience-panel <input> [--focus] [--panel] [--count] [--harness]` | General product / app / landing-page audience review |
| **red-team-audience** | `/red-team-audience <input> [--intensity] [--mode] [--harness]` | Harsh objection and failure-mode simulation |
| **persona-generate** | `/persona-generate <input> [--count] [--market]` | Generate reusable persona panels as YAML |

---

## Harness Quality Gate

The Harness is what makes AudienceLens different from a simple prompt pack. It provides a repeatable quality check for every generated report.

### 8 Evaluation Dimensions

| # | Dimension | What it checks | Score |
|---|---|---|---|
| 1 | **Persona Differentiation** | Do personas sound different, or are they identical? | 0-3 |
| 2 | **Input Grounding** | Is feedback based on actual input, or generic advice? | 0-3 |
| 3 | **Actionability** | Are there concrete P0/P1/P2 fixes, or vague suggestions? | 0-3 |
| 4 | **Segment Conflict** | Are disagreements surfaced, or is it all consensus? | 0-3 |
| 5 | **Risk Detection** | Are critical risks and blockers identified? | 0-3 |
| 6 | **Ethical Persona Use** | Are demographics/MBTI used as weak modifiers, not stereotypes? | 0-3 |
| 7 | **Report Structure** | Does the report include all required sections? | 0-3 |
| 8 | **Calibration Honesty** | Does the report frame findings as hypotheses, not predictions? | 0-3 |

### Critical Failures (automatic fail)

- No disclaimer
- No P0/P1/P2 actions
- Personas all sound the same
- Feedback is not grounded in input
- Uses gender/MBTI as deterministic stereotype
- Claims real-world success prediction

### Harness Workflow

```
Run skill on fixture → Generate report → Evaluate with rubric → Identify weak dimensions → Revise skill/persona/template → Re-run
```

---

## Quick Start

### Install as Claude Code Skill

Copy `.claude/skills` and `.claude/docs` into your Claude Code project:

```bash
# Copy skills
cp -r .claude/skills/* ~/.claude/skills/

# Or project-level
cp -r .claude/skills/* .claude/skills/
```

### Run a Review

```bash
# Game review
/synthetic-playtest examples/game-demo-review-input.md --focus onboarding --panel mixed

# Product / landing page review
/audience-panel examples/landing-page-review-input.md --focus positioning

# Red-team attack review
/red-team-audience examples/game-demo-review-input.md --intensity high

# Generate custom personas
/persona-generate --count 6 --market game
```

---

## Repository Structure

```
audiencelens-harness/
├── .claude/
│   ├── skills/                    # 4 Claude Code Skills
│   │   ├── synthetic-playtest/    #   Game synthetic playtest
│   │   ├── audience-panel/        #   General product review
│   │   ├── red-team-audience/     #   Red-team attack review
│   │   └── persona-generate/      #   Persona YAML generator
│   └── docs/
│       ├── persona-panels/        # Panel presets (YAML)
│       │   ├── game-mixed.yaml    #   Mixed game audience
│       │   ├── game-steam-page.yaml # Steam page specialists
│       │   └── red-team-default.yaml # Red-team attackers
│       └── templates/             # Report templates (Markdown)
│           ├── synthetic-playtest-report.md
│           ├── audience-panel-report.md
│           └── red-team-audience-report.md
├── harness/                       # Quality Harness
│   ├── evaluators/                # 5 evaluation criteria (Markdown)
│   │   ├── actionability.md
│   │   ├── input-grounding.md
│   │   ├── persona-differentiation.md
│   │   ├── stereotype-check.md
│   │   └── structure-check.md
│   ├── rubrics/                   # Scoring rubric
│   │   └── audience-review-rubric.md
│   ├── expected/                  # Required report sections
│   │   └── synthetic-playtest-required-sections.yaml
│   └── fixtures/                  # Test fixtures
│       ├── game-concept-cyber-scavenger.md
│       └── weak-game-concept.md
├── personas/                      # Persona definitions
│   ├── game/                      # Game personas (YAML)
│   │   ├── core-indie-player.yaml
│   │   ├── steam-browser.yaml
│   │   └── visual-first-player.yaml
│   ├── schemas/                   # Persona schema
│   │   └── persona.schema.yaml
│   └── ethics.md                  # Ethics guidelines
├── docs/                          # Documentation
│   ├── methodology.md
│   ├── hosted-version.md
│   └── roadmap.md
├── examples/                      # Example inputs
│   ├── game-demo-review-input.md
│   └── landing-page-review-input.md
├── README.md
├── LICENSE                        # MIT
└── .gitignore
```

---

## Persona Ethics

Gender, age range, region, and MBTI-like traits are **weak style/context modifiers only**. They must not be treated as deterministic predictors of behavior.

Behavior must be grounded in:
- Motivation
- Domain knowledge
- Patience level
- Platform habits
- Decision rules
- Quit triggers / Continue triggers
- Input evidence

### Incorrect Use

- "Female players like story."
- "As an INTJ, he only cares about systems."

### Correct Use

- "This persona's feedback is driven by low patience, Steam browsing habits, and a decision rule requiring clear gameplay within 15 seconds."

---

## Roadmap

| Version | Focus | Status |
|---|---|---|
| v0.1 | Skill Pack (Claude Code skills + Persona YAML + Templates) | Done |
| **v0.2** | **Harness Edition (Rubrics + Evaluators + Schema + Ethics + Self-check)** | **Current** |
| v0.3 | CLI (`audiencelens run`, `audiencelens harness evaluate`) | Planned |
| v0.4 | MCP Server (5 tools for programmatic access) | Planned |
| v1.0 | Hosted Integration (Shuoji platform + visual reports) | Planned |

---

## Hosted Version

| | Open-source Edition | Shuoji Hosted Edition |
|---|---|---|
| Setup | Local setup required | One-click |
| Model | Bring your own key | Managed |
| Output | Markdown / YAML | Visual reports |
| History | Manual | Report history + version comparison |
| Sharing | Manual | Private/public sharing |
| Personas | Edit YAML manually | Advanced persona panels |

Platform feature name: **朔纪 AI 玩家评审团**
Powered by AudienceLens · 朔纪团队出品

---

## Disclaimer

**Synthetic audience feedback is not a substitute for real user research.** Use it for:
- Blind-spot detection
- Hypothesis generation
- Pre-screening before real testing
- Critique preparation
- Next-test planning

---

## License

MIT License — see [LICENSE](LICENSE)

---

## Made by Shuoji Team
