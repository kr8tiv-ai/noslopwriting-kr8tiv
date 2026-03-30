# No AI Slop Writing

**Make writing sound authentically human by eliminating AI detection signals, injecting natural variation, and producing text with genuine cognitive texture.**

A Claude Code skill that transforms AI-generated text into prose that reads like it was written by a person with opinions, experiences, and imperfect attention --- not by a word-prediction machine optimizing for statistical likelihood.

---

## Why This Exists

AI detectors have gotten scary good. GPTZero hits 99.3% accuracy. Turnitin now specifically detects text that's been run through humanizer tools. Pangram Labs claims 99.85%. And the word "delve" has become so radioactive that its mere presence in your text is basically a confession.

But here's the thing most humanization tools get wrong: they focus entirely on what to *remove* (kill list words, structural patterns) and almost nothing on what to *add*. Removing "delve" and "landscape" gets you maybe 30% of the way there. The other 70% is about injecting the cognitive texture that only real human writing has --- the self-corrections, the tangents, the tonal shifts, the moments where the writer visibly thinks on the page.

This skill does both. It's built on research from 30+ open-source projects, academic papers from Carnegie Mellon, EMNLP, and PNAS, detection tool documentation from GPTZero, Turnitin, Originality.ai, Copyleaks, and Pangram Labs, and community-sourced techniques from Reddit, Twitter, and the Wikipedia AI Cleanup project.

---

## What's Inside

```
noslopwriting-kr8tiv/
|-- SKILL.md                          # The main Claude Code skill (install this)
|-- references/
|   |-- kill-list.md                  # Complete vocabulary kill list with replacements
|   |-- structural-patterns.md        # 14 structural tells and how to break each one
|   |-- genre-rules.md                # Genre-specific rules (blog, social, marketing, tech, academic, journalism, fiction, crypto)
|   |-- examples.md                   # Before/after transformation examples
|-- SOURCES.md                        # Full source attribution with links
|-- LICENSE                           # MIT
|-- README.md                         # You are here
```

---

## Install

### Claude Code (CLI)

```bash
# Clone to your Claude skills directory
git clone https://github.com/kr8tiv-ai/noslopwriting-kr8tiv.git ~/.claude/skills/noslopwriting-kr8tiv
```

Or manually copy `SKILL.md` to `~/.claude/skills/noslopwriting-kr8tiv/SKILL.md`.

### Cursor / Windsurf / Any AI Coding Tool

Copy the contents of `SKILL.md` into your project's system prompt, custom instructions, or rules file.

### ChatGPT / Claude Web / Gemini

Paste the contents of `SKILL.md` as the first message in your conversation, or add it to Custom Instructions.

---

## How It Works

### Automatic Trigger

The skill activates when you:
- Ask to "make it sound human," "humanize," "remove AI tone," "sound natural"
- Mention AI detectors (GPTZero, Originality.ai, Turnitin, etc.)
- Request articles, blog posts, social media content, or any public-facing text
- Say "no slop," "anti-slop," "avoid AI detection"

When triggered, it applies all rules silently. No narration. No "I'm now removing AI tells." Just naturally human text from the start.

### The 7-Pass Editing System

When revising existing text:

| Pass | What It Does |
|------|-------------|
| **1. The Purge** | Find-and-replace sweep of 100+ kill list words and phrases |
| **2. Structure Breaking** | Breaks uniform paragraphs, five-paragraph essays, formulaic transitions, rule-of-three patterns |
| **3. Burstiness Injection** | Varies sentence lengths (3-word fragments to 40-word run-ons), paragraph lengths, information density, and readability |
| **4. Cognitive Texture** | Adds self-corrections, visible thinking, strong opinions, genuine uncertainty, process emotions, tangents |
| **5. Voice & Specificity** | Injects specific references, personal experiences, contractions, conjunction starters, tonal oscillation |
| **6. Stylometric Hardening** | Normalizes type-token ratio variance, hapax legomena, function words, sentence openers, punctuation patterns |
| **7. Read-Aloud Test** | Every sentence that sounds like a press release gets rewritten |

---

## What Makes This Different

Most humanization tools stop at vocabulary replacement. This skill goes deeper across three layers:

### Layer 1: Surface (What other tools do)
- Kill list vocabulary removal
- Structural pattern breaking
- Sentence length variation

### Layer 2: Statistical (What detectors actually measure)
- Type-token ratio variance across paragraphs
- Hapax legomena (words used only once) density
- Function word distribution normalization
- Sentence opener diversity (5+ types)
- Punctuation pattern variation
- Readability standard deviation across sections

