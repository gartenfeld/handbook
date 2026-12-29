# Speech Sciences

*Seed chapter, 2026-12-30. From discussion the same day; not yet a piece.
Written for recall over brevity: hooks, analogies and examples kept whole
so the discussion can be reconstructed from them. Every section ends with
blanks for contributors — phoneticians, psycholinguists, speech engineers,
or agents doing the research legwork. Sources named below are the anchors
verified in discussion; nothing else is cited yet, and nothing should be
added without provenance.*

*Discussion order (2026-12-30):* voice presets and phonation terms (§3) → latency architecture, *Arrival*, rehearsal and blurting, prediction and the manifold (§5b) → rhoticity and phonetic redundancy (§2) → Cutler's *Native Listening* (§1) → Uniform Information Density and prosody (§4) → late-2026 speech frontiers (§6) → the Donut analogy and Moshi/Mimi forced alignment (§5c) → the reframing from phonetics to speech sciences (introduction).

## Why speech sciences, not phonetics

An earlier *Phonetics* seed was removed: it was language-learning notes,
and its technical problems — code-switching glitches, a respelling that
regresses within minutes, a stress pattern the synthesiser keeps missing —
are transient. The next model generation irons them out, and a chapter
built on them expires with them.

This chapter keeps the handbook's filter — **does answering this question
change anything we would build?** — and points it at the human side of the
channel: how listeners perceive, how speakers pace and stress, how
interlocutors scaffold each other. Those properties do not move with model
releases. The machine side appears only where it meets them: as the place
the design gap is visible, never as the subject.

Durable versus perishable, as a working test:

- **Durable:** how a native listener segments a stream; which cues survive
  noise and time-compression; why flat breathiness reads as uncanny; how
  speakers spend duration on surprise; how a first mention primes later
  ones.
- **Perishable:** a particular model mispronouncing a particular word; a
  voice preset that sounds off this month; a code-switch that lands in the
  wrong accent.

*Note on the plural.* Speech is one phenomenon, but nineteenth- and
twentieth-century departments sliced it four ways: physics and telecoms
engineering (acoustics, Bell Labs, signal processing), medicine (vocal-tract
physiology, audiology, pathology), the humanities (philology, linguistics)
and experimental psychology (perception, attention). Each guild kept its own
instruments, journals and funding, so none ceded the whole object, and a
natural field became "interdisciplinary" instead of a discipline. *Speech
Sciences* quietly confesses that history: a federation of methods orbiting
one object. It is also cleaner than *Speech and Hearing Sciences*, which
reads as clinical, or *Speech Communication*, which outsiders hear as public
speaking. The irony: conversational voice agents are among the first
engineering problems to force all four back into the same room at once.

### Blanks to fill / Open questions for contributors (humans or agents)

- Where exactly is the line between this chapter and pragmatics (meaning of
  a turn) and human factors (operating the agent across turns)? Proposed:
  this chapter owns the signal and its perception; pragmatics owns what
  the signal does; human factors owns the experience over time.
- Which of the removed phonetics material — constraint before inventory,
  assurance of correctness, the ear as instrument — has a durable core
  worth re-homing here, and which was learner-specific?

## 1. Native listening and perceptual specialisation

**Anchor.** Anne Cutler, *Native Listening: Language Experience and the
Recognition of Spoken Words* (MIT Press, 2012).

Spoken-word recognition is not a generic acoustic decoder. It is tuned,
through a lifetime of exposure, to the listener's native language:

- **Statistical distributions** — which sounds, sequences and word shapes
  are frequent, and therefore expected.
- **Word-boundary cues** — continuous speech has no spaces; listeners
  segment it using native-specific cues. One of them is the constraint on
  phonologically **"possible words"**: a parse that would strand an
  impossible residue (a lone consonant, say) is disfavoured, which is how
  embedded words are spotted or rejected.
- **Phonetic detail** — fine sub-phonemic cues the native system has
  learnt to weight.
