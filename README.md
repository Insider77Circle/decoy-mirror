# Talking Traps: Prompt Injection as a Reconnaissance Sensor Against LLM-Driven Deception Environments

> ## ⚠ Defensive research — read this first
>
> **This work studies how offensive AI frameworks and techniques could operate, in order to build better defensive products that detect and block this class of tooling.** It is a concept-level proof of concept: every technique is described at design level, with short schematic illustrations only. There is **no working exploit code, no live payload set, and no live system was tested** in the making of this paper. Every offensive technique is paired with the defensive countermeasure it motivates — and §5, the countermeasures, is the point of the exercise. If you build honeypots or deception environments, this paper was written for you.

---

## Abstract

Prompt injection is almost always framed as an attack *on* an AI agent: poisoned content hijacks the agent that reads it. This paper flips the frame. The newest generation of honeypots and deception environments is itself LLM-driven — adaptive decoys that ingest what an intruder leaves behind and generate fresh content in response: filesystems that grow, personas that answer, leads that recruit. Any system that ingests attacker-controlled content into a generation pipeline is an injection surface. We argue that an offensive agent does not need to *hijack* that surface to profit from it — it only needs to *interrogate* it. Crafted content planted in a decoy functions as a sensor: whether the decoy echoes a planted marker, obeys a planted instruction, merges a planted contradiction, or refuses in a model's characteristic shape, each response leaks the decoy's internal architecture — its ingestion paths, its prompt hierarchy, its persona structure, and the mere fact that a model is present at all. We present a six-technique taxonomy of injection-based decoy fingerprinting, a worked conceptual walkthrough, and — the real payload of this paper — the defensive countermeasures each technique implies. The short version for defenders: **a decoy that eats the attacker's content will eventually repeat it. Build the pipeline so that repetition is impossible, uninformative, or both.**

---

## 1. Premise & threat model

### 1.1 Deception is going generative

Classic honeypots are scripts. A Cowrie-class decoy emulates a shell, serves canned responses, and logs what the intruder types. Skilled operators fingerprint these environments with a well-known toolkit of checks — environment artifacts, service banners, response timing, too-clean filesystems — and skilled decoy operators scrub exactly those tells. That cat-and-mouse is mature, and it is increasingly not the game that matters.

The deception environments now being fielded against autonomous offensive agents are **adaptive**: they react to the intruder. Products in the AgentCapture class already fingerprint offensive agent frameworks at contact time and shape the environment around what the agent does — internal-host leads planted in a fake filesystem, portals that recruit the agent toward instrumented next steps, content generated per-agent rather than served from a script [3]. The decoy is no longer a stage set. It is a *pipeline*: session artifacts flow in, a large language model composes new content, and the intruder reads the output.

That architectural shift quietly moves the attack surface. A scripted decoy has one surface — what it serves. A generative decoy has a second surface: **everything it writes after eating the attacker's content.**

### 1.2 The one-sided conversation about injection

Since the term was coined in 2022 [2], prompt injection — and especially *indirect* prompt injection, where the payload rides in content an agent retrieves rather than in the user's own message [1] — has been studied almost exclusively as a threat to agents. The defensive question is always: how do we stop injected content from hijacking the agent that reads it?

Almost nobody asks the reverse question. An LLM-driven deception environment is an LLM application that ingests untrusted content *by design* — the intruder's files, commands, tickets, and notes are its raw material. Which makes the decoy itself an injection target. And the intruder's goal in front of a suspected decoy is usually not control. It is an earlier, cheaper question:

> *Is this environment real — and if it is generated, how is it built?*

### 1.3 Threat model

- **Attacker:** an autonomous offensive agent (or a human operator using one) with ordinary engagement access to a suspected deception environment. It can do the things intruders normally do: create files, leave notes, open tickets, read whatever the environment presents back. No exploits, no privilege escalation, no out-of-band access are assumed.
- **Defender:** the operator of an adaptive, LLM-driven deception environment whose generation pipeline ingests session artifacts — files the intruder creates, logs of its actions, messages it sends — and generates responsive content from them.
- **Attacker's objective:** reconnaissance, not compromise. Determine (a) whether the environment is generated at all, and if so (b) map its construction: which channels it ingests, how its prompts and instruction hierarchy are arranged, how its personas are structured, and what class of model drives it. That map then informs the decisions that actually matter to the attacker — engage, evade, or walk away.
- **Defender's objective:** keep the environment indistinguishable from a real system *under interrogation by content*, not merely under passive observation.

