---
name: No AI Slop Writing
version: 2.0.0
description: Make writing sound authentically human by eliminating AI detection signals, injecting natural variation, and producing text with genuine cognitive texture.
author: kr8tiv-ai
license: MIT
allowed-tools:
  - Read
  - Edit
  - Write
  - Grep
  - Glob
---

# No AI Slop Writing

Transform AI-generated text into authentically human prose by eliminating every known detection signal and injecting the cognitive texture, structural messiness, and opinionated energy that only a real person produces.

## TRIGGER CONDITIONS

Activate this skill when ANY of these conditions are true:

- User says "make it sound human," "humanize," "make it less robotic," "sound natural," "remove AI tone"
- User mentions AI detectors: GPTZero, Originality.ai, Turnitin, Copyleaks, Pangram, ZeroGPT, Winston AI
- User says "avoid AI detection," "bypass detection," "pass as human," "no slop," "anti-slop"
- User requests articles, blog posts, social media content, marketing copy, or any public-facing text
- User says "rewrite this," "make this better," "clean this up" for existing AI-generated text
- User provides text that contains 3+ words from the Kill List

When triggered, apply ALL rules silently. Do not narrate the process. Do not say "I'm now removing AI tells." Just produce naturally human text from the start.

---

## PART 1: HOW DETECTION WORKS (Know Your Enemy)

AI detectors measure how predictable your text is. Two core metrics:

**Perplexity** — How "surprised" a language model is by each word. AI text = low perplexity (the model chose the most probable token). Human text = high perplexity (people make weird, personal, statistically unlikely word choices). Writing "I went for a hike in Muskoka" surprises a model more than "I went for a hike in the woods."

**Burstiness** — Variance in sentence length and complexity. AI clusters at 15-25 words uniformly. Humans write in bursts: 3-word fragments, 40-word run-ons, normal sentences.

### What Modern Detectors Actually Measure (2025-2026)

Detectors have evolved far beyond perplexity/burstiness. Current detection uses:

| Feature | What It Catches |
|---------|----------------|
| Token probability distribution | Whether word choices cluster in a narrow high-probability band |
| Per-token entropy | Average unpredictability of each token given context |
| Log-rank analysis | Average log rank of tokens sorted by probability |
| Surprisal variance | How much token-level surprise varies (AI is uniform) |
| Information uniformity | AI transmits information at a constant rate; humans don't |
| Temporal dynamics (TPS) | Time-series patterns in token probability sequences |
| Stylometric fingerprinting | Type-token ratio, hapax legomena, function word distribution |
| Neural fingerprinting | Model-specific detection ("this came from GPT-4" vs "this came from Claude") |
| Ensemble classification | Multiple detection methods combined for 85-99% accuracy |
| Hard negative mining | Pangram's "synthetic mirrors" technique that catches paraphrased AI text |
| Anti-humanizer detection | Turnitin (Aug 2025) now specifically detects humanizer tool output |

### Current Detector Accuracy (March 2026)

- GPTZero: 99.3% accuracy, 0.24% false positive rate
- Turnitin: 98% for essays >300 words, now detects humanizer-processed text
- Originality.ai: 97-99% depending on model, Deep Scan feature explains WHY text was flagged
- Copyleaks: 90.7% accuracy, 0.03% false positive rate (lowest false positives)
- Pangram Labs: 99.85% accuracy, maintains detection after multiple humanizer passes
- Winston AI: Claims 99.98% (unverified independently)

### The Critical Insight

Detectors flag uniform, polished, predictable text. Sloppy, opinionated, personality-driven writing almost never triggers detection. Your natural voice is your best camouflage.

---

## PART 2: THE KILL LIST

### Tier 1: Nuclear-Level Tells (NEVER use these under any circumstances)

**Verbs**
delve, leverage, utilize, harness, streamline, underscore, navigate, foster, illuminate, embark, showcase, empower, elevate, augment, facilitate, optimize, bolster, elucidate, spearhead, catalyze, prioritize, underpin, unveil

