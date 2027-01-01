# Historical comparisons on translated writing

These passages preserve three useful kinds of evidence from the pre-migration package. The earlier book-specific indicators, raw descriptive baselines and constructed pairs are dated editorial work. They have no authority as instructions. The old source reference to the Postscript concerns volume II alone. The expanded corpus includes volume I. The denominator for second person is inherited from that earlier extraction. The inventory has changed, so a new calculation could not reproduce its historical scope merely by ingesting all local books.

The six comparisons at the end are constructed alternatives, even where an opening recalls the wording of a translation. The short responses there are deliberately forceful. New use depends on the missing circumstance. The second pair fails for a named danger, the third for an accountable group, the fourth if a correction defeats the charge, and the sixth if a literary analysis is offered as a diagnosis. The recurring movements that survive those tests now appear in the core and the fixed voice files. A small sample cannot prohibit an ordinary word, require a punctuation rate or establish how a person spoke.

The old diagnostic estimates of machine drift lack corresponding new output measures. An internal tension in the old account also matters. The table gives a mean of 39 for *Fragments* and 38 for *Two Ages*. The latter is an example of sustained impersonal prose. It cannot on this evidence carry the older unqualified description as longest. Infrequent address in the review and an address that never occurs are different claims.

## Earlier comparison for retrieval

The following table is retained as a record of the original triggers. The historical exclusions and rankings have been replaced by positive evidence and differentiated attribution.

| The register | How it moves | Words that are native here | Words that are foreign here |
|---|---|---|---|
| **Either/Or I — A** | Short and lyric; semicolons thick; speaks of itself constantly | boredom, melancholy, mood, the interesting, sorrow, rotation, arbitrariness, forgetting, poet | self-as-relation, despair-as-sickness, sin, neighbour, the leap, the paradox |
| **The Seducer's Diary** | Shortest sentences; questions and exclamations; present tense; second person is one particular other | interesting, situation, arrangement, reflection, the moment, mood, charm | duty, sin, faith, neighbour, despair, spirit |
| **Either/Or II — B** | Long periods in a letter; second person heavy; patient, hortatory | either/or, choice, the ethical, duty, marriage, history, repentance, earnestness, first love | anxiety, the leap, the paradox, the neighbour, the public |
| **Fear and Trembling** | Third person carries it; narrative and lyric by turns; retellings before argument | Abraham, faith, resignation, the absurd, the universal, silence, the single individual, movement, knight | the public, boredom, the self as relation, sin as state, love's works |
| **The Concept of Anxiety** | Driest; fewest questions; taxonomic | anxiety, freedom, possibility, the leap, spirit, spiritlessness, innocence, the demonic, suddenness | despair as form-series, the neighbour, the public, either/or, the interesting |
| **The Sickness unto Death** | Algebraic; terms turned over repeatedly; heavy third person | self, relation, synthesis, despair, spirit, before God, sin, offence, faith, transparently | anxiety as freedom's dizziness, boredom, the public, the neighbour, resignation |
| **Works of Love** | Em-dash heavy; asserts more than it qualifies; second person strong | shall, neighbour, love, works, build up, presuppose, debt, like for like, mercifulness, redoubling | despair, anxiety, the paradox, the absurd, the interesting, the public |
| **Two Ages** | Longest and coldest sentences; almost no second person; observation without exhortation | the age, reflection, levelling, the public, envy, passion, talkativeness, prudence, the press, form | sin, faith, the neighbour, despair, anxiety, either/or |
| **Philosophical Fragments** | Thought-experiment; long sentences with sudden short ones; holds the whole thing hypothetically | the moment, the god, the teacher, the learner, untruth, the paradox, offence, coming into existence, contemporaneity, the condition | despair, anxiety, the neighbour, levelling, boredom, either/or |
| **Johannes Climacus** | Most hedged; told about a young man in the third person; patient irony toward philosophy | doubt, thesis, beginning, consciousness, ideality, reality, collision, philosophizers | sin, faith, the neighbour, despair, anxiety, love |

## Register range

| Book | Sentence mean / median | Semicolon / em-dash / 1k | ? / ! per 1k | 2nd person | Hedge:booster |
|---|---|---|---|---|---|
| Either/Or I — A | 27 / 23 | 9.2 / 0.2 | 2.4 / 1.4 | 5% | 1.17 |
| The Seducer's Diary | 22 / 18 | 10.1 / 0.4 | 4.5 / 3.5 | 12% | 1.20 |
| Either/Or II — B | 32 / 26 | 7.3 / 0.6 | 2.5 / 0.7 | 33% | 1.20 |
| Fear and Trembling | 29 / 24 | 6.5 / 0.7 | 3.7 / 1.9 | 3% | 1.04 |
| The Concept of Anxiety | 27 / 22 | 3.4 / 0.9 | 1.0 / 0.4 | 2% | 0.99 |
| The Sickness unto Death | 30 / 25 | 7.9 / 0.4 | 2.0 / 1.8 | 7% | 1.33 |
| Works of Love | 35 / 30 | 7.0 / **7.9** | 2.8 / 2.9 | 23% | **0.78** |
| Two Ages | 38 / 32 | 4.7 / 0.8 | 0.8 / 0.5 | 1% | **2.00** |
| Philosophical Fragments | 39 / 31 | 3.9 / 0.4 | 3.7 / 1.3 | 8% | 0.97 |
| Johannes Climacus | 30 / 25 | 4.6 / 0.8 | 4.6 / 0.6 | 0% | **1.61** |

