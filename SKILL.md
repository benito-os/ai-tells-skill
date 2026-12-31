---
name: ai-tells
description: Review and rewrite web pages, landing pages, dashboards, app screens, portfolios, UI copy, docs, essays, memos, READMEs, emails or chat replies so they stop reading as AI-generated. Use when asked to check whether a design or text "looks AI-generated", "feels generic", "looks like v0, Lovable, Bolt or ChatGPT output", "sounds like Claude", "sounds like AI", or needs to "sound human", "sound better", or drop "AI slop", and when coaching prose voice from scratch. Provides a 25-item page/UI checklist, a 15-item prose/voice checklist, seven positive craft moves, and a 134-tell catalog covering design defaults, Claude's first- and second-order prose habits, antithesis, prestige intensifiers, workshop clichés, drumroll colons, zombie nouns, bold-lead bullets, hedging and podium closers. Returns fail counts, quoted evidence, and concrete rewrites.
---

# ai-tells

Find the marks that make a page or a piece of writing read as machine-made, then replace each with something concrete to the subject.

## When to use

- Before publishing a landing page, dashboard, app screen, personal site or marketing copy that a model drafted or helped draft.
- When reviewing, editing, or rewriting prose—essays, technical docs, READMEs, memos, emails, or chat replies—so it sounds like a person who knows the subject.
- When coaching Claude (or drafting from scratch) to avoid both padded first-order AI prose and choppy second-order "anti-AI" prose.
- When someone says a design or draft "feels generic", "sounds like Claude", "looks like every other AI site", or asks what is wrong with it.
- When writing a design or editorial brief and you want defaults to steer away from.

Skip an individual rule when the owner's brief or house style guide requires the pattern. A requested dark UI is not a tell. A requested three-tier pricing table is not a tell.

## Ground rules

1. One tell is not evidence. A cluster is. A centered hero alone is fine; a centered hero plus a pill badge, two buttons, three icon cards and a stat strip is a template. One em-dash or one three-item list in good prose is fine. Judge combinations.
2. The brief wins. If the brief or house style asked for the pattern, leave it.
3. Over-correcting is its own tell. Visually, do not strip every card, icon and shadow or retreat to cream and terracotta (A1). In prose, do not chop connected thoughts into staccato fragments or ban every em-dash and contrast (A10).
4. Apply the prose rules (I1-I23, M1-M10) and voice coaching below to your own review and chat text too. Plain sentences, concrete nouns, no prompt flattery, no podium closer.
5. Do not patch synonyms onto an AI-shaped paragraph. When a paragraph triggers three or more prose tells, pull out the raw facts and write a fresh sentence.

## Procedure

Route by what you were given:

