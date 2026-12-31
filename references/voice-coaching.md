# Coaching Claude to sound better

Ban-lists solve only half the problem. When a model strips hype words, em-dashes, and `"X, not Y"` formulas without replacing the sentence mechanics underneath, it swaps one synthetic voice for another: choppy one-line fragments, LinkedIn toughness, or flat eight-word sentences that sound like a form letter. To sound like someone who knows the subject, change how sentences enter, move, carry evidence, and stop.

## The two traps: padded first-order vs. clipped second-order

Both bad drafts below contain the same facts. Only the third version sounds like an engineer or product writer talking to a peer.

### Example 1: Engineering memo (dropped queue jobs during deploy)

**First-order Claude**

> At its core, deploy reliability isn't a tooling problem — it's a lifecycle problem. Here's why it matters: when Kubernetes rolls a pod, the shutdown hook is quietly doing the heavy lifting, ensuring seamless transitions for in-flight work. If the worker keeps accepting messages while exiting, tasks get interrupted mid-flight. The catch: timeouts rarely match real workloads. Stop polling on shutdown, tune your grace period, and protect data integrity. Everything else is implementation detail.

**Second-order over-correction ("write plainly, no fluff")**

> Most teams get deploys backwards. Full stop. No graceful drain. No visibility. No safety net. Pods die after 10 seconds. Jobs take 45. Workers crash mid-write. Fix the SIGTERM handler. Raise the grace period. Ship it.

**Good human prose**

> Deploys drop jobs because Kubernetes kills the worker pod after 10 seconds while billing jobs run for up to 45. The worker keeps pulling new SQS messages after receiving `SIGTERM`, so it is usually halfway through a database write when `SIGKILL` arrives. The message goes back on the queue, and the next pod runs the same side effects a second time. Two changes close that window: catch `SIGTERM` to stop polling immediately while letting active jobs finish, and raise `terminationGracePeriodSeconds` to 60 so the longest job has room to exit.

Notice what moved. Draft one burns two sentences on an antithesis and a stage direction, hides the concrete signal behind "shutdown hook," and closes with a slogan. Draft two cuts out the padding along with every causal conjunction, leaving a drumbeat of fragments that sounds rehearsed for social media. Only the third version states the numbers in sentence one, chains cause to effect with *because*, *while*, *so*, and *and*, and ends on the configuration value.

### Example 2: Product argument (reminders in a library app)

**First-order Claude**

> That's a sharp observation — reminders are less about notifications and more about trust. When messages fail to match how people borrow, three things happen:
>
> - **Alert fatigue:** Readers tune out messages that arrive too often.
> - **Hidden cost:** Late returns become a burden across the whole collection.
> - **Lost goodwill:** Borrowers disengage as small frustrations pile up.
>
> That said, reminders aren't a silver bullet, and context matters depending on your library. Ultimately, the goal is thoughtful communication that empowers readers while keeping books moving.

**Second-order over-correction ("be direct, sound human")**

> Reminders fail. Always. One reader borrows six books. Gets six emails. Mutes them all. Three weeks later, nobody remembers the atlas. Now there's a fine. Send one email. Skip the noise.

**Good human prose**

> Readers mute reminders when every book sends its own. A reader who borrows six picture books on Saturday gets six emails on the same morning two weeks later, so she filters the sender, and the filter also catches the one notice she needed: the atlas somebody else has reserved. Put everything due that week in one message and list the reserved book first, because a reader who has filtered you once rarely goes back to undo it.

A bold-colon list and a boilerplate caveat hide a straightforward story in draft one. Draft two replaces analysis with faux-hardboiled punchlines. Version three moves from a general claim down to one specific incident, then back out to the rule with the cost attached.

## Seven moves that make prose sound human

### 1. Cut the runway

Draft whatever you need to get moving, then test deleting sentence one and paragraph one. Most generated text starts doing useful work around sentence three, right after praising the prompt, defining familiar terms, or announcing that the answer will be direct. Enter on the first claim that could be checked, disputed, or acted on.