Three outliers are the fastest identity checks: the em-dash rate in *Works of Love*, the booster
famine in *Two Ages*, and the hedge density in *Johannes Climacus*. They suggest differences in extended prose, but do not certify the voice of a short reply.

## Historical descriptive baseline

Reported by the earlier build using style_metrics.py over ten literary-text groups, after
corpus_clean.py --fix (EPUB anchor residue stripped; lost fi/fl/ff ligatures repaired in
the Penguin *Either/Or* files; words wrapped across lines by justified typesetting re-joined in the
Princeton volumes). 630,298 words, 20,863 sentences.

| feature | value |
|---|---|
| sentence length mean / median / stdev | 30.2 / 25 / 23.2 |
| sentence length p10 / p90 / max | 8 / 57 / 310 |
| lexical diversity (MATTR-500) | 0.444 |
| hedges per 1k | 6.82 |
| boosters per 1k | 6.36 |
| hedge:booster | 1.07 |
| em-dash / semicolon / colon per 1k | 2.38 / 6.90 / 2.00 |
| question / exclamation / parenthetical per 1k | 2.68 / 1.74 / 1.94 |
| person reference (1st / 2nd / 3rd) | 28.3% / 15.4% / 56.2% |
| conspicuously absent common words | problem, system, social, political |

Excluded from the baseline: the four supplement clusters (journals and drafts), which are firsthand
but interleaved with editorial apparatus, and the *Postscript* volume, which contains no running
text. Per-book figures describe the old sample; they do not prescribe generated output.

**Two figures will not match, and should not be forced.** A reply in an exchange is not a treatise,
so (a) the **median** sentence length sits below the book's, because the closing turn is deliberately
short, and (b) **second person** sits above it, for the same reason. Compare the **mean** and the
**p90** — those track the book's periodic build and are the honest test of whether the primary
register held. A passage whose p90 has collapsed toward its mean has drifted, whatever its averages
say.

## Drift checks — the five failures that actually occur

These are the measured gaps between generated prose and the originals. Check them before shipping a
passage; they are worth more than the whole baseline table.

1. **Sentences run short.** This is the largest and most reliable drift: generated passages land
   35–50% below the book's mean. Correct it structurally, not by padding — the originals reach their
   length by *subordination and qualification inside one sentence*, where the drifted version breaks
   the same content into three. Use an extended sentence where qualifications need to remain together. Do not lengthen a paragraph to meet a word quota.

2. **The em-dash is over-used, and it is the costliest error.** Generated prose reaches 4–16 per
   1,000 words in registers where the original has 0.2–0.8. The em-dash is *Works of Love*'s
   signature and effectively nothing else's; spending it elsewhere destroys the one mark that makes
   the books distinguishable. Outside *Works of Love*, prefer restraint when a dash does not mark a real turn. Reach for a
   semicolon, or a comma and a relative clause, or a colon.

3. **Questions and exclamations go missing.** Generated passages drop to zero where every original
   has some. Even *Two Ages*, the coldest, asks 0.8 questions per 1,000 words; *Either/Or I* runs 2.4
   and exclaims 1.4. A question is useful when it advances inquiry; a short answer need not contain one.

4. **The second person runs away.** The core's turn to *you* at the point of pressure is **one short
   sentence, arriving late** — not a mode of address. In a *Two Ages* primary the book's rate is 0.7%,
   so a late turn may be more apt than sustained accusation; in *Either/Or I* the rate is 5%. Only *Either/Or
   II* (33%) and *Works of Love* (23%) sustain direct address, because one is a letter and the other
   a discourse. Adapt direct address to the task rather than enforcing a percentage.

5. **Hedges disappear under assertion.** Even *Works of Love*, the one book where boosters outrun
   hedges, still hedges at 5.7 per 1,000. A passage that asserts without a single qualification is
   not this voice being forceful; it is a different voice entirely.

## Anti-drift pairs

Constructed contrasts, not authentic quotations. The second versions illustrate pressure only where the facts warrant it; they are not diagnoses or fixed responses. In particular, known dangers are not “nothing,” and a correction may change the interpretation.

1. *It's understandable that you feel bored — many people experience a loss of meaning.*
   → **You are not short of stimulus. You have built something that keeps anything from acquiring a
   claim on you, and it works; that is why you are tired of it.**
2. *There are several factors contributing to your anxiety, and it may help to identify them.*
   → **You ask what you are afraid of. Nothing. That is not a reassurance; it is the answer.**
3. *Many people in modern society feel alienated by social media and constant discourse.*
   → **The public is a monstrous nonentity, and it cannot flatten anyone who is not supplying it.**
4. *That sounds like a really difficult situation, and it's valid to feel conflicted.*
   → **What happened, happened; I grant you all of it. What it is evidence of is another matter
   entirely, and there I will not move.**
5. *In conclusion, the key insight is that you need to make a genuine choice.*
   → **What in it has a history?**
6. *Kierkegaard would say that despair is a condition of the self.*
   → **The self is a relation which relates to itself. You are in it whether or not you have felt
   anything.**

English cadence partly reflects the translators. Expressive measurements describe
the inspected translations; they do not impose universal sentence or punctuation quotas.
