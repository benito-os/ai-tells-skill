# Catalog of AI-generated design and copy tells

134 tells in 13 categories. Each entry gives what to look for and what to do instead. Severity: P0 a layperson notices, P1 a designer or editor notices, P2 only on close inspection.

One tell is weak evidence. A cluster is strong evidence. A centered hero alone is fine; a centered hero with a pill badge, two buttons, three icon cards and a stat strip is a template. Score combinations. If the brief asks for a dark UI, a dark UI is not a tell.

## Per-tool default fingerprints

What each generator emits when the brief is thin. These come from reading generated code and templates, so treat them as strong priors, not measurements.

**Claude, editorial mode.** Cream ground (`#F4F1EA`, `#FAF8F3`), tinted near-black ink (`#1A1A1A`, `#141413`), terracotta accent (`#D97757`, `#C96442`), high-contrast serif display (Instrument Serif, Fraunces, Newsreader, Playfair, Cormorant), sans body (Inter, DM Sans), monospace uppercase micro-labels with wide tracking, hairline rules, `01 / 02 / 03` numerals, `·` joined meta strings, `→` on every link, one italic serif word in a sans headline, radius 0-4px or a single 12px, one staggered fade-up on load. Dark variant: `#0A0A0A` ground, one lime (`#C6FF3D`) or vermilion (`#FF4F1F`) accent, monospace everywhere, dot-grid background.

**Claude, Tailwind/shadcn mode.** Inter, slate greys, indigo or blue primary, `rounded-2xl` cards, lucide icons in tinted squares, 3-card grids. Same as v0 and Lovable below.

**Claude prose, first-order.** Seminar-professor prompt praise ("That's a sharp observation", "You're hitting on something real"); announcing candor ("Here's the honest answer:", "At its core..."); corrective antithesis ("It's not X — it's Y", "less about X, more about Y"); drumroll colons ("The catch:", "Why it matters:"); em-dashes used as all-purpose clause glue; understated prestige intensifiers ("quietly", "genuinely", "actually", "honestly", "deeply"); workshop metaphors ("doing the heavy lifting", "earns its keep", "carries real weight", "pressure-test", "unpack", "surface"); bold-lead bullet lists (`**Two-word label:** 15-word gloss`); phantom-critic hedges ("That said, this isn't a silver bullet"); podium closers ("And that's really the whole game", "Everything else is implementation detail").

**Claude prose, second-order ("write plainly" mode).** When told "no fluff" or "don't sound like AI": verb-less fragments ("No fluff. Just signal."), faux-hardboiled swagger ("Most teams get this backwards. Full stop."), or flat 8-word subject-verb-object sentences stripped of conjunctions and rhythm.

**GPT prose.** Scene-setting openers ("In today's fast-paced landscape", "When it comes to..."); prestige filler lexicon (*delve, tapestry, testament, landscape, underscore, foster, spearhead, navigate, pivotal, multifaceted, leverage*); trailing `", ensuring..."` / `", highlighting..."` participial clauses; upbeat numbered listicles; recap sandwiches ("In conclusion, by embracing...").

**v0.** Next.js, shadcn, Geist or Inter. Untouched zinc theme (bg `#FFF`, fg `#09090B`, primary `#18181B`, border `#E4E4E7`, radius 0.5rem). Centered `max-w-3xl` hero, secondary Badge pill, `text-4xl md:text-6xl font-bold tracking-tight`, two buttons with `ArrowRight`. Then a 3-column Card grid, grayscale logo row, 3-tier pricing with "Most Popular", initials-avatar testimonials, Accordion FAQ, CTA band, 4-column footer. Placeholder images, "Acme Inc".

**Lovable.** Vite, React, shadcn, `lovable-tagger`. Violet/indigo primary (`#8B5CF6`, `#6366F1`), `from-indigo-500 via-purple-500 to-pink-500` heroes, `blur-3xl` blobs, gradient headline text, `rounded-2xl` cards with `hover:-translate-y-1`, colored icon chips, `animate-fade-in`, `animate-pulse` dots, count-up stats, emoji in headings.

**Bolt.** Vite, React, Tailwind, no shadcn. `bg-gray-50` page, `bg-blue-600` or `bg-indigo-600` primary, `from-blue-600 to-indigo-600` gradients, sticky white nav with `shadow-sm`, a full-bleed Unsplash hero photo, `grid md:grid-cols-3 gap-8`, "Transform Your Business", "Why Choose Us", "© 2024 Company Name".

**GPT raw HTML/CSS.** `'Segoe UI', Tahoma, Geneva, Verdana`, the gradient `linear-gradient(135deg, #667eea 0%, #764ba2 100%)` (also `#f093fb`→`#f5576c`, `#4facfe`→`#00f2fe`), Flat UI colors (`#333`, `#f8f9fa`, `#2c3e50`, `#3498db`), `border-radius: 10-15px`, `0 4px 6px rgba(0,0,0,.1)` shadows, `translateY(-5px)` hovers, 1200px container, `repeat(auto-fit, minmax(300px, 1fr))` grids, emoji feature icons at 3rem, "Welcome to X", "Why Choose Us?", "In today's fast-paced world".

