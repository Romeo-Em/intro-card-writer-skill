---
name: intro-card-content
description: Write the left-side content for Vault UI empty-state intro cards (title, badges, description, three benefit bullets, actions, diagram caption). Use when drafting or reviewing first-time-user intro/welcome card copy for a feature such as ACL policies, auth methods, namespaces, or secrets engines.
---

# Intro Card Content

Use this skill to write the copy for an empty-state intro card shown to
first-time users. The card has content on the left and a diagram on the
right. This skill covers the text only, plus a one-line caption for the
diagram. It does not design the diagram.

## Two card styles

Existing cards follow one of two styles. Pick one and stay consistent
within a card.

- **Welcome style** (ACL policies, auth methods, namespaces, secrets
  engines): `Welcome to <Feature>` title, badges directly under the
  title, bullets that bold key phrases inside a sentence. Best for core,
  foundational features.
- **Task style** (replication, OIDC, SCIM, snapshot recovery, agent
  registry): an outcome-led title, description, then an `Enterprise`
  badge, and bullets that open with a bold action phrase. Best for
  Enterprise or advanced features where the user is trying to achieve a
  specific outcome.

Default to Welcome style for core engines and the Task style for
Enterprise or advanced features, unless the user specifies otherwise.

## Anatomy (top to bottom)

1. **Title**
2. **Badges** (optional, short labels; in Task style they follow the
   description)
3. **Description**: 1-2 sentences
4. **Three benefit bullets**: each has an icon, with bold key phrases
5. **Actions**: primary button, `Skip`, `View documentation`
6. **Diagram caption**: one sentence under the diagram

## Rules by element

### Title
- Default: `Welcome to <Feature name>` (for example, `Welcome to Namespaces`).
- Use the feature's UI name, with the same capitalization as the nav.
- Task style: start with a verb that names the outcome, not the
  feature. Patterns in use:
  - `Set up <thing>` (`Set up performance replication`,
    `Set up disaster recovery replication`)
  - `<Verb> <outcome>` (`Restore supported paths from a snapshot`,
    `Automate identity provisioning with SCIM`,
    `Let client apps sign in users through Vault`)
  - `Register and govern AI agent identities in Vault`,
    `Build on identity you already trust`
- Keep outcome-led titles under ~8 words. Do not use a full stop.

### Badges
- `Setup time: N min`: use 15 or 30 min. Ask or estimate for the full
  first-run flow, not just the first click. Used on Welcome-style
  cards; Task-style Enterprise cards usually omit it.
- `Optional`: for features most clusters can run without.
- `Beta`, `Enterprise`: reflect the real release status and edition.
  Every Enterprise-only feature must carry the `Enterprise` badge.
- Maximum of three. Do not invent badges.

### Description
- One or two sentences, about 20-35 words.
- Say **what it is** and **what it lets the user do**. Start with the
  feature as the subject (`Policies govern...`, `Namespaces let you...`,
  `Auth methods securely verify...`).
- Plain language. No marketing adjectives. Define jargon the first time
  (`SCIM (System for Cross-domain Identity Management)`).
- Task style: state the outcome first, then the mechanism
  (`Recover deleted or changed supported secrets from a Raft snapshot.`).
  If a supported-types or configuration-method note matters, add it as a
  second short sentence.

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

Task style bullets: open with a **bold action phrase** (verb first), then
a short clause that says why or how. They do not need to follow the
value / how / prerequisite order, but still use exactly three and keep
each to 1-2 lines. Examples:
- `**Configure a recovery secondary** so it stays synchronized with the
  primary and ready for failover.`
- `**Automatically deprovision users** when removed from your IdP,
  reducing the window where access could be retained inappropriately.`
- `**Limit replication when needed** with path filters and local mounts
  for region-specific data boundaries.`
When a rule matters, lead with it in bold as a full statement
(`**No entity can authenticate until you attach an assignment.**`).
Use backticks for literal values such as `allow_all`.

Variant: a bold sub-heading per bullet (as in the SPIFFE card) is
acceptable when the card has a section title like `Built for workload
identity`. Keep the heading to 2-4 words and the body to one sentence.

### Actions
- Primary button: a verb plus the object (`Create a policy`,
  `Enable a new method`, `Enable a Secret engine`, `Register via CLI`).
  Use `Guided start` or `Get started` only when a wizard exists.
- Name the real setup path. If setup happens outside the UI, say so:
  `Configure via Terraform`, `Register via CLI`. Other labels in use:
  `Create DR cluster`, `Enable replication`, `Upload snapshot`,
  `Configure OIDC Provider`.
- Include `Skip` (secondary) and `View documentation` (link). Both
  external-opening actions (CLI, Terraform, docs) get the external-link
  icon.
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

**Performance replication** (Task style)
- Title: Set up performance replication. Badge: Enterprise
- Description: Performance replication connects Vault clusters across
  regions so workloads can use nearby clusters while shared Vault state
  stays synchronized from the primary.
- Bullets: **Replicate shared Vault state** from the primary to
  secondaries; **Serve most client requests nearby** while each cluster
  keeps its own tokens and leases; **Limit replication when needed** with
  path filters and local mounts.
- Action: `Enable replication`

**Disaster recovery replication** (Task style)
- Title: Set up disaster recovery replication. Badge: Enterprise
- Bullets: **Configure a recovery secondary**; **Generate required DR
  operation tokens**; promote the secondary with a **DR operation token**
  so failover remains a controlled administrative action.
- Action: `Create DR cluster`

**SCIM** (Task style)
- Title: Automate identity provisioning with SCIM. Badge: Enterprise
- Bullets: **Automatically provision and deprovision** users from your
  IdP; **Automatically deprovision users** when removed; **Sync group
  membership** without per user configuration.
- Action: `Configure via Terraform` (external)

**OIDC provider** (Task style, no badge)
- Title: Let client apps sign in users through Vault
- Bullets lead with a rule: **No entity can authenticate until you
  attach an assignment.**; **Each namespace has its own default provider
  and key.**
- Action: `Configure OIDC Provider`

**Snapshot recovery** (Task style)
- Title: Restore supported paths from a snapshot. Badge: Enterprise
- Action: `Upload snapshot`
