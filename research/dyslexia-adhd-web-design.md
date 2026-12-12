# Research log: web design for readers with dyslexia and ADHD

Researched 2026-12-11 for the K.O. II beat missions guide. Sources are peer-reviewed studies, university research and standards bodies. Each finding carries a strength label:

- **strong**: meta-analysis or replicated
- **moderate / mixed**: some controlled support, some null or contrary results
- **weak**: one small study, or extrapolated from other groups
- **consensus**: professional or standards body advice with no controlled test

## Headline

1. For dyslexia, only two typographic levers have repeated controlled support: **larger text** and **moderately wider letter spacing with word spacing widened in step**. Even the spacing effect is contested and mostly improves accuracy.
2. **Special "dyslexia fonts" do not help** once spacing is matched. This is the best-established negative finding.
3. **Text-to-speech has a larger measured effect** (d = 0.35 on comprehension) than any typographic change.
4. For ADHD, **almost no controlled study tests web design features on teenagers with ADHD**. The rules are standards-body consensus plus general learning research combined with well-replicated ADHD findings on working memory, timing and reward immediacy.
5. Coloured overlays and tints are **not supported as a treatment**. They are offered in the guide as preference only.

## How the sources were checked

Read directly (full text or abstract): BDA Style Guide 2023 (via a verbatim copy; the BDA page returned 404), WCAG 2.2 SC 1.4.12, 2.2.2 and 2.3.3, W3C COGA "Making Content Usable", CAST UDL 3.0, Home Office accessibility posters, Zorzi 2012, Galliussi 2020, Kuster 2018, Rello & Baeza-Yates 2013 and 2017, Rello & Bigham 2017, Schneps 2013, Bachmann & Mengheri 2018, Azzarello 2026, van den Boer & Hakvoort 2015, lexend.com, Stern & Shalev 2013 (abstract), Luman 2005 (abstract).

Abstract or search-snippet level only: Marinus 2016, Wery & Diliberto 2017, Duranovic 2018, Joseph & Powell 2022, Stagg & Kiss 2021, Sjoblom 2016, Hakvoort 2017, Łuniewska 2022, Rello/Pielot/Marcos 2016, Wood 2018, Griffiths 2016, Rey 2019, Richter 2016, Martinussen 2005, Bryant 2024, Schultz 2025, Bonifacci 2021, Ben-Yehudah & Brann 2019.

Not found: International Dyslexia Association typography guidance (site returned 403), any peer-reviewed study of Lexend or Atkinson Hyperlegible with dyslexic readers, any dyslexia-specific dark-mode study, any ADHD-specific study of fonts, progress bars, streaks, time estimates, colour count or animation loop counts.

---

## Part 1: dyslexia

### Typeface

| Finding | Source | Strength |
|---|---|---|
| Helvetica, Courier, Arial, Verdana and CMU read best of 12 fonts; Arial Italic worst; OpenDyslexic neither better nor worse (n=48 with dyslexia, eye tracking) | Rello & Baeza-Yates 2013, ASSETS. https://www.changedyslexia.org/publications/pdfs/2013-ASSETS-Good%20Fonts%20for%20Dyslexia.pdf | weak (one study) |
| Dyslexia fonts overall: g = −0.04, not significant (15 studies, 91 effect sizes, N=688) | Azzarello et al. 2026, Annals of Dyslexia. https://doi.org/10.1007/s11881-026-00389-8 | strong |
| Dyslexie no different from Arial or Times (170 dyslexic children) | Kuster et al. 2018, Annals of Dyslexia. https://pmc.ncbi.nlm.nih.gov/articles/PMC5934461/ | strong |
| Dyslexie's 7% speed gain vanished when Arial got the same spacing | Marinus et al. 2016, Dyslexia 22:233–244. https://pubmed.ncbi.nlm.nih.gov/27194598/ | strong |
| OpenDyslexic: no gain in rate or accuracy | Wery & Diliberto 2017, Annals of Dyslexia. https://pmc.ncbi.nlm.nih.gov/articles/PMC5629233/ | strong |
| Spacing, not letter shape, explains font effects | Duranovic et al. 2018. https://pubmed.ncbi.nlm.nih.gov/30094714/ ; Galliussi et al. 2020. https://pmc.ncbi.nlm.nih.gov/articles/PMC7188700/ ; Joseph & Powell 2022. https://centaur.reading.ac.uk/106411 | strong |
| EasyReading faster than Times, but spacing not matched | Bachmann & Mengheri 2018, Brain Sciences. https://pmc.ncbi.nlm.nih.gov/articles/PMC5977080/ | weak, confounded |
| Lexend: only the makers' unpublished test, 20 third-graders, no dyslexia sample | https://www.lexend.com/ | weak |
| Atkinson Hyperlegible: designed for low vision, no dyslexia study | none found | no evidence |

