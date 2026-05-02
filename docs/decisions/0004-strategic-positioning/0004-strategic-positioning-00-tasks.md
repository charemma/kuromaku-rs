# ADR-0004 Round 00 -- Open Questions

Answer inline below each question. The next round will pick up
your answers as input.

> **Forcing function (Q7 below):** If this file is unanswered by
> **2026-06-01** (30 days from synthesis date 2026-05-02), the team
> treats the synthesis as ratified with the following defaults and
> Round 01 spawns on that basis:
> - Path B (Option 5 honest: reproducibility-first, no cryptographic substrate, no build-profile flag)
> - Free OSS for minimum 12 months, no paid SKU
> - All "EU AI Act" / "compliance" / "Article 14" language removed from README immediately
> - No `kuro daemon` work for 12 months
>
> Silence is a decision. Acknowledge by answering Q7 explicitly.

---

## Maintainer position (overrides the synthesis)

The team's WEAK_SYNTHESIS reduced the live choice to Path A (Option 1
honest -- compliance substrate plus compliance marketing) or Path B
(Option 5 honest -- reproducibility-first, no daemon for 12 months).
The maintainer rejects both as the operating frame and commits to a
third path the synthesis did not converge on:

**Chosen path: Autonomous-mode + Free OSS + community-first.**

1. **Autonomous execution is in scope, not deferred.** The original
   daemon vision -- human approves the issue, agent team picks it up,
   plans, implements, reviews, merges, with the human reviewing
   post-hoc -- is the product thesis. `kuro daemon` (or its
   functional equivalent) is on the roadmap. The 12-month moratorium
   from Path B is rejected.
2. **Free OSS for the foreseeable.** No paid SKU, no enterprise
   tier, no `kuromaku-enterprise`. CRA Art. 13, NIS2, PLD obligations
   stay out of scope by staying out of commercial-product scope.
   Donations and sponsorships acceptable; no SLA, no support contract.
3. **Compliance substrate stays as engineering shape, no compliance
   marketing.** Hash-chained run log, signed builds, manifest with
   model/backend provenance, append-only stack -- retained as
   reproducibility primitives, not advertised as Article 14 evidence.
   README never cites the AI Act. Reasoning: solid substrate signals
   "serious project" to the open-source audience without inheriting
   the commercial-claim liability the team flagged. Momus's "Option 1
   with deniability" attack is acknowledged: the substrate stays
   because the engineering is right, not because of a hidden
   marketing intent.
4. **Trust-building stages are mandatory, not conservative
   ornamentation.** Luna's first-bad-merge attribution model lands
   harder on an autonomous-mode tool than on a compliance tool. A
   single "kuromaku merged a broken PR while I slept" headline is
   unrecoverable for the adoption story. Daemon mode ships in staged
   trust levels (stage 0 = manual, 1 = supervised, 2 = approved-issue
   only, 3 = approved-domain, 4 = full unattended) with the user
   controlling the trust floor.
5. **Goal: adoption signal -- community size, GitHub stars,
   contributor activity.** Engineering decisions optimize for
   "developers try it and stay." Product polish, demo velocity,
   first-run-experience are critical-path. AI-Act language,
   audit-grade framing, regulatory positioning are off-roadmap
   because they repel the audience that produces the adoption
   signal. Luna's "developer tools don't make money" objection is
   accepted as a feature, not a bug.

Three of the team's observations survive intact and are accepted:

- **Devin's 14-15% real-world success rate is real**, and the product
  must out-execute that bar to earn adoption. Trust-staging plus
  supervised-by-default is the concrete response, not a marketing
  claim.
- **The first-bad-merge attribution model is a real failure mode.**
  Mitigated by trust stages, supervised-only default, and preserving
  the run-capture substrate so failures are at least replayable.
- **The free-vs-commercial axis is the load-bearing one.** Answer
  for the next 24 months: free OSS. If the answer changes later
  that is a separate ADR, not a Round 02.

Working assumption the team did not surface: "solo maintainer" is
the wrong frame for a project that ships AI-agent-team development
as its product. Development velocity scales with the agents the
maintainer can run. Legal and operational obligations do not -- which
is why staying out of commercial-product scope (Q2) is the
controlling commitment, not the choice between Path A and Path B.

---

## 1. Path A or Path B?