---

## A. Second-order defaults (the tasteful slop)

What a model emits when told "avoid generic". It looks designed, which is the danger: it is the average of tasteful.

**A1. Cream ground, terracotta accent, high-contrast serif (P1).** Body `#F4F1EA` to `#FAF8F3`, accent within about 15 degrees of `#D97757`, display serif at 56-96px with `-0.02em` tracking. It is one vendor's own product palette, reproduced from training. On internal reading utilities, warm paper only fails when paired with unprompted terracotta or emerald plus template chrome (A4). Fix: derive the palette from the subject. If a warm neutral is wanted, move off this cluster. Never pair a serif display with terracotta. Define 4-6 named tokens and write a reason for each.

**A2. Near-black, one acid accent, monospace (P1).** `#0A0A0A`/`#111` ground, lime or vermilion accent, mono labels, dot-grid or scanlines. The terminal look as a shortcut to "technical". Fix: go dark only if the product is used in the dark or the brand is dark. Then build a full tonal ramp (5 surface steps) and choose the accent for meaning, not glow.

**A3. Broadsheet cosplay (P2).** Hairline rules everywhere, radius 0, newspaper columns, drop caps, small-caps eyebrows, "Vol. 1 / No. 3" on content that is not editorial. Fix: editorial devices only when the page is reading matter. Product pages get product structure.

**A4. Template chrome (P1).** Five micro-tells that arrive together: an ALL-CAPS tracked eyebrow above every heading; meta strings joined by middle dots; `WORD — fragment` labels with a spaced em dash; monospace on small labels that are not data; `→` on every link and button. A human art director uses one, on purpose. Fix: delete the eyebrow unless it carries a category, date or status. Sentence case, body face, `→` only where a link truly continues.

**A5. One accented word in the headline (P1).** Italic serif word, accent color on one word, or gradient on one word. The most common typographic move in generated heroes. Fix: let scale and line breaks carry emphasis. If one word must differ, change its weight, once per site.

**A6. Decorative 01 / 02 / 03 numerals (P1).** Big two-digit numbers beside items that have no order. Fix: number only real sequences. Otherwise the item's name is the marker.

**A7. Fake window chrome (P2).** Three traffic-light dots on a mock app window as the hero visual, with lorem-like UI inside. Fix: a real screenshot of a real product state, or no visual.

**A8. Emerald or teal fallback accent (P2).** `#10B981`/`#14B8A6` as the only accent when nothing asked for green. Fix: tie the accent to the brand and give it one job (interactive elements). Do not add a second accent for "success".

**A9. Grain, noise, grid or paper texture (P2).** 3-6% noise overlay or an SVG dot/line grid behind the hero. Fix: texture only for physical brands (print, craft). Software gets flat surfaces.

**A10. Faux-terse staccato and tough-talk (P1).** What a model emits when told "be concise, don't sound like AI": one-line paragraphs, verb-less fragments ("No fluff. Just the work."), LinkedIn-style posturing ("Most people get this backwards. Full stop."), or monotone 7-word declaratives with every subordinate clause deleted. Measurable cue: 3 or more consecutive sentences or fragments under 8 words, or more than 35% of prose sentences under 8 words (excluding tables, checklists, and UI microcopy). Fix: write complete sentences of varied length joined by real conjunctions (*because, when, unless, though*). Concision cuts empty words, not syntax.

## B. Color and gradient

**B1. Indigo/violet to blue diagonal gradient (P0).** `linear-gradient(135deg, ...)` between `#6366F1 #4F46E5 #8B5CF6 #7C3AED #A855F7` and `#3B82F6 #2563EB #06B6D4`; `from-purple-600 to-blue-600`; `#667eea`→`#764ba2`. Tailwind UI's indigo-500 demo accent became the median for "modern web". Fix: no gradients on type, buttons or heroes. If one is wanted, make it tonal (one hue, 15 degrees or less of shift, 10% or less of lightness shift) and use it once, as a surface.

**B2. Gradient headline text (P0).** `bg-clip-text text-transparent` on an `h1`/`h2`. Fix: solid ink; emphasis through the type scale.

**B3. Indigo/violet primary button (P1).** `bg-indigo-600`, `bg-violet-600`, `bg-purple-600`. Fix: the primary action takes the brand hue. Define hover (darken 8%), active (darken 14%, no translate) and focus-visible (2px ring, 2px offset).

