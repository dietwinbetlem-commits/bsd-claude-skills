---
name: skill-creator
description: Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to test a skill, benchmark skill performance with variance analysis, or optimize a skill's description for better triggering accuracy.
---

# Skill Creator

A skill for creating new skills and iteratively improving them.

At a high level, the process of creating a skill goes like this:

- Decide what you want the skill to do and roughly how it should do it
- Write a draft of the skill
- Create a few test prompts and run claude-with-access-to-the-skill on them
- Help the user evaluate the results both qualitatively and quantitatively
  - While the runs happen in the background, draft some quantitative evals if there aren't any (if there are some, you can either use as is or modify if you feel something needs to change about them). Then explain them to the user (or if they already existed, explain the ones that already exist)
  - Use the `eval-viewer/generate_review.py` script to show the user the results for them to look at, and also let them look at the quantitative metrics
- Rewrite the skill based on feedback from the user's evaluation of the results (and also if there are any glaring flaws that become apparent from the quantitative benchmarks)
- Repeat until you're satisfied
- Expand the test set and try again at larger scale

Your job when using this skill is to figure out where the user is in this process and then jump in and help them progress through these stages.

## Communicating with the user

Pay attention to context cues to understand how to phrase your communication. The default case:

- "evaluation" and "benchmark" are borderline, but OK
- for "JSON" and "assertion" you want to see serious cues from the user that they know what those things are before using them without explaining them

## Creating a skill

### Capture Intent

1. What should this skill enable Claude to do?
2. When should this skill trigger? (what user phrases/contexts)
3. What's the expected output format?
4. Should we set up test cases to verify the skill works?

### Write the SKILL.md

- **name**: Skill identifier
- **description**: When to trigger, what it does — include both what the skill does AND specific contexts for when to use it. Make descriptions slightly "pushy" to combat undertriggering.
- **the rest of the skill**

### Skill Writing Guide

#### Anatomy of a Skill

```
skill-name/
├── SKILL.md (required)
│   ├── YAML frontmatter (name, description required)
│   └── Markdown instructions
└── Bundled Resources (optional)
    ├── scripts/    - Executable code for deterministic/repetitive tasks
    ├── references/ - Docs loaded into context as needed
    └── assets/     - Files used in output (templates, icons, fonts)
```

Keep SKILL.md under 500 lines. Reference files clearly from SKILL.md with guidance on when to read them.

#### Writing Patterns

- Use imperative form in instructions
- Explain the **why** behind everything — today's LLMs are smart and respond better to reasoning than rigid MUSTs
- Keep prompts lean — remove things that aren't pulling their weight
- If you find yourself writing ALWAYS or NEVER in all caps, reframe and explain the reasoning instead

## Running and evaluating test cases (Claude Code only)

Put results in `<skill-name>-workspace/` as a sibling to the skill directory. Organize by iteration (`iteration-1/`, `iteration-2/`, etc.).

For each test case, spawn two subagents in the same turn — one with the skill, one without (baseline). Launch everything at once.

While runs are in progress, draft quantitative assertions. Good assertions are objectively verifiable and have descriptive names.

After runs complete:
1. Grade each run
2. Aggregate into benchmark: `python -m scripts.aggregate_benchmark <workspace>/iteration-N --skill-name <name>`
3. Launch viewer: `python <skill-creator-path>/eval-viewer/generate_review.py <workspace>/iteration-N --skill-name "my-skill" --benchmark <workspace>/iteration-N/benchmark.json`

## Improving the skill

1. Generalize from the feedback — don't overfit to specific examples
2. Keep the prompt lean — remove unproductive steps
3. Explain the why — transmit understanding, not just instructions
4. Look for repeated work across test cases — bundle common scripts

## Description Optimization (Claude Code only — requires `claude -p` CLI)

After the skill is done, run the optimization loop:

```bash
python -m scripts.run_loop \
  --eval-set <path-to-trigger-eval.json> \
  --skill-path <path-to-skill> \
  --model <model-id> \
  --max-iterations 5 \
  --verbose
```

This auto-optimizes the description for triggering accuracy.

## Claude.ai-specific instructions

- No subagents: run test cases one at a time, follow the skill's instructions yourself
- No browser viewer: present results directly in conversation
- No quantitative benchmarking: focus on qualitative feedback
- Description optimization: not available (requires `claude -p` CLI)
- Packaging: works if Python is available locally

## Notes for BSD Advies context

- Claude Code is installed and available — full skill-creator functionality works
- Use `claude -p` for description optimization
- Skills repo: this repository (`bsd-claude-skills`)
- Lucidchart skill is in `skills/lucidchart/SKILL.md`