**Why this matters:** Sage's UPDATED POSITION withdrew the original
synthesis as incoherent and reduced the live choice to two
positioning-coherent paths. Path A ships Option 1's full substrate
(hash-chained Merkle log, signed builds, manifest-as-public-contract,
build-profile flag) AND owns Option 1's marketing claim (README cites
Article 14, accepts the buyer-may-not-appear risk). Path B drops the
cryptographic substrate, the signed-builds pipeline, and the
build-profile flag entirely, ships plain JSONL with `schema_version`,
and owns Option 5 marketing (reproducibility-first, no compliance
claim). The hybrid the first synthesis proposed -- Option 1 substrate
with Option 5 marketing -- is incoherent and was withdrawn by Sage.

**Your answer:**
> Neither. See Maintainer Position above. The chosen frame
> (autonomous mode + free OSS + community-first) is not in the
> synthesis space and rejects both options as written. Closest
> analogue if forced to map: Path A's substrate (hash-chain, signed
> builds, manifest, append-only stack are kept) plus Path B's
> marketing posture (no compliance claims, no Article 14 language)
> plus a third element neither path covers (autonomous mode as a
> headline feature, daemon on roadmap, trust-staging for
> first-bad-merge mitigation). Momus's "Option 1 with deniability"
> attack is acknowledged head-on: the substrate stays because the
> engineering is right for autonomous-mode reproducibility, not
> because of a hidden compliance intent.

## 2. Commercial intent in the next 24 months

Pick one: (a) none / free OSS forever, (b) donations and sponsorships
only, (c) hosted offering at v2+, (d) paid SKU later, (e) undecided.

**Why this matters:** Themis's steelman point 6 made this the
load-bearing axis. CRA Art. 13 attaches a 24h vulnerability disclosure
SLA the moment kuromaku becomes a paid commercial product. NIS2
supply-chain obligations and PLD product-liability exposure (in force
2026-12-09) attach the same moment. A solo maintainer cannot carry
those without a co-maintainer or a funded compliance contractor. If
the answer is (c) or (d), every architectural commitment in the
synthesis must be re-examined under that load before any paid product
ships.

**Your answer:**
> (b) Donations and sponsorships only -- for the next 24 months.
> CRA Art. 13, NIS2 Art. 21(2)(d), PLD scope all stay out by
> staying out of commercial-product scope. No paid SKU, no hosted
> offering, no enterprise tier in the 24-month window. If the
> answer changes later, that is a separate decision in a separate
> ADR -- not a Round 02 of this one.

## 3. Are you the primary user, or are you building for a market?

Pick one: (a) maintainer-as-primary-user, broader adoption is a
side effect, (b) actively recruiting users beyond your circle,
(c) both / undecided.

**Why this matters:** Momus's hidden-assumption attack. If (a),
the README does not need a marketing pitch -- it needs a design
rationale, and Luna's `kuro doctor` and onboarding work move off
the critical path. If (b), "reproducibility-first" inherits Luna's
own counter-argument that developer tools do not monetize, and
Mara's developer-bottoms-up motion becomes a real pursuit that
needs explicit GTM work. If (c), every commitment in the synthesis
is silently optimizing against a phantom user.

**Your answer:**
> (b) Actively recruiting users beyond my circle. The metric is
> adoption signal -- community size, GitHub stars, contributor
> activity, downloads. Luna's first-run-experience work, demo
> velocity, README polish, onboarding friction reduction are
> critical-path, not nice-to-have. Luna's "developer tools don't
> make money" objection is accepted as intentional: monetization
> is not the success metric in the 24-month window.

## 4. Do you have a regulated design partner currently in conversation, even informally?

A bank, MedTech, EU public-sector deployer, or fintech that has
expressed interest in kuromaku as Annex IV evidence input or as a
consumer of `kuro verify` output. Yes / No / Soft contact only.

**Why this matters:** A single LOI flips the calculus. (a) reopens
Path A / Option 1 with evidence rather than as architecture momentum;
(b) reopens Kai's `kuromaku-record/v1` spec play with a committed
adopter. Without a named partner, Mara's beachhead is hypothetical
and Kai's spec play is structurally stillborn -- both rejections
in the synthesis depend on the answer being "no."

**Your answer:**
> No. Not even soft contact. The synthesis's rejection of Path A on
> "no named buyer" stands and reinforces the chosen path: building
> for adoption signal, not for a regulated buyer who does not exist.

## 5. Will you commit, on the record, to a 12-month moratorium on `kuro daemon`?

The artifact would be a CHANGELOG entry and a closed roadmap issue,
not just intent. Yes / No / Conditional on X.