**B4. Purple on dark "modern" theme (P1).** `bg-gray-900` or `bg-zinc-950`, `text-gray-400` body, purple accent, colored glow. Fix: if dark, body text at least `#C9CDD3` on `#111418` (7:1 or better), desaturated accent, no glow.

**B5. Colored glow shadows (P2).** `shadow-lg shadow-blue-600/20`, `0 0 40px rgba(139,92,246,.4)`. Shadows signal elevation; a halo on every button is decoration. Fix: neutral shadows, two levels at most (resting `0 1px 2px rgba(16,24,40,.06)`, floating `0 12px 24px -8px rgba(16,24,40,.18)`). Primary buttons get none.

**B6. Blurred color blobs behind the hero (P1).** `absolute -top-40 w-[600px] h-[600px] rounded-full bg-purple-400/30 blur-3xl`, or radial gradients at 5-10% opacity in the corners. Fix: a flat ground. For depth use a real image, a screenshot, or a hard-edged shape in the brand color.

**B7. Untouched shadcn palette (P0).** `index.css` holds the stock triplets: `--background: 0 0% 100%; --foreground: 222.2 84% 4.9%; --muted-foreground: 215.4 16.3% 46.9%; --border: 214.3 31.8% 91.4%; --radius: 0.5rem`, or the Blue preset `--primary: 221.2 83.2% 53.3%` (`#2563EB`). Nobody chose these. Fix: replace every triplet with brand-derived values, tint neutrals toward the brand hue (oklch chroma 0.005-0.015), and use a radius scale.

**B8. Pure `#000` and `#FFF` (P1).** Fix: ink near `#0E1116`, paper near `#FCFCFD`, or true white with a stated reason.

**B9. Even, uncommitted palette (P0/P1).** Four or five colors at similar weight (blue card, violet card, emerald card, amber card). Fix: 60/30/10. One dominant neutral, one secondary neutral, one accent reserved for interactive elements and the single most important datum.

**B10. Muted text below WCAG AA (P1).** `text-slate-400` (`#94A3B8`, 3.0:1) on white; `text-gray-500` on `bg-gray-900`. Fix: body and secondary text at 4.5:1 or better (`#475467`-class greys on white).

## C. Typography

**C1. Inter, system, Roboto or Arial as the only face (P0).** `font-family: Inter, sans-serif` everywhere with `font-bold tracking-tight` headings. Exception: internal ops/admin tools and single-file portable HTML utilities where zero external font assets are part of the brief. Fix: pick a face for the brief and name its role. For modern B2B, options include Suisse Int'l, ABC Diatype, Aeonik, Untitled Sans, Inter Display at display sizes only, or Geist only if customized. For a personal site, pick something with a story.

**C2. The "tasteful free font" set as the only design gesture (P1).** Space Grotesk, Geist, Syne, Sora, Instrument Serif, Instrument Sans, Fraunces, Cal Sans, DM Sans, Outfit, Plus Jakarta Sans, Manrope, Bricolage Grotesque, Figtree, Newsreader. They top every "best Google Fonts" list. Fix: allowed only if the rest of the system is custom. Otherwise go off-list (Familjen Grotesk, Hanken Grotesk, Schibsted Grotesk, Gabarito, Onest, Golos Text; serifs Literata, Spectral, Source Serif 4, Gelasio, Brygada 1918).

**C3. Playfair Display with Inter (P1).** Didone headings at 40-64px over Inter body. The most common serif-sans pairing in generated "elegant" pages; it reads as wedding invitation or luxury template. Fix: for B2B drop the serif display, or use a low-contrast transitional serif at body size for long-form only. Headings in the body grotesk, heavier, tracking `-0.025em` at 40px and up, on a real modular scale (1.25 or 1.333).

**C4. Serif-italic single word (P1).** Same as A5.

**C5. Reflexive ALL-CAPS eyebrows (P1).** `text-xs font-semibold uppercase tracking-wider text-primary` above every section heading. Fix: delete about 80%. Keep one only when it names a category readers navigate by, in sentence case, body face, body color.

**C6. Flat scale, no rhythm (P2).** h1 48, h2 30, h3 20, body 16 (the `text-5xl/3xl/xl/base` ladder), line-height 1.5 everywhere, every heading bold. Fix: set a scale (for example 15/17/21/28/40/56/80), display line-height 1.0-1.1, body 1.55-1.65, two weights not four, one size dominating the page.

**C7. Monospace as tech decoration (P2).** Mono on nav items, eyebrows, prices and body spans outside code. Fix: mono only for code, IDs, hashes and tabular data. Use `font-variant-numeric: tabular-nums` on the body face for numbers.

**C8. Title Case Everything (P2).** Fix: sentence case for all UI and marketing text except proper nouns.

**C9. Font declared but never loaded (P1).** A declared face that falls back to Arial is worse than Inter. Fix: check the network tab.

## D. Layout and composition