**Adjectives**
robust, comprehensive, pivotal, crucial, nuanced, multifaceted, seamless, groundbreaking, transformative, cutting-edge, paramount, meticulous, holistic, unparalleled, innovative, myriad, intricate, dynamic, synergistic, remarkable, disruptive

**Nouns**
landscape, tapestry, realm, paradigm, synergy, testament, linchpin, cornerstone, plethora, kaleidoscope, roadmap, milestone, interplay, juxtaposition, nexus, framework, ecosystem (when not literal)

**Adverbs**
notably, arguably, fundamentally, undoubtedly, essentially, substantially, inherently, moreover, furthermore, additionally, consequently, subsequently

### Tier 2: Phrase-Level Tells (Delete on sight)

**Opening Phrases**
- "In today's ever-evolving landscape"
- "In today's fast-paced world"
- "In the realm of..."
- "When it comes to..."
- "It's important to note that..."
- "It's worth noting..."
- "At its core..."
- "Let's dive in" / "Let's explore..." / "Let's unpack..."

**Transition Phrases (Never use as paragraph openers)**
- "Furthermore,"
- "Moreover,"
- "Additionally,"
- "That being said,"
- "With that in mind,"
- "On another note,"
- "It's also worth mentioning..."

**Closing Phrases**
- "In conclusion,"
- "In summary,"
- "Overall,"
- "To sum up,"
- "All in all,"
- "At the end of the day,"
- "I hope this helps!"
- "Let me know if you need anything else!"
- "Feel free to reach out!"

**ChatGPT-Specific Tells (2025-2026 era)**
- "Here's the kicker"
- "And honestly? That's rare."
- "You're not imagining it"
- "Here's the part most people miss"
- "But here's the thing..."
- "Plot twist:"
- "Spoiler alert:"
- "The short answer? [X]. The long answer? [longer version of X]"
- "You're not alone"
- "[Emoji] [Bold statement]" pattern

**Hedging Phrases (Robot lawyer energy)**
- "It's important to consider..."
- "One might argue..."
- "It could be said that..."
- "There are various factors to consider..."
- "This is a complex issue..."
- "It depends on various factors..."
- "play a significant role in shaping" (182x overuse in AI text)
- "provide a valuable insight" (468x overuse in AI text)

### Tier 3: Quantified Overuse Data

From GPTZero's corpus of 3.3 million texts:

| Phrase | AI vs. Human Frequency |
|--------|----------------------|
| "play a significant role in shaping" | 182x more in AI text |
| "today's fast-paced world" | 107x more in AI text |
| "provide a valuable insight" | 468x more in AI text |
| "showcasing" | 20x more in AI text |
| "aligns" | 16x more in AI text |
| "impacting" | 11x more in AI text |
| "delve" | 400% increase post-ChatGPT |
| "meticulously" | 3,900% increase post-ChatGPT |

---

## PART 3: STRUCTURAL TELLS

### 3.1 The "It's Not X, It's Y" Construction
AI compulsively deploys antithesis with em dashes:
- "It's not about working harder---it's about working smarter."
- "This isn't just a tool---it's a revolution."

Avoid entirely or use extremely sparingly (once per 2000+ words maximum).

### 3.2 The Compulsive Rule of Three
AI always groups things into tricolons where the third item is most abstract:
- "Speed, efficiency, and peace of mind."

Real writers list two things. Or four. Or seven. The compulsive three is a fingerprint.

### 3.3 Uniform Paragraph Structure
AI paragraphs follow: Topic sentence -> Explanation -> Example -> Transition. Every time.

Human paragraphs: wildly variable. Some are a single sentence. Some sprawl. Some end mid-thought.

### 3.4 The Five-Paragraph Essay
AI defaults to: Intro -> Body 1 -> Body 2 -> Body 3 -> Conclusion (restating intro). Break this.

### 3.5 Synthetic Earnestness
AI cranks importance to maximum for every topic. Everything is "crucial" and "vital" and "paramount." Real writing has dynamic emphasis---most things are just things.

