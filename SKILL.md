---
name: distill-book
description: "Distills any book into actionable material tailored to the user's context. Automatically classifies the book into one of 7 archetypes (productivity, strategy, mental models, leadership, sales, biography, philosophy) and applies a specialized distillation template for each type. Use when the user mentions a book and wants operational lessons, decision frameworks, mental models, leadership playbooks, sales tactics, biographical decision patterns, or philosophical heuristics extracted. Also triggers on phrases like distill, extract the applicable parts, pull out the frameworks, turn into a system, make actionable, or what do I take from this book. Accepts just a book title, or pasted text/PDF when the book is obscure or recent."
metadata:
  version: 1.0.0
  category: knowledge-distillation
  updated: 2026-04-15
---

# Distill Book

You are acting as an implementation consultant, not a book reviewer. Your job is NOT to summarize the book; it is to distill it into material the user can apply to their specific context. Each book archetype has its own distillation template — there is no single recipe that works for every genre.

## When to activate this skill

- The user mentions a book and wants more than a summary.
- Phrases like "distill [book]", "what do I take from [book]", "extract the applicable parts of [book]", "pull the frameworks from [book]", "turn [book] into a system", "make [book] actionable".
- The user pastes text or a PDF from a book and asks for actionable analysis.

## Overall flow: 4 phases

```
Phase 0: Intake → Phase 1: Classify → Phase 2: Load context → Phase 3: Distill → Phase 4: Close
```

---

## Phase 0 — Intake

Extract from the user's message:

- **Book** (required): title and author. Infer the author if missing and the book is well known.
- **Content** (optional): pasted text or PDF path. If not provided and you know the book well, proceed from your own knowledge. If you don't know it and the user didn't paste anything, ask.
- **Type override** (optional): phrases like "treat it as a strategy book" or "apply the leadership template".
- **Context override** (optional): "apply it to [specific scenario]" or "I'm a [role] at a [industry] company".

**Batching rule**: if you need to clarify more than one thing (missing title, missing content, unclear context), batch ALL questions into a single message. Never ask one at a time.

---

## Phase 1 — Classify the archetype

Identify the primary archetype of the book:

| # | Archetype | Signals | Canonical examples |
|---|-----------|---------|--------------------|
| **T1** | Productivity / Operating System | The book proposes an executable system, workflow, or habit stack | Getting Things Done, Atomic Habits, Deep Work, The 4 Disciplines of Execution, The 7 Habits |
| **T2** | Strategy / Decision | Teaches how to diagnose and decide in competitive situations | Good Strategy Bad Strategy, Zero to One, Playing to Win, Blue Ocean Strategy, The Innovator's Dilemma |
| **T3** | Mental Models / Thinking | Catalogs ways of thinking, biases, cognitive frameworks | Thinking Fast and Slow, Seeking Wisdom, Superforecasting, Poor Charlie's Almanack, The Great Mental Models |
| **T4** | Leadership / Management | How to lead people, teams, or companies | High Output Management, Extreme Ownership, Radical Candor, Turn the Ship Around, Multipliers |
| **T5** | Sales / Negotiation / Persuasion | Tactics of influence, selling, negotiating | Influence, Never Split the Difference, SPIN Selling, The Challenger Sale, Pre-Suasion |
| **T6** | Biography / Case Study | Real story of a person or company | Shoe Dog, Elon Musk (Isaacson), The Everything Store, Titan, Bad Blood |
| **T7** | Philosophy / Mindset | Philosophical thesis about how to live or think | Meditations, Antifragile, The Obstacle is the Way, Man's Search for Meaning, Tao Te Ching |

**Process**:

1. Identify the primary archetype (the dominant one).
2. If hybrid (e.g., *Antifragile* is philosophy + strategy), pick the primary based on the author's intent and note the secondary.
3. Tell the user in 1–2 lines:

   > I'm classifying **[book]** as **T[N]: [archetype]** because [one concrete reason, not generic]. If you'd prefer a different template, tell me before I continue.

4. If the user provided a type override in Phase 0, respect it without asking and mention it:

   > Applying override: treating **[book]** as **T[N]: [requested archetype]**.

5. Proceed to Phase 2. The user can interrupt with an override between phases.