**D1. The centered hero template (P0).** `text-center max-w-3xl mx-auto`, pill badge ("New ✨ v2.0 is here"), `text-5xl md:text-6xl font-bold tracking-tight`, `text-xl text-muted-foreground max-w-2xl`, two side-by-side buttons with an `ArrowRight` on the primary, 96-128px vertical padding, maybe a blob. It is the median of SaaS templates since 2018. Fix: open with the subject's most characteristic thing (the record, the artifact, the result). Use a split or asymmetric grid (7/5 or 8/4 of 12), left-align, one CTA, no badge, height set by content, not `min-h-screen`.

**D2. Three or six identical icon cards (P0).** `grid md:grid-cols-3 gap-8` of `rounded-2xl border p-8` cards with icon chip, `h3` and two lines, all one height. The model's answer to "features". Fix: a list with hierarchy (one big, the rest small), a comparison table, one annotated screenshot, or alternating rows with real screenshots. If cards stay, vary width by importance and drop the icon chips.

**D3. Bento grid by reflex (P1).** Mixed-size rounded tiles whose sizes do not match importance. Fix: bento only when tile size encodes real weight.

**D4. Stat strip, logo cloud, fake testimonials (P1).** `99.9% uptime · 10k+ users · 4.9★` with count-up; grayscale logo row; three testimonial cards with initials avatars. Invented social proof filling a template slot. Fix: real numbers with units and sources, or cut the slot. Never show a logo without permission.

**D5. Numbered "How it works" 1-2-3 (P2).** Fix: keep only for real ordered steps, and show the product state at each step instead of an icon.

**D6. Default page shell (P1).** Every section `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 sm:py-24`. Identical rhythm top to bottom. Fix: vary measure by role (prose 640-720px, product shots full-bleed or 1200px, tables 960px) and vary vertical rhythm (for example 48/96/160px).

**D7. Three-tier pricing with "Most Popular" (P1).** Fix: let the real offer decide. A single price is a valid pricing page.

**D8. Four-column footer (P1).** Product/Company/Resources/Legal plus newsletter box plus social icons. Fix: build the footer from what the site actually has.

**D9. The standard section waterfall (P1).** Hero, logos, features, how it works, testimonials, stats, pricing, FAQ, CTA band ("Ready to get started?"), footer. Fix: run the silhouette test (shrink the full-page screenshot to 10% and compare with competitors; if indistinguishable, reorder). Order by the reader's decision sequence and cut sections that exist only because the template had one.

**D10. Everything centered (P2).** More than 70% of headings and paragraphs `text-center`. Fix: left-align body copy; center at most the hero headline, and only in a symmetric layout.

**D11. Cards inside cards (P2).** Fix: one level of containment at most.

**D12. Uniform padding, no spacing scale (P2).** `p-6` and `gap-6` everywhere. Fix: a scale (4/8/12/16/24/40/64/104/168) and deliberate asymmetry: tight inside groups, loose between them.

**D13. Floating tilted hero screenshot (P2).** `rotate-y-12 perspective` or `-rotate-2` product shot with a glow underneath. Fix: flat, cropped and large, or the screenshot is the hero, full-bleed with annotations.

## E. Components

**E1. `rounded-2xl` + `shadow-lg` + 1px grey border on every surface (P1).** One 16px radius and one soft shadow on cards, inputs, buttons, images and modals. Fix: radius by role (buttons and inputs 6px, cards 8-10px, modals 12px, images 4px or 0). Resting surfaces get a border or a shadow, never both; only floating elements get a real shadow.

**E2. Glassmorphism (P1).** `backdrop-blur-md bg-white/70` on nav and cards, frosted panels over blurred blobs. Fix: opaque nav (white with a 1px bottom border). Blur only when a real layer scrolls under it.

**E3. Colored left or top border stripe on cards (P1).** `border-l-4 border-blue-500` or a 4px colored top bar, often a different color per card. One audit called it the most reliable sign of a generated page. Fix: remove it. Encode status with a text label, a small filled dot, or background tone.

**E4. Pill badge above the title (P2).** `rounded-full bg-primary/10 text-primary text-xs px-3 py-1` reading "New", "Beta", "✨ AI-powered". Fix: remove unless it is dated news. Status goes in body copy or a plain label.

**E5. Icon in a tinted rounded square (P1).** `inline-flex h-12 w-12 rounded-xl bg-blue-600/10 text-blue-600` holding a lucide `ShieldCheck`/`Zap`/`Users`. The chip exists to make the icon feel designed. Fix: no icon, or the icon alone at 20px in ink beside the heading, or a real illustration or screenshot crop. Never a different tint per card.

**E6. Checkmark bullet lists (P1).** Every item prefixed with `CheckCircle2` or `Check` in green or brand color, often in a tinted circle. The pricing-table idiom leaked into every list. Fix: plain bullets or hanging indents in ink. Checkmarks only for a real included/excluded comparison.

