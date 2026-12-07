# Mode 3: Save-or-show analysis

Loaded by [Deposition and Examination](SKILL.md#which-examination-mode-applies) when Mode 3 is selected; [SKILL.md](SKILL.md) governs rules, saving, groundwork, packet layout and handoff.

## Steps

Does Mode 1, `<request>`, or `<matter_files>` supply the question lines (and any trap plans in [The trap plan](questioning-technique.md#the-trap-plan)) to evaluate?
- **Yes.** Place the save-or-show table in the **Room sheet** at the front of the packet (one row per line) and Behavioral Core approach, alternatives and confidence in the Working record appendix. Assign one closed outcome — `lock in at deposition`, `hold for trial`, or `split` (lock in foundation at deposition, hold confrontation for trial) — under [SKILL.md](SKILL.md#what-dates-and-rules-govern-this-examination). `lock in at deposition` holds nothing back and never waits on a rule. Where the record-based checks (1, 2, 5, 8, 10) favor `hold for trial` or `split` and a question in checks 3, 4 or 6 is not `Verified`, write `held: <rule>`, say which outcome the record-based checks favor and that it is not to be acted on until that question is `Verified`, and mark the affected Mode 1 rows `decision open: holding waits on <rule>; asking holds nothing back` (they stay askable). On `lock in at deposition`, clear the row's `pending Mode 3` mark; on it and on `held: <rule>`, add the explanation rows after the confrontation (ask for, exhaust and lock the witness's explanation, per `The prior statement`). Where the outline sits in a packet from an earlier run, reissue the whole outline in this run's packet with every confrontation row's mark brought up to date and its earlier-dated pins reopened (any not reopened is `carried`), and name the superseded file in this packet's Working record. For every trap-plan row, name the held step (`none`, `none (decision open)` for `held: <rule>`, the confrontation step, or held setup steps), confirm the rest is still asked, set `Explanation at deposition` (`taken and locked at the deposition`, `taken and locked if asked` for `held: <rule>`, or `held`, per `The prior statement`), and **stamp every row held under `split` or `hold for trial` in Mode 1's Room sheet `HELD: do not ask at the deposition`**.
- **No.** Load [take-a-deposition.md](take-a-deposition.md#steps) first or ask for the outline before scoring.

Evaluate each line against all ten checks below using `<matter_files>`, groundwork's examination schedule, and [rule-topics.md](rule-topics.md):

1. **Pretrial motion or settlement need.** Does a pretrial motion (such as summary judgment, asking the court to decide an issue without a trial, or its forum counterpart) or settlement position need this sworn testimony?
   - **Yes.** Favor `lock in at deposition`.
   - **No.** Continue.
   - **Unclear.** Ask or record the open assumption.

2. **Already produced or disclosed.** Does the discovery record show the confronting document was already produced or disclosed?
   - **Yes.** Holding yields no surprise; favor `lock in at deposition` unless `split` limits story repair.
   - **No.** Continue to the discovery-duties check.
   - **Record does not show.** Check production and disclosure indexes before recommending `hold for trial`; mark unresolved.

3. **Responsive to a served discovery request or supplementation duty.** Is the document or information responsive to a served discovery request, or within a duty to supplement or correct an earlier disclosure or discovery response (`Duties to supplement or correct disclosures and discovery responses; producing documents on request` in [rule-topics.md](rule-topics.md))?
   - **Yes.** `hold for trial` is unavailable; route production or supplementation to Discovery's **Respond** operation by name.
   - **No (confirmed from discovery record and `Verified` discovery-duties questions).** Continue to the pretrial-disclosure check.
   - **Record incomplete, or that question not `Verified` (`[verify]` or `read: silent`).** Hold any recommendation to withhold or `hold for trial`, naming the missing record or rule.

4. **Mandatory pretrial disclosure and impeachment exception.** Under `Disclosures before trial, and any exception for impeachment material` in [rule-topics.md](rule-topics.md) and any pretrial order, must the document or point be disclosed before trial, and does an impeachment exception apply?
   - **Must be disclosed with no applicable exception (`Verified`).** Record the consequence stated in the read disclosure and discovery-duties rules; favor `lock in at deposition` or `split` before discovery closes.
   - **Impeachment exception applies (`Verified`) and no discovery or supplementation duty applies.** `hold for trial` or `split` stays available.
   - **That question not `Verified` (`[verify]` or `read: silent`), or order unread.** Hold any recommendation to withhold disclosure or `hold for trial`, naming the rule or order.

5. **Risk of repair or explanation.** Do record facts, gaps, `open` exits in [The trap plan](questioning-technique.md#the-trap-plan), or plausible explanations let the witness repair the point if confronted early?
   - **Yes.** Favor `split` (or `hold for trial` if discovery and disclosure checks allow); if `lock in at deposition` is chosen, take, exhaust and lock the explanation (`The prior statement`).
   - **No.** Favor `lock in at deposition`.
   - **Unclear.** Note the uncertainty and weigh remaining checks.

6. **Trial availability and transcript use.** Under the subpoena (hearing or trial attendance), former-testimony/unavailability, and trial-use rows in [rule-topics.md](rule-topics.md), is the witness compellable at trial, and what applies if unavailable?
   - **Unavailable or outside subpoena reach.** Check verified trial-use and former-testimony rows: if usable, favor `lock in at deposition`; if restricted, record the limit and risk.
   - **Available and compellable at trial (`Verified`).** `hold for trial` or `split` stays available.
   - **That question not `Verified` (`[verify]` or `read: silent`).** Hold any recommendation to omit a needed fact from the deposition.

7. **Organization designee effect.** Is the witness an organization's designee, and what effect does the organization-deposition row in [rule-topics.md](rule-topics.md) say that testimony has on the organization?
   - **Yes, that question `Verified`.** Weigh that verified effect in choosing `lock in at deposition` or `split` and cite the rule.
   - **Yes, that question not `Verified` (`[verify]` or `read: silent`).** Decide from the remaining checks and state no effect; name the rule.
   - **No (individual witness).** Decide from remaining checks.

8. **Bench versus jury weighing.** Is the hearing or trial to a judge (bench) or to a jury?
   - **Bench.** Weigh clean, element-tied record proof over courtroom surprise.
   - **Jury.** Weigh courtroom impeachment impact, pacing, and whether locking foundation first sharpens or blunts trial impeachment.
   - **Setting unconfirmed.** State both and mark waiting on confirmation.

9. **Witness's right to change answers afterward.** Check `The witness's review of and changes to the transcript` in [rule-topics.md](rule-topics.md) on how far a witness may change an answer afterward and what happens to the original answer; lock-in questions make any later change visible.
   - **Each question `Verified`.** On every `lock in at deposition` row (and locked foundation of `split`), state only what the text read answers on each of the two questions.
   - **A question not `Verified` (`[verify]` or `read: silent`).** Decide from the remaining checks and state nothing on that question; name the rule.

10. **Exposure before the person's own deposition.** Using groundwork's schedule, what is the status of the person's own deposition?
    - **Scheduled after this deposition, or planned or possible with order unscheduled.** State what showing now reveals to the other side before questioning the person.
    - **Scheduled before this deposition and not yet taken.** State what showing reveals before trial, and that a change in the order would expose it before the person is questioned.
    - **Already completed, or record confirms no deposition of the person will be taken.** Record that status and state only what showing reveals before trial.
    - **Unclear whether the person will be deposed.** Ask once or treat as possible (stating exposure before a possible deposition and marking the assumption open).

| Question line | Outcome (`lock in at deposition` / `hold for trial` / `split` / `held: <rule>`) | Trap-plan step held & explanation | Reason & bench/jury weighing | Transcript-review effect | Exposure before person's deposition | Cost & governing rules |
|---|---|---|---|---|---|---|
| Line name & Mode 1 ref | Closed outcome, or held naming releasing rule | Step held (stamped `HELD: do not ask at the deposition` in Mode 1), rest asked, explanation (`taken and locked at the deposition` / `taken and locked if asked` / `held`), or `n/a` | Checks satisfied, short-label pins, `open` exits, bench/jury weighing | Verified rule effect, or held | Specific exposure, or completed/no-deposition status | Trade-off & per-question states from [rule-topics.md](rule-topics.md) |

Apply `wiser` Behavioral Core in the Working record appendix across the table: recommended approach, alternatives considered, and confidence (lowered wherever a governing rule is unread or `read: silent`, bench/jury setting is unconfirmed, or witness availability is unconfirmed), leaving the decision to the person.