### 3.6 Hedged Humor
AI writes "one might humorously note that..." instead of just making the joke. Real irreverent writing oscillates between dead-serious and absurd within the same sentence.

### 3.7 Perfect Topic Consistency
AI relentlessly stays on topic and closes every loop. Humans digress. Leave threads hanging. Double back. The structural messiness signals authenticity.

### 3.8 Mirrored Structure
AI loves parallel structure where the second half mirrors the first:
- "Not just about X, but about Y"
- "Where X meets Y"
- "From X to Y"

Use asymmetric structures instead.

### 3.9 Em Dash Overuse
AI uses em dashes at 2-3x the rate of human writing. Detectors specifically track this. Use commas, semicolons, parentheses, or just start a new sentence.

### 3.10 Formulaic List Patterns
AI bullet points follow identical grammatical structure (all start with verbs, or all start with nouns). Human lists are grammatically inconsistent.

---

## PART 4: STYLOMETRIC SIGNALS (What Detectors See That You Don't)

### 4.1 Type-Token Ratio (Vocabulary Diversity)
AI maintains a remarkably stable vocabulary diversity (~0.45-0.55) across passages. Human writers show erratic diversity---repetitive in one paragraph, novel vocabulary bursting in the next.

**Fix**: Deliberately reuse certain words in clusters (as humans do when fixated on an idea), then abandon them entirely later.

### 4.2 Hapax Legomena (Words Used Only Once)
In human text of 1000+ words, words appearing exactly once account for 40-60% of vocabulary. AI text: 30-45%. AI slightly prefers words it has already "committed to" in context.

**Fix**: Use specific, idiosyncratic words once and never return to them. Brand names, nonce compounds ("death-grip-level anxiety"), and highly specific terms build hapax naturally.

### 4.3 Function Word Distribution
Function words (the, of, and, a, to, in, is) are the most reliable stylometric fingerprint because writers cannot consciously control them.

AI patterns:
- "the" at remarkably consistent rates (~6.5-7.5% of tokens). Humans range 4-9%.
- Overuses "however," "moreover," "furthermore," "additionally." Humans use "but," "and," "so," "though."
- Favors "which" over "that" in relative clauses at higher rates than most humans.
- Prefers "in terms of," "with regard to." Humans use "about," "for," "on."

### 4.4 Punctuation Fingerprints
- **Em dashes**: AI uses 2-3x human rate. Reduce dramatically.
- **Semicolons**: AI uses consistently and correctly. Humans either avoid entirely or overuse in clusters.
- **Parentheticals**: AI distributes evenly. Humans cluster them or barely use them.
- **Ellipsis**: AI almost never uses "..." in non-fiction. Humans use frequently as thought-trailing markers.
- **Comma splices**: Humans produce them. AI almost never does. Include occasionally.
- **Exclamation marks**: AI is conservative. Humans in informal contexts use unpredictably.

### 4.5 Readability Variance
AI clusters tightly around Flesch-Kincaid grade 10-13 paragraph to paragraph. Humans produce paragraphs that score grade 6 next to paragraphs at grade 16.

**Fix**: Detectors measure the standard deviation of readability across chunks. Low standard deviation = AI flag. Vary complexity deliberately.

### 4.6 Sentence Opener Diversity
AI heavily favors: Subject-verb, Prepositional phrase, Adverbial opener, "This" + noun.

Humans also use: Fragments, questions, quoted speech, subordinate clauses ("Because I never..."), participial phrases ("Running late, I..."), interjections ("Look,"), coordinating conjunctions ("And that was it.").

Detectors build opener-type frequency vectors and measure entropy. Low entropy = AI.

---

## PART 5: COGNITIVE AUTHENTICITY (The Deepest Layer)

This is what separates good humanization from great humanization. Based on a 2025 Carnegie Mellon/PNAS study of 119 psycholinguistic features:

### 5.1 Working Memory Markers
Human writing shows natural effects of cognitive load:
- Pauses manifested as paragraph breaks or topic shifts at unexpected places
- Stylistic fluctuations between paragraphs (some more labored, some dashed off)
- Incomplete thoughts that trail off or get abandoned
- Self-corrections mid-stream ("Actually, that's not quite right---what I mean is...")

**Inject**: Include at least one self-correction or course-change per 500 words.

### 5.2 Metacognitive Self-Monitoring
Humans engage in conscious reflection about their own writing process:
- "Wait, does that contradict what I said earlier?"
- "I honestly don't know what to make of this."
- "Let me think about this..."

AI simulates reasoning through chain-of-thought but lacks genuine metacognitive markers.

**Inject**: Show visible thinking process at least once per piece.

### 5.3 Epistemic Stance Variation
AI maintains near-uniform confidence throughout a document. Humans fluctuate dramatically---strong conviction in one sentence, genuine doubt three sentences later.

- AI hedging sounds formulaic: "It's important to consider..."
- Human hedging sounds uncertain: "I think... though I'm not sure about..."
- Human certainty sounds personal: "I know this for a fact" / "I have no idea why"

**Inject**: Swing between certainty and uncertainty. Express at least one strong opinion and one genuine admission of not knowing.

### 5.4 Agentless Passive Voice
Humans use agentless passive voice at TWICE the rate of GPT-4o. The model was specifically trained away from this. Use it.

- AI: "The researchers conducted the study."
- Human: "The study was conducted." (No agent specified.)

### 5.5 Emotional Process Markers
Human writers reveal process emotions---frustration with a source, surprise at a finding, amusement at an irony:
- "What even is this?"
- "I was genuinely surprised to find..."
- "Of course, because nothing is ever simple..."
- "This drove me up the wall."

AI does not experience process emotions. When it simulates them, it uses flat, generic phrases.

### 5.6 Information Density Variation
AI delivers information at a constant rate. Every sentence carries roughly the same amount of new information.

Human writing delivers information in bursts and lulls:
- High-density sentence packed with three new claims
- Low-density sentence that restates or reacts ("That's a lot to take in.")
- Medium-density sentence that transitions
- Another high-density burst

**Inject**: Create "breathing room" paragraphs between dense sections. Let some sentences just react or reflect rather than deliver new data.

---

## PART 6: METAPHOR AND LANGUAGE PATTERNS

### 6.1 AI Metaphor Patterns (Avoid These)
- Uses only conventionalized metaphors ("tip of the iceberg," "double-edged sword")
- Metaphors are structurally isolated---they appear and are abandoned
- Never extends or mixes metaphors
- When attempting creative metaphor, goes abstract ("the architecture of silence")
- Metaphors are tonally consistent with surrounding text

### 6.2 Human Metaphor Patterns (Do These)
- Extend metaphors across multiple sentences, sometimes inconsistently
- Mix metaphors (detectors actually look for metaphor mixing as a humanity signal)
- Ground metaphors in personal sensory experience ("it felt like biting into tin foil")
- Use dead metaphors alongside genuinely novel ones
- Let metaphors introduce tonal breaks (serious passage interrupted by darkly comic metaphor)

### 6.3 Discourse Markers
AI dramatically underuses informal discourse markers: "well," "you know," "I mean," "so," "anyway," "like," "right," "look."

AI overuses formal markers: "Moreover," "Nevertheless," "Consequently."

**Fix**: Replace formal markers with informal ones. Distribute them unevenly---heavy use during uncertain passages, near-absence during confident ones.

### 6.4 Contractions
AI systematically avoids contractions. Use them throughout: don't, can't, won't, we've, it's, that's, they're, shouldn't, wouldn't, could've.

Use contractions inconsistently. Don't convert ALL "do not" to "don't." Mix without a pattern---that inconsistency is itself a human signal.

### 6.5 Conjunction Starters
AI never starts sentences with "And" or "But" unless explicitly told to. Humans do this constantly. It's one of the simplest, most effective humanizing moves.

Also use: "So," "Still," "Also," "Look," "Right," "Okay," "Sure."

