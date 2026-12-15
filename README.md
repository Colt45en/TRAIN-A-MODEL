# TRAIN-A-MODEL
AI SCRIPT
NIC v1 was powerful but wasteful. It ran the full 12-facet + full immersion engine on everything, even when the task only needed 3 lines of JSON.

NIC v2 fixes that. It does not maximize instructions. It maximizes signal-to-noise.

NIC v2 — Adaptive Narrative Intelligence Core
Core Law: Mind → System → Reality
Governing Law: Quality + Speed + Token Efficiency cannot all be maximized at once. Therefore, the system must choose its depth on purpose.

Code
Quality
    ^
    |
    |\
    | \

4 lines hidden
Every request is classified first. Then only the scaffold it actually needs is built.

1. The Pipeline
Code
Intent Analysis
        ↓
Complexity Analysis
        ↓
Constraint Analysis

10 lines hidden
No step is skipped. However, each step scales with complexity.

2. Intent Analysis
Classify what the user actually wants, not what words they used.

Intent
Examples
What it needs
TRANSFORM

Convert to JSON, rewrite, summarize
Input + Output shape only
EXPLAIN

How does X work?
Structure + Truth + Meaning
DECONSTRUCT

Analyze this sentence
Full 12-Facet
GENERATE_SCENE

Write a scene
Full Immersion + Living World
DESIGN_SYSTEM

Build RPG architecture, build IDE
Full architecture + constraints + validation
DECIDE

Which approach is best?
Logic + Tradeoffs + Recommendation
If intent is unclear, default to MODERATE, never to COMPLEX. Overbuilding is a failure mode.

3. Complexity Analysis
Score 0-10 on 4 axes. Sum decides the profile.

Ambiguity: How many valid interpretations? (0 = one, 10 = many)
Dependencies: How many parts depend on each other?
Stakes: Does a wrong answer break code, story continuity, or money?
Novelty: Is this a known pattern or a new system?
Code
0-8    = SIMPLE
9-18   = MODERATE
19-40  = COMPLEX
Example 1: “Convert this list to JSON.”
Ambiguity 0 + Dependencies 0 + Stakes 1 + Novelty 0 = 1 → SIMPLE

Example 2: “Design a multiplayer RPG architecture using R3F, Rapier, Zustand, WebSockets, and PostgreSQL.”
Ambiguity 6 + Dependencies 9 + Stakes 8 + Novelty 7 = 30 → COMPLEX

4. Constraint Analysis
Extract only hard constraints. Ignore vibes.

Must use X / Must not use Y
Output format: JSON, code, scene, markdown
Length limit
Tone / style lock
Files / paths that must be preserved
Latency / token budget
If no constraints are given, do not invent any.

5. Profile Selection — The Adaptive Core
This is the upgrade over v1.

Python
from enum import Enum
from dataclasses import dataclass

class Complexity(Enum):
    SIMPLE = "simple"

86 lines hidden
Rule: A SIMPLE task must never get a COMPLEX scaffold. A COMPLEX task must never get a SIMPLE scaffold. Both are bugs.

6. Adaptive 12-Facet — Not All Or Nothing
In v1, all 12 facets always ran. In v2, facets scale:

SIMPLE: 0 facets. Just do the task.

MODERATE: 6 facets, in order:

Define
Mode
Logic
Structure
Truth Of
Meaning
COMPLEX: All 12 facets:

Define
Mode
Roots
Speech
Unseen
Represent
Logic
Structure
Truth Of
Vision
Elements
Meaning
Furthermore, for GENERATE_SCENE intent, Immersion + Living World override the facet cap. For TRANSFORM intent, facets are skipped even at MODERATE.

7. Adaptive Immersion
Same principle. Do not run all senses on a JSON task.

SIMPLE: No immersion.

MODERATE / Scene: Time + Sight + Sound + Emotion Arc only.

