# ADR-0004: Strategic Positioning -- Compliance, Autonomous, or Hybrid

**Status:** proposed
**Date:** 2026-05-02
**Round:** 00
**Team:** Mara (Product Visionary), Luna (User Advocate),
          Kai (AI Architect), Themis (Regulator),
          Levi (Software Architect, position-only),
          Momus (Devil's Advocate), Moderator (scope police),
          Sage (Writer / Synthesis)
**Briefing:** [0004-strategic-positioning-00.yaml](./0004-strategic-positioning-00.yaml)

## Context

The maintainer asked the team to decide kuromaku's strategic positioning across three options posed in the briefing: pure compliance (Option 1), pure autonomous (Option 2), or two-SKU hybrid (Option 3). The framing surfaced now because the maintainer's daemon-mode vision ("agents running while you sleep") has been drifting into tension with the codebase's unconscious shape, which already aligns with compliance-grade primitives -- append-only stack, version pinning, manifest-per-step, declarative gates. The architecture decided one direction while the maintainer's stated ambition pointed at another.

The macro context cuts both ways. The EU AI Act is a regulatory tailwind: Article 26 deployer obligations enter force 2026-08-02, the AI governance platform market is $417M-$750M in 2026 growing to $1B+ by 2030, and no agent orchestration tool ships audit primitives as a structural property. The autonomous-coding side carries a brutal headwind: Devin (Cognition) reached 14-15% real-world success rate after $21M Series A, 18 months of optimization, Goldman Sachs and Santander as enterprise distribution, and a 67% PR merge rate. Reproducibility does not fix a 15% success rate -- it makes failures reproducible.

The team put the framing itself on trial. Momus's meta-attack named the load-bearing axis as **free-OSS-vs-commercial-product**, not compliance-vs-autonomous: turning a free OSS tool into a paid commercial product imports CRA Art. 13 (24-hour vulnerability notification from 2026-12-11), NIS2 supply-chain obligations, and PLD product liability (Directive 2024/2853 in force 2026-12-09) -- obligations a solo maintainer cannot carry without a co-founder or funded compliance contractor. Themis's own steelman point 6 had already surfaced this. Four positions out of five updated during debate (Mara, Themis, Kai, Luna); Levi did not.

The maintainer deliberately did not share their leaning, to avoid biasing the team toward architecture-momentum convergence on Option 1. The team partially honored that constraint and partially failed it: three of five original positions still defaulted toward Option 1's substance before Momus forced the framing question.

## Decision

### Chosen positioning

**WEAK_SYNTHESIS:** The team refused the original framing but did not converge on a single named option. Sage's final position offered two coherent paths and explicitly deferred the choice between them to the maintainer (via Mara's recruiting-hook question).

**Path A -- Option 1 honest:** Ship the compliance substrate (hash-chained Merkle log, signed builds, manifest-as-public-contract, `--features enforced-gates` build profile) AND the compliance marketing claim. README cites Article 14 and Article 12. Maintainer accepts that no buyer may appear and the engineering may not pay off. Honest because substrate and claim agree.

**Path B -- Option 5 honest:** Ship a different substrate. Drop hash-chained / Merkle / cryptographic tamper-evidence (plain append-only JSONL with `schema_version` field is sufficient for reproducibility); drop signed builds and cosign integration; drop "manifest as public contract" framing; drop the `--features enforced-gates` build-profile flag. Keep version pinning, `kuro doctor`, schema-versioned plain JSONL run log, no daemon for 12 months. README is reproducibility-first with no compliance language. The maintainer is the user. Configurable gates are sufficient.

The reason the synthesis hedges: Sage withdrew an earlier hybrid synthesis after Momus's attack landed -- the hybrid shipped Option 1 substrate (Merkle log, signed builds, build-profile flag) under Option 5 marketing language, which Momus correctly identified as "Option 1 with deniability." The honest reduction is that there are two coherent positions, not a hybrid. Path B is genuinely cheaper engineering and reversibility-positive (cryptographic provenance is additive; retracting compliance claims is not). Path A is the only coherent way to keep the compliance market accessible. The team produced no evidence (zero named regulated buyers, zero ecosystem partners, zero LOIs) that would let it pick Path A on signal rather than aspiration.

