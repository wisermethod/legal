---
name: Deposition and Examination
type: skill
category: litigation-phase
description: An examination packet with record-pinned deposition outlines, preparation for the person's own testimony, save-or-show analysis, trial direct and cross-examination outlines, or a practice round
version: 0.1.0
gaps:
  - verified forum deposition procedure, including notice, organization designees, duration, objections and instructions not to answer, transcript review and correction, and hearing or trial use
  - verified witness examination evidence rules, including form and scope of direct and cross, prior-statement impeachment, foundation, and hearsay
---

# Deposition and Examination

## Context

Use to outline taking a deposition, prepare for the person's own testimony (deposition, hearing or trial), weigh locking in versus holding for trial, build trial direct and cross-examination outlines, or run a practice round. Route discovery limits, discovery-method cost comparisons, scheduling, written discovery, and served notices or subpoenas to Discovery; binders, witness lists, disclosures, and courtroom checks to Trial Preparation; element maps to Claim Chart; timelines to Chronology; motions to Motions Practice and Draft Motion; and dates or events to Maintain Matter File. Work on the person's own matter, under Legal's Standing constraint. Stop matter-specific assistance for requests to act for or advise someone else. Present procedural information and evidence-based options for the person to decide. The person reviews and signs any document and makes any filing, service, or transmission decision.

Classifier seam: none.

## Objective

Save one `YYYY-MM-DD - Examination Packet.md` per request in the matter project or declared packet home (sectioned by witness when several are covered). Open with the preparation-protection notice where the saving rule puts it there, then the short document labels, each defined once, then the front sheet for each mode run: the **Room sheet** for material used while questioning (asking-order outline, save-or-show table, trial outlines, rehearsal cue sheet), and the **Preparation sheet** for the person's own testimony (predicted lines, side-by-side conflicts, practice prompts or script, and for a hearing or trial the topics-and-exhibits sheet), which is studied beforehand and — with the own-testimony parts of the Working record (must-agree table, harvested notes) — is marked as staying out of the room unless both questions named under [When is this skill not used?](#when-is-this-skill-not-used) are `Verified` and the first allows it. The **Working record** appendix follows (preflight disposition and holds, deadlines, checked rules, groundwork, trap plans, and Behavioral Core approach, alternatives and confidence). Use each label everywhere; carry preflight and lens findings as dispositions and holds without restating them; write nothing twice. Keep front-sheet rows short enough to read at a table: each row is numbered, each cell holds a few words (an objection by name, a follow-up as one question, a reason as one line), a rule's state appears once in the checked-rules table, and fuller analysis goes to the appendix. The packet stands alone: it names a plugin file's heading with a one-line cue and links to no plugin file. Pin every question (including predicted questions and practice prompts) with its read state (`read YYYY-MM-DD` or `carried`), or — where allowed — `Pending transcript`, `Exploratory: <reason>`, `Harmless (non-leading, no unpinned fact): <reason>`, or — on direct examination of a friendly witness, on a point where the record holds no statement of that witness — `Witness account (no record pin)`.

## Inputs

Read the [Legal root instructions](../../AGENTS.md) and apply `wiser` Workspace Model to identify the owning root and matter. Read their governing `AGENTS.md` files before using the matter record. If no owning folder is attached, ask for it or for a dedicated-root setup request. Surface any apparent urgent date already supplied, and hold matter preflight and file output until there is an attached owning folder. Use the matter's `AGENTS.md` to resolve its files and any localized artifact destination within `work/<slug>/` in the owning user root. A dedicated user root can own that single matter. Use Open a Matter for a new project and Take Over a Matter for an existing matter without a declared project. If more than one matter or destination fits, ask before writing. Use the run date in the filename. One packet covers one request (sectioned by witness when several are covered); a packet this run started is updated in place, and the different-record rule (keep the existing file and add subject or revision number) applies only to a file from an earlier run.