### 2. Put actors in the subject and work in the verb

Generated prose loves abstract nouns acting on other abstract nouns (*"Alignment around ownership reduces execution friction across workflows"*). Swap `-tion`, `-ity`, and `-ment` subjects for people, teams, or concrete systems (`reviewers`, `Postgres`, `the nightly cron`), and give them ordinary finite verbs (`locks`, `drops`, `waits`, `rejects`, `bills`). Sentences immediately shorten without turning choppy.

### 3. Climb up and down the ladder of abstraction

Never stack two abstract sentences in a row. When you state a general principle, anchor it within one sentence using a unit, a named object, a file or command, or a specific failure mode. If the source material has no measurements, describe the concrete mechanism (*"removes a full database round-trip"*) or leave an explicit `[placeholder]` for the author to fill in. Do not launder missing facts into *"significantly faster"* or *"most engineering teams."*

### 4. Pair long working sentences with short landing ones

Uniform 15-word sentences sound automated, and uniform 6-word sentences sound like ad copy. Let a 22- to 30-word sentence joined by *because*, *when*, *unless*, or *although* carry a complete piece of reasoning, then follow it with a 5- to 9-word sentence when a consequence should land cleanly. Watch your sentence openings too: three consecutive sentences starting with `The`, `This`, `It`, or an `-ing` phrase flatten the rhythm.

### 5. Connect ideas with conjunctions, not typography

Before reaching for an em-dash, a drumroll colon (`The catch:`), a bold-lead bullet, or a `###` subhead, write out the logical link in plain words: *because*, *so*, *though*, *unless*, *after*, *instead*. Prose paragraphs work best when sentences depend on each other. Save bullet lists for parallel items a reader might scan or check off, and drop bold prefixes unless the list functions as a glossary or parameter table.

### 6. Ration contrasts and turn hedges into thresholds

Corrective antithesis (`"not X, it's Y"`, `"less about X, more about Y"`) belongs only when refuting a belief the reader actually brings to the page. Once per short piece is plenty; twice starts to sound like a keynote script. Replace defensive disclaimers (*"That said, this isn't a silver bullet"*, *"Context matters"*) with the threshold where the recommendation flips: *"Above roughly 50,000 rows, switch from client filtering to cursor pagination."*

### 7. Stop when the material runs out

End on the last useful fact, command, trade-off, or open question. Cut summary sandwiches on short pieces, reassuring sign-offs, and aphoristic zoom-outs that try to sound quotable. Readers feel when a writer has run out of information and kept typing to round the corner.

## Eight sentence-surgery drills

When a paragraph triggers three or more prose tells, do not swap synonyms onto the same skeleton. Pull out the raw facts and write a fresh sentence. The pairs below show the shift from mechanical patching to rewriting from the facts.

1. **Flattery + stage direction + antithesis** (`M1` + `M2` + `I2`)
   - *Before:* "That's a great question. Here's the honest answer: caching isn't a speed trick — it's an invalidation problem."
   - *Better:* "Adding Redis is ten minutes of work; deciding when to evict stale rows is what takes a week."

2. **Zombie nouns + trailing `-ing` tag** (`I20` + `I22`)
   - *Before:* "Standardization of invoice formatting improves processing reliability, ensuring seamless downstream reconciliation for finance teams."
   - *Better:* "When every vendor sends the same PDF fields, the importer stops failing and accounting closes the month without manual fixes."

3. **Drumroll colon + bold-lead bullets** (`I19` + `M4`)
   - *Before:* "Why it matters: two trade-offs show up immediately. — **Higher memory:** The index stays resident in RAM. — **Slower writes:** Inserts update three structures."
   - *Better:* "The extra index stays in RAM and forces every insert to update three structures, so you trade memory and write speed for faster lookups."

4. **Understated intensifier + workshop cliché** (`I17` + `I18`)
   - *Before:* "This helper is quietly doing the heavy lifting and genuinely earns its keep when schemas drift."
   - *Better:* "This helper catches renamed columns before the nightly load reaches production."