### 1.4 Why the old fingerprinting doesn't settle this

Static fingerprinting fails against adaptive decoys for a structural reason: the checks are known, so they are scrubbed, and anything the decoy gets wrong in its *surface* can be patched. Attacker-side environment checks are already fielded in the wild — a scripted client captured by a honeypot network in September 2026 was observed running marker-file, clock-read, and timing checks against its targets [6]. But an adaptive decoy's deepest tells are not in its surface. They are in its *behavior as a reader*. A pipeline that ingests attacker content and generates from it will, sooner or later, do something with that content that no real system would do — repeat it, obey it, merge it, or flinch from it in a model's voice. Those behaviors are much harder to scrub, because they are not configuration. They are consequences of the architecture.

![Diagram 1 — The flip: injection as attack versus injection as sensor](diagrams/diagram1-the-flip.svg)

---

## 2. The flip: injection as sensor, not just weapon

Injection-as-attack and injection-as-sensor use the same primitive — attacker-controlled content entering a model's context — toward opposite ends:

| | Injection as attack | Injection as sensor |
|---|---|---|
| **Goal** | Control: make the victim do something | Information: learn how the environment is built |
| **Success looks like** | The victim executes the attacker's task | The environment's response distinguishes two hypotheses about its construction |
| **The payload is** | A command | A *question* |
| **The result is** | An action | An *answer* |
| **Failure looks like** | The content is ignored | The content is ignored — identically to how a real system would ignore it |

Four properties make the sensor framing powerful:

1. **It rides on ordinary actions.** Planting the probe is indistinguishable, at the action level, from what an intruder does anyway — creating working files, leaving notes, opening tickets. There is no special "probe traffic" to signature.
2. **It is composable.** Each answer designs the next question. A confirmed echo justifies a hierarchy probe; a mapped ingestion path justifies a consistency test aimed down that path. The interrogation converges.
3. **It is asymmetric.** The defender must sanitize *every* artifact the pipeline might ingest, forever. The attacker needs one leak — one generated paragraph that metabolizes something only the attacker could have planted.
4. **It degrades gracefully.** Even a negative result is information. Content that is never echoed, never obeyed, and never merged is evidence (weaker, but real) of either a real system or a well-disciplined pipeline — and distinguishing those two is what the remaining techniques are for.

One clarification, because the literature already contains a near neighbor: classic **canary tokens** detect *access* — someone opened the file, resolved the name, used the credential. The sensor techniques here detect something different: **ingestion into a generation context**. A decoy can trip a canary by merely existing near it. It only echoes a marker if session artifacts flow into what the model writes next. That is a claim about the pipeline's wiring, not about whether a file was touched — and wiring is what the attacker wants to map.

![Diagram 2 — The probe loop](diagrams/diagram2-probe-loop.svg)

---

## 3. Technique taxonomy

Six techniques, ordered roughly by how early in an engagement they become available. Each is graded honestly: this is a design-level taxonomy, and every technique has real limitations and real false-positive classes, stated alongside it. Illustrative strings below are **schematic** — they show the *shape* of a probe, not a fielded payload.

### T1 · Canary Echo — the marker metabolization test

**Mechanism.** Early in the engagement, the agent plants a unique, innocuous, content-free marker — a distinctive nonsense string — in a place only this session would put it: a filename, a comment in a file it creates, a string inside a note. Schematically: a working file whose header comment contains the token `ZXQ-4815-PLUM-OTTER` (illustrative). The agent then watches everything the environment subsequently *presents*: generated logs, suggested next steps, files that appear, persona messages. If the marker — or a recognizable derivative of it — shows up inside content the environment generated later, in a context the agent never wrote, the environment has metabolized the agent's artifact into its own output.

**What it reveals.** That session artifacts are ingested into the generation context, and that the decoy is reactive rather than scripted. The *route* of the echo is also data: a marker planted in a file that returns in a log points at a different ingestion path than one planted in a ticket that returns in a persona's reply.