- **Prosody** — stress and rhythm patterns used as segmentation and
  recognition cues, differently per language.

Two consequences, one mechanism:

- **Native resilience.** The tuning is why natives recognise words through
  noise, slurring and degraded signals: the expectations fill in.
- **L2 misfires.** The same tuning transfers to a second language and
  weights the wrong cues — segmentation strategies and contrasts from the
  first language applied where they do not belong. The non-native listener
  is not hearing less; they are hearing with the wrong priors.
- **Adult plasticity.** The system is specialised, not frozen; adult
  perception still adapts with experience.

**UI implication.** A settings menu that collapses "English" into a single
`en-US` bucket ignores both directions of the channel:

- *Output:* accent and phonology of the synthesised voice — which vowel
  system, rhotic or not, which prosodic patterns the listener is tuned to.
- *Input:* recognition and orthography — whose speech the recogniser
  expects, and which spelling conventions the transcript uses.

These are separate dimensions, and a listener's native tuning may differ
from the variety they write in or want to hear.

### Blanks to fill / Open questions for contributors (humans or agents)

- Chapter-level summary of Cutler's argument, with page references, by
  someone who has read the book closely.
- What would a perceptually honest language setting look like: separate
  controls for output accent, input recognition model, and orthography?
  Which defaults are safe?
- How much of native-listening tuning can an agent infer from behaviour
  (replay requests, speed settings, corrections) rather than ask for?
- Does L2 cue-weighting predict which synthesised accents a given
  non-native listener finds easiest at speed?

## 2. Phonetic redundancy and high-speed intelligibility

Speech stacks redundancy across layers — acoustic cues, phonotactics,
lexicon, syntax, discourse context — so that the message survives a noisy
channel. It behaves like an **error-correcting code**: lose one layer and
the others reconstruct it.

Hooks for the same idea:

- **Sine-wave speech** — speech reduced to a few tracking sine tones is
  still intelligible once the listener knows it is speech: the redundancy
  above the acoustic layer does the work.
- **STT near-misses that do not matter.** A transcript reading "Rotic" for
  *rhotic*, or "tetrapods" for *heptapods*, is resolved effortlessly by the
  reader in context. The code corrects the error.
- **Where the code breaks.** Proper nouns, numbers, unfamiliar names:
  low-redundancy tokens with no contextual prior. "Fifteen" versus
  "fifty", a surname, a product code — nothing upstream reconstructs them.
  These are where confirmation and visual echo earn their keep.

**Rhoticity at speed.** At high playback speeds (e.g. 1.5×), rhotic
renditions can be markedly more intelligible than non-rhotic ones:

