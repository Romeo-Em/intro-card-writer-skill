---
name: intro-card-content
description: Write the left-side content for Vault UI empty-state intro cards (title, badges, description, three benefit bullets, actions, diagram caption). Use when drafting or reviewing first-time-user intro/welcome card copy for a feature such as ACL policies, auth methods, namespaces, or secrets engines.
---

# Intro Card Content

Use this skill to write the copy for an empty-state intro card shown to
first-time users. The card has content on the left and a diagram on the
right. This skill covers the text only, plus a one-line caption for the
diagram. It does not design the diagram.

## Anatomy (top to bottom)

1. **Title**
2. **Badges** (optional, short labels)
3. **Description**: 1-2 sentences
4. **Three benefit bullets**: each has an icon, with bold key phrases
5. **Actions**: primary button, `Skip`, `View documentation`
6. **Diagram caption**: one sentence under the diagram

## Rules by element

### Title
- Default: `Welcome to <Feature name>` (for example, `Welcome to Namespaces`).
- Use the feature's UI name, with the same capitalization as the nav.
- For new or marquee features, an outcome-led title is allowed
  (`Register and govern AI agent identities in Vault`,
  `Build on identity you already trust`). Keep it under ~8 words.

### Badges
- `Setup time: N min`: use 15 or 30 min. Ask or estimate for the full
  first-run flow, not just the first click.
- `Optional`: for features most clusters can run without.
- `Beta`, `Enterprise`: reflect the real release status and edition.
- Maximum of three. Do not invent badges.

### Description
- One or two sentences, about 20-35 words.
- Say **what it is** and **what it lets the user do**. Start with the
  feature as the subject (`Policies govern...`, `Namespaces let you...`,
  `Auth methods securely verify...`).
- Plain language. No marketing adjectives. Define jargon the first time.

### Three bullets
Always exactly three. Each is 1-2 lines (about 15-30 words), and each
does one job. Use this order of intent:

1. **Value**: what the user gets or the principle it enforces
   (least privilege, isolation, dynamic credentials).
2. **How it works**: the concept or structure that matters
   (separate paths, hierarchical, unique path per engine).
3. **Prerequisite or caution**: what they need before starting, or
   when not to use it (`You'll need a privileged token`,
   `Should not be used like folders`, `Do not mix them`).

Formatting:
- Bold 1-3 key phrases per bullet, not whole sentences
  (`**least privilege**`, `**separate logical partitions**`).
- Address the user as "you" only when it is a prerequisite.
- Include concrete examples in parentheses (`LDAP, Okta`, `KV`, `AppRole`).
- Suggest an icon per bullet by meaning (shield, globe, lock,
  database, building, user). Icon choice is a hint for design.

Variant: a bold sub-heading per bullet (as in the SPIFFE card) is
acceptable when the card has a section title like `Built for workload
identity`. Keep the heading to 2-4 words and the body to one sentence.

### Actions
- Primary button: a verb plus the object (`Create a policy`,
  `Enable a new method`, `Enable a Secret engine`, `Register via CLI`).
  Use `Guided start` or `Get started` only when a wizard exists.
- Always include `Skip` (secondary) and `View documentation` (link).
- Do not add more than one primary action.

### Diagram caption
- One sentence, under 25 words, restating the diagram's takeaway
  (`Policy works as a checkpoint to determine...`).
- Do not repeat the description.

## Voice

- Sentence case everywhere except the feature name.
- Present tense, active voice, no exclamation marks.
- Direct and operational, written for an operator setting up Vault.
- Be accurate about Vault behavior. Check claims against the docs
  before writing a bullet that states a rule or limit.
- Avoid: "powerful", "seamless", "easily", "simply", "robust".

## Workflow

1. Gather inputs: feature name, one-sentence purpose, who uses it,
   edition/release status, setup time, primary action, docs URL.
   Ask for any that are missing rather than guessing.
2. Draft in the output format below.
3. Self-check against the checklist.
4. Offer one alternative for the description or a weak bullet only if
   asked.

## Output format

```
Title: ...
Badges: Setup time: 15 min | Optional
Description: ...
Bullets:
1. [icon: shield] ...
2. [icon: globe] ...
3. [icon: lock] ...
Primary action: ...
Secondary: Skip
Link: View documentation
Diagram caption: ...
```

## Checklist

- [ ] Title matches the feature's nav name
- [ ] Description is at most 2 sentences and says what it is plus what it does
- [ ] Exactly three bullets: value, how it works, prerequisite/caution
- [ ] Bold used only on key phrases
- [ ] Primary button is a verb plus object; `Skip` and docs link present
- [ ] Badges are accurate (time, Optional, Beta, Enterprise)
- [ ] No filler words, no exclamation marks
- [ ] Caption does not repeat the description

## Reference examples

**ACL Policies**
- Description: Policies govern the behavior of all users, tokens, and
  entities by defining the rules (ACLs) that explicitly grant or forbid
  access to specific paths and operations within Vault.
- Bullets: ensure the principle of **least privilege**; policies apply
  **hierarchically** in multi-tenant environments; you'll need a
  **privileged token** (such as Root) to write the cluster-wide policy.
- Action: `Create a policy`

**Namespaces**
- Description: Namespaces let you create secure, isolated environments
  where independent teams can manage their own secrets engines, auth
  methods, and policies within a single Vault cluster.
- Bullets: use for multi-tenancy with strict **administrative and
  configuration isolation**; segment into **separate logical partitions**;
  should not be used like folders, use for **large-scale, highly-regulated**
  environments.
- Badges: Setup time: 15 min, Optional. Action: `Guided start`

**Secrets engines**
- Description: Secrets engines in Vault securely manage, store, and
  dynamically generate secrets, certificates, and encryption keys.
- Bullets: store **static** passwords (KV) or generate dynamic,
  time-limited credentials; one cluster can host multiple instances with
  a **unique path**; to generate **dynamic credentials** you'll need a
  privileged account on the target system.
- Action: `Enable a Secret engine`