- **For a page, screen or UI:** Collect a 1440px screenshot plus stylesheet and markup (mark source-only items "not checked" if you only have a screenshot). Score the **25-item page and UI checklist** below: `0-2` clean, `3-6` mild, `7-12` sloppy, `13+` terminal (start over rather than patching); any `★` is a P0 blocker for a business site. Run the silhouette check at 10% width as a note (if the block order reads hero, cards, cards, dark band, CTA, footer, suggest reordering by the reader's decision sequence). Check visible text against the prose rules too.
- **For prose, docs, copy or a response (text without UI):** Score the **15-item prose and voice checklist** below: `0-1` clean, `2-4` mild, `5-8` heavy, `9+` terminal (rewrite from the facts); any `★` is an immediate giveaway. Quote each offending span with its tell ID and supply a concrete rewrite. Read `references/voice-coaching.md` for multi-tell sentence-surgery patterns and register calibration.
- **When drafting from scratch or coaching Claude's voice:** Follow **How to sound better** below (and `references/voice-coaching.md`) while drafting, then run the 15-item prose checklist and top-and-tail cut before delivering.

For any review, use `references/tells-catalog.md` when you need the full reasoning, severity, or numeric thresholds. Report the fail count and band, the fails with quoted evidence and fixes, borderline calls, and what to keep.

## How to sound better (coaching Claude)

Banning hype words and em-dashes without changing sentence mechanics produces a second-order costume (A10): clipped one-line fragments, faux-tough swagger, or flat eight-word sentences. Replace the mechanics instead:

1. **Cut the runway.** Test deleting sentence one and paragraph one. Enter on the first falsifiable claim, number, incident, or answer; skip prompt praise and candor announcements.
2. **Put actors in the subject and work in the verb.** Swap abstract `-tion`/`-ity` nouns (`alignment`, `complexity`, `friction`) for people or concrete systems (`reviewers`, `Postgres`, `the billing cron`) and ordinary finite verbs (`locks`, `drops`, `waits`, `bills`).
3. **Climb up and down the abstraction ladder.** Never stack two abstract sentences in a row. Anchor general claims within one sentence using a unit, a named object, a command, or a failure mode. If data is missing, name the mechanism or leave an explicit `[placeholder]`.
4. **Pair long working sentences with short landing ones.** Let a 22- to 30-word sentence with *because*, *when*, *unless*, or *although* carry a causal chain, then use a 5- to 9-word sentence to land the consequence. Avoid three consecutive `The`, `This`, `It`, or `-ing` openings.
5. **Connect ideas with conjunctions, not typography.** Before reaching for an em-dash, a drumroll colon (`The catch:`), a bold-lead bullet, or a `###` subhead, write the logical link (*because, so, though, unless, after, instead*). Write prose paragraphs when sentences depend on each other; save bullets for parallel items.
6. **Ration contrasts and turn hedges into thresholds.** Keep corrective antithesis (`"not X, it's Y"`) for beliefs the reader actually holds, at most once per short piece. Replace `"That said / context matters"` with the boundary where advice flips (*"Above 50k rows, paginate server-side"*).
7. **Match the room and stop on the last useful fact.** Answer directly in chat; lead with commands and failure modes in docs; move between cases and claims in essays; name verb and object in UI copy. Cut summary sandwiches and aphoristic codas.

Target calibration (same facts, three voices):

- *First-order Claude:* "At its core, deploy reliability isn't a tooling problem — it's a lifecycle problem. The shutdown hook is quietly doing the heavy lifting, ensuring seamless transitions."
- *Second-order over-correction:* "Most teams get deploys backwards. Full stop. No graceful drain. No safety net. Pods die. Fix SIGTERM. Ship it."
- *Better:* "Deploys drop jobs because Kubernetes kills the pod after 10 seconds while billing jobs run for up to 45. Catch `SIGTERM` to stop pulling SQS messages and raise `terminationGracePeriodSeconds` to 60."

Read `references/voice-coaching.md` for full 3-way genre examples, eight sentence-surgery drills, a five-room register guide, and the five-step self-edit pass.

## The 25-item page and UI checklist

| # | Check (FAIL if true) | How to check |
|---|---|---|
| 1 ★ | Primary body/UI face is Inter, Roboto, Arial, Open Sans, system-ui or Segoe UI, with no distinct display face chosen for the brief (skip on internal ops/admin tools and single-file portable HTML utilities with zero external font assets) | computed `font-family` on `body` and `h1` |
| 2 | Display face is Playfair Display, Instrument Serif, Fraunces, Newsreader, DM Serif, Cormorant, Space Grotesk, Geist, Syne, Sora, Outfit, Plus Jakarta, Manrope or Cal Sans, and nothing else in the system is custom | `<link>` / `@font-face` |
| 3 ★ | Any gradient on text, on a button, or on the hero background between two hues 30 degrees or more apart; or a hue within 15 degrees of indigo `#6366F1`, violet `#8B5CF6` or `#667eea` used as primary | `linear-gradient`, `bg-clip-text`, `bg-gradient-to-` |
| 4 | Ground within ΔE 6 of cream `#F4F1EA` and accent within 15 degrees of terracotta `#D97757`; or ground at or below `#111` with a lime, acid or vermilion sole accent (on internal reading utilities, warm paper only fails when paired with unprompted terracotta/emerald + template chrome) | sampled pixels |
| 5 | Stock shadcn tokens present unchanged (`--radius: 0.5rem` plus any of `215.4 16.3% 46.9%`, `214.3 31.8% 91.4%`, `222.2 84% 4.9%`, `221.2 83.2% 53.3%`) (src) | `index.css` / `globals.css` |
| 6 ★ | Hero is a centered headline, subhead and two side-by-side buttons, with or without a pill badge | screenshot |
| 7 | Pill or capsule badge above any H1 or H2 ("New", "Beta", "✨", product status) | screenshot |
| 8 ★ | A row of 3, 4 or 6 same-size cards, each with an icon, a title and 1-3 lines of text | screenshot |
| 9 | Icon in a tinted rounded square (chip) at the top of any card or section | screenshot |
| 10 | Checkmark glyphs (✓, CheckCircle) as list bullets outside a real included/excluded comparison | screenshot |
| 11 | A 3-4px colored stripe on one edge of a card | screenshot |
| 12 | A dark band or dark card with `border-white/10`-style hairline cards inside, or a purple/neon accent on dark | screenshot |
| 13 | `backdrop-filter: blur` on the nav or on cards | stylesheet / frosted look |
| 14 | Colored glow shadow on buttons or cards (shadow color is not neutral) | `shadow-<hue>-`, tinted `rgba` |
| 15 | Blurred color blobs or radial washes behind the hero | `blur-3xl`, `radial-gradient` |
| 16 | Stat strip with round numbers, grayscale "trusted by" logo row, or testimonial cards with placeholder or initials avatars | screenshot |
| 17 | Three-tier pricing with a "Most popular" highlight | screenshot |
| 18 | Same `border-radius` on buttons, inputs, cards, images and modals | measure 3 element types |
| 19 | Tracked-out ALL-CAPS eyebrow above 2 or more section headings, or ALL-CAPS form labels | screenshot |
| 20 | `→` / ArrowRight appended to 2 or more CTAs or links; or "Get started", "Learn more", "Join waitlist" or "Submit" used 3 or more times | screenshot |
| 21 | Identical fade-up or slide-in on 3 or more sections, hover-lift on non-link cards, count-up numbers, or bounce easing (src) | `whileInView`, `fade-up`, `animate-bounce`, `cubic-bezier` with y above 1 |
| 22 | Emoji used as icons or bullets; or lucide `Sparkles`, `Zap`, `Rocket` or `Shield` as feature icons | screenshot |
| 23 | Headline is the company name or a formula ("The future of X", "[Verb] your [noun]", "Everything you need to", "Built for modern teams", "Meet X"); or the closing band is "Ready to ...?" | screenshot |
| 24 | Copy has 2 or more of: negation pair or list ("no X, no Y"); "X not Y" or "X over Y" antithesis; triad of adjectives; em-dash pivot into reassurance; self-congratulatory qualifier ("deliberately", "thoughtfully", "carefully crafted"); hype adjectives ("seamless / powerful / robust / elevate / unlock / supercharge / streamline / empower"); understated prestige intensifiers ("quietly / genuinely / actually"); workshop clichés ("doing the heavy lifting / earns its keep"); drumroll colons ("Here's the thing:"); trailing ", ensuring / enabling" tags | read the hero and first two sections |
| 25 | Dashboard or app only: a row of 3-4 equal KPI cards with "+x% vs last month" and arrow icons; or no empty, loading or error state designed; or a "Welcome back, {name}" banner; or a launcher grid of equal pastel tiles | screenshot of the home screen |

## The 15-item prose and voice checklist

Score text-only drafts, docs, essays, memos, emails, and replies against these 15 items. Bands: `0-1` clean, `2-4` mild, `5-8` heavy, `9+` terminal. Items marked `★` are immediate giveaways.

| # | Check (FAIL if true) | IDs |
|---|---|---|
| P1 ★ | Prompt flattery, candor announcements ("Here's the honest answer:"), question restatement, or throat-clearing runway before the first real claim | M1, M2, M3, I13, I15 |
| P2 ★ | Incidental corrective antithesis ("not X, it's Y", "less about X, more about Y", "X over Y") used more than once per 500 words, or knocking down a strawman; a single positioning contrast countering a real market default (e.g., "billed yearly, not monthly" where pricing is introduced) passes | I2 |
| P3 | Negation pair or list ("No X. No Y.") used for rhetoric rather than a literal specification | I1 |
| P4 | Drumroll setups ("The catch:", "Here's the thing:", "Why it matters:", "Translation:") | I19, M2 |
| P5 | Em-dashes used more than twice per 300 words, to pivot into reassurance, or to stuff a multi-item list mid-clause | I3 |
| P6 | Two or more triads (three-adjective runs, three parallel one-liners, anaphora chants) where three is rhythmic habit rather than the real count | I4, I21 |
| P7 ★ | Hype lexicon (*seamless, robust, unlock, elevate, streamline, empower, delve, tapestry, pivotal*) OR understated prestige intensifiers (*quietly, genuinely, actually, honestly, deeply, fundamentally*) that fail the deletion test (removing the word loses no literal manner or factual contrast) | I7, I15, I17 |
| P8 | Workshop clichés (*doing the heavy lifting, earns its keep, carries weight, at the intersection of, unpack, surface, pressure-test*) or self-praising craft adverbs (*thoughtfully, deliberately, carefully crafted, intentional*) | I6, I8, I18 |
| P9 | Zombie-noun sentences where abstract nouns act on abstract nouns (*alignment, friction, velocity, optionality*) without a concrete actor | I20 |
| P10 | Trailing participial significance tags (`", ensuring..."`, `", enabling..."`, `", highlighting..."`, `", making it easy to..."`) on 2 or more sentences | I22 |
| P11 | Metronome rhythm (4+ consecutive 12-18 word sentences, or 3+ identical openings) OR second-order staccato gravel (3+ consecutive <8-word sentences/fragments, or >35% of prose sentences under 8 words outside tables, checklists, and UI microcopy) | I16, A10 |
| P12 | Bold-lead bullet monotony (`- **Label:** gloss`) where paragraphs belong or where the bold label echoes the sentence | M4 |
| P13 | Subheading fragmentation or preview/recap sandwiches on a short piece (<400 words) substituting for logical transitions | M5, M9 |
| P14 | Phantom-critic disclaimers ("That said, not a silver bullet", "Context matters") or non-committal "it depends" false balance | M6, M7, I5 |
| P15 ★ | Podium closer / mic-drop coda ("And that's the whole game", "Everything else is detail"), rallying cry, or soft/invented quantifiers instead of specifics | M8, M10, I10 |

## The tells by category

IDs match `references/tells-catalog.md`, which holds the full reasoning, numeric values and severity for each. Each line here is the tell, then the fix after the arrow.

### Per-tool fingerprints

Use these to guess where a draft came from. They are strong priors, not proof.

- Claude, editorial: cream ground, terracotta accent, high-contrast serif, mono micro-labels, hairline rules.
- Claude, Tailwind mode, v0: Inter or Geist, zinc/slate shadcn theme, centered hero with Badge, 3-column Card grid.
- Claude prose, first-order: prompt praise, "Here's the honest answer:", "not X — it's Y", drumroll colons, "quietly / genuinely / actually", "heavy lifting / earns its keep", bold-lead bullets, phantom-critic hedges, podium closers.
- Claude prose, second-order: clipped verb-less fragments ("No fluff. Just signal."), faux-hardboiled swagger, or flat 8-word sentences stripped of conjunctions.
- GPT prose: scene-setting openers, *delve / tapestry / pivotal / underscore*, trailing `", ensuring..."` clauses, recap sandwiches.
- Lovable: violet/indigo gradients, `blur-3xl` blobs, `animate-fade-in`, emoji in headings.
- Bolt: stock Tailwind greys and `bg-blue-600`, Unsplash hero photo, "Why Choose Us".
- GPT raw HTML: `#667eea`→`#764ba2` gradient, Segoe UI, emoji icons, `translateY(-5px)` hovers.

### A. Second-order defaults (what "avoid generic" produces)

- A1 Cream ground, terracotta accent, high-contrast serif → derive the palette from the subject; never pair serif display with terracotta.
- A2 Near-black ground, one acid accent, monospace → go dark only if the product or brand is dark; build a tonal ramp.
- A3 Broadsheet costume (rules, drop caps, "Vol. 1") on non-editorial content → editorial devices only for reading matter.
- A4 Template chrome: caps eyebrow, middle-dot meta, `WORD — fragment` labels, mono labels, `→` everywhere → keep at most one, on purpose.
- A5 One accented or italic word in the headline → carry emphasis with scale and line breaks.
- A6 Decorative 01/02/03 numerals on unordered items → number only real sequences.
- A7 Fake window chrome with traffic-light dots → use a real screenshot or nothing.
- A8 Emerald or teal fallback accent → tie the accent to the brand, one job.
- A9 Grain, noise, grid or paper texture → flat surfaces unless the brand is physical.
- A10 Faux-terse staccato and tough-talk ("No fluff. Just the work.", "Full stop.") → complete sentences of varied length joined by real conjunctions.

### B. Color and gradient

- B1 Indigo/violet to blue diagonal gradient → no gradients; if one, tonal and used once as a surface.
- B2 Gradient headline text → solid ink.
- B3 Indigo/violet primary button → brand hue, with hover, active and focus-visible defined.
- B4 Purple on dark "modern" theme → body text 7:1, desaturated accent, no glow.
- B5 Colored glow shadows → neutral shadows, two levels at most.
- B6 Blurred color blobs behind the hero → flat ground, or a real image or shape.
- B7 Untouched shadcn palette → replace every token with brand-derived values.
- B8 Pure `#000` / `#FFF` → near-black ink, near-white paper, or a stated reason.
- B9 Even, uncommitted palette → 60/30/10 with the accent on interactive elements only.
- B10 Muted text under 4.5:1 → raise to AA.

### C. Typography

- C1 Inter or system font as the only face → choose a face for the brief and name its role.
- C2 Trendy free-font list as the only design gesture → go off-list or make the rest custom.
- C3 Playfair Display with Inter → drop the serif display for B2B, or use a transitional serif for long-form only.
- C4 Serif-italic single word → see A5.
- C5 Reflexive ALL-CAPS eyebrows → delete about 80%; sentence case for the rest.
- C6 Flat scale, uniform line height, all-bold headings → set a modular scale, two weights, one dominant size.
- C7 Monospace as decoration → mono for code and data only; `tabular-nums` for numbers.
- C8 Title Case Everything → sentence case.
- C9 Font declared but never loaded → check the network tab.

### D. Layout and composition

- D1 Centered hero template → open with the subject's characteristic thing; asymmetric grid, one CTA, no badge.
- D2 Three or six identical icon cards → hierarchy list, comparison table, annotated screenshot, or alternating rows.
- D3 Bento grid by reflex → bento only when tile size encodes weight.
- D4 Stat strip, logo cloud, fake testimonials → real figures with sources, or cut the slot.
- D5 Numbered "How it works" → only for real ordered steps, with product state at each.
- D6 Same `max-w-7xl` shell and padding on every section → vary measure and vertical rhythm by role.
- D7 Three-tier pricing with "Most Popular" → let the real offer decide.
- D8 Four-column footer with newsletter and socials → footer from what the site has.
- D9 Standard section waterfall → silhouette test; order by the reader's decision sequence.
- D10 Everything centered → left-align body copy.
- D11 Cards inside cards → one level of containment.
- D12 Uniform padding, no spacing scale → scale with tight groups and loose gaps between them.
- D13 Tilted floating hero screenshot with glow → flat, cropped, large, or full-bleed.

### E. Components

- E1 Same `rounded-2xl`, shadow and border on every surface → radius and elevation by role.
- E2 Glassmorphism → opaque nav; blur only over a real scrolling layer.
- E3 Colored left or top stripe on cards → status as a label, dot or background tone.
- E4 Pill badge above the title → remove unless it is dated news.
- E5 Icon in a tinted rounded square → no icon, a bare 20px icon, or a real illustration.
- E6 Checkmark bullets → plain bullets; checks only for included/excluded comparisons.
- E7 Missing component states → specify hover, active, focus, disabled, loading, empty, error; transition named properties.
- E8 Dark card with hairline border inside a dark band → tone steps, or no cards.
- E9 Stock effect-library components (Spotlight, Beams, Meteors, Marquee) → delete.
- E10 Status-chip overload → chips for real changing state only.
- E11 Modal-first UX → inline edit, side panels, undo toasts.
- E12 Every button primary → one primary per view.

### F. Motion

- F1 Identical fade-up on every section → one page-load moment, nothing scroll-triggered; also fixes hidden content in crawlers and print.
- F2 Bounce or overshoot easing → ease-out, 120-200ms for state, 250-400ms for layout.
- F3 Count-up numbers → show the number.
- F4 Hover lift on non-link cards → hover on interactive elements only, as color or underline.
- F5 Pulsing live dots → one per viewport, only for fast-updating data.
- F6 Ignores `prefers-reduced-motion` → handle it.
- F7 Copied "Linear glow" → borrow the idea of atmosphere, not the effect.

### G. Iconography

- G1 Untouched lucide set, one per card → see E5.
- G2 Emoji as icons or bullets → a real icon set or none.
- G3 Worn glyphs (Sparkles, Zap, Shield, Rocket, BarChart3, Users, ArrowRight, CheckCircle2) → retire Sparkles; pick icons for the specific noun, or none.

### H. Imagery

- H1 Stock team-at-laptop photo → product screenshots or photography with a point of view.
- H2 Glossy 3D blobs and abstract AI renders → the product, or nothing.
- H3 Corporate Memphis figures → the product, or considered illustration.
- H4 Placeholder avatars and media (DiceBear, pravatar, `bg-muted` boxes) → real or none.
- H5 Fake product mock with traffic-light dots → see A7.
- H6 Alt text like "diverse team collaborating" → describe the actual image.

### I. Copy and sentence-level prose

- I1 Negation pairs and lists ("No X. No Y.") → state what is.
- I2 Antithesis ("X, not Y", "X over Y", "less about X, more about Y") → one plain declarative; ration corrective antithesis to real reader beliefs.
- I3 Em-dash pivot into reassurance or mid-clause list stuffing → full stop, new sentence, or cut.
- I4 Triads and three-adjective taglines → one item or four; three only if there are three.
- I5 Reassurance filler ("You're in control", "No credit card required") → delete or give a fact with a unit.
- I6 Self-congratulatory qualifiers ("thoughtfully", "carefully crafted") → say what it is.
- I7 Vague warmth and stock adjectives (seamless, robust, unlock, streamline, delve) → a claim with a number, noun or verb.
- I8 Reach-for-a-metaphor flourishes → literal nouns.
- I9 Headline formulas, or the company name as the H1 → name the category and scope in one repeatable sentence.
- I10 Formula section headings ("Why X?", "Ready to get started?") → headings that state the content.
- I11 Generic CTA labels → name the action and its object.
- I12 "Whether you're a X or a Y" sweeps → name one audience.
- I13 Rhetorical-question openers → cut.
- I14 Subhead that restates the heading → the subhead adds the fact the heading could not fit.
- I15 Exclamation marks, "In today's fast-paced world", "Say goodbye to", "Join thousands" → delete.
- I16 Uniform sentence rhythm → vary length on purpose.
- I17 Understated prestige intensifiers (quietly, genuinely, actually, honestly, deeply, fundamentally) → delete and state the fact or mechanism.
- I18 Workshop clichés (heavy lifting, earns its keep, carries weight, unpack, surface, pressure-test, friction) → literal action or property.
- I19 Drumroll colons ("The catch:", "Here's the thing:", "Why it matters:", "Translation:") → cut the announcer or join with *but*, *so*, or *because*.
- I20 Zombie nouns and abstract subjects (alignment, complexity, friction acting on each other) → person or concrete system with a finite verb.
- I21 Anaphora and parallel-clause chants ("When you X... When you Y... When you Z...") → merge or vary openings outside reference lists.
- I22 Trailing participial significance tags (`", ensuring..."`, `", enabling..."`, `", highlighting..."`) → end the sentence; give real consequences their own subject and verb.
- I23 Scare-quote tweezers and italic voice stress ("*that* is the problem") → exact noun, stressed word at clause end.

### J. Dashboard and app UI

- J1 Equal 3-4 KPI card row with "+x% vs last month" → one primary figure at 2x, secondaries as a divided row, baselines stated.
- J2 Every metric in a card; cards in cards → cards group fields; single numbers sit on the page.
- J3 256px icon sidebar with search, avatar and bell → navigation named after the product's real objects, plus a breadcrumb.
- J4 Gradient area chart, no axis labels, fake points → chart chosen for the question, labeled axes, honest sample data.
- J5 Decorative gradients on status → solid semantic colors with text labels.
- J6 Status badge on every row → plain text unless state changes.
- J7 Happy path only → design loading, empty, zero-data and error states.
- J8 "Welcome back, {Name}! 👋" banner → show open items and the next thing to do.
- J9 Launcher of equal pastel tiles → a list with purpose lines and live counts.
- J10 Mixed row density → one density tier per screen.
- J11 Proportional numerals in tables → tabular figures, right-aligned.
- J12 Mouse-only, buried export → keyboard path and a visible export.
- J13 Low-code builder defaults (thick brand-blue header, white boxes with shadow as cards, 3 KPI tiles, one radius everywhere, Welcome label) → token record, radius 4-6 on controls, tone steps instead of shadows, text status labels.

### K. Personal sites and portfolios

- K1 "Hi, I'm {Name} 👋" with a typewriter role cycle → drop the greeting; start with the work.
- K2 Gradient-ringed avatar above the greeting → cut or use a real portrait with context.
- K3 About / Projects / Skills / Contact nav with theme toggle → nav from the content you have.
- K4 Skills grid or progress bars → cut; show the work.
- K5 Project cards with "GitHub" and "Live demo" buttons and tag rows → write what each project did and learned.
- K6 Vertical dotted timeline → a plain dated list.
- K7 Pulsing "Open to work" or "Currently building" pill → plain sentence if true.
- K8 "Let's connect" footer, social icon row, "Made with ❤️" → one contact line.
- K9 Blog cards with reading time and gradient covers → a plain index of titles and dates.
- K10 3D tilt, scroll-to-top, cursor follower → delete.
- K11 Dark default with one neon accent → see A2.
- Category fix: one structural idea no template has (organized by year, a map, a ledger, index cards), text-first, one memorable detail.

### L. Code-level fingerprints

- L1 `lovable-tagger`, `gpt-engineer`, "Built with v0", generator domains → remove the markers and the defaults behind them.
- L2 `transition-all` everywhere, `className` over 200 characters, repeated identical siblings → extract components and name transitions.
- L3 `container mx-auto px-4` on every section → vary the shell (see D6).
- L4 Rendered placeholders (Lorem ipsum, "Coming soon", `/placeholder.svg`) → real content or remove the section.
- L5 Stock shadcn `components.json` and HSL tokens → see B7.
- L6 Stale copyright year, default favicon, missing OG tags, broken heading order, missing alt text → fix the metadata.
- L7 Google Fonts link for Inter plus a trendy serif → see C2 and C3.

### M. Framing, structure and conversational voice

- M1 Seminar-professor flattery openers ("That's a sharp observation", "Good instinct —") → answer on word one.
- M2 Announcing directness or simplicity ("Here's the honest answer:", "At its core...") → cut the stage direction; say the plain thing.
- M3 Throat-clearing runway paragraph → delete opening sentences until the first falsifiable claim.
- M4 Bold-lead bullet monotony (`- **Label:** gloss`) → write connected paragraphs; reserve bullets for parallel items.
- M5 Subheading fragmentation on short pieces (<400 words) → zero or one heading, real transitions.
- M6 Phantom-critic disclaimers ("That said, not a silver bullet", "Context matters") → state the boundary threshold or cut.
- M7 Non-committal false balance ("Ultimately, it depends") → recommend the default and name what flips it.
- M8 Podium closers ("And that's really the whole game", "Everything else is detail") → stop on the last useful fact or action.
- M9 Preview-and-recap sandwiches → cut both on short pieces; put the decision up top on long docs (>1,500 words).
- M10 Soft quantifiers and laundered numbers ("significantly faster", "most teams") → real number with unit, concrete mechanism, or `[placeholder]`.

## Output format

Keep the report short and concrete.

For a page, screen or UI:

```
Score: N / 25 (band). Blockers: #3, #6 (or none).

Fails
- #6 Hero: centered h1, subhead, two buttons (hero section). D1 → split layout, left-aligned, one CTA that names its action.
- #24 Copy: "No setup. No training. No risk." (hero) is a negation list. I1 → "Upload a photo of the receipt. The total and date fill in."

Borderline
- #18 Two radii in use (8px buttons, 16px cards); passed.

Keep
- The real screenshots, the short sign-up form, the dated changelog.

Silhouette: hero, cards, cards, dark band, CTA, footer. Matches the standard waterfall (D9).
```

For prose, docs, copy or a response:

```
Score: N / 15 (band). Blockers: P1, P7 (or none).

Fails
- P1 Opener: "That's a great question. Here's the honest answer:" (lines 1-2). M1, M2 → delete and start with the cause.
- P7 Intensifier: "quietly doing the heavy lifting" (sentence 2). I17, I18 → name what the helper checks.
- P15 Closer: "And that's the whole game." (last sentence). M8 → stop on the config value.

Rewrite
<fresh paragraph built from the same facts, not a synonym swap>
```

When asked to fix rather than review, make the changes, then re-score and report the new count.