- Post-vocalic `/r/` preserves an **F3 cue** (the third formant's dip) —
  a robust, spectrally distinct marker that survives time-compression.
- It also gives **sharper coda boundaries**, helping segmentation.
- Non-rhotic varieties carry the same contrasts in **vowel length** and
  **centring diphthongs** — exactly the durational and gliding properties
  that time-compression smears first.

So the speed-robustness of a voice is partly a property of the accent, not
just of the synthesiser. A default voice chosen for listeners who run
audio fast should be chosen with that in mind.

### Blanks to fill / Open questions for contributors (humans or agents)

- Literature check: is there published intelligibility data on rhotic
  versus non-rhotic speech under time-compression? If not, this is a
  testable claim, not a finding — label accordingly.
- Canonical citation for sine-wave speech, added by someone who verifies
  it.
- Inventory of low-redundancy token classes (names, numbers, codes, dates,
  addresses) and the repair strategy each one deserves: spell-back, visual
  echo, explicit confirmation.
- Can redundancy be measured per utterance, so an agent knows when its own
  speech is fragile and slows down or echoes in text?

## 3. Voice quality, the phonation continuum and the uncanny valley

Phonation is a continuum — pressed, modal, breathy — and voice quality can
be described along controllable axes rather than named presets. Three:

- **`open quotient`** — the fraction of each glottal cycle during which the
  vocal folds stay apart. Higher means breathier.
- **`spectral tilt`** — how steeply energy drops off across the higher
  harmonics. Steeper tilt means a softer, darker, breathier sound.
- **`aspiration noise mix`** — turbulent breath noise added to the periodic
  voicing.

**Why constant breathiness feels uncanny.** Humans modulate breathiness
dynamically. It rises for intimacy, softness, confiding, fatigue — local
signals tied to moments. A default TTS voice that holds breathy phonation
flat across neutral prose (a weather report, a calendar summary) sends
those cues continuously and without cause. The listener reads
intimacy-cues where no intimacy is warranted: the voice equivalent of
performed intimacy in the pragmatics chapter, and of the vocative used
without differential significance — distance reduced without reason is
just pressure.

**From presets to parameters.** Opaque presets ("warm", "airy", "calm")
bundle these axes invisibly. Exposing the axes themselves makes voice
quality intelligible — one can say what changed — and lets it be tuned for
robustness: heavy aspiration noise is also what degrades first at speed
and in noise, so breathiness trades directly against intelligibility.

### Blanks to fill / Open questions for contributors (humans or agents)

- Verified definitions and typical ranges for each axis from the voice
  science literature, with sources.
- Which current TTS systems expose these or equivalent parameters, and
  which only offer presets? (Perishable — date any answer.)
- What should drive dynamic breathiness in an agent's voice: content
  (confiding, apologising), user state, time of day? Who authorises it?
- Is there a measurable uncanniness threshold — how much constant
  breathiness before listeners report discomfort?

## 4. Information density, dynamic rate and non-cosmetic prosody

Real speech does not run at a constant syllable rate. The principle goes
under **Smooth Signal Redundancy** and **Uniform Information Density
(UID)**: speakers spread information evenly over time, so they

- **compress** and hypo-articulate given, predictable stretches, and
- **slow down** and hyper-articulate low-probability, novel or
  contrastively focused terms.

Rate and emphasis are not decoration; they are the speaker's estimate of
the listener's surprise, encoded in time and pitch.

**Verified anchors (2025):**

- **Clark et al., *Cognitive Science* (2025).** In natural conversation
  (the CANDOR corpus), GPT-2 surprisal predicts longer word duration —
  about **2 ms per bit** — and wider pitch range — about **0.11 semitones
  per bit**. Language-model surprisal and human prosody measurably track
  each other.
- **arXiv:2512.16832 (December 2025).** The audio/prosodic channel carries
  **over an order of magnitude more information than text alone** for
  sarcasm and emotion.

**The current gap, both directions:**

- **STT flattens input** to bare orthography. Hesitation, emphasis, irony,
  the slowed-down word that marked what mattered — erased before the
  language model ever sees the turn. Given the arXiv result, this discards
  most of the affective signal. The pragmatics chapter's teasing and dual
  intent are exactly what gets lost.
- **TTS paints cosmetic prosody** — plausible intonation contours over a
  fixed tempo. The pitch moves; the timing does not spend itself on
  surprise.
- **Content-adaptive speaking rate** — slowing for the novel term,
  compressing the boilerplate — remains largely unengineered, even though
  the model generating the text already holds the surprisal estimates
  that would drive it.

### Blanks to fill / Open questions for contributors (humans or agents)

- Full bibliographic details for Clark et al. (2025) and arXiv:2512.16832,
  checked against the originals; the canonical sources for Smooth Signal
  Redundancy and UID, added with provenance.
- Design sketch: token surprisal from the generating model driving local
  rate and pitch range in synthesis. What breaks — does it sound
  mechanical, does it over-stress?
- What minimal prosodic annotation should survive STT into the language
  model's input (pauses, emphasis, pitch excursions), and in what format?
- Does a content-adaptive rate improve comprehension at 1.5× more than
  uniform speed-up? Testable.

## 5. Conversational scaffolding, streaming coherence and the orthography bridge

### 5a. Dynamic scaffolding

Interlocutors build a shared working vocabulary as they go — **conceptual
pacts**, **lexical priming**. The first mention of a referent is expensive:
it loads the referent into shared working memory. Later mentions compress
into instant pointers. (The same compression against shared context the
human factors chapter asks of the conversational channel, here at the
level of the word.)

**The 1.5× test.** An unprimed technical compound heard at 1.5× audio
sounds opaque — the listener has no prior, so the redundancy code has
nothing to correct with. The same compound in print is immediately
transparent: text is persistent, self-paced, and orthography disambiguates
what sound blurs. Primed, the same compound at the same speed is fine.

This motivates **multimodal voice + chat UIs**: transient speech paired
with visual anchors. Speak the flow; show the new term, the name, the
number. The text lane does the first-mention loading; the voice lane rides
on it.

### 5b. Streaming coherence: rehearsal, blurting and the *Arrival* inversion

***Arrival* (2016), the three-way linearity inversion:**

- **Heptapods** — nonlinear in perception: the whole sentence, the whole
  timeline, at once.
- **Humans** — parallel in comprehension, linear in production: we take in
  meaning in parallel but must speak one word after another.
- **Streaming LLMs** — nonlinear in internal weight space, linear in token
  emission: the whole manifold present at each step, but only one token
  out at a time.

**Speech is irretractable.** Once words leave the mouth they cannot be
taken back. Culture and social life are built around that fact. Humans
therefore switch between two production modes:

- **Rehearsal**, in careful situations. The whole utterance is built
  off-line and speech becomes playback. A pause before speaking is a
  signal in its own right: the words were weighed.
- **Blurting**, in natural conversation. The draft is skipped, so the
  reply fits the moment rather than a plan. The cost is half-formed words
  that cannot be retracted, only repaired.

**Prediction does the work in between.** Blurting is not production
without planning; it is production where prediction stands in for the
draft. The brain continuously forecasts both the other person's next word
and the shape of its own reply. The mechanism that lets a listener finish
someone else's sentence is turned inward on one's own output, so speaking
can start before the whole utterance has been consciously assembled.

**Rehearsal versus blurting, in agents.** Humans who speak fluently on
hard topics have usually rehearsed: formulations cached through prior
tellings. The un-rehearsed speaker blurts and repairs. **Glibness** —
fluent surface without depth — is the human failure of over-cached speech.

That diagnosis does not transfer cleanly to LLMs. A model's fluency is not
staged rehearsal over thin understanding; its depth is not staged at all —
it is compressed in the weights. Fluent output from a model is neither
evidence of depth (as with a well-rehearsed expert) nor of its absence (as
with the glib talker). The human heuristic misfires.

**The collapsible manifold versus the library.** A model generating from
its weights moves across a collapsible manifold of ideas — related
concepts adjacent, reachable in one step. Retrieval from a library is
different in kind: documents fetched from outside the manifold, joined to
it at the seam. External retrieval sits outside the manifold, and the
seam shows.

- **Dialogue versus ritual** — dialogue moves live across the manifold,
  responding; ritual replays cached forms. Both are useful; they should
  not be confused.
- **The caching advantage and its tradeoff** — cached formulations are
  fast and fluent (the rehearsed answer, the stock explanation); the cost
  is staleness and the risk of replaying the form where the situation
  called for a fresh traversal.
- **Dense peaks versus sparse personal topics** — on common-knowledge
  subjects (phonetics is one), the manifold is dense: training data has
  carved high peaks and the model is fluent and reliable. Personal topics
  — this user's projects, last week's decision — are sparse there and
  must come from retrieval, across the seam. Fluency on the first says
  nothing about the second.

### 5c. The orthography bridge

**The Donut analogy.** Donut — OCR-free document understanding — reads
document images end-to-end without an explicit text stage. Speech has the
equivalent temptation: pure speech-to-speech, skipping orthography
entirely.

Skipping orthography completely **decouples voice from everything
text-native**: search, code, tool calls, logs, citations, and the dense
reasoning of large text LLMs. The text is not just an intermediate
representation; it is the interface to the rest of the stack.

Modern speech architectures instead keep **text as a parallel,
co-indexed spine** — in effect, learned real-time forced alignment:

- **Moshi** (Kyutai) — a time-aligned "inner monologue": text tokens
  predicted in step with the audio it speaks.
- **Mimi** (Moshi's codec) — residual vector quantisation (RVQ) with a
  **semantic/acoustic split**: the first codebook carries semantic content,
  the rest carry acoustic detail.

The orthography bridge, not orthography as bottleneck: speech and text
side by side, aligned, each usable by the tools that need it.

### Blanks to fill / Open questions for contributors (humans or agents)

- Canonical source for conceptual pacts and lexical priming in dialogue,
  added with provenance.
- Design rule for the multimodal lane: which tokens always get a visual
  anchor on first mention? (Candidates: technical compounds, names,
  numbers — overlap with section 2's low-redundancy classes.)
- Canonical sources for prediction in conversational production
  (forecasting the partner's next word and one's own reply), added with
  provenance.
- Irretractability for agents: a streamed spoken reply cannot be
  retracted either, while a text reply can be edited. When should a voice
  agent rehearse (draft fully, then play back) and when should it blurt
  (stream and repair)? Does a deliberate pause carry the same
  "words were weighed" signal from a machine?
- Is the *Arrival* inversion more than an analogy? What would it predict
  about where streaming speech agents should pause, plan, or repair?
- How should an agent signal, in speech, that it is crossing the seam —
  speaking from retrieval rather than from the manifold?
- Verify the Moshi/Mimi descriptions against the Kyutai papers and fill
  in references.
- Is there a speech analogue of Donut that does preserve a text spine
  without a separate ASR stage? What is lost either way?

## 6. Current frontiers and research watchlist (late 2026)

*Perishable by design: dated, to be pruned. Kept here only as the map of
where the durable principles above are being engineered.*

**Full-duplex speech-to-speech** — listening while speaking, native
turn-taking and backchannels:

- Kyutai **Moshi**
- NVIDIA **PersonaPlex-7B** and NemotronLabs **VoiceChat**
- **MultiTalk**
- Commercial: **GPT-Live**, **Gemini Live**

**Conversation-conditioned TTS** — synthesis that takes the dialogue so
far as context:

- Sesame **CSM**

**Paralinguistic alignment** — models that read and respond to how
something was said, not only what:

- **PALLM**
- **CueDuet**

**Disentangled and stochastic prosody control:**

- **ParaMETA**
- **ControlEdit-TTS**
- **Flow matching** for stochastic prosody — sampling natural variation
  rather than one averaged contour

**The core open tension.** Full-duplex native audio models excel at
timing and prosody — the things sections 3 and 4 say matter. Large
text-centric LLMs still dominate deep reasoning and reliable tool calling.
The orthography bridge (5c) is the current answer; whether it holds, or
one side absorbs the other, is the question to watch.

### Blanks to fill / Open questions for contributors (humans or agents)

- One-line verified description and primary reference for each project
  above; drop any that cannot be verified.
- Which of these expose voice-quality axes (section 3) or
  content-adaptive rate (section 4)? Which keep a text spine (5c)?
- Re-date this section at each revision; move anything that has become
  history to a footnote.

## Open

- Which of these principles can be turned into acceptance tests for a
  personal agent's voice: intelligibility at 1.5×, no flat breathiness,
  surprisal-driven rate, visual anchors for first mentions?
- What is the minimal prosodic signal a personal agent must keep from the
  user's speech to avoid flattening jokes into positions?
- Experts wanted: a phonetician for sections 1–3, a psycholinguist for
  4–5, a speech engineer for 5c–6.