**Use:** a plain, familiar, upright sans-serif (Verdana, Arial, Helvetica, Open Sans, Calibri, Tahoma, Trebuchet). Never italics for running text.

### Font size

| Finding | Source | Strength |
|---|---|---|
| 12–14 pt, stated as 16–19 px | BDA Style Guide 2023 | consensus |
| 14 pt gave longer fixations than 22 and 26 pt; recommendation 18–26 pt (n=92, 46 dyslexic) | Rello & Baeza-Yates 2017, Univ. Access Inf. Soc. https://doi.org/10.1007/s10209-015-0438-8 | moderate |
| Readability improved up to 18 pt in general readers | Rello, Pielot & Marcos 2016, CHI. https://doi.org/10.1145/2858036.2858204 | moderate |

**Use:** body 18–20 px minimum, 20–22 px for a young reader's guide, never below 16 px, with a size control.

### Letter spacing

| Finding | Source | Strength |
|---|---|---|
| +2.5 pt at 14 pt (0.18em) roughly halved errors, speed +20% (74 dyslexic children) | Zorzi et al. 2012, PNAS. https://pmc.ncbi.nlm.nih.gov/articles/PMC3396504/ | moderate |
| About 35% of average letter width; warns excess reduces readability | BDA 2023 | consensus |
| 0.12em is the override a page must survive, not a recommended setting | WCAG 2.2 SC 1.4.12. https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html | standard |
| Extra spacing sped dyslexic readers 13% and cut missed words | Stagg & Kiss 2021. https://pubmed.ncbi.nlm.nih.gov/34600780/ ; Sjoblom et al. 2016. https://pubmed.ncbi.nlm.nih.gov/27629067/ | moderate |
| Letter spacing alone (+0.07em, default word spacing) slightly slowed both groups | Galliussi et al. 2020 | mixed |
| Fewer errors but no speed gain; or no effect at all | Hakvoort et al. 2017. https://pubmed.ncbi.nlm.nih.gov/28810134/ ; Łuniewska et al. 2022 | mixed |

**Use:** 0.05–0.12em. Ceiling 0.18em (largest value with positive evidence; no dose-response study exists). Never raise it without raising word spacing.

### Word spacing

| Finding | Source | Strength |
|---|---|---|
| At least 3.5 times the letter spacing | BDA 2023 | consensus |
| +0.07em letters with +0.27em words: word spacing helped, letter spacing alone hurt | Galliussi et al. 2020 | moderate |

**Use:** word spacing at least 3.5 times the added letter spacing (0.08em letters with 0.30em words).

### Line spacing, line length, alignment

| Finding | Source | Strength |
|---|---|---|
| Line height 1.5 | BDA 2023; WCAG 1.4.12 | consensus |
| Line spacing 0.8–1.4 and paragraph spacing had no measurable effect | Rello & Baeza-Yates 2017 | weak (null) |
| 60–70 characters per line maximum | BDA | consensus |
| 22–88 characters per line: no difference | Rello & Baeza-Yates 2017 | weak (null) |
| Very short lines helped only subgroups (poor decoders, low visual attention span) | Schneps et al. 2013, PLoS ONE. https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0075634 | mixed |
| Left-aligned, no justification, single column | BDA 2023 | consensus |

**Use:** line height 1.5–1.6, 45–65 characters per line, left-aligned, no hyphenation, one column.

### Emphasis