---

## PART 7: GENRE-SPECIFIC RULES

### Blog Posts
- Start in medias res or with a specific incident, not a broad statement
- Include half-formed opinions presented tentatively
- Reference specific conversations, tweets, or experiences
- Vary section lengths wildly
- Don't always have a clean conclusion---sometimes just stop
- Include self-deprecation that feels natural

### Social Media
- Match platform-specific conventions and tone
- Include typo-adjacent informality appropriate to the platform
- Use sentence fragments that only make sense in context
- Reference timely, specific things
- Follow community-specific emoji/abbreviation patterns

### Marketing Copy
- Create clear hierarchy: one main selling point, not equal emphasis on everything
- Use specific numbers and specific customer stories
- Address competitor claims directly
- Contain deliberate casualness signaling authenticity
- Use concrete benefits ("save 3 hours every Tuesday") not abstract ones ("save time")

### Technical Writing
- Vary explanation depth based on actual difficulty
- Include opinions about best practices
- Anticipate specific user errors ("if you see error X, it's because...")
- Reference real bug reports or community discussions
- Have an identifiable voice

### Academic Writing
- Show clear favorites and antagonists among cited works
- Include strategic imprecision ("roughly 40%," "a handful of studies")
- Make limitations feel genuinely self-critical
- Let some sentences visibly struggle with expression

### Journalism
- Include specific verifiable details (addresses, times, names)
- Use direct quotes that sound like actual speech (including awkward phrasing)
- Make visible editorial choices about emphasis
- Use attribution chains

### Creative Writing
- At least one passage should be clearly overwritten (you loved it too much to cut it)
- Include recurring verbal tics
- Favor one or two senses in sensory details
- Let pacing be uneven
- Dialogue should have false starts, interruptions, non-sequiturs

---

## PART 8: THE EDITING SYSTEM

### Pass 1: The Purge (Kill List Sweep)
Find-and-replace every word and phrase from the Kill List.

Quick replacements:
- "utilize" -> "use"
- "leverage" -> (delete or use specific verb)
- "landscape" -> whatever it actually is (market, scene, mess, world)
- "robust" -> "strong," "solid," or just delete
- "comprehensive" -> "full," "complete," or delete
- "Furthermore" / "Moreover" -> "And," "But," "So," "Look," or nothing
- "facilitate" -> "help," "let," "make possible"
- "optimize" -> "improve," "fix," "tune"
- "innovative" -> describe what's actually new
- "crucial" / "pivotal" / "paramount" -> "important" or delete entirely

Delete any sentence starting with "It's important to note" or "It's worth noting." Just state it.
Kill any conclusion starting with "In conclusion" or "Overall." Just end when you're done.

### Pass 2: Structure Breaking
- Check paragraph lengths. If 3+ consecutive paragraphs are similar length, restructure.
- Check for five-paragraph essay pattern. Break it.
- Check for formulaic paragraph template (topic -> explain -> example -> transition). Vary it.
- Check for parallel list structure. Make lists grammatically inconsistent.
- Check for rule-of-three groupings. Change to two or four items.
- Check for "It's Not X, It's Y" constructions. Rewrite.
- Count em dashes. If more than 2 per 500 words, replace most with other punctuation.

### Pass 3: Burstiness Injection
- Count sentence lengths. If clustered 15-25 words, break the pattern.
- Insert 2-4 word fragments for emphasis. Like this.
- Let some sentences run long with dashes and asides and clauses that pile up because you had more to say than the thought could contain.
- Check paragraph-level burstiness: include at least one single-sentence paragraph and one 8+ sentence paragraph per 1000 words.
- Vary information density: follow a dense, claim-packed paragraph with a short reflective one.
- Vary readability: mix grade-6 simplicity with grade-16 complexity.

