# Distill Book

> A Claude Code skill that turns books into actionable material — not summaries.

**`distill-book`** classifies any book into one of 7 archetypes and applies a specialized distillation template to each. Philosophy books get philosophy treatment. Strategy books get strategy treatment. Biographies get biography treatment. No more forcing *Meditations* into a 4-week habit plan.

---

## Why this exists

Most book-summary tools treat every book the same way: bullet points, key quotes, maybe a "5 takeaways" list. This works fine for productivity books like *Atomic Habits* — books where the author literally hands you a system to execute.

It fails for almost everything else.

- Force *Meditations* by Marcus Aurelius into a "Week 1 setup / Week 2 habit" framework and you've drained the philosophy out of it. Stoic insights are meant to be internalized, not checklisted.
- Pull "5–7 non-negotiable principles" from *Shoe Dog* and you've turned Phil Knight's specific, contextual decisions into generic advice that applies to nobody.
- Apply a "daily checklist" to *Thinking, Fast and Slow* and you've completely missed the point of mental models.
- Try a "4-week implementation plan" on *Good Strategy Bad Strategy* and you'll produce nothing useful, because strategy is about diagnosis and decision, not routine.

**Different book archetypes need different extraction strategies.** A one-size-fits-all template is a one-size-fits-none template.

This skill fixes that.

---

## The 7 archetypes

| # | Archetype | What the skill produces | Canonical examples |
|---|-----------|-------------------------|--------------------|
| **T1** | **Productivity / Operating System** | Step-by-step workflow, 4-week implementation plan, pocket checklists (daily/weekly/monthly) | *GTD*, *Atomic Habits*, *Deep Work*, *The 4 Disciplines of Execution* |
| **T2** | **Strategy / Decision** | Frameworks with guiding questions, stress-test prompts, decision matrices, red-flag triggers | *Good Strategy Bad Strategy*, *Zero to One*, *Playing to Win* |
| **T3** | **Mental Models / Thinking** | Model catalog with triggers, bias countermeasures, pocket cheatsheet, self-diagnosis questions | *Thinking, Fast and Slow*, *Seeking Wisdom*, *Superforecasting* |
| **T4** | **Leadership / Management** | Situational playbook, literal scripts for hard conversations, meeting rituals, early red flags | *High Output Management*, *Extreme Ownership*, *Radical Candor* |
| **T5** | **Sales / Negotiation / Persuasion** | Tactic table with exact phrases, defenses against the same tactics, role-play scenarios | *Influence*, *Never Split the Difference*, *SPIN Selling* |
| **T6** | **Biography / Case Study** | Decision patterns, inflection points, implicit principles, anti-romanticization warnings | *Shoe Dog*, *Elon Musk*, *The Everything Store* |
| **T7** | **Philosophy / Mindset** | Heuristics, reframes for common situations, reflection questions (**no execution plan**) | *Meditations*, *Antifragile*, *The Obstacle is the Way* |

Each template ends with a **closing question** designed to push the user from reading to action — because the whole point is to do something with the book, not just feel smart about having read it.

---

## Who this is for

- **Knowledge workers** who read a lot and want to extract the applicable parts without re-reading
- **Leaders and managers** looking for situational playbooks they can use this week
- **Founders and operators** who treat books as strategic inputs, not entertainment
- **Strategic thinkers** who want frameworks they can actually apply to real decisions
- **Lifelong learners** frustrated with "book summary" apps that flatten every genre into the same format
- **Anyone using Claude Code** who wants structured, actionable extraction from their reading

If you've ever finished a book feeling like you got something valuable but couldn't articulate what, this skill is for you. It forces the book into a shape you can actually use.

---

## Features

- **7 archetype templates** — not one generic template
- **Automatic classification** with user override — if the skill misclassifies, say "treat it as a strategy book" and it will
- **Hybrid book handling** — identifies primary + secondary archetypes (e.g., *Antifragile* = strategy + philosophy)
- **Context adaptation** — reads your `CLAUDE.md` if present to tailor the "Adaptation" section to your role, or accepts inline context ("I'm a PM at a SaaS startup")
- **Optional saving** — outputs markdown files you can keep in version control, pipe to Obsidian, or feed to NotebookLM
- **Anti-pattern warnings** — explicit guards against the common failure mode of each archetype (e.g., T7 explicitly forbids turning philosophy into checklists)
- **Transparent classification** — the skill tells you which archetype it chose and why, and lets you override before generating anything
- **Terminology preserved** — uses the author's actual terms (e.g., "Inbox", "Tactical Empathy", "Commander's Intent") and defines them inline

---

## Installation

### Option A: Clone directly into your Claude Code skills directory

```bash
git clone https://github.com/edgarmrueda-alt/distill-book.git ~/.claude/skills/distill-book
```

On Windows (git-bash):

```bash
git clone https://github.com/edgarmrueda-alt/distill-book.git "$HOME/.claude/skills/distill-book"
```

### Option B: Manual install

1. Download `SKILL.md` from this repository.
2. Create the directory: `~/.claude/skills/distill-book/`
3. Place `SKILL.md` inside.

### Verify installation

In a Claude Code session, ask:

```
what skills do I have available?
```

You should see `distill-book` in the list. Or simply try it:

```
distill Atomic Habits
```

---

## Usage

### Basic

```
distill Atomic Habits
```