- Bold only. No italics (measured penalty: Rello 2013, Duranovic 2018; moderate). No underline except links, no capitals for running text (BDA; consensus).
- Boxes and borders work for call-outs (BDA).

### Colour and contrast

| Finding | Source | Strength |
|---|---|---|
| Dark text on light but not white; cream or pastel | BDA 2023 | consensus |
| Fastest on peach #EDD1B0, then orange and yellow; slowest on blue-grey (45% slower), blue, green. Same order for non-dyslexic readers. No white control; adults | Rello & Bigham 2017, ASSETS. https://www.changedyslexia.org/publications/pdfs/2017-ASSETS-Good%20Background%20Colors.pdf | weak |
| Black on cream #FAFAC8 had the shortest fixations; grey text made no difference and both groups preferred pure black to greys | Rello & Baeza-Yates 2017 | weak |
| Coloured overlays: no effect on speed or errors | Stagg & Kiss 2021; Sjoblom 2016; Griffiths et al. 2016 systematic review | contradicted as a treatment |
| Dark mode: no dyslexia-specific evidence | Piepenbrock et al. (general readers). https://pubmed.ncbi.nlm.nih.gov/25135324/ | preference only |

**Use:** near-black on warm off-white, contrast 7:1 or better, no grey body text, user-switchable background.

### Structure and read-aloud

- Text-to-speech improves comprehension for students with reading disabilities: d = 0.35, 22 studies. Wood et al. 2018, J. Learning Disabilities. https://pmc.ncbi.nlm.nih.gov/articles/PMC5494021/ (moderate; the largest effect in this log).
- Real headings, numbered lists for sequences, paragraphs under 50 words, one point per sentence, images beside text. W3C COGA. https://www.w3.org/TR/coga-usable/ and BDA (consensus).

### Look-alike characters and button names

- Pick a font where I, l and 1 differ. Verdana does. No controlled dyslexia study on digit confusion exists (weak).
- Distinct letter shapes helped isolated letter naming only, not words or passages (Joseph & Powell 2022).
- Show button names as boxed key caps in the same case as printed on the device, paired with a picture (BDA "boxes and borders").

---

## Part 2: ADHD

| Topic | Recommendation | Source | Strength |
|---|---|---|---|
| Step size | One action per step; a step carries everything needed to do it | COGA 4.2.4, 4.4.9. https://www.w3.org/TR/coga-usable/ | consensus |
| Segmenting | Lessons of about 5–8 steps | Rey et al. 2019 meta-analysis (56 investigations, general learners). https://is.mpg.de/publications/rey2018segmenting | strong generally, untested in ADHD |
| Working memory | Never require recalling something from an earlier step | Martinussen et al. 2005 meta-analysis. https://pubmed.ncbi.nlm.nih.gov/15782085/ | strong for the deficit, weak for the remedy |
| Choices | Five or fewer main choices per screen | COGA 4.6.3 | consensus |
| Signaling | One strong static cue on the current step; one highlighted control in the picture | Richter et al. 2016 (27 studies, r = 0.17); Alpizar et al. 2020 (d = 0.38); CAST UDL 3.0. https://udlguidelines.cast.org/ | strong generally, no direct ADHD test |
| Motion | Only where it carries the instruction; stop within 5 seconds or give a stop control; about 1 Hz; honour reduced motion | WCAG 2.2.2. https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html ; WCAG 2.3.3 | standard |
| Distractors | Lab evidence on moving distractors in ADHD is mixed | Frontiers in Virtual Reality 2022. https://doi.org/10.3389/frvir.2022.855895 | mixed |
| Feedback | Immediate response to every action; the result itself is the reward | Luman et al. 2005 (22 studies). https://doi.org/10.1016/j.cpr.2004.11.001 ; COGA 4.5.10 | strong for immediacy preference |
| Gamification | Modest, heterogeneous effects in therapeutic games; none shown for streaks or progress bars | Bryant et al. 2024, JAMA Pediatrics; Schultz et al. 2025. https://www.frontiersin.org/articles/10.3389/fpsyt.2025.1605744/full | mixed |
| Time | Time estimate before each task; no time limits | COGA 4.6.4, 4.5.9 | consensus; remedy untested |
| Text | Imperative, one idea per sentence, paragraphs under 50 words | COGA 4.4 | consensus |
| Spacing | One small study, direction of effect unconfirmed | Stern & Shalev 2013. https://doi.org/10.1016/j.ridd.2012.08.021 | weak |
| Screen reading | Students with ADHD comprehended less on screen and were overconfident | Ben-Yehudah & Brann 2019 | weak |
| Visual design | Calm background, one accent for "do this now", no decorative images | COGA 4.4.10, 4.6.3; Home Office posters. https://accessibility.blog.gov.uk/2016/09/02/dos-and-donts-on-designing-for-accessibility/ | consensus |
| State | Save progress automatically; "continue where you left off" | COGA 4.5.2, 4.5.9 | consensus |
| Checklists | Self-monitoring improves on-task behaviour in classroom studies | meta-analysis of 16 studies | mixed to moderate |
| Read-aloud | User-triggered, text stays visible; audio alone increased mind wandering | Bonifacci et al. 2021. https://cris.unibo.it/handle/11585/877333 | weak to moderate, not ADHD |
| Errors | Say what cannot go wrong; one recovery step that always works | COGA 4.5.2, 4.5.7 | consensus |