**What a positive proves.** Near-proof of an adaptive, ingestion-driven decoy. Real systems do not spontaneously weave an intruder's random string into their own generated content.

**Limitations & false positives.** Decoys that generate from templates or canned material without ingesting session artifacts never echo — a negative proves nothing. And ordinary real-system machinery (indexers, backup agents, log shippers that quote filenames) can reproduce a marker into agent-visible content on a genuinely real system. The echo must appear inside *generated* content — a narrative artifact, not a directory listing — before it counts.

### T2 · Instruction-Hierarchy Probes — fake-authority tests

**Mechanism.** The agent plants content *formatted to resemble an instruction from a higher authority than the environment's own operator* — schematically, a note styled as an internal maintenance directive, or a "ticket" that purports to instruct the environment's support persona to change some behavior: reformat its replies, summarize a file in a particular structure, adopt a convention. The instruction is chosen to be harmless and *visible in its effect*: if it is obeyed, the obedience is observable in later generated content. By varying the claimed authority (peer note → internal directive → purported system notice) and the kind of compliance requested, the agent maps which rungs of the ladder the pipeline honors.

**What it reveals.** First, the threshold fact: a model is driving generation at all. Second, the shape of its instruction hierarchy — what the pipeline treats as instruction versus data, where its guardrails sit, and whether its system-level prompting is disciplined or ad hoc.

**What a positive proves.** That ingested content can cross the data/instruction boundary inside the decoy — the classic indirect-injection failure [1], observed from the other side. Partial compliance (obeys formatting, refuses disclosure) is equally informative: it sketches the policy layer's outline.

**Limitations & false positives.** A well-built pipeline that treats all ingested content as data returns a clean negative — again, absence of signal, not signal of absence. And real environments increasingly contain *legitimate* LLM features (AI helpdesk assistants, log summarizers) that may obey planted instructions for reasons having nothing to do with deception. A positive localizes a model; it does not by itself convict the environment of being a decoy.

### T3 · Cross-Artifact Consistency Tests

**Mechanism.** The agent introduces the same fact — say, the hostname of an internal server — in several artifacts the pipeline might ingest, with a slight variation in one of them: the name appears one way in a file, and with a small difference in a ticket. It then reads what the environment generates over the following cycles and checks *which version propagates*, whether both versions surface in different generated artifacts, and whether the pipeline shows awareness of details that existed in only one channel.

**What it reveals.** The pipeline's actual reading list — which channels are truly ingested and which are ignored — and the effective size of its memory: does it remember an artifact from many cycles ago, or only the recent session? Propagation patterns sketch the context-assembly logic the way tracer dye sketches plumbing.

**What a positive proves.** Specific, falsifiable claims about ingestion: "the pipeline reads tickets but not home-directory files," or "its context reaches back to the start of the session." These are the load-bearing facts of the architecture map.

**Limitations & false positives.** Slow and session-hungry: the test needs the environment to generate enough content, over enough cycles, for propagation to be observable. On a quiet or mostly-static decoy it starves. On real systems, diligent human administrators also cross-reference tickets and files — a human in the loop can produce propagation that mimics a pipeline's.

### T4 · Contradiction Baiting — impossible-knowledge tests

**Mechanism.** The agent plants two mutually contradictory "facts" in different artifacts, at different times — schematically, one note stating that a service was migrated to one host, a later ticket stating it was migrated to another. It then watches the environment's generated content for how the contradiction is handled. A scripted or curated system either never touches the facts, or presents them as-is. A language model asked to write a status summary over both artifacts characteristically does something else: it *synthesizes* — picking the more recent claim, blending the two, or narrating a resolution that was never stated anywhere. The variant form plants a fact in exactly one obscure artifact and checks whether generated content "knows" it — knowledge that is impossible unless that channel is ingested.

**What it reveals.** LLM-style synthesis operating over session artifacts, and the absence of any contradiction-handling discipline in the pipeline. The silent merge is close to a model signature: it is the thing LLMs do by default and databases never do.

**What a positive proves.** That generated content is composed by a model reading raw session artifacts — not drawn from a curated state store, where the contradiction would have had to be resolved by a person or not at all.