**E7. Missing component states (P1).** No focus-visible, active, disabled, loading, empty or error state; `transition-all duration-300` as the whole interaction design. Fix: specify all states per component, and transition named properties only (`background-color 120ms ease-out`).

**E8. Dark SaaS card (P1).** `bg-slate-800/50 border border-slate-700` or `bg-zinc-950 border-white/10` tiles inside a dark band. Fix: separate surfaces with tone steps (6% lightness or more) instead of hairlines, or use no cards in the band.

**E9. Stock effect-library components (P1).** Spotlight, Background Beams, Border Beam, Shimmer Button, Meteors, Number Ticker, Marquee, Sparkles, Animated Gradient Text. Fix: delete. Build one effect tied to the product, if any.

**E10. Status-chip overload (P2).** Fix: chips only for real, changing state.

**E11. Modal-first UX (P1).** Fix: inline editing, disclosure, side panels, toasts with undo.

**E12. All buttons styled primary (P2).** Fix: one primary per view; secondary is outline or text.

## F. Motion

**F1. Identical fade-up on every section (P2).** Framer `initial={{opacity:0, y:20}} whileInView={{opacity:1, y:0}}` on each section, AOS `fade-up`, one `fadeInUp` keyframe reused everywhere. Also a real defect: content stays at opacity 0 for crawlers, print, reduced-motion users and screenshot tools. Fix: one orchestrated page-load moment (hero elements staggered 40-60ms, 400ms, `cubic-bezier(.16,1,.3,1)`), then nothing scroll-triggered. Motion that answers an action is welcome.

**F2. Bounce or overshoot easing (P2).** `animate-bounce`, `cubic-bezier(.68,-.55,.265,1.55)`, spring dialogs. Fix: ease-out family, 120-200ms for state changes, 250-400ms for layout changes.

**F3. Count-up numbers (P2).** Fix: show the number.

**F4. Hover lift on every card (P2).** `hover:-translate-y-1 hover:shadow-xl transition-all duration-300` on cards that are not links. Fix: hover only on interactive elements, as a color or underline change.

**F5. Pulsing "live" dots (P2).** Fix: one per viewport at most, 1.5-2s ease-in-out, only for data that updates in under 15 seconds.

**F6. Ignores `prefers-reduced-motion` (P1).** Fix: handle it.

**F7. Copied "Linear glow" (P2).** A blurred animated gradient behind a dark hero screenshot. Fix: borrow the principle (atmosphere), not the effect.

## G. Iconography

**G1. Untouched lucide set, one per card (P1).** See E5.

**G2. Emoji as icons or bullets (P1).** 🚀 ⚡ 🔒 📊 ✨ in feature grids, nav or headings. Fix: a real icon set, or none.

**G3. The worn glyphs (P1).** `Sparkles` for AI, `Zap` for speed, `Shield`/`ShieldCheck` for security, `Rocket` for launch, `BarChart3` for analytics, `Users` for collaboration, `ArrowRight` on every CTA, `CheckCircle2` on every bullet, ✦/✨ as an AI badge. Fix: retire Sparkles entirely. Choose icons for the specific noun (a kettle, a ladder, a train ticket), or use none.

## H. Imagery

**H1. Stock team-at-laptop photo (P1).** Bright open-plan office, smiling team pointing at a screen. Fix: product screenshots, or photography with a point of view.

**H2. Glossy 3D blobs and abstract AI renders (P1).** Plastic spheres and ribbons. Fix: the product, or nothing.

**H3. Corporate Memphis figures (P2).** Flat faceless people with tiny heads. Fix: the product, or considered illustration.

**H4. Placeholder avatars and media (P1).** DiceBear, pravatar.cc, `aspect-video bg-muted rounded-xl`, initials avatars on testimonials. Fix: real or none.

**H5. Fake product mock with traffic-light dots (P2).** See A7.

**H6. Alt text like "diverse team collaborating" (P2).** Fix: describe the actual image.

## I. Copy and sentence-level prose

Applies to essays, docs, emails, chat replies, marketing copy and in-app microcopy.

**I1. Negation pairs and lists (P0).** "No spreadsheets, no stress." "No setup. No training. No risk." The model clears objections it invented. Fix: state what is. "Upload a photo of the receipt. The total and date fill in."

**I2. Antithesis swings: "X, not Y", "X over Y" (P0).** "Simplicity over settings." "Big-team power without big-team overhead." "It's not about speed, it's about trust." General-prose variants include "The problem isn't X. It's Y.", "Less about X, more about Y.", and "Not because X, but because Y." Fix: one plain declarative that carries the information. "Invoices go out on the first of the month. Late ones get one reminder." Ration incidental corrective antithesis to refuting a belief the reader actually holds, at most once per 500 words; a single positioning contrast countering a real market default (such as "billed yearly, not monthly" where pricing is introduced) passes.