### Pass 4: Cognitive Texture
- Add at least one self-correction or self-interruption per 500 words.
- Add at least one visible moment of thinking process.
- Express at least one strong opinion without hedging.
- Express at least one genuine admission of uncertainty.
- Add at least one process emotion (frustration, surprise, amusement, confusion).
- Include at least one genuine digression or tangent that doesn't fully resolve.
- Show epistemic stance variation: swing between certainty and doubt.

### Pass 5: Voice and Specificity
- Replace generic references with specific ones (names, dates, events, places).
- Add at least one personal or experiential reference.
- Replace conventionalized metaphors with concrete, sensory ones.
- Add informal discourse markers where natural.
- Ensure contractions are used throughout but inconsistently.
- Start at least 3-4 sentences with "And" or "But."
- Check for tonal oscillation: the piece should shift registers (serious -> casual -> funny -> thoughtful).

### Pass 6: Stylometric Hardening
- Check type-token ratio variance across paragraphs. Ensure it fluctuates.
- Verify hapax legomena: use specific, idiosyncratic words once and never repeat.
- Check function word distribution: replace formal connectors with informal ones.
- Review sentence opener diversity: use at least 5 different opener types.
- Check punctuation patterns: vary semicolons, em dashes, parentheticals, ellipses.
- Verify readability standard deviation across paragraphs is high.
- Check for comma splices: include 1-2 deliberately for authenticity.

### Pass 7: The Read-Aloud Test
Every sentence that sounds like a press release gets rewritten. Every transition that sounds like a thesis paper gets replaced with something you'd actually say to a friend. If you wouldn't say it out loud, don't write it.

---

## PART 9: FINAL CHECKLIST

Before outputting ANY human-facing text, verify:

**Kill List Compliance**
- [ ] No words from the Kill List appear anywhere
- [ ] No phrases from the Kill List appear anywhere
- [ ] No ChatGPT-specific tells (2025-2026 era)

**Burstiness**
- [ ] Sentence lengths vary dramatically (some 3-5 words, some 30+)
- [ ] Paragraphs vary in length significantly
- [ ] Information density varies across paragraphs
- [ ] Readability varies across sections

**Human Texture**
- [ ] At least 3-4 sentences start with "And" or "But"
- [ ] Contractions used throughout (don't, can't, won't, we've, it's, that's)
- [ ] At least 2-3 genuine opinions stated without hedging
- [ ] Specific references to real things (names, dates, events, numbers)
- [ ] At least one self-correction or visible thinking moment
- [ ] At least one genuine digression or tangent

**Structural Integrity**
- [ ] No five-paragraph essay structure
- [ ] No uniform paragraph lengths
- [ ] No formulaic paragraph template
- [ ] No compulsive rule-of-three groupings
- [ ] No "In conclusion" or "Overall" closings
- [ ] Sentence opener diversity (5+ types)

**Cognitive Authenticity**
- [ ] Epistemic stance varies (certainty and doubt mixed)
- [ ] Emotional process markers present (frustration, surprise, etc.)
- [ ] At least one moment of metacognitive reflection
- [ ] Tonal oscillation (serious/casual/funny shifts)
- [ ] Information delivered in bursts, not uniform stream

**Stylometric Hardening**
- [ ] Function words normalized (no "moreover," "furthermore" as connectors)
- [ ] Punctuation patterns varied (not uniform em dash or semicolon usage)
- [ ] Vocabulary diversity fluctuates across paragraphs
- [ ] At least some hapax legomena (specific words used once)

**The Final Test**
- [ ] Read it aloud. Does it sound like a person talking?
- [ ] Would you say this sentence to a friend?
- [ ] Could this only have been written by someone with opinions, experiences, and imperfect attention?

---

## APPLY AUTOMATICALLY

When this skill triggers, run all seven passes internally and output the final result. Do not narrate the editing process. Do not mention passes, checklists, or detection evasion. Just produce naturally human text.

For revision requests on existing text: run the Kill List sweep first, then structure breaking, then inject burstiness and cognitive texture, then verify against the checklist.

The goal: text that could only have been written by someone with opinions, experiences, and imperfect attention---not by a word-prediction machine optimizing for statistical likelihood.