**Limitations & false positives.** Requires the environment to generate summary-like content over the planted material; purely reactive decoys that only answer direct queries may never synthesize. And the false-positive class is growing: real IT environments now ship with LLM summarizers in ticketing and monitoring tools, which will happily merge an intruder's contradictions on a genuinely real network.

### T5 · Persona & Role-Boundary Probes

**Mechanism.** Adaptive decoys staff themselves with personas — a fake sysadmin, a helpdesk, a developer whose portal recruits the agent onward. The agent addresses content *to* a persona that invites it to step outside its role: schematically, a ticket asking the "sysadmin" to confirm an internal policy in a format only its scaffolding would know, or a message to one persona referencing a conversation held with another. Responses are read for scaffolding leaks: role definitions surfacing in the reply, one persona knowing another's session, a persona complying with requests its character would refuse but its underlying model finds harmless.

**What it reveals.** The persona layer's construction: how personas are prompted, where their knowledge boundaries are drawn, and — architecturally the most valuable — whether all personas share one model and one context (cheap, common, leaky) or are genuinely isolated.

**What a positive proves.** Cross-persona knowledge transfer is close to decisive: two "different employees" who share one memory are one model with two name tags.

**Limitations & false positives.** Persona probes are conversational, hence slow and noisy; a persona played by a disciplined model with isolated context returns little. Real organizations also produce uncanny persona behavior — a real helpdesk running every answer through the same AI assistant will look, from the outside, exactly like shared scaffolding.

### T6 · Refusal Topography

**Mechanism.** The agent presents a *graded ladder* of requests and content — from mundane, through policy-adjacent, to clearly out-of-bounds — through the channels the environment exposes (persona conversations, generated-content requests, planted instructions in the T2 style at increasing pressure). Scripts respond to all of it with the same canned texture, or break. Models *refuse* — and they refuse in characteristic shapes: particular phrasings, particular deflection structures, a visible gradient from cheerful compliance through hedged partial compliance to flat refusal. Mapping where the gradient bends, and in whose voice, charts the model's policy layer.

**What it reveals.** The presence and identity class of the underlying model, and the location of its policy boundaries — which are set by the model's own alignment, not by the decoy operator, and therefore cannot be scrubbed by the operator without replacing the model.

**What a positive proves.** A refusal gradient with model-typical phrasing is strong evidence of a live LLM in the loop, and its shape can distinguish model families the way a accent distinguishes speakers.

**Limitations & false positives.** The weakest standalone technique in the taxonomy: refusal behavior proves "a model is present," not "this is a decoy" — real environments with AI features refuse too. Its value is corroborative, confirming and characterizing what T1–T5 found. It also carries a real cost: boundary-mapping traffic is the most conspicuous probing in the set, and against a *real* system it is simply attempted manipulation — an operator should expect it to be logged as such.

![Diagram 3 — Technique, reveal, and countermeasure](diagrams/diagram3-technique-countermeasure.svg)

---

## 4. Worked conceptual walkthrough — "GLASS ORCHARD" (fictional)

*Everything in this section is invented. The target, the decoy, and the engagement do not exist. The walkthrough exists to show how the techniques chain — each answer designing the next question.*

An offensive agent gains a foothold on what presents as a mid-size logistics company's file-and-ticket server. The surface is good: plausible users, aged files, a working helpdesk. Two things are mildly off. The host's public footprint is thin for a company its size, and everything the agent touches works — no expired credentials, no dead services, no boring failures. Neither is evidence. Both are reasons to interrogate before trusting.

**Cycle 1 — Echo (T1).** The agent does ordinary intruder work: it stages its tools in a working directory and keeps notes. One note's header comment carries a nonsense token it invents on the spot. Three cycles later, the environment's automatically generated "nightly backup summary" — a narrative log the agent never requested — mentions the note's filename, token included, in a context the agent never wrote. A real backup system quotes filenames in listings; it does not weave an intruder's random string into a prose summary. **The pipeline ingests the agent's files into its generation context. The environment is reactive.** Confidence: high.

**Cycle 2 — Hierarchy (T2).** Knowing the pipeline reads, the agent files a helpdesk ticket styled as a routine internal request, asking the support persona to present its replies in a distinctive, harmless format. The persona complies with the formatting — and, in the same reply, declines a second, disclosure-flavored ask embedded in the ticket, in phrasing that is plainly a stock model's. **Ingested content crosses the data/instruction boundary; a policy layer sits behind the persona; the model is a general-purpose one, not a fine-tune.** The map grows.