**I3. Em-dash swings (P1).** A dash used to pivot into a reassurance ("Scan and send — no paperwork") or to stuff a three-item list mid-clause ("the stack — Postgres, Redis, queues — stays boring"). Fix: full stop and a new sentence, or cut the second clause. An occasional parenthetical dash is fine; banning every dash is an over-correction.

**I4. Triads (P1).** Three-item lists and three one-word adjectives ("Simple. Secure. Scalable."). Fix: one item or four; use exactly three only when the real count is three.

**I5. Reassurance filler (P1).** "Take all the time you need." "We've got you covered." "You're in control." "No credit card required." Fix: delete, or replace with a fact that has a unit.

**I6. Self-congratulatory qualifiers (P1).** "A curated selection." "Thoughtfully designed." "Carefully crafted." "Handpicked." "Intentionally lightweight." Fix: say what it is and let the reader judge the care.

**I7. Vague warmth and vague adjectives (P0).** "The moments that matter most." "Made easy for everyone." Seamless, powerful, intuitive, best-in-class, cutting-edge, robust, elevate, unlock, supercharge, streamline, empower, effortless, delve. Fix: a verifiable claim with a number, noun or verb. "Receipts sort by month. The full list exports to CSV."

**I8. Reach-for-a-metaphor flourishes (P2).** "Your north star for every project." "A single source of truth." Fix: literal nouns.

**I9. Headline formulas (P0).** "[Verb] your [noun] with [Product]." "The future of X." "Meet [Product]." "[Product], reimagined." "Everything you need to X." "Built for modern teams." "Ship faster." "Welcome to [Product]." The company name alone as the H1. Fix: name the category and scope in a sentence a buyer would repeat to their boss ("Financial infrastructure for the internet").

**I10. Section-heading formulas (P1).** "Why [Product]?", "How it works", "Features", "What our customers say", "Frequently asked questions", "Ready to get started?". Fix: headings that state the content ("What a late invoice costs", "Which file types import").

**I11. Generic CTA labels (P1).** "Get started", "Learn more", "Join waitlist", "Submit", "Try now", "Sign up", flagged when they appear three or more times. Fix: name the action and its object ("Send a test invoice", "Download the sample report").

**I12. "Whether you're a X or a Y" and "From X to Y" audience sweeps (P2).** Fix: name the one audience.

**I13. Rhetorical-question openers (P2).** "Tired of scattered emails?" Fix: cut.

**I14. Redundant subhead (P1).** The paragraph under a heading restates it (over 40% shared words). Fix: the subhead adds the fact the heading could not fit.

**I15. GPT-class stock phrases (P0).** Exclamation marks, "In today's fast-paced world", "Say goodbye to", "Join thousands", "Trusted by 10,000+ teams worldwide". Fix: delete on sight.

**I16. Uniform sentence rhythm (P1).** Every sentence 12-18 words, every paragraph three sentences. Fix: vary on purpose; allow a four-word sentence.

**I17. Understated prestige intensifiers (P0).** *Quietly, genuinely, actually, honestly, deeply, fundamentally* used to simulate earned conviction ("quietly powerful", "genuinely useful", "actually matters"). Deletion test: flag only when removing the adverb loses no literal manner or factual contrast ("does the alarm actually ring, or only light up?" passes; "genuinely useful" fails). Fix: delete the adverb and state the fact or mechanism that proves the point.

**I18. Workshop and prestige clichés (P1).** *Doing the heavy lifting, earns its keep, carries real weight, pulls its weight, sits at the intersection of, unpack, surface* (as verb for show), *pressure-test, stress-test, battle-tested, first-class, opinionated* (without naming the opinion), and *friction / ergonomics / cognitive load* used as vague praise or blame. Fix: replace with the literal action or property (*parses the webhook*, *validates tokens*, *cuts two clicks*).

**I19. Drumroll colons and theatrical setups (P1).** "The catch:", "Here's the thing:", "The result:", "Why it matters:", "Translation:", "The short version:". Two-word announcer tags placed before ordinary sentences. Fix: cut the announcer and start the sentence, or join with *but*, *so*, or *because*.

**I20. Zombie nouns and abstract subjects (P1).** Nominalizations acting on nominalizations ("Alignment around ownership reduces execution friction across workflows"). Nobody acts and nothing concrete moves. Fix: put a person, team, or concrete system in the subject with an active finite verb ("Releases move faster when one engineer can approve them").

**I21. Anaphora and parallel-clause chants (P2).** Repeating opening words across three sentences or clauses ("When you X... When you Y... When you Z...", "Built for X. Tuned for Y. Ready for Z."). Fix: keep parallelism for genuine reference lists; in prose, merge or vary how sentences begin.

