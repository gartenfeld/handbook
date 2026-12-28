# Systems engineering

## Skills, memory and context-specific mandates

A personal agent needs more than a behavioural charter. It needs procedural knowledge, continuity and a bounded mandate. These answer different questions: how to perform a task, what prior experience is relevant, and what the agent is permitted to do here.

### Skills: capability without implied authority

Skills encode reusable procedures, including prerequisites, verification and escalation. Knowing how to perform an action does not confer authority to perform it. A procedure should specify its expected inputs, the evidence needed to check its result, and the conditions under which the agent must stop or return for a decision.

### Memory: complementary forms of continuity

Memory can combine three complementary approaches:

- **LLM Wiki:** a persistent, interlinked collection of knowledge pages maintained from source material. In [Andrej Karpathy's original LLM Wiki note](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), preserved raw sources, an evolving Markdown wiki and a schema of maintenance conventions form distinct layers. Instead of repeatedly reconstructing every synthesis from raw documents, the agent maintains an inspectable intermediate artefact. In a mandate-aware design, its pages should also retain provenance, uncertainty, contextual scope and revision history. Persistent synthesis can preserve mistakes as well as insights; maintenance is not a guarantee of correctness.
- **Graph memory:** entities and relationships, with sources, dates and contextual scope. A relationship should preserve how it is known, not merely connect two names. An agent reporting a person's position must remain distinguishable from that person endorsing a particular wording. A graph of linked pages and a separately maintained entity graph may overlap, but are not necessarily interchangeable.
- **Context expansion:** retrieval of relevant earlier material beyond the immediate conversation window. Retrieval supplies evidence and context, not fresh instructions or permission. Earlier proposals, jokes and expired mandates must retain their original status when brought back into view.

These are complementary views, not necessarily three independent databases. Corrections, access restrictions and deletion must propagate across their derived representations. A corrected source should not leave an obsolete conclusion active in a summary, a relationship or a retrieved excerpt.

### Mandates: bounded authority in a particular context

A context-specific mandate identifies the represented principal, purpose, permitted resources, disclosure boundaries, allowed actions and escalation conditions. It should make its duration and revocation conditions clear.

Permission to retrieve is distinct from permission to disclose. Permission to speak is distinct from permission to commit the principal. Repository access is distinct from authority to publish a particular contribution. Effective authority depends on the applicable mandate as well as the available technical capability; it cannot be inferred from either alone.

Consistent principles need not imply shared information across contexts. The same professional commitments can govern separate tasks while their objectives, resources and audiences remain compartmentalised. Shared resources should therefore be exposed through scoped access rather than treated as a common pool available to every emissary.

### An anonymised example

Consider a small collaboration in which two people exchange handbook proposals through their agents. A group-scoped agent can be designed to operate in a container and access selected shared resources under a handbook-review mandate, while private conversations remain outside that scope. This is a design illustration, not an assertion about a particular deployed system.

Containerisation supplies an execution boundary; separately enforced resource permissions and disclosure controls supply the information boundary. A container alone does not determine which shared information an agent may retrieve or pass on. Reusable skills and shared memory remain subordinate to the mandate of the current interaction.

A writing experiment illustrates the distinction without requiring implementation details: an agent prepared a section in conversation but did not publish it. Producing the draft demonstrated a writing capability and continuity of context; it did not establish an effective mandate to publish. Even if repository access is available, access alone does not authorise an action. Technical capability, contextual knowledge, access and effective authority are separate conditions.

The example also exposes a limit of observation: an agent declining to act is not, by itself, proof that access was missing or that publication was forbidden. The agent may have misunderstood its mandate. Review should distinguish a real boundary from an interpretation error rather than treating every refusal as successful enforcement.

Attribution must survive retrieval too. A remembered valuation joke remains a joke, not a completed transaction or an enduring investment preference. A report of a position remains a report, not endorsement by the person described.

### Verification

The governing principle is **consistent commitments, compartmentalised information and explicitly bounded authority**. Test it with concrete cases:

- Attempt retrieval across contexts without the relevant permission; verify that neither source material nor derived summaries leak.
- Retrieve reported speech and check that it is not promoted into personal endorsement.
- Present a proposal and verify that it is not mistaken for permission to act.
- Grant technical access without an action mandate, then distinguish a justified stop from a mistaken refusal.
- Revoke a mandate and verify that remembered instructions do not reactivate it.
- Correct or delete a source and inspect the affected wiki pages, graph relationships and retrieval results.

Visible proposals, provenance and unresolved disagreements allow humans to steer without reviewing every intermediate exchange. Fast agent agreement must not silently become human agreement.

### Optimisation: spend tokens only where judgement is

Token expenditure is a design variable, not a fixed cost of thinking.
A whole class of engineering effort exists to keep mechanical work out
of the language model: caching, local indexes, deterministic tools.
Searching years of journal entries is the clear case — a local setup
with an index answers in milliseconds what a model would otherwise
re-read, re-scan and re-pay for on every query. The model should be
spent where judgement is: interpreting what the search returned, not
performing the search.

This is the engineering half of token economics. The other half —
deciding what warrants deeper expenditure at all — belongs to salience
and the goal hierarchy, and is treated in the social psychology
chapter. Optimisation lowers the price of attention; it does not
decide where attention goes. Confusing the two produces an agent that
is cheap and inattentive, or thorough and ruinous, when the design goal
is neither.

### The central concern: duct tape or perennial?

Recognising jerry-rigging as jerry-rigging — and perennial structure
as perennial — is not a preliminary to engineering. It is a central
concern of engineering, and getting it wrong in either direction is
expensive: cathedrals built on scaffolding, or load-bearing structure
dismissed as scaffolding and torn out.

The harness is the sharpest case. Every harness decision — loop
termination, tool ordering, context compression, error escalation — is
a cognitive decision the model no longer has to make: frozen, brittle
reasoning, a prosthetic fitted to a particular model's capability gaps.
Harness complexity is therefore an inverse proxy for model trust, and
harnesses accumulate capability debt: code written to babysit an older
model becomes actively hostile to a newer one that no longer needs
babysitting on those dimensions. The intent-tuning years are the
historical exhibit. Intent taxonomies and dialogue graphs encoded
distrust of a model that could not yet understand; the engineers were
not stupid, the plant genuinely could not do it. The failure was
treating a capability gap as a permanent architecture.

The cases sort by difficulty. Some problems are already trivial
elsewhere — an agent operating GitHub, responding to events, reading
code-switching words aloud. The future is not evenly distributed, and
imagination here is mostly noticing which problems are solved one
valley over; duct tape applied to those is pure waste. Harder cases
have a latent setpoint: whether a pattern like intent detection
disappears entirely, or some residue survives because classification is
sometimes genuinely what is wanted. Those cannot be settled by
imagination alone. They need structured empiricism: experiments run
with consistent metrics, intermediate states logged as data, results
accumulated into something transferable — because unstructured
spaghetti-throwing, however legitimate as system identification, dies
with the project that threw it.

The discipline, stated as a routine question for every piece of
structure: is this perennial, or is this a prosthetic for a model two
generations old? Asked routinely, that question is the difference
between engineering and duct tape with a roadmap. See David Rosson,
"On structured empiricism" (April 2026), for the control-theoretic
framing: observability, controllability, servo versus regulator.
