# Mode 5: Practice round

Loaded by [Deposition and Examination](SKILL.md#which-examination-mode-applies) when Mode 5 is selected; [SKILL.md](SKILL.md) governs rules, [What may be saved to the packet?](SKILL.md#what-may-be-saved-to-the-packet), groundwork, packet layout and handoff.

## Binding limit

Standing do-nots and the altered-records check in [SKILL.md](SKILL.md#what-groundwork-must-exist-before-a-question-is-written) bind every round: ask no question on a held line. The bar in [When is this skill not used?](SKILL.md#when-is-this-skill-not-used) applies to every round. When the person is questioned, follow [answering-technique.md](answering-technique.md#binding-limit) and never write, suggest or script an answer. When the person questions, keep simulated witness answers grounded in `<matter_files>` under [questioning-technique.md](questioning-technique.md#binding-limit).

## Steps

### 1. Which setting and form of practice round apply?

- **Setting (closed list):** `deposition`, `hearing or trial`, or **Unclear** (ask once and wait).
- **Form (closed list):**
  - **The person is questioned** (own deposition, or cross-examination at a hearing or trial). Load [answering-technique.md](answering-technique.md) and continue to step 2.
  - **The person questions** (taking a deposition, or trial cross-examination). Load [questioning-technique.md](questioning-technique.md) and continue to step 2.
  - **Both.** Run in the order `<request>` names; if no order is named, run the examination that comes first on the matter's schedule (or ask once if unscheduled), loading the matching technique file for each.
  - **Unclear.** Ask once naming both forms and wait.

### 2. Does the prerequisite preparation exist in `<matter_files>` or this run?

Any pins from a prerequisite packet dated earlier than the run date are `carried` until reopened (`read YYYY-MM-DD`).

- **The person is questioned:** does Mode 2 preparation for this setting (must-agree table, harvested opposing notes, pinned predicted lines) exist? **Yes:** use it. **No:** load and run [own-deposition.md](own-deposition.md#steps) for the selected setting first.
- **The person questions:** does a Mode 1 outline with trap plans (`deposition`) or Mode 4 cross outline (`hearing or trial`) exist? **Yes:** use it. **No:** load and run [take-a-deposition.md](take-a-deposition.md#steps) or [trial-examination.md](trial-examination.md#steps) first.

### 3. Is the session interactive?

Can the person answer or ask questions in turn during this conversation?

- **Yes (interactive).** Run step 4A or 4B below, then apply step 5; anything kept goes to the Preparation sheet (4A) or the Room sheet (4B).
- **No (non-interactive).** Place in the front sheet of the packet, then apply step 5:
  - **The person is questioned (Preparation sheet):** record-pinned questions from Mode 2's predicted lines, harvested notes and must-agree table (each with pin, `read YYYY-MM-DD` / `carried` state, and heading from [Question forms](answering-technique.md#question-forms)), with **no answers** written.
  - **The person questions (Room sheet):** a rehearsal cue sheet naming each chapter goal, trap-plan exit, and record-grounded witness reactions (evasion, lack of recall, listed exits), with **no scripted dialogue for the person**.

### 4. Run the live round (interactive sessions)

#### 4A. The person is questioned

1. Play the opposing examiner strictly from Mode 2's pinned predicted lines, harvested notes and must-agree table using [Question forms](answering-technique.md#question-forms). Ask **one question at a time** and wait.
2. **Conflict and no-memory check on every answer.** Check against **every pinned entry in the must-agree table (sworn, signed or correspondence), every harvested opposing note, and the person's earlier stated recollection**:
   - **Conflicts with any pinned must-agree entry or harvested note.** Note `conflicted with a pinned statement` for the debrief, stop that line immediately, show pin and answer side by side, and return to the consistency decision in [own-deposition.md](own-deposition.md#steps). Never supply or smooth an answer.
   - **No-memory answer ("I don't know" or "I don't recall") where a pinned must-agree entry or stated recollection states the fact.** Note `no-memory answer against a pin or stated recollection` for the debrief, stop that line immediately, show pin or recollection and answer side by side, and return to the consistency decision in [own-deposition.md](own-deposition.md#steps). Never score `nothing given away`.
   - **No-memory answer where only a harvested opposing note states the fact.** Show the note beside the answer, note `shown, not scored` for the debrief, and continue. Never score `nothing given away`.
   - **Neither.** Continue.
3. **Short-run debrief.** After a short run of a few questions, report per answer:
   - **Question form:** heading from [Question forms](answering-technique.md#question-forms).
   - **Observable check (closed list):**
     - `volunteered`
     - `answered before reading the document`
     - `did not answer the question asked` (non-responsive or incomplete — show the question asked and the answer given side by side, plus any relevant must-agree pin)
     - `conflicted with a pinned statement` (stopped above)
     - `no-memory answer against a pin or stated recollection` (stopped above)
     - `shown, not scored` (no-memory answer against a harvested note only)
     - `nothing given away`
   - **Truth checks (ask, never label):** because the skill cannot observe personal truth or knowledge, whenever a question used a premise, paraphrase or invitation to estimate/guess, **ask**:
     - *Premise check:* "The question built in `<X>`. Is `<X>` true as you recall?"
     - *Paraphrase check:* "The questioner summarized your words as `<Y>`. Is `<Y>` completely accurate?"
     - *Estimate-or-guess check:* "Your answer gave `<Z>`. Do you know that, is it a labelled estimate with a basis, or was it a guess?"
   - **Follow-up prompt:** on any observable fault (other than stopped conflict/no-memory lines and `shown, not scored`) or inaccurate premise/paraphrase or guess, ask for **the shortest answer that is true and complete for the question asked**. **Never supply it.**

#### 4B. The person questions

1. Play the witness grounded in `<matter_files>` (including evasion, lack of recall, and trap-plan exits), one question at a time.
2. **Chapter debrief.** Report against [questioning-technique.md](questioning-technique.md#methods):
   - **Open exits:** each trap-plan exit left open before confrontation.
   - **Multi-fact or conclusion questions:** questions with more than one fact, slanted words or a conclusion (`One fact per question, and no conclusions`).
   - **Stop point and deposition explanation:** continuing past the stop point on trial cross or held confrontations (`One fact per question, and no conclusions`), or failing to ask for, exhaust and lock the witness's explanation after showing a confrontation at deposition (`The prior statement`).
   - **Sequence handling:** `The evasive answer`, `Exhausting "I don't know" and "I don't recall"`, `Fix the muddled question and the hedged answer on the spot`, `Questions before the document, then the exhibit drill`, `Chapters`, Binding-limit tone — plus `Whether to cross-examine at all`, `Order within a cross-examination`, and `Know the answer, or do not ask it at trial` for trial cross.

### 5. What is saved to the packet?

Apply [What may be saved to the packet?](SKILL.md#what-may-be-saved-to-the-packet) before writing any practice-round record to disk (including counts or labels derived from the person's answers). The 4B debrief of how the person questioned is not their account: it is saved to the Room sheet when the person asks to keep it, less any quoted question of theirs that states their own account, which follows that rule.
