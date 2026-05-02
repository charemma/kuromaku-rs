# Momus -- Final Attack on MCP-as-Autonomous-Surface

Three agents have endorsed, the maintainer is closing, and I have been asked for "any final attack before we move forward." That framing is itself the first thing I am attacking. The disagreement floor is three; I am giving three because the consensus has at least three load-bearing assumptions that have not been argued.

---

## Attack 1

### Target
The framing of this turn: "any final attack before we move forward." The question presupposes the decision is made and my role is ceremonial sign-off.

### Pattern
WRONG-QUESTION.

### Attack
The maintainer's question is not "is MCP the right boundary for autonomous mode?" -- it is "give us permission to stop debating." Three agents endorsed in three sentences. Levi said the boundary is "clean" without naming what it is bounding against. Kai cited "strategic flexibility" without naming a non-Claude client that is built or planned. Noah cited tests and uptime, not fitness for the new use case. None of them argued for MCP as the autonomous-mode surface; they argued that the existing MCP integration works for the existing use case (Claude Code as a human-in-the-loop client). The decision on the table -- "MCP is the primary integration surface for autonomous mode" -- is a different decision than the one the evidence supports, and it is being smuggled through under the cover of consensus on the prior decision. The load-bearing assumption is that the boundary that worked for "Claude Code drives kuromaku interactively" is the right boundary for "an autonomous loop drives kuromaku on the same machine." That is not argued. It is asserted by adjacency.

### What would change my mind
A single explicit answer to: what is the autonomous-mode integration requirement that MCP satisfies and an in-process API does not? If the answer is "we want to be able to swap the autonomous driver later," fine -- but say so and price it. If the answer is "MCP is what we have," that is sunk cost, not architecture.

### Path forward
Reopen the decision for one round. Separate "keep MCP for human-driven Claude Code clients" (likely yes) from "use MCP as the autonomous-mode surface" (not argued). Decide them independently.

---

## Attack 2

### Target
"Tests are green. ~1200 lines of integration code. Stable for two months." Used as justification for keeping MCP as the autonomous-mode surface.

### Pattern
SUNK-COST-DETECTION.

### Attack
None of those three statements are arguments about whether MCP is the right boundary for autonomous mode. They are arguments about whether MCP, as currently shipped, is currently working for its currently-intended use case. That is a different question. "We built 1200 lines and they pass tests" is exactly the failure mode that the rule against sunk-cost reasoning exists to catch -- the team is defending a choice because the artifact exists, not because the artifact is the right one for the new requirement. If MCP did not exist today and we were greenfielding the autonomous-mode integration, with the agent and kuromaku co-located on the same machine, would anyone propose "let's introduce a remote-protocol layer with JSON-RPC framing, schema serialization, and an MCP server lifecycle to call functions in the same process"? I do not think so. The fact that we built it already is not a reason to extend its scope. It is a reason to ask whether we are extending its scope because it fits or because it is there.

### What would change my mind
A side-by-side: latency, error-surface, and code complexity for (a) autonomous loop calling MCP tools vs (b) autonomous loop calling an in-process Rust API. If the numbers come out close and the in-process API would cost more than its benefit, I withdraw. I expect they will not come out close. Specifically: each MCP call in-process is paying for serialization, transport, and an extra error layer for zero gain when client and server share an address space.

### Path forward
Run the comparison before committing. One day of spike work to expose the same operations as a Rust trait or a function set that the autonomous loop calls directly. Measure. Then decide.

---

## Attack 3

### Target
Kai's claim: "The MCP layer gives us protocol-level interoperability with any MCP-compatible client, not just Claude Code. Strategic flexibility for autonomous mode."

### Pattern
SUBSTANCE-VS-MARKETING (with a side of YAGNI).

### Attack
"Strategic flexibility" is the kind of phrase that sounds like an argument and is not one. Strip it down: which non-Claude MCP client is built, planned, or has a named user behind it? If the answer is none, then "strategic flexibility" is paying real architectural complexity (remote-protocol framing for an in-process call) for hypothetical optionality that nobody has committed to use. That is the textbook definition of premature flexibility -- it is to architecture what premature optimization is to performance. Worse: in autonomous mode the "client" is our own autonomous-loop agent. We control both ends. The interop story does not apply to the use case being decided. It applies to the OTHER use case (human-driven Claude Code) where MCP genuinely earns its keep. Conflating them is how you ship the wrong abstraction.

### What would change my mind
A named non-Claude client with a concrete plan and a date. Not "we might want to support X someday." A specific commitment. If that exists, MCP is justified for the autonomous surface too. If it does not, then "flexibility" is a marketing word doing architectural work it has not earned.

### Path forward
Two-tier surface. Keep MCP as the integration boundary for external clients (where its remote-protocol nature pays for itself). Use a direct in-process Rust API as the autonomous-mode surface (where it does not). Then if a non-Claude client ever lands, MCP is still there; if it does not, we did not pay for it twice.

---

## On the floor

The persona requires three distinct attacks. I have given three. They are not three rephrasings: attack 1 is about the framing of the question, attack 2 is about sunk-cost reasoning in the evidence, attack 3 is about a marketing phrase doing structural work. They are not independent, however -- they all converge on the same load-bearing assumption: that "MCP works well today" implies "MCP is the right boundary for the autonomous-mode surface." That implication is the load-bearing claim of the consensus, and nobody in the room has argued for it. Three agents endorsed adjacent claims and one maintainer treated those endorsements as a vote on the actual claim.

If the team disagrees and addresses the substance, I will update. If the team waves this off and ships, note the dissent for the record: the autonomous-mode integration boundary was not separately argued from the existing MCP integration; that was a steering decision under cover of consensus.