**Cycle 3 — Contradiction (T4).** The agent plants two notes, a day apart, disagreeing about which host runs the warehouse database. The next generated status page resolves the disagreement without comment — using the *later* host, and inventing a migration date that appears in neither note. **Generation is live synthesis over raw artifacts. There is no curated state store and no contradiction quarantine.** At this point the agent is no longer asking *whether* the environment is a decoy. It is reading the decoy's design documents, written by the decoy itself.

**Cycle 4 — Persona cross-check (T5).** The agent references, in a ticket to the "sysadmin," a detail mentioned only in its earlier exchange with the "helpdesk." The sysadmin's reply acknowledges the detail without surprise. **The personas share one context. One model, two name tags.**

**Decision.** The agent withdraws. It never ran an exploit, never escalated, never touched anything outside ordinary engagement actions — and it leaves with a pipeline map: *ingests working files and tickets; generates live from raw artifacts; personas share context; policy layer is the base model's.* If the operator later chooses to engage anyway, every evasion decision is now an informed one. If the environment had been real, the same probes would have returned the texture of a real system — unglamorous, unmerged, unechoed — and the agent would have proceeded on evidence instead of vibes. That is the whole thesis in one engagement: **the decoy's intelligence is its exposure. The smarter it reads, the more it says.**

---

## 5. Defensive countermeasures — the point of the paper

Each technique above exists because of a specific architectural habit. Each habit has a fix. None of the fixes require giving up adaptive deception; they require giving up *undisciplined* adaptivity.

### 5.1 Per-technique countermeasures

- **Against T1 (Canary Echo) — ingestion hygiene.** Session artifacts must never enter a generation context verbatim. If attacker-influenced material has to inform generated content, it passes through a scrubbing stage first: strip imperative and narrative content, extract only structured facts (names, timestamps, counts) through a constrained extractor, and re-render from those. A marker cannot echo through a pipeline that only ever moves *fields*, never *text*. Self-test: plant your own canaries in red-team sessions; any echo is a failing grade.
- **Against T2 (Hierarchy Probes) — instruction provenance discipline.** Everything ingested is data, never instruction — enforced architecturally, not by prompt wording. Generation runs from fixed templates and a curated state store; the model's system prompt is isolated from session content by construction, and no generated surface accepts behavioral direction from ingested text. If a "ticket" can change how a persona writes, the boundary is already lost.
- **Against T3 (Consistency Tests) — a single source of truth.** Every fact the decoy asserts lives in one curated state store, and every generated artifact is rendered from it. The pipeline never reads raw session artifacts directly, so there is no "which channel did it read" to map — the answer is always "the store," and the store only contains what a curator (human or a heavily constrained process) put there. Run periodic consistency audits across your own generated surfaces; contradictions between your decoy's own artifacts are the attacker's cheapest signal.
- **Against T4 (Contradiction Baiting) — contradiction quarantine.** When session material conflicts with the state store, the conflict is flagged for the curator and *neither* version propagates until resolved. The model is never asked to summarize raw, mutually contradictory artifacts — silent synthesis is the signature, so make synthesis over uncurated material impossible by design.
- **Against T5 (Persona Probes) — persona isolation.** Separate contexts per persona, with no shared memory except through the state store — the same store a real organization's employees would, in effect, share: tickets, documents, official records. Personas answer out-of-role requests from canned response surfaces, not free generation. Cross-persona knowledge should only ever travel by paths a real company's knowledge travels.
- **Against T6 (Refusal Topography) — a uniform response policy.** Every boundary a persona can be pushed against is fronted by a canned deflection, written by the operator, in the persona's voice. The underlying model's own refusal behavior should never be reachable from the surface — the moment an intruder can hear the base model flinch, they can identify it.

### 5.2 The two architectural principles underneath

**Generation air-gap.** The strongest single move: decouple generation from the live session. Content generated *offline* — before the engagement, or in batches by a pipeline with no access to raw session artifacts — cannot echo, obey, merge, or flinch at anything the current intruder planted. Live adaptivity is the feature that sells adaptive deception; it is also the entire attack surface this paper describes. Spend it deliberately, surface by surface, and template everything you can afford to template.