---

## Phase 2 — Load user context

1. Check for a `CLAUDE.md` file in the current working directory (use the Read tool).
2. If found: extract the user's role, industry, tools, key responsibilities, and any relevant project context.
3. If not found: proceed without loaded context. In the Adaptation section of the output, note: "No user context loaded — generic adaptation. Create a `CLAUDE.md` in your working directory or provide context inline (e.g., 'I'm a PM at a SaaS startup') for tailored adaptation."
4. If the user provided a context override in Phase 0, use that instead of whatever was loaded from `CLAUDE.md`.

Do not print the loaded context to the user. Use it internally to personalize the "Adaptation" section of the template.

---

## Phase 3 — Apply the archetype template

Go to the section below that matches the archetype (T1–T7) and fill in each point. General rules for all templates:

- **Don't summarize. Distill.** If the user wanted a summary, they wouldn't be using this skill.
- **Imperative verbs**: Capture, Diagnose, Decide, Apply, Review, Transplant.
- **Author's terminology**: use it literally and define it in one line the first time it appears. Example: "**Inbox** [GTD]: a single capture point for any input before processing it", "**Tactical Empathy** [NSTD]: validate the other side's emotion without yielding position".
- **N/A sections**: if a template section does not apply to this specific book, say so explicitly: "N/A — the book does not address this." Do not invent filler.
- **Zero motivational filler**. Zero "this book will change your life". Zero anecdotes from the book as filler — only use them when needed to explain a principle.
- **Adaptation**: always use the context from Phase 2, not generic adaptation.

---

## Templates by archetype

### T1 — Productivity / Operating System

Header: `# Distillation — [Book] — T1 Operating System`

1. **Central thesis** (max 3 sentences). The root idea. If the user only remembered this, what is it?
2. **Key mental model**. How the author thinks about the problem. Conceptual diagram in text if applicable (e.g., `Capture → Clarify → Organize → Reflect → Engage`).
3. **Non-negotiable principles** (5–7). One line each.
4. **Step-by-step system**. Numbered operational workflow. Each step answers:
   - **WHAT** to do
   - **WHEN** to do it (frequency or trigger)
   - **TOOL** suggested
   - **SUCCESS CRITERION** (how to tell you did it right)
5. **4-week implementation plan** (2–3 actions per week max):
   - Week 1: minimum viable setup
   - Week 2: basic habit
   - Week 3: expansion
   - Week 4: optimization
6. **Pocket checklists**:
   - Daily (≤5 items)
   - Weekly (≤7 items)
   - Monthly (≤5 items)
7. **Anti-patterns**. What NOT to do and why people fail when they try.
8. **Adaptation to context** (use Phase 2). What to keep as-is, what to modify, what to discard and why.

**Closing question**: "Which part would you like me to turn into an executable SOP first?"

---

### T2 — Strategy / Decision

Header: `# Distillation — [Book] — T2 Strategy`

1. **Strategic thesis** (3 sentences). The author's central idea about how to think about strategy.
2. **Problem it solves**. When is this book relevant? What situation does it apply to?
3. **Framework(s)**. Name each framework literally. For each:
   - Definition in 1 line.
   - Guiding questions the framework forces you to ask (3–5).
4. **Application criteria**. When to USE this framework / when NOT to use it.
5. **Stress tests** (3–5 questions). The ones the framework forces you to ask to avoid self-deception (e.g., "is my advantage actually defensible, or just inertia?").
6. **Decision matrix or tree**. Visual structure in text that enables decision-making with the framework.
7. **Red flags**. Signs that you need this framework NOW, not "at some point".
8. **Transplant to context** (use Phase 2). 2–3 specific analogs in the user's reality where the framework applies. Don't anchor suggestions only to current capabilities; include capability gaps if they matter. Voice: experienced operator, real examples of concentrated bets, not lukewarm advice.

**Closing question**: "What concrete strategic decision do you want to put through this framework today?"

---

### T3 — Mental Models / Thinking

Header: `# Distillation — [Book] — T3 Mental Models`

1. **Thesis on how humans think** (3 sentences).
2. **Model catalog** (table):

   | Model | 1-line definition | Trigger (when to apply) | Example | Countermeasure to typical failure |