Claude will:
1. Classify it as T1 (Productivity)
2. Tell you the classification and let you override
3. Apply the productivity template
4. Ask a closing question
5. Offer to save the output

### With inline context

```
distill Good Strategy Bad Strategy — I'm a product manager at a SaaS startup deciding whether to expand into enterprise
```

The "Adaptation" section will be tailored to your specific situation instead of generic advice.

### With type override

```
distill Thinking Fast and Slow but treat it as a leadership book
```

Useful when a book has a secondary archetype you want to emphasize for a specific situation.

### With pasted content

```
distill this book: [paste full text or PDF path]
```

For obscure, recent, or non-English books Claude may not have strong knowledge of.

### With project context from CLAUDE.md

If you have a `CLAUDE.md` file in your current working directory, the skill reads it automatically and uses it to tailor the "Adaptation" section. No need to repeat your context every time.

### With custom save location

After generation, when asked "Save this distillation?", you can say:

```
yes, but save to ~/notes/books/
```

And the skill will create the directory if needed.

---

## What you actually get

Here's what the skill produces for a T4 (Leadership) book like *Extreme Ownership*:

1. **Author's philosophy of leadership** — 3 sentences
2. **Non-negotiable principles** — 5–7 bullets
3. **Situational playbook** — a table of 8–12 common situations with recommended actions and rationale
4. **Scripts for hard conversations** — literal phrases you can adapt for feedback, delegation, accountability, public recognition
5. **Rituals and meetings** — concrete formats and cadences (e.g., "Daily Tactical Brief, 10 min, standing, no laptops")
6. **Early red flags** — signals something is wrong before it blows up
7. **Classic lethal errors**
8. **4-week behavioral change plan** — adapted to your actual team if you provided context

Plus a closing question: "Which situation with your team would you like to convert into an SOP first?"

For a T7 (Philosophy) book like *Meditations*, you get a completely different shape: heuristics, reframes, reflection questions — and an **explicit warning** against turning it into a 4-week checklist.

This is the whole point: **the output shape matches the book's actual shape.**

---

## Customization

The skill is a single markdown file (`SKILL.md`). Fork it, edit the templates, add your own archetype — it's all plain text, no code, no build step.

Common customizations:

- **Save location**: change the default in Phase 4 from `~/distilled-books/` to wherever you keep notes
- **Context source**: change Phase 2 to read from a different file (e.g., `~/.config/my-context.md`)
- **Output language**: translate the templates if you want output in a language other than English
- **Add an archetype**: append a T8 for a genre you care about (e.g., T8 Technical / Textbook, T8 Science / Research)
- **Routing to a knowledge base**: modify Phase 4 to route distilled books to topic folders (e.g., T4 leadership books go to `~/notes/leadership/`)

The router-and-templates pattern makes extending the skill straightforward. If you build something useful, consider opening a PR.

---

## Philosophy (why the skill is structured this way)

The skill deliberately resists three temptations that kill most book-summary tools:

1. **The "single template" temptation**: one beautiful 8-section format that works for everything. It doesn't. The shape of a biography is not the shape of a philosophy book.

2. **The "more content" temptation**: longer output = more value. Wrong. Distillation means compression with retention. The goal is what you can apply, not what you can print.

3. **The "neutral summarizer" temptation**: the skill refuses to be a neutral summarizer. It acts as an *implementation consultant*. It tells you what to do, not what the book says.

These three constraints are why each template is opinionated, why closing questions are mandatory, and why the T7 philosophy template explicitly forbids forcing execution plans.

---

## Contributing

PRs welcome for:

- New archetypes with clear, non-overlapping use cases and canonical examples
- Improved classification signals (especially for edge cases)
- Better closing questions (the ones that actually push action)
- Additional "special cases" (hybrid books, technical references, non-Western philosophy, etc.)
- Translation to other languages (maintain one file per language in subdirectories)

Please keep the core philosophy intact: **each archetype has its own shape; do not collapse them into one generic template.**

---

## FAQ

**Q: Does this work with any language model?**
A: This is specifically a Claude Code skill. The frontmatter format and skill-loading mechanism are Claude Code conventions. You could adapt the templates to other systems, but the install instructions assume Claude Code.

**Q: Can I use this without Claude Code?**
A: You can copy-paste the template prompts from `SKILL.md` into any chat interface (Claude.ai, ChatGPT, etc.) and get similar results, but you lose the automatic classification and context loading.

**Q: What if my book doesn't fit any archetype?**
A: Check "Special cases" in `SKILL.md`. For truly unusual books, override the classification with "treat it as T[N]" or provide pasted content. If a new archetype would genuinely serve others, open a PR.

**Q: Does the skill read my whole Claude Code project?**
A: Only `CLAUDE.md` in the current working directory, and only for the "Adaptation" section. It does not scan your codebase.

**Q: Can I save in a different format (JSON, YAML)?**
A: The skill saves markdown by default. Fork `SKILL.md` and change Phase 4 if you want a different format.

---

## License

MIT — see [LICENSE](LICENSE).

---

## Acknowledgments

Built as a Claude Code skill. The 7-archetype taxonomy emerged from frustration with "one template fits all" book summary tools that produced mediocre output for any genre that wasn't strict productivity. The core insight: *Meditations*, *Shoe Dog*, and *GTD* should never be summarized the same way — and now they aren't.