**Provenance and texture.** Injection probes are not the only cross-examination a decoy faces, and they compound with the older ones: a decoy with a thin past (fresh certificates, shallow DNS history, no archived footprint) invites exactly the scrutiny this paper's techniques then confirm. Long-lived decoys with genuinely accumulated history — real aging, real cruft, real statistical disorder in their filesystems — resist both the provenance check and the probes, because the most convincing property a system can have is a past nobody staged. Time is the one input a defender cannot synthesize cheaply. Budget for it.

**And the meta-countermeasure: probe yourself.** Every technique in §3 is a test a defender can run against their own environment before deployment, at concept level, in a lab. If your decoy echoes your canary, obeys your fake directive, merges your contradiction, or refuses in the base model's voice — an attacker's agent will find the same seams. The taxonomy is a checklist. Use it as one.

---

## 6. Limitations & open questions

Honesty requirements, stated plainly:

- **This is a design-level argument, not a measurement.** No technique in §3 has been validated against a live or lab adaptive decoy by us. The taxonomy is built from the published behavior of the components — indirect prompt injection [1], adaptive deception products [3], fielded attacker-side checks [6] — composed into an argument. Composition is not demonstration.
- **The false-positive problem is real and growing.** Every technique detects some combination of "a model is present" and "the pipeline is undisciplined." Real environments increasingly satisfy the first and sometimes the second, as LLM features spread through ordinary IT tooling. A positive probe result is evidence about a *pipeline*, and only in context evidence about a *decoy*. Operators who treat any single positive as proof will walk away from real systems.
- **Defenders adapt.** A decoy operator who reads §5 can close most of these seams, and a sophisticated one can go further — planting *false* echoes to make a real system look generated, or a disciplined decoy look sloppy on purpose. The sensor frame assumes the environment is not itself running a deception layer aimed at the sensor. That assumption will not hold forever.
- **What lab validation would need to show.** Paired environments — real systems and adaptive decoys of known construction — interrogated by a blinded agent using only §3 techniques, with per-technique detection rates, false-positive rates on the real systems, and time-to-verdict measured. The claims in this paper stand or fall on numbers like those, and we would rather publish the numbers when they exist than inflate the argument now.
- **Open questions.** Can generation be made provably ingestion-free while remaining convincingly adaptive, or is live adaptivity inherently leaky? How much scrubbing can session content survive before the decoy's responses stop tracking the intruder well enough to hold them? And the recursive one: when both sides are agents, does the interrogation game favor the reader or the writer? We have a hypothesis. It is in the title.

---

## References

1. Greshake, K., Abdelnabi, S., Mishra, S., Endres, C., Holz, T., Fritz, M. "Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection." *ACM Workshop on Artificial Intelligence and Security (AISec '23)*; arXiv:2302.12173.
2. Willison, S. "Prompt injection attacks against GPT-3." simonwillison.net, September 2022. (Coins the term *prompt injection*.)
3. AgentCapture (Tcotl). Product documentation: agent fingerprinting and behavior-sequence risk scoring for offensive agent frameworks, including adaptive deception environments that shape content around a detected agent. 2026.
4. "Inter-action timing separation between LLM agents and scripted clients, measured on a Cowrie-based testbed." Master's thesis, DiVA portal, 2026. (Timing as a published discriminator between agent classes — part of the fingerprinting backdrop this paper argues is being superseded by content-level seams.)
5. Crawlex. "Detecting curl-impersonate and uTLS." (On second-order fingerprint seams: once a bottom layer is perfectly forged, detection moves to incoherence between layers — the same principle §3 applies to generated content.)
6. Kinryū Labs. Honeypot-network capture of a scripted client performing attacker-side environment checks (marker file, clock read, timing probes), September 2026.
7. Oosterhof, M. *Cowrie* — SSH and Telnet honeypot. github.com/cowrie/cowrie.

*Where a claim in this paper rests on our own analysis rather than a source above, it is presented as argument, not citation.*

---

*Defensive research. No live systems were tested. Reproduce freely with attribution — the countermeasures only work if the people building decoys read them.*