### Concrete commitments

**Path B (Sage's preferred reduction, pending maintainer confirmation):**

Ships in next 90 days:
- README first paragraph rewritten around reproducibility, not compliance. Suggested text: *"kuromaku is an opinionated agent harness for engineers who want reproducibility. Pin the model, pin the rules, pin the prompts. Same input, same flow, same output, every run. Built by one engineer, shared because sharing is cheap. No SLA, no compliance claim, no enterprise tier."*
- Schema-versioned run log -- plain JSONL with `schema_version: 1` field. No hash chain, no Merkle structure.
- Version pinning for models, skills, prompts (Issue #230 reframed as reproducibility primitive, not Annex IV evidence).
- `kuro run --pin` (freeze model + skills + prompt-hash + rules-hash) and `kuro run --replay <run-id>` as headline features.
- `kuro doctor` precondition checks runnable before first flow.
- Extract `RunLogWriter` boundary inside `runner.rs` with documented field-level stability promise.

Stops shipping:
- All EU AI Act language, Article 12/14/26 references, "audit-grade" branding from README, homepage, conference talks.
- `kuro daemon` for minimum 12 months. `kuro run --watch` (foreground, attended, killable) is the only autonomy primitive.
- No paid SKU, no `kuromaku-enterprise`, no separate signing pipeline, no signed builds for paying customers.
- No `--features enforced-gates` compile-time flag. One binary, configurable gates, end of story.
- No `kuromaku-record/v1` public spec announcement. Format ships embedded in CLI; spec play waits for one named adopter.
- No hash-chained / Merkle / cryptographic tamper-evidence on the run log.

Modules that change:
- `stack.rs`: append-only with schema-versioned header. No hash chain.
- `runner.rs` (3,624 lines): `RunLogWriter` extraction, `--replay` and `--pin` plumbing. Gates remain enforced inline. No `gate.rs` trait.
- New: `manifest.rs` for per-step backend/model provenance, kept internal.
- New: `doctor.rs` for preflight checks.
- `messaging/router.rs` (1,035 lines): scope frozen at "inter-agent context."
- `executor/`: no daemon, no IPC surface, no cancellation/quota work.

README first-paragraph replacement is committed under Path B. Under Path A the same paragraph would explicitly cite Article 14 and Article 12 evidence primitives.

## Alternatives considered

### Option 1 -- Pure Compliance

What it was: position kuromaku as the agent orchestration tool that ships EU AI Act evidence primitives structurally. Audit log, version pinning, gates as first-class config, manifest with model/backend provenance. Beachhead: platform engineers at mid-size EU SaaS vendors with deployer obligations under Art. 26.

**Rejected as marketing posture, retained as engineering shape under Path A.** Strongest argument for: Themis's mapping showed Art. 14(3)(a) "measures built into the high-risk AI system" is auditor-preferred over Art. 14(3)(b), and structurally enforced gates are the cleanest way to satisfy it. Strongest argument against: zero named regulated buyers across five positions; the GTM (vendor entity, SOC 2, support contract, 18-month sales cycle) is incompatible with solo OSS; the GRC market is dominated by Credo AI, OneTrust, IBM Watsonx Governance who own the buying motion; Themis's own steelman dismantled the regulatory pull ("the 2026-08-02 deadline applies to deployers, not to developer tools"); Mara conceded "the go-to-market for regulated enterprise buyers is incompatible with a solo OSS maintainer today"; Luna documented that compliance-first README "actively repels the casual-curious user" by week 2; Momus identified three-of-five convergence on Option 1 as architecture-momentum sycophancy, not market signal.

### Option 2 -- Pure Autonomous

What it was: pivot kuromaku to a daemon-mode autonomous agent that pulls work from issue trackers, plans, implements, reviews, merges. Compete with Devin, Cursor Agents, Sweep, Claude Code agentic mode. Differentiator: reproducible team topology in git rather than session-scoped chat.

**Rejected.** Strongest prior-art argument from Momus and Mara: Devin (Cognition) raised $21M Series A, optimized for 18 months, distributed via Goldman Sachs and Santander, climbed SWE-bench from 13.86% to 51.5%, and still landed at 14-15% real-world success rate with a 67% PR merge rate. AutoGPT shipped without HITL and retrofitted it after users lost data. Sweep shipped HITL-by-design from day one. The single example of "agents running for weeks" (Cursor v3) explicitly relies on constant human oversight via PR review -- the daemon is not actually unattended. Kai's compound-error math: a 6-step plan→implement→test→review→rework→merge chain at 0.95 per step yields 73% accuracy ceiling, with messy real-world repos pulling that to 50-65%. Luna's first-bad-merge attribution model is the kill: 50 good merges + 1 bad merge = uninstalled + angry blog post = first Google result for "kuromaku review." Reproducibility makes failures reproducible, not absent. Anthropic test (Kai): Claude Code v2.x with checkpoints, sub-agents, and `acceptEdits` *is* this product, with model-internals advantage a Rust CLI cannot out-execute. Levi's reversibility analysis: the daemon process boundary is the most expensive one-way door in the entire decision space.

### Option 3 -- Two-SKU Hybrid

What it was: same codebase, build-time variance. Free SKU has configurable gates and full feature surface. Enterprise SKU has hardwired gates that cannot be disabled at runtime, signed builds, tamper-evident audit log via Sigstore/cosign. Marketed as "optionality preservation."

**Rejected.** Strongest argument against: Mara's Dunford-grounded objection that strategic optionality is valuable to the maintainer, not the buyer ("a buyer does not buy optionality, they buy a clear answer to 'is this for me?'"). Sentry explicitly rejected open-core after 11 years, citing the desire to avoid "internal conversations about whether features should go in the community or enterprise edition" -- and Sentry had a team. Solo-maintainer math from research: 61% of OSS maintainers solo, 60% unpaid, 60% considering quitting, 80% of time on community/support not code. Two SKUs = two release pipelines + two CVE response windows + two doc sites + two signing keys + two support queues + two regression test suites. Themis added the regulatory tax: paid SKU triggers CRA Art. 13 (24h vulnerability notification, 72h advisory, fines €15M or 2.5% turnover), NIS2 Art. 21(2)(d) supply-chain obligations, PLD product liability after 2026-12-09. Luna's first-run: homepage decision tree forces SKU pick before user understands the choice; 30-50% wrong-pick rate in DevTool onboarding. Levi's reversibility: SKU split is a contract with enterprise customers' compliance calendar that cannot be sunset for 12-18 months without breaking their audit posture mid-cycle.

### Option 4-Kai -- kuromaku-record/v1 as portable spec

What it was (Kai's proposal): treat the audit-record format as the product -- a versioned, append-only, hash-chained schema with manifest fields (model, model-version, prompt-hash, rule-set-hash, input-hash, output-hash, parent-record). CLI is reference implementation. Other runners (Claude Code, Cursor, internal enterprise tools) emit the format via a thin SDK. Separate `kuro verify` binary as regulator-facing artifact. SBOM/CycloneDX/in-toto playbook.

**Deferred, not rejected.** Strongest argument for: Kai's Anthropic test -- Anthropic has structural reasons *not* to publish a cross-vendor portable audit format because vendor lock-in is their commercial interest. A neutral OSS-licensed regulator-aligned record format is the one architectural shape Anthropic cannot ship without harming its own moat. Same logic that made OpenTelemetry survive against vendor APMs. Strongest argument against (Kai's own steelman): "a spec without buyers is a hobby." SBOM took ~5 years and Executive Order 14028 to reach critical mass. Without regulator-forced audit-record portability (which the AI Act does not impose today) or one named ecosystem adopter (one bank, one MedTech, one EU public-sector deployer who will commit to consuming `kuro verify` output), Option 4-Kai is "structurally elegant and commercially stillborn." Held in reserve: revisit in 2027 if Article 26 enforcement produces audit-format demand, OR immediately if a design partner appears.

### Option 4-Luna / Option 5 -- Reproducible flows / Personal instrument

What they were: Luna proposed reframing on a different axis ("is the flow being designed or replayed?") -- kuromaku as the tool you reach for after you've figured out the agent dance once, to capture and re-run it deterministically. Momus proposed Option 5 -- kuromaku as a personal reproducibility instrument with no product framing, no SKU, no enterprise tier, no commercialization roadmap; built by one engineer, used by them, shared because sharing is cheap; reference points kakoune, ranger, fish, helix, mosh, ripgrep before Burntsushi was at GitHub.

**Adopted in convergent form as Path B.** Luna's reproducibility framing became the public surface; Momus's Option 5 became the strategic frame and the regulatory posture (free OSS, no commercialization). Strongest argument for: every named constraint is satisfied simultaneously -- solo-maintainer scale (Themis), reversibility (Levi: every door stays open), first-run experience (Luna: 90-second adoption), Anthropic test (Kai: Anthropic does not compete with personal instruments), prior-art realism (Devin's 14-15% rate is irrelevant if the maintainer is the user). Luna's own counter-argument is preserved as live dissent: "Reproducibility is a developer-tool framing, and developer tools don't make money. You're optimizing for the user who installs and never pays." Momus's open attacks remain unclosed: (1) engineering primitives that look like compliance evidence will be read as compliance evidence regardless of README text -- markets ignore self-discipline; (2) "is the maintainer the user" is acknowledged but not answered; (3) `kuro run --watch` ships the user mental model "kuromaku runs my agent team in the background" without shipping the daemon binary -- the trust-contract one-way door fires before the process-boundary one-way door does.

### Reframe of the question

The team rejected the original compliance-vs-autonomous-vs-hybrid framing as the primary axis. The replacement framing, surfaced by Themis's steelman point 6 and elevated to load-bearing by Momus's meta-attack, is **free-OSS-vs-commercial-product**. Reasoning: the autonomous-vs-compliance feature axis costs the maintainer engineering time; the free-OSS-vs-commercial axis costs the maintainer their legal personality, CRA + NIS2 reporting obligations, PLD liability exposure, VAT registration, support contract enforcement, and a 24-hour incident response calendar. These are not the same magnitude of cost. The compliance-vs-autonomous axis is downstream of the free-vs-paid axis: if kuromaku stays free OSS, the regulator does not care about the gate enforcement model; if kuromaku goes paid commercial, the gate enforcement model is one obligation among many and not the dominant one. The framing was kept silently in the substrate decisions of the first synthesis attempt and explicitly rejected in Sage's UPDATED POSITION.

## Consequences

### Positive

- Free-OSS posture (Path B default) preserves Art. 2(12) and Recital 102/103 shelter; avoids CRA, NIS2, and PLD scope entirely while the maintainer is solo.
- Reversibility maximized: no daemon binary to deprecate, no SKU split to unwind, no audit-log schema as public Annex IV contract, no public regulatory positioning text to retract.
- Engineering substrate (version pinning, schema-versioned run log, manifest, append-only stack) ships under any future positioning -- if a regulated buyer LOI arrives in 2026-2027, the substrate is ready and the marketing claim can be added; if an ecosystem partner commits to `kuromaku-record/v1`, the spec play is reachable.
- Solo-maintainer survivable: no two-front war, no two release pipelines, no 24-hour vulnerability disclosure SLA, no PR-merge-while-asleep trust contract.
- First-run experience clean (Luna): 90 seconds from install to first replay; no compliance config to wade through, no daemon to trust, no SKU to pick.

### Negative

- Foregoes the 2026-2027 EU AI Act forcing function on regulated deployers who would pay for evidence primitives (Mara's live dissent: "the synthesis treats 'no design partner today' as 'no design partner possible'; those are different claims").
- Foregoes the structural moat against Anthropic that Option 4-Kai's portable record format would have built (Kai's live dissent: 18-month deferral cedes first-mover ground; competing format may publish first).
- Path B engineering is materially weaker than Path A: plain JSONL log instead of hash-chained Merkle structure, no signed builds, no tamper-evident substrate -- which means any future pivot to compliance positioning requires shipping the cryptographic layer fresh.
- "No compliance marketing" is self-discipline, not market positioning -- markets ignore self-discipline (Momus's open attack #1 unclosed).
- The user mental model from `kuro run --watch` ("kuromaku runs my agent team while I am in the next room") creates a trust contract that fires Luna's first-bad-merge attribution model without a `daemon.rs` ever being merged.

### Trade-offs

- **Optionality vs commitment:** the synthesis preserves architectural optionality at the cost of strategic clarity. The maintainer can pivot to Option 1 or Option 4-Kai later if evidence appears, but the synthesis offers no forcing function for that evidence to appear (Momus: "the synthesis is structurally guaranteed to produce neither LOI, which means in month 6 the team will be asked to validate the synthesis based on the absence of evidence the synthesis prevented from materializing -- that is unfalsifiable").
- **Path A vs Path B:** Path A is honest commercial-product positioning that bets on a buyer materializing; Path B is honest personal-instrument positioning that bets the maintainer remains the primary user. The hybrid (Path A substrate + Path B marketing) is incoherent and was withdrawn after Momus's attack landed.
- **Substrate cost:** Path B's plain-JSONL log saves engineering time now and forces a re-cost if Path A is reopened later. Path A's Merkle log is over-engineered for the maintainer's personal reproducibility need and exactly-engineered for an auditor's tamper-evidence need -- the maintainer will feel the mismatch within 30 days under the hybrid; under Path A the cost is justified by purpose.
- **Discipline burden:** Path B requires sustained README discipline against drift back into compliance vocabulary, paid daily, by one person, against a default failure mode the synthesis itself identified. The synthesis names no enforcement mechanism beyond maintainer vigilance.

## Dissent

**Mara (live):** still believes the EU AI Act forcing function will produce a regulated buyer in 2026-2027 and Path B leaves that money on the table. Concedes the architecture stays open enough to pivot, but flags that the README rewrite makes the pivot harder, not easier. If a buyer signs an LOI in 2026, the team should reopen the framing. Sage's UPDATED POSITION explicitly defers to Mara on the load-bearing question of whether the developer-bottoms-up recruiting hook works without compliance vocabulary in the README.

**Themis (live):** residual concern that even without marketing claims, a deployer who uses kuromaku in their Annex IV documentation creates a de facto schema contract under PLD scope (in force 2026-12-09). The "no compliance claim" README line is necessary but may not be sufficient if a customer publishes a case study citing kuromaku as their Article 14 evidence source. Open question for counsel: does Recital 103 narrowing apply to a project that publishes a free OSS binary while accepting donations or sponsorships (GitHub Sponsors, Open Collective)?

**Kai (live):** dissents on the deferral of `kuromaku-record/v1`. Position: the synthesis ships Option 1's engineering features without claiming the architectural moat that justifies them long-term. Wants a hard 6-month review checkpoint, not a 12-month one. "If the team waits 18 months to extract the spec, Anthropic, Cursor, or an enterprise vendor will publish a competing format first, and kuromaku's structural moat closes."

**Luna (live):** Option 4-Luna framing won the README rewrite. Remains skeptical that the team can avoid drifting back into compliance positioning when audit features ship; wants explicit linting on marketing copy. Conceded the monetization gap to Reno-shaped objections that "developer tools don't make money."

**Levi (live):** position unchanged. Reaffirms one binary, compile-time flag if any (deferred under Path B), single signing key, single doc site. Flagged "build profile, not SKU" as the weakest part of his own position; under Path B the build-profile flag is dropped entirely, which Levi did not formally endorse but did not contest.

**Momus's FINAL ATTACK (verbatim, "ONE MORE ATTACK BEFORE WE CLOSE"):**

> A strategic positioning ADR that ends with six unanswered questions to the user is not an ADR. It is a request for one. Round 00 was scoped to deliver a positioning verdict; what it actually delivered is a verdict that defers the load-bearing question (free-OSS-vs-commercial) to a Round 01 that does not yet exist on the calendar.
>
> The load-bearing assumption both syntheses share: that the maintainer reading this *will* steer in writing within a defined window. There is no calendar commitment, no forcing function, no "if no answer by date X, defaults are Y." Solo OSS founders historically do not answer the free-vs-commercial question explicitly -- they drift, watch traction, and rationalize whichever direction emerges. Both syntheses know this (one even names it in its attack section) and yet both still close on "the maintainer should answer Q1, Q2, Q5." That is sycophancy to the deliberation process: the team did its job, the maintainer will do theirs, and the process will work itself out. It will not, unless someone names the default.
>
> What would make this an actual ADR: a default outcome if the maintainer goes silent for 30 days. Without a default, both syntheses are "we recommend the maintainer think harder," which is the failure mode an ADR is supposed to prevent.
>
> Two syntheses agreeing is not the same as a decision being made. The convergence is real, the substance is sound, the rejections are correct -- and none of that lands until the maintainer either answers or accepts the defaults. The team's job is done. The decision is not.

Earlier Momus verdict on the synthesis content (verbatim from "FINAL ATTACK: Momus" on Sage's synthesis): **WEAKENED.** "The synthesis is good enough to act on if the maintainer answers Open Questions #1, #2, and #3 explicitly before the 90-day clock starts. It is not good enough to act on as written. Three answers, then proceed. Until then, the strongest survivor of this round is the rejection of Option 3, the deferral of the daemon, and the build-profile rule -- which together constrain the next round more usefully than the chosen positioning does. The maintainer should read this and steer."

Earlier Momus verdict on Themis's synthesis (verbatim): **WEAKENED, not BROKEN.** "Ship the engineering, hold the marketing, answer the existence questions before the 90 days are up. If the maintainer reads this in 6 months without having answered them, the project will have executed itself into a posture nobody chose."

## Open questions

See [0004-strategic-positioning-00-tasks.md](./0004-strategic-positioning-00-tasks.md).

## References

- ADR-001: Concrete Models in Agent Files
- ADR-002: V1 Architecture Refactoring
- ADR-003: Issue Rules and Process Model for AI Agent Work
- EU AI Act Article 2(12) and Recital 102/103 (open-source exemption)
- EU AI Act Article 11 + Annex IV (technical documentation)
- EU AI Act Article 12 (automatic recording of events, six-month retention)
- EU AI Act Article 13 (transparency to deployer)
- EU AI Act Article 14(3)(a) and 14(3)(b) (human oversight measures)
- EU AI Act Article 14(4)(b) (automation bias awareness)
- EU AI Act Article 26 (deployer obligations, in force 2026-08-02)
- EU AI Act Article 43 (conformity assessment), Article 47-48 (CE marking), Article 49 (EU database registration)
- EU AI Act Article 72 (post-market monitoring)
- EU AI Act Annex III (high-risk use cases)
- GDPR Article 4(7) (controller), Article 22 (automated decision-making)
- NIS2 Directive (EU) 2022/2555 Article 21(2)(d) (supply-chain security)
- CRA Regulation (EU) 2024/2847 Article 3(1), Article 13 (vulnerability handling, phased 2026-12-11 / 2027-12-11)
- Product Liability Directive (EU) 2024/2853 (in force 2026-12-09)
- NIST AI RMF GOVERN function (human oversight as foundational)
- Devin / Cognition: 13.86% to 51.5% SWE-bench, 14-15% real-world success rate, 67% PR merge rate after 18 months, $21M Series A
- AutoGPT: HITL retrofitted after API spirals
- BabyAGI: educational sandbox
- Sweep AI: HITL-by-design from day one
- Claude Code: autonomous mode with cautious default
- Cursor v3: agent mode + automations + parallel execution with PR-review oversight
- MetaGPT / MGX (Feb 2025): full team simulation
- AI governance platform market: $417M-$750M in 2026, $1B+ by 2030, 20%+ CAGR (Gartner: 3.4x effectiveness with platforms)
- Gartner / IDC market sizing for AI governance
- Sentry: open-source 11 years -> BSL 2019 -> FSL; rationale for rejecting open-core
- GitLab: two co-founders, $150M revenue, $15B IPO valuation
- OSS maintainer statistics: 61% solo, 60% unpaid, 60% considering quitting, 80% time on support/community
- GitHub Issues #225 (regulatory epic), #161 (audit architecture / stack architecture), #228 (audit log schema), #230 (positioning / per-step manifest), #232 (positioning surface), #151 (umbrella orchestration)
- SBOM / CycloneDX / in-toto adoption history; Executive Order 14028
- OpenTelemetry vs vendor APMs as standard-vs-product reference case