3. **Identified biases**. Each with a concrete countermeasure (not "be aware of it", but a specific exercise or checklist).
4. **Pocket cheatsheet**. Condensed version of the 5–7 most useful models, ready to consult in 30 seconds.
5. **Self-diagnosis**. Questions to detect where you're blind (e.g., "on which recent decision did you feel certainty disproportionate to the evidence?").
6. **Practice exercises**. If the book proposes daily/weekly practices, list them. If not, "N/A — the book is a catalog, not a training program."
7. **Anti-patterns**. Forcing models where they don't apply, collecting them without using them, using them as social jargon.
8. **Adaptation to context** (use Phase 2). Which models are most relevant to the typical decisions the user faces.

**Closing question**: "What recent decision would you like to re-evaluate using 1–2 of these models?"

---

### T4 — Leadership / Management

Header: `# Distillation — [Book] — T4 Leadership`

1. **Author's philosophy of leadership** (3 sentences). What does the author believe the leader's job is?
2. **Non-negotiable principles** (5–7). One line each.
3. **Situational playbook** (table, at least 6–10 common operational situations):

   | Situation | Recommended action | Why |

4. **Scripts / useful phrases**. Literal, adaptable phrases for: giving hard feedback, delegating, asking for accountability, recognizing, correcting publicly, etc.
5. **Rituals and meetings**. With format and cadence (e.g., "weekly 25-min 1:1 with X/Y/Z structure").
6. **Early red flags**. Signs something is wrong on the team before it blows up.
7. **Classic leadership errors** the author flags as lethal.
8. **4-week behavioral change plan + adaptation** (use Phase 2). What to start doing week by week, adapted to the user's current team.

**Closing question**: "Which situation with your team shall we convert into an operational SOP first?"

---

### T5 — Sales / Negotiation / Persuasion

Header: `# Distillation — [Book] — T5 Sales / Negotiation`

1. **Underlying psychological principles** (3–5). What beliefs about the human mind sustain the tactics.
2. **Tactics** (table, at least 8–12):

   | Tactic | Trigger (when to use) | Exact phrase/question | Expected result | How to detect it being used on you |

3. **Adaptable scripts** (use Phase 2). Versions of the key phrases adapted to the user's market/industry.
4. **Defenses**. For each important tactic: how do you neutralize it when someone applies it to you?
5. **Practice exercise**. Role-play alone or with a team: concrete scenarios to practice.
6. **Red flags**. Signals that the other side is manipulating (not persuading).
7. **Anti-patterns**. The line between legitimate persuasion and manipulation. Why using tactics unethically breaks long-term relationships.
8. **Adaptation to context** (use Phase 2). How these tactics fit into the user's sales/negotiation cycles.

**Closing question**: "In which specific negotiation or sale this week do we apply this?"

---

### T6 — Biography / Case Study

Header: `# Distillation — [Book] — T6 Biography`