### Layer 3: Cognitive (What no other tool addresses)
- Working memory markers (self-corrections, incomplete thoughts)
- Metacognitive reflection ("Wait, does that contradict what I said earlier?")
- Epistemic stance variation (certainty and doubt mixed unpredictably)
- Information density burstiness (dense claims followed by breathing room)
- Emotional process markers (frustration, surprise, amusement)
- Genuine digressions and unresolved tangents

This third layer is based on a 2025 Carnegie Mellon/PNAS study that mapped 119 psycholinguistic features differentiating human from AI text. It's the hardest layer to fake and the most effective at defeating detection.

---

## The Kill List (Quick Reference)

The full list with replacement suggestions is in [references/kill-list.md](references/kill-list.md). Here are the worst offenders:

**Nuclear-level verb tells:** delve, leverage, utilize, harness, streamline, underscore, navigate, foster, illuminate, embark, showcase, empower, elevate, facilitate, optimize

**Radioactive adjectives:** robust, comprehensive, pivotal, crucial, nuanced, multifaceted, seamless, groundbreaking, transformative, cutting-edge, paramount, meticulous, holistic

**Instant-fail phrases:**
- "In today's ever-evolving landscape" (107x AI overuse)
- "play a significant role in shaping" (182x AI overuse)
- "It's important to note that..."
- "Furthermore," / "Moreover," / "Additionally," as paragraph openers
- "In conclusion," / "Overall," / "To sum up,"
- "Here's the kicker" / "And honestly? That's rare." (ChatGPT 2025-2026 tells)

---

## Detection Landscape (March 2026)

| Detector | Accuracy | Notable |
|----------|----------|---------|
| GPTZero | 99.3% | 7-component model; AI vocabulary detector flagging phrases at 10x-200x overuse |
| Turnitin | 98% | Now detects humanizer-processed text (Aug 2025) |
| Originality.ai | 97-99% | Deep Scan explains WHY text was flagged |
| Copyleaks | 90.7% | Lowest false positive rate (0.03%) |
| Pangram Labs | 99.85% | Maintains detection after multiple humanizer passes |

Key insight: Turnitin's August 2025 update specifically detects text that's been run through humanization tools. Simple vocabulary swapping is no longer enough --- you need the deeper cognitive and stylometric layers.

---

## Genre Support

The skill includes genre-specific rules for:
- **Blog posts** --- Start in medias res, not with broad context
- **Social media** --- Platform-appropriate informality and conventions
- **Marketing copy** --- One selling point with specific numbers, not everything at once
- **Technical docs** --- Varying explanation depth, opinionated best practices
- **Academic writing** --- Strategic imprecision, visible intellectual struggle
- **Journalism** --- Specific details, authentic quotes, editorial choices
- **Creative fiction** --- Uneven pacing, recurring tics, overwritten passages
- **Crypto/Web3** --- Insider slang, self-aware irreverence, technical specificity

Full genre rules in [references/genre-rules.md](references/genre-rules.md).

---

## Research Foundation

This skill synthesizes:

- **12+ academic papers** including studies from Carnegie Mellon, EMNLP, PNAS, ACL, Nature, and arXiv
- **15+ open-source projects** including blader/humanizer (11k+ stars), sam-paech/antislop-sampler, NousResearch/autonovel, and more
- **6 major detection tools** analyzed for their specific detection methods and weaknesses
- **Community techniques** from Reddit (r/ChatGPT, r/ClaudeAI, r/PromptEngineering), Twitter/X, and specialist blogs
- **Wikipedia's "Signs of AI Writing"** guide, maintained by WikiProject AI Cleanup from thousands of real AI-generated edits
- **GPTZero's corpus analysis** of 3.3 million texts quantifying AI vs. human word frequency differences

Full attribution with links in [SOURCES.md](SOURCES.md).

---

## Contributing

Found a new AI tell? A word that should be on the kill list? A detection technique we missed? Open an issue or PR.

**Especially wanted:**
- New ChatGPT/Claude/Gemini-specific vocabulary tells (these evolve fast)
- Genre-specific rules for genres we haven't covered
- Detection tool updates and accuracy benchmarks
- Before/after examples
- Academic papers on AI text detection or stylometric analysis

---

## Credit

Built by [@kr8tiv-ai](https://github.com/kr8tiv-ai).

Standing on the shoulders of: [blader/humanizer](https://github.com/blader/humanizer), [jpeggdev/humanize-writing](https://github.com/jpeggdev/humanize-writing), [sam-paech/antislop-sampler](https://github.com/sam-paech/antislop-sampler), [NousResearch/autonovel](https://github.com/NousResearch/autonovel), [Wikipedia AI Cleanup project](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), and the researchers at Carnegie Mellon, EMNLP, and Pangram Labs whose work makes this possible.

---

## License

MIT. Use it, fork it, improve it, share it.