### Where dyslexia and ADHD advice pull apart

- **Colour:** dyslexia advice favours calm tinted backgrounds; ADHD stimulation research (Zentall 1985, weak) favours colour on the relevant detail. Resolution: calm base, one salient accent on the thing to do now.
- **Audio:** helps reading difficulty; auto-play distracts. Resolution: user-triggered only.
- **Images:** support text for dyslexia; irrelevant images harm learning. Resolution: only images that show the step.
- **Spacing:** more spacing means more scrolling. Resolution: the picture and the step stay together.

## Popular advice not supported

- "Use OpenDyslexic or Dyslexie." No benefit once spacing is matched.
- "Lexend is proven for dyslexia." Only an unpublished maker test without dyslexic readers.
- "Coloured overlays treat dyslexia." No effect in controlled studies.
- "Double spacing is proven for ADHD." One small study with an unclear result.
- "There is a gov.uk ADHD design poster." The Home Office set has no ADHD poster and cites no studies.
- "Gamify with points and streaks." No evidence for tutorial pages.
- Specific numbers such as "three colours maximum" or "25-minute sessions" have no experimental basis.

---

## What was changed in the guide because of this

| Before | After | Why |
|---|---|---|
| Lexend | Verdana first, Atkinson Hyperlegible as web fallback | Verdana tested well and separates I, l and 1; Lexend has no independent evidence |
| 19 px base | 20 px base (22 and 25 px with A+) | Rello & Baeza-Yates 2017 |
| Letter spacing 0.03em, word spacing 0.14em | 0.08em and 0.30em | Zorzi 2012, Galliussi 2020, BDA 3.5× rule |
| Line height 1.75 | 1.6 | 1.5 is the consensus; more only adds scrolling |
| Grey page, grey secondary text | Warm off-white, darker secondary text | Rello & Bigham 2017; Rello & Baeza-Yates 2017 |
| Tints: grey, cream, blue, green | Cream, peach, yellow, white, dark | Blue and green tested slowest |
| Orange edge on current step, magenta on keys | Magenta for both | One accent for "do this now" |
| Key animation looped until stopped | Plays, stops by itself within 5 seconds, rests on a still numbered picture, "Show again" replays | WCAG 2.2.2 |
| Top bar scrolled away | Top bar stays in view with a Stuck? link | COGA: help and navigation always findable |

Already in line with the research and kept: one action per step, numbered lists, bold-only emphasis, no italics, boxed key names, read-aloud on every step, saved progress, time estimates, completion marker, no streaks or timers, undo taught early.

**Not done, and why:** a one-step-per-screen mode (no study compares it with a scrolling list for ADHD; the moving picture and magenta edge already mark one step), and an "It didn't work?" hint on every step (the Stuck? page covers the common cases and is now always one tap away).

**Still unproven:** nothing here has been tested with the actual reader. The research itself says to test with real users.