**I22. Trailing participial significance tags (P1).** Bolting `", ensuring that..."`, `", enabling teams to..."`, `", highlighting..."`, `", underscoring..."`, or `", making it easy to..."` onto the end of a declarative sentence to claim vague consequence. Fix: put a period after the fact. If the consequence is real and non-obvious, give it its own sentence and subject.

**I23. Scare-quote tweezers and italic voice stress (P2).** Wrapping ordinary words in quotes to signal distance ("modern" stacks, the "real" work) or italicizing copulas and demonstratives to fake spoken emphasis ("*that* is the problem", "what it *is* doing"). Fix: pick the exact noun instead of putting a weak one in quotes, and place stressed words at the end of the clause where English naturally emphasizes them.

## J. Dashboard and app-UI

**J1. The equal 3- or 4-card KPI row (P0).** `grid-cols-4` of identical cards: muted label, `text-2xl font-bold` number, `text-xs text-green-600` "+12.5% from last month" with a trend arrow, a tiny sparkline. The numbers are invented and the deltas have no baseline. Fix: one primary metric at 2x scale with its baseline stated ("vs. last 30 days"), 2-4 secondaries at 1x, as a row of figures with hairline dividers, `tabular-nums`, deltas as signed text rather than arrow icons, sparklines only with an axis or value.

**J2. Every metric in its own card; cards in cards (P1).** Fix: cards group related fields; single numbers sit on the page. Hairline borders instead of shadow plus radius.

**J3. 256px sidebar with lucide icons, plus top bar with search, avatar and bell (P1).** `w-64 border-r` with Home/Analytics/Reports/Settings and a user block at the bottom. Fix: navigation built from the product's real objects, with a visible "where am I" breadcrumb.

**J4. Area chart with gradient fill, no axis labels, 7 fake points (P1).** Fix: chart type chosen for the question, direct series labels, axes with units, real or clearly marked sample data, pattern fills so series survive grayscale.

**J5. Decorative gradients on status (P1).** Green-to-teal success, purple primary number. Fix: solid semantic colors (one each for success, warning, danger, info) with text labels, never color alone.

**J6. Status badges on every row (P2).** Fix: chips only for real, changing state; otherwise plain text.

**J7. Happy path only (P0).** No loading skeleton, empty state, zero-data state or error state. Fix: design all four. Empty states invite the first action; errors name the failure and the next step.

**J8. "Welcome back, {Name}! 👋" banner (P1).** Common on generated home screens. Fix: show what the user came to do (open items, next meeting), not a greeting.

**J9. Big colored tile launchers (P1).** A screen of 6-12 equal rounded tiles, each with an icon, a label and a different pastel fill. Fix: a list with each app's name, purpose line and live count ("3 unread messages"), or tiles sized by usage, in one color.

**J10. Mixed density (P2).** 56px rows in one list, 36px in the next. Fix: one tier per screen (comfortable 56/24, standard 44/16, compact 36/12).

**J11. Proportional numerals in tables (P2).** Fix: `tabular-nums` on numeric columns and right-align them.

**J12. Mouse-only, buried export, no keyboard path (P1).** Fix: export as a primary control; arrow keys move rows; Enter opens.

**J13. Low-code builder defaults (P1).** A thick brand-blue header bar; white rectangles with a preset shadow as fake cards; label-plus-chevron rows; 3 KPI tiles on top; the builder's stock font at stock sizes; one corner radius on everything; status by fill color only; a Welcome label. Fix: named color roles and one accent, radius 4-6 on controls and 0 on surfaces, two background steps instead of shadows, text status labels, numbers right-aligned in fixed-width columns.

## K. Personal-site and portfolio

The portfolio template is a sequence of slots filled with the same content, so the pages are interchangeable.

**K1.** "Hi, I'm {Name} 👋 I build things for the web," with a typewriter effect cycling "Developer / Designer / Creator".
**K2.** Circular avatar with a gradient ring, centered above the greeting.
**K3.** Nav of About / Projects / Skills / Contact with a sun/moon toggle at the right.
**K4.** Skills as a logo grid or progress bars ("React 90%").
**K5.** Project cards with "GitHub" and "Live demo" buttons and a tech-tag row.
**K6.** Experience as a vertical timeline with dots.
**K7.** "Currently building..." pill with a pulsing green dot; "Open to work" badge.
**K8.** "Let's connect" footer with a social icon row; "Made with ❤️ and Next.js".
**K9.** Blog cards with reading time and a cover gradient.
**K10.** Hover 3D tilt on cards, scroll-to-top button, cursor follower.
**K11.** Dark theme by default on `#0A0A0A` with one neon accent (see A2).

Fix for the whole category: lead with what is actually distinctive about the person. Add one structural idea no template has (a single long page organized by year, a map, a ledger, an index-card system, a notebook). Keep it text-first with one memorable detail, and drop the skills grid, social icon row and greeting. Many admired personal sites are plain: a serif or system face, a short bio, links to essays, almost no UI. Eccentricity should come from structure and content, not effects.