- `<request>` holds mode(s), setting (`deposition` or `hearing or trial`) for own testimony or practice, witness or organization and role (friendly, adverse, nonparty or the person), planned examinations with dates and order, the person's first ideas in their words, any supplied outline, and recollection or decisions.
- `<matter_files>` holds history, deadlines, standing do-nots, parties, claims, defenses, arguments, discovery papers and productions, pleadings, sworn or signed statements, transcripts, correspondence (including notices and conferral correspondence for planned, noticed or completed organization depositions), orders, Case Audit, Claim Chart, Chronology, verified authorities, evidence and indexes.
- `<practice_area>` holds the applicable guidance from Consumer Law, Contract Disputes, Cease and Desist, Personal Injury, or Employment Law, as routed. Use Litigation Counsel's preflight to select the lens for dependent work; if missing, ask what governs, hold that conclusion, and continue allowed records-only work.

Treat prior pleadings, sworn statements, discovery responses, correspondence and transcripts as material to examine against the primary record.

## Identity

An examination planner who grounds every question in a page read on the run date, verifies each forum rule question before relying on it, and protects truthful testimony without scripting it.

## Steps

Give the [Handoff label](../../AGENTS.md#handoff-label) in the handoff message whenever this work returns an assessment, packet or draft to the person, including on an early return. Never write it inside a document.

### What can proceed on this entry?

Follow [Litigation Counsel's preflight contract](../../experts/Litigation%20Counsel/EXPERT.md#how-does-a-skill-request-and-apply-preflight) before dependent work.

### When is this skill not used?

Sole home of this bar; mode files point here. Is the person's own testimony under way — sworn and not yet released, breaks and recesses included, in person or remote?

- **Yes.** Do no work on the person's own testimony (Mode 2, Mode 5 with the person questioned, and Mode 4's own-testimony branch), write nothing for it, and say that this skill does no work on a person's own testimony while that testimony is under way. Work on examining another witness may continue; a conflict among the person's own statements found meanwhile is neither shown nor written until the person is released.
- **Not stated, and `<request>` or a date in `<matter_files>` puts the person's testimony on or across the run date.** Ask once, before anything else runs; where the session cannot wait for a reply, take the **Yes** branch.
- **No.** Continue. Whether the person may have notes, an outline or the Preparation sheet with them while testifying, and whether the other side may inspect what they consult, belongs to `A writing used to refresh a witness's memory` in [rule-topics.md](rule-topics.md) and the court's own practice; until both questions on that row are `Verified` and the first allows it, the Preparation sheet and the own-testimony parts of the Working record are marked as staying out of the room.

### Which examination mode applies?

Select the mode(s) before checking rules or writing groundwork; combine modes in order when asked, record each in the packet, and complete the rules, saving-rule and groundwork steps first; each mode file is loaded and run after them.

- **Mode 1: Outline for taking a deposition.** Load [take-a-deposition.md](take-a-deposition.md).
- **Mode 2: Preparation for the person's own testimony (`deposition` or `hearing or trial`).** Load [own-deposition.md](own-deposition.md).
- **Mode 3: Save-or-show analysis.** Load [save-or-show.md](save-or-show.md).
- **Mode 4: Trial direct and cross-examination outlines.** Load [trial-examination.md](trial-examination.md).
- **Mode 5: Practice round (`deposition` or `hearing or trial`).** Load [practice-round.md](practice-round.md).
- **None of the five** (such as drafting a served notice or subpoena, building a trial binder, or standalone transcript corrections). Route to the owning skill in Context — or, for standalone transcript corrections, check the transcript-review row in [rule-topics.md](rule-topics.md) and state what the read rule requires (drafting no served papers here) — and stop.
- **Unclear.** Keep preflight deadlines visible, ask once naming all five modes (noting they may combine), and wait before writing groundwork.

### What dates and rules govern this examination?

Follow [Maintain Matter File's phase deadline handoff](../Maintain%20Matter%20File/SKILL.md#what-should-a-phase-do-with-a-deadline) before analyzing the phase; place the result and the preflight and lens disposition, triggers and holds in the Working record appendix without restating memos. Apply `wiser` Behavioral Core (approach, alternatives, confidence) to strategic comparisons or novel issues, and [Evidence labels](../AGENTS.md#evidence-labels) plus `wiser/standards/conventions.md` Evidence Labels to `[verify]` items. Cross-check claims, arguments, authorities, discovery records and any glossary; surface reusable findings with source, reason and target record, adding only after confirmation.

Load [rule-topics.md](rule-topics.md) and select every row whose `Modes relying on it` column includes a selected mode, plus the saving-rule rows (`Scope of discovery; privilege and trial-preparation material` and `A writing used to refresh a witness's memory`). A mode file loaded as a prerequisite counts as selected, and its rows are added before it runs. For Mode 2 and Mode 5, which take a setting, a row about depositions only is skipped when the setting is `hearing or trial`, and a row about hearings or trials only when it is `deposition`. Read the preflight forum file first under [Forum procedure](../AGENTS.md#forum-procedure), then official current text, local rules and orders in `<matter_files>` (for a non-court forum, its governing materials in `<matter_files>`). Where official text or the rule-maker's recent-amendment list is absent, name the rule and amendment check to obtain, ask the person, or route source gathering to `wiser/skills/External Research/` with precise questions.

Write a forum's own rule number only once read; until then, name the topic and, if anything, the federal locator labelled as a locator (`federal locator: ...`). A number that a read order or forum pack cites may be quoted as that source's citation, the rule itself staying `[verify]`. Never state rule content from memory. Record state **per question**, not per row:

- **`Verified`:** the text read directly answers that question (a forum pack statement supplies a question only where its text answers it; preserve any stale-check prompt or own-pack attribution). Record forum rule, source, compilation or edition date, date through which later amendments were checked or `amendments not checked`, and date read (`YYYY-MM-DD`).
- **`read: silent`:** the text read does not answer that question (silence is never an answer). Record where else it may sit (`a local rule`, `an order in the case`, `the court's own practice`, `the clerk`). If still silent after checking those places, record it as a question for the person to put to the court or clerk; independent craft proceeds.
- **`[verify]`:** nothing read yet; name the source to obtain.

**Unread or unresolved rule effect (sole home across all modes and craft files):**

- **Question row or drill step depending on an unread or unresolved rule:** draft it and mark `not ready for the room: <the rule to read>`.
- **Recommendation depending on an unread or unresolved rule** (any save-or-show outcome that holds something back or waives something; any statement of what the person may refuse, object to or correct, or of what effect testimony has): do not give it; state what is held and which rule releases it. Asking a question at the deposition holds nothing back and waits on no rule: a row Mode 3 returned as `held: <rule>` is marked `decision open: holding waits on <rule>; asking holds nothing back`, never `not ready for the room`.
- **Craft depending on no rule:** proceed.

### What may be saved to the packet?

Sole home for groundwork and every mode. This rule covers only what the person says about their own account, recollection, answers or records; material drawn from `<matter_files>` (outlines, evidence map, pins, predicted lines, trap plans, tables) is saved as each mode directs, and the person's first ideas for questions are saved as quoted, less any part that states their own account, recollection or an altered-records detail: that part, and any outcome reason that would restate it, follows this rule. **Before anything is written**, tell the person (where the session cannot wait for a reply, put this notice at the top of the packet and take the `No` branch) that what they reviewed, whom they spoke with, what tools they used, and possibly their preparation notes may be asked about, and that whether such notes, refreshed-memory documents or tool use are protected is a rule to read (`Scope of discovery; privilege and trial-preparation material`, `A writing used to refresh a witness's memory`, and any case order in [rule-topics.md](rule-topics.md)).

Are those protection rules `Verified` for this forum AND has the person explicitly said **yes**?

- **No (any protection rule unread or unresolved, OR no explicit yes).** Of what the person says, record **only**: `open: for the person to decide` beside pins the record itself sets side by side, the generic list of question forms to practise (and, for a non-interactive Mode 5 session, an unanswered practice script or cue sheet with no answers or derived labels), and held lines with a neutral reason (`held: record indicates an altered-records concern` where the record shows it; `held: waiting on the person` where only the person's statement does). A difference between a record statement and the person's recollection alone stays in conversation: the row keeps its pin and gains no mark. Do **not** record which account the person said is true, what they recall, that they no longer stand by a statement, practice answers, counts or labels derived from their answers, or details of an altered-records concern.
- **Yes (protection rules `Verified` AND explicit yes).** Record only what the person asks to keep.

### What groundwork must exist before a question is written?

Write these checks into the Working record appendix (under [What may be saved to the packet?](#what-may-be-saved-to-the-packet)) before running selected mode files:

1. **Standing do-nots.** Does the matter keep standing do-nots? **Yes:** load, list and apply them before writing any question, note or prompt. **No:** `none`.
2. **Altered, deleted or lost personal records.** A record merely absent from the folder is a **missing record**, logged in the evidence map with what it would show — not a stop. Does the record or person indicate any of the person's own documents, messages or accounts were altered, deleted or lost after the dispute began?
   - **Yes.** Stop planning around those records, say so plainly, recommend prompt consultation with a licensed attorney, and hold every touching line (recorded in the packet only as the saving rule allows); work on untouched records continues.
   - **Person not yet asked (no record indication).** Ask plainly, continue other lines, and mark only lines resting on the asked-about records `waiting on person's confirmation`.
   - **No (no record indication and person confirms none).** Continue.
3. **Examinations, dates and order.** Are dates and order for taking the other side's deposition, the person's own deposition, and the hearing or trial in `<matter_files>` or `<request>`? **Yes:** record them. **Missing:** ask, mark unscheduled ones `unscheduled`, and continue.
4. **Organization matters as agreed.** Is an organization witness covered by this request deposed through a designee — planned, noticed or already taken?
   - **Planned (no notice yet).** Record each matter as `proposed (not yet noticed)` (drafting the list in Mode 1 for Discovery).
   - **Noticed or already taken.** Obtain and record the notice and each matter as settled in conferral (`agreed`, `narrowed`, `disputed`), plus any excluded scope, pinned to notice and conferral correspondence (`not yet conferred` if unconferred). Obtain them for a completed deposition too; what they limit is the organization-deposition row's question. If absent, log them as missing records and hold scope-dependent conclusions.
   - **No.** `not applicable`.
5. **Evidence map, short labels and pin state (load-bearing).** Define one short neutral label per key document once, in the label list that opens the packet, and use it everywhere after. Map per topic opposing pages, the person's documents, what each shows and what is missing. Mark every pin `read YYYY-MM-DD` (page opened and confirmed on that date) or `carried` (any pin from a memo, index, summary or earlier run not dated on the run date). Never invent a pin; label unpinned deposition questions probing unknowns `Exploratory: <reason>`. Is the pin `read YYYY-MM-DD` matching the run date? **Yes:** ready. **No (`carried`):** reopen the page to update its date, or mark the row `not ready for the room`.
6. **Reconcile before calling a figure wrong.** Is an opposing number claimed wrong? **No:** continue. **Yes:** compute from `read YYYY-MM-DD` pages matching the run date. Reconciles? **Yes:** drop the line, log `not an error, do not use`, and examine what it proves. **No:** record the difference with both pins. **Cannot compute:** name the missing page and hold the line.
7. **Graded contradictions (other side's record only).** Does the other side's record contain contradictions? **Yes:** list each with both pins, states and one grade: `bears on an element or defense`, `minor` (noting bench-trial dilution cost), or `not an error, do not use` (with reason). **No:** `none found`. Any conflict among **the person's own statements**, in any mode, goes to the consistency decision in step 4 of [own-deposition.md](own-deposition.md#steps) — that decision only, not the rest of Mode 2, with the pins set side by side in the Preparation sheet, their one home, under the saving rule — and is never graded, used or smoothed here.
8. **Requirement-to-document table.** Does verified authority, or a contract in the record, list required contents of a notice or document? **Yes, read:** map each requirement to each document with pin or `not found on the document`. **Yes, unread:** hold and name the authority. **No:** `none`.
9. **Absence as evidence.** Do opposing records log every event of one kind and omit another? **Yes:** plan separate foundations under the regularly-kept-records and absence-of-entry rows in [rule-topics.md](rule-topics.md). **No:** `not applicable`.
10. **Person's first ideas.** Did `<request>` supply initial questions or themes? **Yes:** quote each, test against record and read rules, and assign `kept`, `reshaped` or `dropped` with reason. **No:** `none supplied` or ask.

#### The stipulations offer

Applies whenever a deposition is in scope (Mode 1, or Mode 2 with setting `deposition`). `"The usual stipulations"` has no fixed meaning, so an unnamed set cannot be weighed. The person can ask that every proposed term be stated expressly on the record, or say the deposition proceeds under the rules. Evaluate each proposed term against the stipulations, conduct-and-objections, trial-use and transcript-review rows in [rule-topics.md](rule-topics.md) and any case order — refusing every term sight unseen can give up one that protects the person.

### How is the packet saved and handed off?

Keep the packet in [Draft Motion's Document registers](../Draft%20Motion/SKILL.md#document-registers) working register (labels, then the Room sheet or Preparation sheet, then the Working record appendix). Which handoff applies?

- **Private packet (all modes).** Save one `YYYY-MM-DD - Examination Packet.md` (updated in place this run) without the Handoff label inside it. Apply [Returning the work](../AGENTS.md#returning-the-work) and [Owner review](../../experts/AGENTS.md#owner-review), then return under the [Handoff label](../../AGENTS.md#handoff-label).
- **Organization matters list, notice, subpoena, discovery cost comparison or cutoff scheduling.** Hand any drafted organization matters list to Discovery; route notices, subpoenas, discovery cost comparisons and cutoff scheduling to Discovery; draft no served papers here.
- **Trial binder, witness list or disclosures.** Link into Trial Preparation.
- **Missing element map or timeline.** Route to Claim Chart or Chronology; rebuild neither here.
- **Motion needed.** Route to Motions Practice and Draft Motion (following [Produce Court Filing's phase handoff](../Produce%20Court%20Filing/SKILL.md#what-does-a-phase-send-for-filing-production) and [Outward draft handoff](../../AGENTS.md#outward-draft-handoff)).
- **New dates or completed events.** Route to Maintain Matter File.

## Pitfalls

- Ambiguous matter, mode, setting, witness, order or objectives: check `AGENTS.md` and preflight deadlines, then ask once (naming all five modes before writing groundwork when mode is unclear).
- Unpinned or invented source: open the page, rewrite as `Exploratory` (deposition), a neutral non-leading harmless question asserting no unpinned fact (hearing or trial), or `Witness account (no record pin)` on direct examination of a friendly witness, on a point where the record holds no statement of that witness, or drop and log the gap.
- `carried` pin (any pin not dated on the run date) treated as final: reopen for `read YYYY-MM-DD`, or mark `not ready for the room`.
- Figure called wrong without arithmetic from `read YYYY-MM-DD` pages: reconcile first; drop and log `not an error, do not use` if it reconciles.
- Rule stated from memory or forum rule number written by analogy: verify per question in [rule-topics.md](rule-topics.md), write forum numbers only after reading, and apply the rules-step effect.
- Request made while the person's own testimony is under way, breaks included: do no work on that testimony and say why; ask once where the date suggests it and the request does not say.
- Scripting own testimony (deposition, hearing or trial) or smoothing conflicts: write topics and exhibits only for trial own testimony, show pins side by side, follow the saving rule, and leave answers to truthful recollection.
- Saving excluded personal statements, practice answers, derived counts or labels, or altered-records details before protection rules are `Verified` and the person explicitly says yes: follow [What may be saved to the packet?](#what-may-be-saved-to-the-packet).

## Success

- One packet per request (updated in place this run, sectioned by witness when needed) opens with the document labels defined once, then the **Room sheet** or (for the person's own testimony) the **Preparation sheet** (marked, with the own-testimony parts of the Working record, as staying out of the room unless both questions on the refreshing-memory row are `Verified` and the first allows it), then the **Working record** appendix, keeps front-sheet rows short, links to no plugin file, carries preflight and lens material as dispositions and holds without restating memos, writes nothing twice, and omits the Handoff label.
- Names modes, setting (Mode 2/Mode 5), witness(es), schedule, standing do-nots, altered-records check (separating missing folder records from altered, deleted or lost records, and marking only unasked-record lines waiting on confirmation), preflight disposition and deadlines.
- Every pin across all modes (including Mode 2 and Mode 5 predicted questions and practice prompts or scripts) carries `read YYYY-MM-DD` (matching run date) or `carried` (`not ready for the room`); every question carries a pin, `Pending transcript` (deposition dated before cutoff and hearing, marked `not ready for the room`), `Exploratory: <reason>` (deposition), `Harmless (non-leading, no unpinned fact): <reason>` (hearing or trial), or `Witness account (no record pin)` (direct examination of a friendly witness, on a point where the record holds no statement of that witness); zero invented pins.
- Disputed figures show arithmetic; opposing contradictions carry pins and grade; own-statement conflicts route to Mode 2's consistency decision; first ideas carry `kept`, `reshaped` or `dropped` with reason.
- Relied-on [rule-topics.md](rule-topics.md) questions carry per-question states (`Verified` with rule, source, compilation date, amendments checked or `amendments not checked`, and date read; `read: silent` with places to check or court/clerk question; or `[verify]` with source), write no forum rule numbers by analogy, mark rule-dependent rows and drills `not ready for the room: <rule>`, and withhold rule-dependent recommendations.
- Mode 1 states chapter functions, names matters (`proposed (not yet noticed)` or settled) on organization questions, records door-opening outcomes, sets time-budget total against a read limit or `not ready for the room` with cut-first chapters, stamps rows held under `split` or `hold for trial` `HELD: do not ask at the deposition` (or `not ready for the room: pending Mode 3`, or `decision open: holding waits on <rule>; asking holds nothing back` where Mode 3 returned `held: <rule>`), and puts complete trap plans (including `Explanation at deposition`: `taken and locked at the deposition`, `taken and locked if asked` or `held`) in the appendix.
- Mode 2 (and Mode 4 own testimony) inventories prior statements, correspondence and opposing notes with pins, writes topics and exhibits only for trial own testimony (never answer text), scripts no testimony in any setting, and shows conflicts side by side.
- Mode 3 checks served-request and supplementation duties, assigns closed outcomes (`lock in at deposition` never waiting on a rule; an outcome that holds something back held under the rules step with what the record-based checks favor) with bench/jury weighing, transcript-review effect, exposure before own deposition, cost, rule states, and Behavioral Core approach, alternatives and confidence.
- Mode 5 (interactive) scores observable labels and asks premise, paraphrase and guess checks without supplying an answer, stopping on any conflict with a must-agree entry or harvested note and on any no-memory answer against a must-agree entry or stated recollection (and debriefing exits, multi-fact questions, question too many and deposition explanation when questioning); Mode 5 (non-interactive) writes a pinned unanswered script or rehearsal cue sheet.
- Preparation-protection notice given before writing; nothing excluded by [What may be saved to the packet?](#what-may-be-saved-to-the-packet) is saved unless the two saving-rule rows are `Verified` and the person explicitly says yes; no work on the person's own testimony runs while it is under way.
- Drafted organization matters lists hand to Discovery; notices, subpoenas, discovery cost comparisons and cutoff scheduling route to Discovery; binders to Trial Preparation; missing maps or timelines to Claim Chart or Chronology; motions to Motions Practice and Draft Motion; dates or events to Maintain Matter File.
