# Human Factors — Replacing the Cockpit

*Seed chapter, 2026-12-28. From discussion the same day; not yet a piece.*

## The cockpit

The multi-monitor agent setup — portrait screens of dense text, several
laptops, terminals streaming — is parallelism as theatre with real work
inside it. Each screen is an agent session; the human is the scheduler,
dispatching and harvesting. The monitors are the control-room aesthetic that
makes dispatching feel like command.

It is an artefact of the pre-automation age, where most decisions must pass
through the human bottleneck. Alerts, anything that surfaces, a human must
react to. So a command-and-control centre is needed to "monitor the
situation". The screens are not for producing; they are for reacting.

The gain is real: agents are slow and asynchronous, so running several at
once converts waiting into throughput. But the bottleneck moves rather than
vanishes — to the human's judgement. Reading diffs, catching the
plausible-but-wrong, deciding what matters. Three agents produce three times
the output and three times the review burden, and review does not
parallelise across one skull. Past two or three concurrent threads, most
people are skimming, and skimming is where errors get signed.

There is also the salience problem in furniture form. The setup optimises
for visible activity — streams of text as evidence of agency, proof that
something is happening. A cockpit built partly for the feeling of flight.

## Where real estate still earns its keep

Screen space is now needed only where output must be inspected at matching
fidelity: an interface intended for desk use, inspected on a desk. Frontend
development is the honest case. Everything else — dashboards, log streams —
is information that could be compressed, because most of it is not
decision-relevant. It is shown because the system cannot tell what matters,
so it shows everything and outsources the salience judgement to the human's
eyeballs.

## The conversational alternative

The alternative workflow runs through a conversational channel: one phone,
voice notes, silence unless a threshold is crossed. Economical checking over
frequent polling, applied to the desk itself.

Speech turns are a narrow pipe. Human talk carries noise — false starts,
typos, wrong words — so the information-carrying part must do even more work
per word. Compression against background context is what makes it function:
memory, a goal hierarchy, sensible defaults, and the passing of everything
that required human intervention into automated routines. Not everything is
encoded in the utterance or prompt. The utterance is a pointer into a shared
index, not a self-contained specification.

Presupposition failure is the diagnostic. Asking for a referent the shared
index already holds — "the middle chapters" — is dashboard behaviour:
demanding everything be surfaced explicitly instead of resolving the pointer
against the background.

So replacing the cockpit requires building a different kind of interactional
speech system: one designed for compression against shared context. The
cockpit optimises for the human as monitor. The conversation optimises for
the human as judge, called in only where judgement is the scarce resource.

## Intertextuality

Tangentially, this is what David's supervisor Mikko Tolonen researches:
intertextuality. Meaning in interpretation — hermeneutics — is not entirely
in the text fragment itself; it is in how the fragment links to other things.
*Pale Fire* and hyperlinks are the standing exhibits: a text whose sense
lives in its commentary, its cross-references, its links outward.

The conversational interface is intertextual in exactly this sense. An
utterance means what it points to. Its sense is carried by the background
contexts it links into — the archive, the goal tree, the prior discussion —
not by the words on the surface. A dashboard tries to make each screen
self-contained; a conversation trusts the links.

## Open

- What is the review-burden ceiling: how many concurrent agent threads can
  one judge actually sign for?
- Which inspections genuinely require matching fidelity, and which are
  habit?
- Can compression against shared context be measured — information per turn,
  against what baseline?
