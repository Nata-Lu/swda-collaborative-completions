# Collaborative Completions in Dyadic Telephone Conversations
### Corpus Analysis — SwDA (Switchboard Dialogue Act Corpus)

> This notebook is part of an internship project at **LPL/LIS, Aix-Marseille University** (MaSCo program) investigating collaborative completions in human–human and human–LLM conversations. This component focuses on the human–human baseline: identifying and characterising `^2`-tagged utterances in the Switchboard corpus as proxies for interactional alignment and conversational agency.

---

## Research Question

Do collaborative completions (tagged `^2` in SWBD-DAMSL) serve as proxies for **interactional alignment** and **conversational agency** in dyadic telephone conversations between strangers?

## Pipeline

| Step | Description |
|------|-------------|
| 1. Setup & data loading | Corpus reader, path definitions, session management |
| 2. Corpus-level exploration | Conversations, speakers, topics, demographics |
| 3. Completion distribution | Tag variant analysis, per-conversation counts, topic and demographic correlates |
| 4. Position analysis | Testing the *second-half hypothesis* — do completions cluster toward conversation end? |
| 5. Data preparation | Building annotated completion dataframe with context windows for manual taxonomy annotation |

## Data

[Switchboard Dialogue Act Corpus (SwDA)](https://github.com/cgpotts/swda) — 1,155 dyadic telephone conversations between strangers, annotated with SWBD-DAMSL dialogue acts.

| Metric | Value |
|--------|-------|
| Conversations | 1,155 |
| Unique speakers | 440 |
| Mean utterances/conversation | 192 (median 173) |
| Total `^2` completions identified | 744 |
| Conversations containing completions | 455 (39.4%) |

## Key Findings

**Completion distribution**
- 744 collaborative completions across 455 conversations (39.4%); 60.6% of conversations contain none, confirming completions are a selective rather than universal phenomenon.
- Distribution is strongly right-skewed: median 1 completion/conversation, mean 1.64, max 7.
- 96.2% are standalone `^2` tags; the remaining 3.8% are compound tags (e.g. `qy^2`, `sd^2`) carrying additional functional information.

**Conversation length**
- Completion count correlates positively with utterance count (Pearson r = 0.321) and duration (r = 0.170), both p < 0.001.
- Utterance count is nearly twice as strong a predictor as clock time, suggesting turn-taking density matters more than raw duration.

**Topic**
- No systematic topic effect: everyday topics (Restaurants, Baseball) top the ranking, but thematic category is not a reliable predictor. Completions appear to depend on interactional dynamics rather than subject matter.

**Speaker demographics**
- No significant effect of sex, education, dialect area, or age difference on completion frequency. Demographic similarity does not predict collaborative completion occurrence.

**Position analysis — the second-half hypothesis**
- Wilcoxon signed-rank test confirms completions occur significantly later in conversations than chance (W = 157,367.5, p < 0.001): mean position 0.535, median 0.550; 55.1% occur after the midpoint.
- Effect is modest: conversations do not show a sharp late-conversation surge, consistent with a gradual common-ground accumulation model rather than a threshold effect.
- In longer conversations, the first completion appears at a relatively earlier point (Spearman ρ = -0.188, p < 0.001), suggesting more turns create more opportunities for alignment to emerge.

## Methodological Note

Raw `act_tag` values are used throughout rather than the `damsl_act_tag()` normalisation method. The normalisation regex strips `^`-modifiers from compound tags (`sd^2` → `sd`), which would silently discard ~60 compound-tag completions. Standalone `^2` is unaffected, but the raw tags are used to preserve the full picture.

## Output

The notebook produces a context-windowed annotation sheet (`cc_annotation_sheet.csv`) with 10-utterance pre-context and 5-utterance post-context for each of the 744 completions, ready for manual taxonomy annotation covering:
- Triggering mechanism (solicited / unsolicited)
- Syntactic type (Expansion / CTCU Completion / Terminal item)
- Pragmatic function (affiliative / disaffiliative with subfunctions)
- Ratification status

## Dependencies

```
swda          # cgpotts/swda corpus reader (cloned from GitHub)
pandas
numpy
matplotlib
seaborn
scipy
```

## Repository Structure

```
.
├── swda_completions_analysis.ipynb   # Full analysis notebook (Colab-native)
└── README.md
```

> **Note:** The notebook is designed to run in Google Colab with data stored in Google Drive. Open directly in Colab using the badge below — no local setup required.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/swda_completions_analysis.ipynb)

## References

- Godfrey, J. J., Holliman, E. C., & McDaniel, J. (1992). SWITCHBOARD: Telephone speech corpus for research and development. *ICASSP*.
- Jurafsky, D., et al. (1997). Switchboard SWBD-DAMSL shallow-discourse-function annotation coders manual.
- Potts, C. SwDA corpus reader. https://github.com/cgpotts/swda