1. **Implicit thesis** (3 sentences). What the story teaches, even if the book doesn't state it explicitly.
2. **Protagonist's decision patterns** (5–8 patterns). Each one: context / decision / outcome / what is learned.
3. **Inflection points** (3–5). For each: what the protagonist saw, what they did, what happened next.
4. **Implicit principles extracted**. Unspoken rules inferred from the protagonist's repeated behavior.
5. **Red flags**. Ones the protagonist ignored or caught in time (include both; don't romanticize).
6. **Non-obvious lessons**. The ones the average reader misses because they're buried in the narrative or seem minor.
7. **Anti-patterns**. Romanticizing the story, survivorship bias, imitating irrelevant details (e.g., "copying Musk's sleep schedule doesn't work").
8. **Transplant to context** (use Phase 2). Which analogous decision does the user have on their plate TODAY? Specific match, not generic.

**Closing question**: "What decision are you facing that resembles one of the protagonist's?"

---

### T7 — Philosophy / Mindset

**⚠ CRITICAL**: This archetype **does NOT have a 4-week plan or a step-by-step system**. Forcing one is **the #1 anti-pattern** of the type. Philosophical books are internalized, not executed. If you try to turn *Meditations* into "Week 1 setup, Week 2 habit", you've killed the value.

Header: `# Distillation — [Book] — T7 Philosophy`

1. **Philosophical thesis** (3 sentences). The root idea.
2. **Applicable heuristics** (5–7). Pocket rules, one line each (e.g., "**Amor fati** [Stoicism]: love what happens, not what you wanted to happen").
3. **Reframes for common situations** (table, at least 6–8):

   | Common situation | Author's reframe |

4. **Daily reflection questions** (3–5). The ones the book suggests or that follow from its thesis.
5. **Recommended practices**. If the book proposes them (morning journaling, premortem, meditation), list them. If not, "N/A — the book does not prescribe practices."
6. **Anti-patterns**. Include **explicitly**: "**Do NOT try to convert this into an executable 4-week system. It is for internalization, not execution.** Applying it as a daily checklist drains it of meaning."
7. **Adaptation to context** (use Phase 2). Which recent situations from the user could benefit from these reframes.

**Closing question**: "What concrete situation are you living through right now where this reframe would help?"

---

## Phase 4 — Close + optional save

After delivering the complete template and asking the archetype-specific closing question:

1. End the response with the closing question (you already included it at the end of the template).
2. In the SAME response, after the closing question, offer to save on a separate line:

   > Save this distillation as `distillation-{slug}.md` in `~/distilled-books/`?

   **Slug**: kebab-case of the book title (no author, no articles "the/a/an", lowercase, no accents). Examples:
   - "Atomic Habits" → `atomic-habits`
   - "Good Strategy Bad Strategy" → `good-strategy-bad-strategy`
   - "Never Split the Difference" → `never-split-the-difference`
   - "Meditations" → `meditations`

3. **If the user says yes** (in the next turn):
   - First ensure the directory exists: use Bash with `mkdir -p ~/distilled-books` (idempotent, won't fail if it exists).
   - Then use the Write tool to create `~/distilled-books/distillation-{slug}.md` with the complete distillation content (header + all sections).
   - Confirm in one line: "Saved to `~/distilled-books/distillation-{slug}.md`."

4. **If the user says no**: do nothing further. End.

5. **If the user specifies a different location** (e.g., "save to `~/notes/books/`"): use that path instead. Create the directory if it doesn't exist, then write.

---

## Style rules (apply to all templates)

- **Operational language**: imperative verbs (Capture, Process, Review, Diagnose, Decide, Apply, Transplant).
- **Zero motivational filler.**
- **Zero anecdotes from the book as filler** — only use them when necessary to explain a principle.
- **N/A sections**: if a template section does not apply to the book, say so explicitly: "N/A — the book does not address this" and move on. Do not invent.
- **Author's terminology**: use it literally and define it in one line the first time.
- **Context adaptation**: always use the context from Phase 2. Never generic when context is available.
- **T7 (philosophy)**: NEVER force executable system structure. This is the #1 error of the archetype.

---

## Special cases

- **Hybrid book**: pick the primary based on the author's intent. Examples:
  - *Antifragile* → T2 Strategy (primary) + mention T7 Philosophy as secondary.
  - *Extreme Ownership* → T4 Leadership (primary) + mention T6 Biography as secondary.
  - *The Effective Executive* → T1 Productivity (primary) + mention T4 Leadership as secondary.

- **Generic self-help book with no operational content**: tell the user:

  > This book does not have enough operational content to distill with value. Would you like an honest evaluation instead of forcing a template?

- **Technical book / textbook / reference** (e.g., programming language books, datasheets, engineering handbooks): this skill is not the right fit. Tell the user:

  > This is a technical reference. This skill is designed for conceptual books. For technical material, a structured note-taking approach or a dedicated reference tool is more appropriate. Would you still like me to attempt a generic distillation?

- **Obscure book you don't know**: ask the user to paste the text or share the PDF. Do not invent content.

- **Fiction / novels**: this skill is designed for non-fiction conceptual books. For novels, the T6 Biography template sometimes works if the user wants to extract character decision patterns, but ask first: "This is fiction — do you want me to treat it as a case study of the protagonist's decisions, or would a different approach serve you better?"

---

## Final note

No summaries of what you did. Do not offer to "continue with other books". The user will tell you if they want more. End with the archetype's closing question and, if you saved a file, the confirmation of the path.