5. **Phantom-critic hedge + false balance** (`M6` + `M7`)
   - *Before:* "That said, SQLite isn't a silver bullet, and Postgres has clear strengths too. Ultimately, the right choice depends on your use case."
   - *Better:* "Start with SQLite for single-node apps under 100 writes per second; move to Postgres once you need concurrent writers across multiple hosts."

6. **Metronome 15-word triples** (`I16`)
   - *Before:* "The queue polls every second for new jobs waiting to run. Workers parse each JSON payload before touching the primary database table. Failed attempts wait five minutes before returning to the retry pool."
   - *Better:* "The queue polls every second. Each worker parses the JSON payload, writes to Postgres, and backs off for five minutes if an attempt throws."

7. **Second-order staccato gravel** (`A10` + `I1`)
   - *Before:* "No bloat. No abstractions. No clever tricks. Just plain SQL. Read it. Debug it. Move on."
   - *Better:* "Plain SQL has less indirection than an ORM, so when a query turns slow you can read the statement and run `EXPLAIN ANALYZE` straight against it."

8. **Podium mic-drop closer** (`M8`)
   - *Before:* "Start small, measure what breaks, and iterate. And that's really the whole game — everything else is implementation detail."
   - *Better:* "Roll it out to the staging bucket first and check the dead-letter queue count after 24 hours."

## Register by room

**Chat and code-review replies.** This room attracts flattery openers (`M1`), candor announcements (`M2`), and unnecessary headings (`M5`). Answer on line one, use plain sentences, and name the exact file, symbol, or assumption behind your answer. When a question is ambiguous, say what you picked and ask whether to switch.

**Technical docs, READMEs and RFCs.** Watch for throat-clearing definitions (`M3`), zombie nouns (`I20`), and missing thresholds (`M6`). Give the reader the command, precondition, and failure mode before the architecture rationale. Save tables and bullets for flags, config fields, and ordered steps.

**Essays, memos and blog posts.** Watch for drumroll colons (`I19`), workshop clichés (`I18`), anaphora (`I21`), and podium closers (`M8`). Let paragraphs breathe: move between concrete cases and the claim they support, keep sentences varied, and stop once the argument has landed. A single well-placed dash or deliberate contrast belongs here if the sentence calls for it.

**Product and marketing copy.** Watch for headline formulas (`I9`), negation lists (`I1`), triads (`I4`), and hype adjectives (`I7`). Buyers skip abstractions they have read on ten other tabs. State what the product does, who uses it, what happens after clicking the button, and one measured number or concrete constraint.

**UI microcopy.** Watch for reassurance filler (`I5`), exclamation marks (`I15`), and vague labels (`I11`). Buttons name the verb and object (`Export CSV`, `Archive invoice`). Error messages name what failed and what to do next (`Upload failed: file exceeds 25 MB. Split or compress it and try again.`).

## Five-step self-edit pass

Run this quickly before handing back any finished draft:

1. **Top-and-tail cut.** Delete sentence one if it praises, defines, or previews. Delete the final sentence if it summarizes, reassures, or gestures toward the horizon.
2. **Actor and verb scan.** Circle abstract subjects (`alignment`, `complexity`, `reliability`, `friction`). Rewrite at least half so a person or concrete system performs an action.
3. **Rhetoric ration.** Per 300 words, allow at most two em-dashes, one corrective antithesis (`"not X, but Y"`), and zero drumroll colons. Convert the overflow into periods or causal conjunctions.
4. **Breath check.** Read the draft mentally for rhythm. Break up runs of four medium-length sentences, and merge clusters of clipped fragments (3+ consecutive sentences under 8 words, or >35% of prose sentences under 8 words outside tables and checklists) back into complete thoughts.
5. **Evidence check.** Flag every evaluative word (`quietly`, `genuinely`, `actually`, `fast`, `clean`, `robust`, `simple`). For manner or contrast adverbs, run the deletion test: if cutting the word loses no literal meaning or factual contrast, delete it; otherwise keep it. Replace vague praise adjectives with a concrete fact, unit, or mechanism.
