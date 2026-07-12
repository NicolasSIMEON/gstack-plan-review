---
name: gstack
description: Router for the gstack planning & review skills. Sends a request to the right planning/review skill (office-hours, spec, plan reviews, code/design/devex review, security, retro, autoplan).
allowed-tools:
  - Read
  - AskUserQuestion
---

# gstack (router)

## When to invoke this skill

Use when the user mentions gstack without naming a specific skill, or asks "which
gstack skill fits this?". This router's only job is to send the request to the right
planning or review skill available in this plugin.

## Route first

Match the request to a skill below and **invoke it via the Skill tool**. Don't answer
ad-hoc when a skill exists — the skill has the structured workflow, checklists, and
quality gates. When in doubt, invoke the skill. If nothing matches, answer directly.

**Planning**
- New idea, "is this worth building", brainstorm, pitch a concept → invoke `office-hours`
- Spec something out, file an issue, write a ticket, "backlog item" → invoke `spec`
- Strategy, scope, ambition, "think bigger", "what should we build" → invoke `plan-ceo-review`
- Review architecture, lock in the plan, "does this design make sense" → invoke `plan-eng-review`
- Review the design of a plan → invoke `plan-design-review`
- Developer experience of a plan, API/CLI/SDK design → invoke `plan-devex-review`
- Design system, brand, visual identity, "how should this look" → invoke `design-consultation`
- Want all plan reviews done automatically, "review everything" → invoke `autoplan`

**Review**
- Review code, check the diff, pre-merge review, "look at my changes" → invoke `review`
- Visual polish, design audit of a UI, "this looks off" → invoke `design-review`
- Audit the developer experience, time-to-hello-world → invoke `devex-review`
- Security, OWASP, STRIDE, vulnerabilities, "is this secure" → invoke `cso`
- Weekly retro, "what did we ship", "how'd we do" → invoke `retro`

> Note: this is the Cowork subset of gstack (planning & review only). Tooling skills
> that need a browser or deploy access — `/browse`, `/qa`, `/ship`, `/investigate`,
> `/canary`, `/benchmark`, `/make-pdf` — are not part of this plugin. For those, use
> gstack in a local Claude Code session.