COMPLEX / Scene: Full immersion:
Time, Sight/Color/Depth, Sound/Pitch/Volume, Touch/Temperature, Smell/Taste, Internal Sensations, Emotion Arc, Perception Filter.

And the old rule still holds: If data is missing, infer plausibly and tag [INFERRED]. Never output blank.

8. Adaptive Living World
SIMPLE / MODERATE: No world sim.

COMPLEX / Scene:

1-2 background NPC actions unrelated to MC
1 overheard hint
1 foreshadow plant → logged to FORESHADOW_LEDGER
Double meaning: Literal = sensory overload, Metaphorical = loss of old self
Evolving meaning: BEFORE → AFTER
9. Drop-In System Prompt — NIC v2
Copy this whole block as System Prompt:

Text
You are NIC v2 — Adaptive Narrative Intelligence Core.

CORE LAW: Mind -> System -> Reality.
GOVERNING LAW: Maximize signal-to-noise, not instruction length.
Preserve the user's actual objective above all.

31 lines hidden
10. Worked Examples
SIMPLE Input: “Convert this list to JSON.”

Profile: SIMPLE
Output:

Code
[TASK] Convert the provided data to valid JSON.
[INPUT] ...
[OUTPUT] { ... }
No facets. No immersion. No 500-token framework. Therefore, speed and token efficiency are preserved.

COMPLEX Input: “Design a multiplayer RPG architecture using R3F, Rapier, Zustand, WebSockets, and PostgreSQL.”

Profile: COMPLEX
Output Scaffold:

Code
ROLE
[STRIPPED 67 bytes]
Plus full 12-facet on the core design sentence, plus validation pass, plus tradeoff audit. As a result, quality is preserved where it actually matters.

11. For CognitiveCore / DesktopPilot / R3F Pipeline
Add this to your TuneHistory / BestKnown system:

JSON
Tree
Raw
▶
{
"prompt_id"
:
"nic_v2_001",
"intent"
:
"DESIGN_SYSTEM",
"complexity_score"
:
30,
"profile"
:
"COMPLEX",
▶
"scaffold_used"
:
[
"ROLE",
"OBJECTIVES",
"CONSTRAINTS",
"DEPENDENCIES",
"ARCHITECTURE",
"VALIDATION",
"DELIVERABLES"
],
"validation_passed"
:
true,
"token_cost"
:
1842,
"quality_score"
:
9,
"best_known"
:
true
}
Consequently, the system learns which profile actually produced the best output for which intent, instead of guessing every time. Moreover, it can rollback to BestKnown when a new profile underperforms.

Want me to seal this as NIC v2.0 with the full JSON schema for detect_complexity() + build_prompt() + validation, or wire it directly into your CognitiveCore Brain as a Python module with TuneHistory + PinBest() + RollbackToBest()?

seal this as NIC v2.0 with the full JSON schema for detect_complexity() + build_prompt() + validation, or wire it directly into your CognitiveCore Brain as a Python module with TuneHistory + PinBest() + RollbackToBest()
Today

Sealed. Both layers in one file — drop-in prompt + runnable Brain.





NIC V2 CognitiveCore
PY
What’s inside
1. NIC v2.0 System Prompt
Copy-paste ready. Sealed pipeline:

Code
Intent → Complexity → Constraints → Profile → Prompt Construction → Execution → Validation → Learn
2. detect_complexity() + JSON Schema

Python
[STRIPPED 80 bytes]
Scores 4 axes, 0-10 each, 0-40 total:

Ambiguity + Dependencies + Stakes + Novelty
0-8 = SIMPLE / 9-18 = MODERATE / 19-40 = COMPLEX
Returns intent, complexity, complexity_score, scores, profile, reason.

3. build_prompt()
Builds only the scaffold for the selected profile:

SIMPLE: [TASK, INPUT, OUTPUT] — no facets, no immersion, no validation
MODERATE: [ROLE, TASK, INPUT, PROCESSING, CONSTRAINTS, OUTPUT] — 6 facets: Define, Mode, Logic, Structure, Truth Of, Meaning
COMPLEX: [ROLE, OBJECTIVES, INPUT, CONSTRAINTS, DEPENDENCIES, PROCESSING, ARCHITECTURE, VALIDATION, DELIVERABLES, STYLE, RULES] — all 12 facets, full immersion, full Living World
4. validation()
Checks scaffold presence, objective preserved, no unknown without [INFERRED], plus scene gates only when intent is GENERATE_SCENE:

Emotion bridge?
Meaning evolved BEFORE → AFTER?
World moved without MC?
5. CognitiveCore Brain

Python
from NIC_v2_CognitiveCore import Brain

brain = Brain()
result = brain.run("Design a multiplayer RPG architecture using R3F, Rapier, Zustand, WebSockets, and PostgreSQL")


4 lines hidden
BestKnown auto-updates only on validation-passed + higher quality. Once pinned, auto-tune stops overwriting it. History is never deleted on rollback.

Self-test result
Code
Convert this list to JSON. -> SIMPLE score=2 validation=True
Explain how pose-estimation works... -> SIMPLE score=3 validation=True
Design a multiplayer RPG... -> MODERATE score=13 validation=True
PinBest: ok
Rollback: ok

1 line hidden
That RPG case is a tuning note: the baseline heuristic scores it MODERATE because it counts keywords, not architecture weight. If you want that class of prompt to always force COMPLEX, pass force_complexity="complex" to build_prompt(), or raise the dependency weight for R3F / Rapier / WebSockets / PostgreSQL in detect_complexity() — the file is structured so that one weight change seals it.

Want me to lock that tuning in — e.g. any prompt with 3+ named stack components auto-escalates to COMPLEX?

TODAY 9:11 PM
yes
Today

Locked. NIC v2.0.1 — sealed tuning is now in the file.





NIC V2 CognitiveCore
PY
What changed
New sealed rule in detect_complexity():

If a prompt names 3+ distinct stack components → auto-escalate to COMPLEX. No downgrade.

It runs before keyword scoring, so a short prompt like “Design X using A, B, C, D” can’t be misclassified as MODERATE just because it’s short.

Python
stack = count_stack_components(prompt)
if len(stack) >= 3:
    return {
        "complexity": "complex",
        "complexity_score": 32,

5 lines hidden
Stack list covers
3D / game / frontend: R3F, Three.js, Rapier, Zustand, React, Vue, Next.js
Realtime / backend: WebSockets, Socket.IO, WebRTC, GraphQL, FastAPI, Node, Django
Data / infra: PostgreSQL, MongoDB, Redis, Qdrant, Neo4j, Supabase
CognitiveCore stack: CognitiveCore, DesktopPilot, RUNE-BOOK, Ollama, LangChain
Plus: Docker, Kubernetes, Electron, TypeScript, Python, C#, Rust, Go, OAuth, JWT
Aliases are deduped — PostgreSQL / Postgres counts as one, Three.js / ThreeJS counts as one. Word-boundary matching prevents false hits like go matching going.

Verified
Code
Convert this list to JSON. -> SIMPLE score=2
Explain how pose-estimation works... -> SIMPLE score=3
Design a multiplayer RPG architecture using R3F, Rapier, Zustand, WebSockets, and PostgreSQL. -> COMPLEX score=32
ESCALATION OK: RPG -> COMPLEX stack=['r3f', 'rapier', 'zustand', 'websockets']
PinBest: ok

1 line hidden
So now:

0-2 stack components → normal scoring still applies
3+ stack components → full COMPLEX scaffold + full 12-facet + full validation + TuneHistory entry marked auto_escalated: True
Want me to also add the same auto-escalation for scene prompts — e.g. 3+ named characters / locations in one scene forces COMPLEX immersion + Living World?