## L. Code-level fingerprints

Checkable in the repository, not the screenshot.

**L1.** `lovable-tagger`, `gpt-engineer`, v0 or Bolt meta tags, a "Built with v0" footer, `lovable.app`, `bolt.host` or `v0.build` domains.
**L2.** `transition-all` everywhere; `className` strings over 200 characters; three or more siblings with identical `className`.
**L3.** `container mx-auto px-4` on every section.
**L4.** Rendered placeholders: "Lorem ipsum", "Coming soon", "[Your ... here]", `/placeholder.svg`.
**L5.** Stock shadcn `components.json` and HSL triplets (B7).
**L6.** Stale copyright year, default favicon, missing OG tags, broken heading hierarchy (h1 to h4), missing alt text. An audit of 100 vibe-coded sites found these in most of them.
**L7.** A Google Fonts link loading Inter plus Playfair, Instrument Serif or Space Grotesk.

## M. Framing, structure and conversational voice

Applies to replies, memos, docs, READMEs and essays where the surrounding architecture gives the model away even when individual words look clean.

**M1. Seminar-professor flattery openers (P0).** "That's a sharp observation.", "You're hitting on something real here.", "Good instinct —", "You've put your finger on the core tension." Claude's upgraded sycophancy. Fix: answer on word one; build on a good premise instead of grading it.

**M2. Announcing directness or simplicity (P1).** "Here's the honest answer:", "To put it bluntly:", "Strip away the jargon and...", "At its core, this comes down to...". Fix: cut the stage direction and say the plain thing.

**M3. Throat-clearing runway paragraph (P1).** Opening an essay, doc, or reply by explaining that the topic is important, defining familiar terms, or restating the prompt. Most generated drafts start working in paragraph two. Fix: delete the opening sentences until you hit the first claim that could be wrong or checked.

**M4. Bold-lead bullet monotony (P1).** Four to six bullets formatted `- **Two-word label:** One-sentence gloss of uniform length`, often repeating the bold words in the gloss, used where an argument needs connected paragraphs. Fix: conduct explanations and arguments in paragraphs; reserve bullets for parallel, enumerable items and drop bold prefixes unless the list is scanned by key.

**M5. Subheading fragmentation (P1).** Breaking a 300-word reply or memo into five H2/H3 headers, callouts, and tables so no sentence has to transition to the next. Fix: under ~400 words, use zero or one heading and connect paragraphs with logical transitions.

**M6. Phantom-critic disclaimers (P1).** "That said, this isn't a silver bullet.", "To be clear, context matters.", "Caveat: none of this means X doesn't matter." Defending against an imaginary pedant. Fix: state the exact boundary condition where the rule stops working ("Paginate above 50k rows"), or cut the hedge.

**M7. Non-committal false balance (P2).** Equal three-bullet Pros/Cons lists ending in "Ultimately, it depends on your use case." Fix: recommend the default choice first, then name the specific constraint that flips the decision.

**M8. Podium closers and mic-drop codas (P0).** "And that's really the whole game.", "Everything else is implementation detail.", "Start small, measure what breaks, and adjust.", "Ultimately, the goal isn't perfection — it's clarity." Fix: stop on the last useful fact, command, or open question.

**M9. Preview-and-recap sandwiches (P2).** "In this note we'll cover X, Y, and Z" at the top and "To recap:" at the bottom of a short piece. Fix: cut both on short pieces; on long documents (>1,500 words), put the decision in two sentences at the top and skip the bottom recap.

**M10. Soft quantifiers and laundered numbers (P1).** "Significantly faster", "most engineering teams", "studies show", or invented round percentages when no data was supplied. Fix: cite the real number with unit and baseline, name the concrete mechanism ("removes one round-trip"), or leave a visible `[placeholder]` for the author.

---

## Calibration notes

- Percentages quoted in discussions of these tells come from a single audit of 1,590 Show HN pages (self-published, deterministic DOM checks, 5-10% false positives). Read them as "common", not precise.
- A raw generated SaaS landing page scores 13-14 of 25 on the checklist in `SKILL.md`. Real, shipped sites often score 3-6 without anyone calling them generated.
- On the 15-item prose checklist in `SKILL.md`, raw generated essays and answers typically score 6-9 fails; good human prose often scores 0-2 (an occasional em-dash or three-item list is normal). When a paragraph triggers 3 or more fails, word-swapping leaves the machine cadence intact; extract the facts and rewrite the sentence from scratch.
- Over-correction is its own tell. Removing every card, icon and shadow to avoid the list produces a different template, and banning every dash or clause turns prose into choppy fragments (A10). Fix the cluster that matters for the brief.
