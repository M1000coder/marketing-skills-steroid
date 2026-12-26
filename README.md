# Marketing Skills Steroid

![Marketing Skills Steroid](assets/hero.svg)

**Get found and chosen: ten skills for SEO, offers, landing pages, email and social content that earns clicks.**

Ten original, ready-to-install skills. Each one is a focused procedure with inputs, steps, an output format and guardrails — not a vague persona prompt. Works in Claude Code as `/skill-name`, and each `skills/<name>/` folder can be uploaded to Claude.ai where custom skills are supported.

## Try it in 30 seconds

```bash
git clone https://github.com/M1000coder/marketing-skills-steroid.git
cd marketing-skills-steroid
./install.sh          # copies the 10 skills to ~/.claude/skills
```

Then in Claude Code type e.g. `/seo-intent-mapper` — or just describe the task and let the skill description trigger it.

Project-only install instead: copy `skills/*` into your project's `.claude/skills/`.

## The 10 skills

| Command | Skill | What it does |
|---|---|---|
| `/seo-intent-mapper` | SEO Intent Mapper | Maps target queries to search intent and the page type that satisfies it. Use before writing or restructuring pages so content matches what searchers want. |
| `/keyword-cluster-planner` | Keyword Cluster Planner | Groups related keywords into topic clusters with a pillar page and supporting posts. Use when planning content architecture for a blog or resource hub. |
| `/social-caption-batch-builder` | Social Caption Batch Builder | Turns one content idea into platform-specific captions with hooks and calls to action. Use when repurposing a post, video, or announcement across channels. |
| `/landing-page-message-matcher` | Landing Page Message Matcher | Audits a landing page for message match between ad promise, headline, and call to action. Use when traffic arrives but conversions disappoint. |
| `/email-sequence-architect` | Email Sequence Architect | Designs a multi-email sequence with purpose, timing, and subject lines per message. Use for onboarding, launches, or re-engagement campaigns. |
| `/competitor-angle-auditor` | Competitor Angle Auditor | Compares competitor messaging angles to find crowded claims and open positioning space. Use before a rebrand, launch, or campaign planning session. |
| `/content-calendar-prioritizer` | Content Calendar Prioritizer | Ranks content ideas by audience value, effort, and timeliness into a realistic calendar. Use when ideas outnumber the team's capacity to publish. |
| `/product-launch-storyteller` | Product Launch Storyteller | Shapes a launch narrative from problem, tension, and product proof for announcements. Use when a feature list needs to become a story people remember. |
| `/ad-copy-test-designer` | Ad Copy Test Designer | Designs structured ad copy variants that test one variable at a time. Use when running small-budget tests and wanting learnable results. |
| `/community-reply-playbook` | Community Reply Playbook | Builds reply templates for common community questions, praise, and complaints. Use when a small team answers comments and needs consistent, human tone. |

## Also inside

- `.claude/agents/marketing-specialist.md` — a subagent that routes work to these 10 skills.
- `.claude/commands/marketing.md` — a `/marketing` command that picks the right skill for your task.
- `.claude-plugin/plugin.json` — plugin manifest for Claude Code plugin installs.
- `index.html` — offline catalog page listing every skill with copy-ready install commands.
- `tests/test.js` — validation suite (frontmatter rules, uniqueness, structure). Run `node tests/test.js`.

## Honest limits

Skills are instructions, not new model abilities or tools. They cannot browse, run code or access accounts unless your Claude setup already can. Quality still depends on the inputs you give; each skill says what it needs and refuses to invent the rest.

Free to use, modify and share. No account, no tracking, no uploads.
