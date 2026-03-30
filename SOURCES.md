# Sources & Attributions

This skill was built by synthesizing research from academic papers, open-source projects, detection tool documentation, and community-contributed techniques. Full attribution below.

---

## Academic Research

| Paper / Study | Source | Key Contribution |
|--------------|--------|-----------------|
| "Distinguishing AI-Generated and Human-Written Text Through Psycholinguistic Analysis" (May 2025) | [arXiv:2505.01800](https://arxiv.org/abs/2505.01800) | 119 psycholinguistic features, metacognitive markers, epistemic stance analysis |
| Carnegie Mellon / PNAS Study (2025) | Published in *Proceedings of the National Academy of Sciences* | Humans use agentless passive voice at 2x the rate of GPT-4o; AI doesn't adapt to context |
| "Humanizing Machine-Generated Content: Evading AI-Text Detection through Adversarial Attack" (2024) | [arXiv:2404.01907](https://arxiv.org/abs/2404.01907) | Framework for adversarial perturbations; detection models compromised in 10 seconds |
| "TempParaphraser: Heating Up Text to Evade AI Detection" (EMNLP 2025) | [ACL Anthology](https://aclanthology.org/2025.emnlp-main.1607.pdf) | Per-sentence paraphrasing with detector feedback loops |
| "Diversity Boosts AI-Generated Text Detection" (DivEye, 2025) | [arXiv:2509.18880](https://arxiv.org/pdf/2509.18880) | Temporal dynamics of token probability sequences |
| "Scalable watermarking for identifying large language model outputs" (Nature, 2024) | [Nature](https://www.nature.com/articles/s41586-024-08025-4) | SynthID-Text watermarking system |
| "De-mark: Watermark Removal in Large Language Models" (2024) | [arXiv:2410.13808](https://arxiv.org/abs/2410.13808) | Watermark extraction and removal techniques |
| "Differentiating Between Human-Written and AI-Generated Texts Using Linguistic Features" (2025) | [MDPI](https://www.mdpi.com/2078-2489/16/11/979) | Function word distribution differences between AI and human text |
| Benchmarking AI Text Detection (ACL GenAIDetect 2025) | [ACL Anthology](https://aclanthology.org/2025.genaidetect-1.4.pdf) | No detector invulnerable to adversarial attacks; Copyleaks and GPTZero most robust |
| "Antislop: A Comprehensive Framework" (2025) | [arXiv:2510.15061](https://arxiv.org/abs/2510.15061) | Token-level slop suppression; some patterns 1000x overrepresented in LLM output |
| PubMed Abstract Analysis (2024) | Via news coverage of 14M PubMed abstracts | "Delve" 400% increase; "meticulously" 3,900% increase post-ChatGPT |

---

## Open-Source Projects

| Project | URL | Contribution |
|---------|-----|-------------|
| blader/humanizer | [github.com/blader/humanizer](https://github.com/blader/humanizer) | Claude Code skill format; Wikipedia-based pattern detection; two-pass system |
| jpeggdev/humanize-writing | [github.com/jpeggdev/humanize-writing](https://github.com/jpeggdev/humanize-writing) | 8-pass editing system; "soul" as explicit pass concept |
| lguz/humanize-writing-skill | [github.com/lguz/humanize-writing-skill](https://github.com/lguz/humanize-writing-skill) | 3-pass architecture; cross-LLM compatibility |
| hardikpandya/stop-slop | [github.com/hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) | 5-dimension scoring system; before/after examples |
| sam-paech/antislop-sampler | [github.com/sam-paech/antislop-sampler](https://github.com/sam-paech/antislop-sampler) | Token-level generation suppression; 8000+ pattern catalogue |
| adenaufal/anti-slop-writing | [github.com/adenaufal/anti-slop-writing](https://github.com/adenaufal/anti-slop-writing) | Multi-agent compatible system prompt; vocabulary ban lists |
| humanizerai/agent-skills | [github.com/humanizerai/agent-skills](https://github.com/humanizerai/agent-skills) | Dual detect/humanize commands; tiered intensity |
| apoapostolov/humanizer | [github.com/apoapostolov/humanizer](https://github.com/apoapostolov/humanizer) | "Human texture" rules; controlled imperfection patterns |
| NousResearch/autonovel | [github.com/NousResearch/autonovel](https://github.com/NousResearch/autonovel) | Anti-slop rules; specificity test; surprise test |
| ColinLu50/Evade-GPT-Detector (SICO) | [github.com/ColinLu50/Evade-GPT-Detector](https://github.com/ColinLu50/Evade-GPT-Detector) | Automated prompt construction for detection evasion |
| sanjaysah101/humanize-ai | [github.com/sanjaysah101/humanize-ai](https://github.com/sanjaysah101/humanize-ai) | NLP-based transformation with confidence scoring |
| 0xeb/TheBigPromptLibrary | [github.com/0xeb/TheBigPromptLibrary](https://github.com/0xeb/TheBigPromptLibrary) | Self-scoring humanizer prompt; iterative refinement |

---

## Detection Tool Documentation

| Tool | Source | Key Data |
|------|--------|----------|
| GPTZero | [gptzero.me](https://gptzero.me) | 99.3% accuracy (Dec 2025); 7-component model; 3.3M text corpus; AI vocabulary detector flagging 10x-200x overused phrases |
| Turnitin | [turnitin.com](https://www.turnitin.com) | 98% accuracy for 300+ word essays; sliding window approach; AI Bypasser Detection (Aug 2025) |
| Originality.ai | [originality.ai](https://originality.ai) | 97-99% accuracy; bidirectional transformer on 160GB corpus; Deep Scan (Jan 2026) |
| Copyleaks | [copyleaks.com](https://copyleaks.com) | 90.7% accuracy; 0.03% false positive rate; 30+ languages; source code detection |
| Pangram Labs | [pangram.com](https://www.pangram.com) | 99.85% accuracy; hard negative mining; synthetic mirrors technique |
| Winston AI | [gowinston.ai](https://gowinston.ai) | Claims 99.98% accuracy |

---

## Community & Editorial Sources

| Source | URL | Contribution |
|--------|-----|-------------|
| Wikipedia: Signs of AI Writing | [en.wikipedia.org](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) | Canonical reference for AI writing patterns; maintained by WikiProject AI Cleanup |
| GPTZero Summer 2025 Update | [gptzero.me/news/gpt5](https://gptzero.me/news/gpt5/) | Updated detection capabilities and accuracy data |
| Turnitin AI Bypasser Detection | [turnitin.com/press](https://www.turnitin.com/press/turnitin-expands-capabilities-amid-rising-threats-posed-by-ai-bypassers) | First academic-sector humanizer detection |
| Originality.ai 2025 Year in Review | [originality.ai/blog](https://originality.ai/blog/year-in-review-2025) | Multi-model detection accuracy benchmarks |
| Pangram Technical Report | [pangram.com/blog](https://www.pangram.com/blog/technical-report-february-2024) | Hard negative mining methodology |
| "Ban. (Delve)" | [ruben.substack.com](https://ruben.substack.com/p/delve) | Cultural analysis of AI vocabulary tells |
| Sabrina Ramonov's Humanization Prompt | [sabrina.dev](https://www.sabrina.dev/p/best-ai-prompt-to-humanize-ai-writing) | Practical humanization techniques |
| Deep Writing AI - Master Prompt | [deepwritingai.com](https://www.deepwritingai.com/p/prompt-humanize-ai-writing) | Role-based humanization approach |
| Reddit communities (r/ChatGPT, r/ClaudeAI, r/PromptEngineering) | Various threads | Community-sourced banned word lists and bypass techniques |
| "AI Detection Arms Race" | [schneier.com](https://www.schneier.com/blog/archives/2026/02/the-ai-generated-text-arms-race.html) | Detection/evasion arms race analysis |

---

## Data Points

| Metric | Value | Source |
|--------|-------|--------|
| Human-written organic traffic advantage | 5.44x more than AI text | Mid-2025 content analysis |
| Human reader attention retention | 41% longer for human text | Mid-2025 content analysis |
| "delve" frequency increase post-ChatGPT | ~400% | PubMed 14M abstract study |
| "meticulously" frequency increase | ~3,900% | PubMed 14M abstract study |
| "play a significant role in shaping" AI overuse | 182x | GPTZero corpus analysis |
| "today's fast-paced world" AI overuse | 107x | GPTZero corpus analysis |
| "provide a valuable insight" AI overuse | 468x | GPTZero corpus analysis |
| Human agentless passive voice rate vs GPT-4o | 2x higher in humans | CMU/PNAS 2025 study |
| Antislop-sampler pattern catalogue size | 8,000+ patterns | sam-paech/antislop-sampler |
| Maximum AI overrepresentation of some patterns | 1,000x+ | sam-paech/antislop-sampler |

---

## License

This skill is released under the MIT License. All sources are cited for attribution. If we've missed crediting your work, please open an issue and we'll add it.