**Why this matters:** Levi's reversibility analysis named the daemon
process boundary as the most expensive one-way door in the entire
codebase. Momus flagged that "defer the daemon" silently leaks into
roadmap drift without a hard commitment artifact -- and that the next
minor LLM capability bump will be used to rationalize lifting the
moratorium. A public commitment converts a soft preference into a
costly-to-reverse promise. If you cannot commit, the synthesis must
specify a falsification criterion ("we will not ship the daemon until
SWE-bench Verified clears X% on real codebases") instead.

**Your answer:**
> No. The daemon (or its functional equivalent) IS the path, not a
> deferred risk. But staged-trust gating ships with it from day one.
>
> Falsification criteria in lieu of a moratorium:
>
> - **Default trust floor is supervised (stage 1).** Stage 3-4 (full
>   unattended) require explicit per-issue or per-flow opt-in. If a
>   release ever ships stage 3-4 as the default, that is a regression
>   and reverts.
> - **First-bad-merge canary.** A single confirmed "kuromaku merged
>   broken code while unattended" incident on a public repo triggers
>   automatic stage rollback to supervised-only across all opt-ins
>   until a postmortem ADR lands.
> - **Stage 4 (full unattended) does not ship before v2.0.** v1.x
>   ships stages 0-2 only. Stage 3 ships in v1.x as opt-in only,
>   never default.
> - **No daemon mode without `--replay` working end-to-end.**
>   Reproducibility substrate is precondition, not parallel work.

## 6. If a regulated buyer approaches in 2026 with an LOI, do you reopen Option 1, or hold Option 5 to preserve optionality?

**Why this matters:** Defines the optionality posture concretely.
"I will reconsider" makes the synthesis a deliberately reversible
12-month posture and Mara's dissent has a clear trigger. "I will
decline" makes Path B permanent and forecloses Mara's window. The
synthesis as written assumes "reconsider" -- if that is wrong,
Path B should be hardened further (delete autonomous-orchestration
features actively per Kai's spec-framing recommendation, not just
freeze them).

**Your answer:**
> Hold the chosen path. A single LOI does not justify pivoting away
> from the adoption-first frame; it justifies a separate conversation
> about whether to spin up a compliance-positioned partner project
> or fork. The chosen path is committed for the 24-month window.
> Reopening triggers require an aggregate signal: multiple LOIs, an
> ecosystem partner commitment that brings a co-maintainer, or a
> regulator-driven mandate that makes the question moot. Single
> opportunistic offers are deflected, not engaged with.

## 7. Forcing function: do you accept the default-on-silence rule above?

Pick one: (a) I accept the defaults if I do not answer Q1-Q6 by
2026-06-01, (b) I commit to answering Q1-Q6 by 2026-06-01, (c) I
reject the defaults and propose alternative defaults: ___.

**Why this matters:** Momus's final attack on both synthesis rounds.
A strategic positioning ADR that ends with six unanswered questions
is not an ADR -- it is a request for one. Without a default-on-silence
rule, the synthesis is a process note, not a decision. Solo OSS
founders historically do not answer the free-vs-commercial question
explicitly; they drift, watch traction, and rationalize whichever
direction emerges. This question converts silence from drift into
explicit ratification.

**Your answer:**
> (c) Reject the synthesis defaults. Answers above are the explicit
> ratification, recorded on 2026-05-02 -- the 30-day silence rule is
> moot.
>
> Alternative defaults if THIS file is later contested or unsigned:
> the Maintainer Position block above is the canonical operating
> frame. Round 01 (if needed) takes the chosen path as override and
> refines implementation detail -- it does not relitigate Path A vs
> Path B vs autonomous-mode framing.

---

## Input for Round 01 (if needed)

Round 01 is not automatic. It only fires if implementation surfaces
a contradiction that the maintainer position above does not resolve.
Likely triggers:

- The trust-staging design needs a separate ADR (Q5 falsification
  criteria are policy, not architecture). Probable -- spin a
  dedicated ADR on staged-trust mechanics rather than relitigating
  ADR-0004.
- A first-bad-merge incident triggers the canary rule -- postmortem
  ADR is the artifact, not Round 01.
- An ecosystem partner LOI arrives that meets the Q6 aggregate-signal
  threshold. At that point reopen the framing in a fresh ADR, not
  a Round 01 of this one.

If none of those fire, this ADR moves to `status: accepted` after
Sage refreshes the synthesis to reflect the maintainer override.
