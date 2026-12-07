
# Intro card writer skill

An agent skill for writing the content of empty-state intro cards shown to
first-time users in the Vault UI. Each card has content on the left and a
diagram on the right. This skill covers the left-side text and a one-line
diagram caption. It does not design the diagram.

## What it produces
<img width="1035" height="616" alt="SPIFFE" src="https://github.com/user-attachments/assets/63394514-b24f-44ce-9c1a-42104ed6f399" />

- Title (for example, `Welcome to Namespaces`)
- Badges (setup time, Optional, Beta, Enterprise)
- A 1-2 sentence description
- Three benefit bullets: value, how it works, prerequisite or caution
- Actions: a primary button, `Skip`, and `View documentation`
- A diagram caption

## Install

Copy `SKILL.md` into a skill folder your agent reads, for example:

```sh
mkdir -p ~/.agents/skills/intro-card-content
cp SKILL.md ~/.agents/skills/intro-card-content/SKILL.md
```

## Use

Ask your agent to write an intro card for a feature and give it:

- Feature name and a one-sentence purpose
- Edition and release status
- Setup time
- Primary action
- Docs URL

The skill asks for anything missing, then returns the card copy in a fixed
format and checks it against a checklist.

## Files

- `SKILL.md`: the skill, with rules, output format, checklist, and examples
