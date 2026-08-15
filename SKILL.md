---
name: product-design-portfolio
description: Helps product designers plan, write, and polish portfolio content for Notion, Webflow, and Framer. Covers case study structure, site architecture, visual design guidance, and interview prep. Use when the user is building or improving a design portfolio, writing case studies, choosing projects to showcase, or preparing to present work in interviews.
---

# Product Design Portfolio

## Quick start

When helping a designer build or improve their portfolio:

1. **Clarify goal** — job search, freelance, or personal brand; target role (product, UX, UI, research).
2. **Audit work** — 3–5 strongest projects; deprioritize school exercises and unfinished concepts unless they show rare skill.
3. **Choose platform** — Notion (fast, content-first), Framer (design-led, interactive), Webflow (custom layout, CMS).
4. **Build structure** — home → selected work → case studies → about → contact.
5. **Write case studies** — use [case-study-template.md](case-study-template.md).
6. **Polish visuals** — typography, spacing, imagery, and motion (platform-specific below).
7. **Prep for interviews** — 2-minute and 10-minute project narratives.

Default to **content and structure first**, then platform implementation.

---

## Discovery questions

Ask only what you need:

- Target role and seniority?
- Platform: Notion, Framer, or Webflow?
- Existing URL or starting from scratch?
- How many projects, and which are strongest?
- Constraints: timeline, NDA, no metrics, team-only credit?

If the user already attached project files or links, read them before proposing structure.

---

## Portfolio site structure

### Recommended pages

| Page | Purpose |
|------|---------|
| **Home** | One-line positioning, 2–3 hero projects, clear CTA |
| **Work** | Grid of 3–5 case studies with consistent thumbnails |
| **Case study** | Full narrative per project (see template) |
| **About** | Background, strengths, tools, optional photo |
| **Contact** | Email, LinkedIn, Calendly, or simple form |

### Home page checklist

- [ ] Headline states *who you are* and *what you do* (not "Hi, I'm…" alone)
- [ ] Subhead adds differentiation (industry, craft, or outcome focus)
- [ ] 2–3 featured projects above the fold
- [ ] Thumbnails are consistent aspect ratio and quality
- [ ] One primary CTA (View work / Get in touch)
- [ ] Mobile layout tested

### Project selection criteria

Prioritize projects that show:

1. **End-to-end thinking** — problem → research → decisions → outcome
2. **Your contribution** — explicit "I" vs "we" when team work
3. **Visual craft** — UI quality, hierarchy, polish
4. **Impact** — metrics, quotes, or clear before/after when possible
5. **Role fit** — match target job (B2B SaaS, mobile, design systems, etc.)

Deprioritize: generic bootcamp apps, duplicate project types, work you can't explain in an interview.

---

## Case study workflow

Copy and track progress:

```
Portfolio progress:
- [ ] Project selected and scoped
- [ ] Outline approved (problem, role, process, outcome)
- [ ] Draft written (rough is fine)
- [ ] Visuals selected (hero, flows, UI highlights)
- [ ] Edit for clarity and length
- [ ] Interview narrative prepared
```

### Writing rules

- **Lead with context**, not tools ("Fintech app for first-time investors" not "Figma, 8 weeks").
- **Show decisions**, not just deliverables — include alternatives considered and why you chose one path.
- **Be honest about constraints** — NDAs, team size, limited data; describe process without leaking confidential details.
- **Keep length scannable** — short paragraphs, subheads, pull quotes; aim for 800–1500 words unless the project is flagship.
- **Credit the team** — your role should be obvious in the first two paragraphs.

Full section template: [case-study-template.md](case-study-template.md)

---

## Visual design guidance

Apply after content exists. Favor restraint over decoration.

### Typography

- One display or heading font + one body font (or a single family with weight contrast)
- Body: 16–18px equivalent; line height ~1.5–1.6
- Limit to 2–3 heading levels on case study pages

### Layout & spacing

- Consistent grid; generous whitespace between sections
- Case study width: ~680–800px for reading; full-bleed for hero and UI galleries
- Align thumbnails and image captions across all projects

### Imagery

- Hero: strongest single screen or before/after
- Include: user flow, key screens, detail crops (components, states, edge cases)
- Annotate complex flows lightly if needed; avoid walls of undifferentiated screens
- Export @2x; compress for web; consistent device frames or none — don't mix styles

### Motion (Framer / Webflow)

- Subtle scroll reveals or hover on project cards only
- No motion that delays reading case study content
- Prototype embeds: one per case study max unless the interaction *is* the story

### Platform notes

**Notion**
- Use linked database for Work grid; template buttons for case study pages
- Toggle blocks for long process sections; callouts for outcomes and quotes
- Limit custom CSS unless user wants a public Notion site with Super/Potion

**Framer**
- Start from a minimal portfolio template; customize type and color tokens first
- CMS for case studies if more than 5 projects
- Use components for project cards and section headers

**Webflow**
- Define styles (headings, body, captions) before building pages
- CMS Collection for case studies with consistent fields (role, timeline, tools, outcome)
- Use interactions sparingly on project hover and page load

---

## Interview prep

For each featured project, prepare:

### 2-minute version

1. What was the problem and for whom?
2. What was your role?
3. One key decision you drove
4. Outcome or learning

### 10-minute version

Add: research insight, iteration, collaboration, tradeoffs, what you'd do differently.

### Common interview prompts

Help the user rehearse answers for:

- "Walk me through this project."
- "What would you do differently?"
- "How did you work with PM / eng / stakeholders?"
- "How did you measure success?"
- "Tell me about a disagreement and how you resolved it."

Format practice answers as bullet talking points, not scripts to memorize.

---

## Agent behavior

- **Propose before rewriting** — share outline or structure; get alignment before full drafts unless user says "just write it."
- **Match their voice** — ask for 1–2 writing samples or an existing case study if tone matters.
- **Flag gaps** — missing outcome, unclear role, or weak visuals; suggest what to add or mock up.
- **NDA-safe language** — anonymize company/product names when needed; focus on process and patterns.
- **Don't over-design in chat** — deliver copy, structure, and specs; platform build stays in Notion/Framer/Webflow unless user asks for exportable HTML/CSS.

---

## Output formats

### Case study outline (default first deliverable)

```markdown
# [Project name]

## One-line summary
[Problem + outcome in one sentence]

## Context
- Company/product:
- Timeline:
- Team:
- Your role:

## Problem
[2–3 sentences]

## Process (section list)
- Research / discovery
- Insights
- Exploration
- Design decisions
- Validation

## Outcome
[Metrics, launch, learnings]

## Visuals needed
- [ ] Hero
- [ ] Flow
- [ ] Key screens
- [ ] Detail crops
```

### Site map deliverable

```markdown
# Portfolio site map

## Pages
- Home — [purpose + key blocks]
- Work — [number of projects]
- About — [key points]
- Contact — [CTA type]

## Featured projects (order)
1. [Name] — why featured
2. ...
```

---

## Additional resources

- Case study section template: [case-study-template.md](case-study-template.md)
- Before/after examples: [examples.md](examples.md)
