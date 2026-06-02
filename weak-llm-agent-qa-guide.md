# Weak LLM Agent QA Guide: Failure Modes & Mitigations

This guide documents the top failure modes when using weaker LLMs (e.g., Llama-3-8B, Gemma-2-9B, Mistral-7B) as the "brain" of an agent, along with detailed strategies, architectural recommendations, and implementation reasoning.

---

## Point 1: Prompt & Instruction Compliance

### The Problem
Weaker models frequently ignore or misinterpret system instructions. This is the foundational failure—everything downstream depends on the agent correctly understanding *what* it's supposed to do.
*   **Symptoms:** Ignores tool-use format requirements; skips multi-step instructions; hallucinates tools or arguments; outputs conversational filler when told to be terse.

### Why It Happens
Weak models have lower "instruction following capacity." They haven't been as aggressively aligned, and their attention mechanisms are less precise on long/complex prompts. They struggle with "meta-prompting" (following instructions about *how* to follow instructions).

### Strategies & Suggestions

| # | Strategy | Why It Works |
| :--- | :--- | :--- |
| **A** | **Simplify & Harden System Prompt:** Strip to imperative essentials. Use bullet points. Remove nuance. | Reduces cognitive load in the attention layers; less ambiguity for the model to mis-parse. |
| **B** | **Few-Shot Examples:** Provide 2-3 concrete examples of correct tool-call format and behavior inside the prompt. | Weak models are better at pattern-matching than abstract reasoning. Examples ground them. |
| **C** | **Schema-Constrained Decoding:** Use JSON mode or grammar-guided decoding (e.g., via `llama.cpp` or `outlines`). | Bakes compliance into generation rather than hoping the model "understands" the format. |
| **D** | **Self-Consistency Loop:** After generating, run a quick validation (even with the same model). If invalid, retry. | Catches common failures without needing a stronger model. |

### Recommendation: **C + B Combined**
Schema-constrained decoding (C) is the strongest single move—it turns a "hope the model complies" problem into a "the decoder guarantees compliance" problem. Paired with few-shot examples (B), you cover both format *and* behavioral correctness.

---

## Point 2: Multi-step Reasoning & Planning

### The Problem
Agents rarely do just one thing; they need to chain steps. Weaker models consistently break these chains.
*   **Symptoms:** Loses track of intermediate results; skips steps; makes decisions based on stale context; gets stuck in loops.

### Why It Happens
Weak models have limited working memory. They don't have strong latent reasoning capabilities, so they can't hold a multi-step plan in their "mind." Each turn is essentially a fresh inference—the plan must be reconstructed from context, and weak models are bad at reconstructing plans they didn't just write.

### Strategies & Suggestions

| # | Strategy | Why It Works |
| :--- | :--- | :--- |
| **A** | **Externalized Plan State:** Maintain a structured plan object outside the LLM (JSON/memory). Update it each step and feed it back. | Offloads working memory to a deterministic structure. The model just reads "step 1 done," rather than inferring it from history. |
| **B** | **Single-Action Scheduling:** Force the model to output exactly *one* tool call per turn with a short justification. | Prevents overreaching; each step is small enough to reason about correctly. |
| **C** | **Step Summaries:** After each step, generate a 1-2 sentence summary of what happened. Prune old raw messages. | Keeps context relevant; weak models drown in long conversational history. |
| **D** | **Explicit Branching Decisions:** Ask the model to choose from concrete options (A, B, or C) based on the current state. | Reduces open-ended reasoning to constrained choice, which weak models handle better. |

### Recommendation: **A + D Combined**
Externalized plan state (A) gives the weak model a "scaffold" to lean on. Combined with explicit branching (D), you turn open-ended multi-step reasoning into a series of small, directed decisions.

---

## Point 3: Tool Use & Schema Understanding

### The Problem
Weaker models frequently fail to use tools correctly. They know the *idea* of a tool but mess up the *mechanics*.
*   **Symptoms:** Missing required arguments; passing string `"true"` instead of boolean `true`; ignoring useful optional arguments; nesting arguments incorrectly.

### Why It Happens
Weak models have poor **schema literacy**. They aren't good at reading structured JSON metadata and translating it into correct arguments. Their training data has far more free-form text than structured tool-call outputs.

### Strategies & Suggestions

| # | Strategy | Why It Works |
| :--- | :--- | :--- |
| **A** | **Minimal, Imperative Descriptions:** Give the model natural-language "what this does + what you MUST provide" per tool. Strip schema syntax. | Weak models parse natural language better than JSON schema definitions. |
| **B** | **Argument Scaffolding:** The harness pre-fills the tool call template with required args as placeholders (e.g., `null`), and the model fills in the blanks. | Reduces the problem from "generate correct JSON" to "fill in this one field." |
| **C** | **Input Validation + Auto-Retry:** Validate tool calls against the schema before executing. If invalid, return the error and ask for a fix. | Turns a failure into a self-correcting loop. Weak models can often fix errors they see; they can't always get it right the first time. |
| **D** | **Tool Whitelisting:** Only expose 2-3 relevant tools per step, rather than dumping 10 at once. | Reduces decision noise. Weak models with too many options start guessing rather than reasoning. |

### Recommendation: **C + D Combined**
Input validation with auto-retry (C) is the safety net that makes weak models usable. Combined with tool whitelisting (D), you reduce the probability of errors in the first place.

---

## Point 4: Context Window & Information Loss

### The Problem
Weak models have a dramatically lower information retention rate as context grows. You might have 32K tokens available, but the model effectively "forgets" after ~4-8K.
*   **Symptoms:** Contradicts itself; repeats actions it already did; slowly drifts in tone and quality; output shrinks over time ("shrinking context" syndrome).

### Why It Happens
It's a **retrieval quality** issue within the attention mechanism. Weak models have less capacity to attend to distant tokens meaningfully. Long context tricks (RoPE scaling) help the model *see* the tokens, but weak models can't *use* them effectively.

### Strategies & Suggestions

| # | Strategy | Why It Works |
| :--- | :--- | :--- |
| **A** | **Aggressive Context Pruning:** Keep only the system prompt, the last 3-5 message pairs, and a running summary. Discard raw history. | Matches the model's actual effective capacity. Garbage in = garbage out; don't feed garbage. |
| **B** | **Running Summary Injection:** Maintain a concise summary of past events/actions. Re-inject it at the start of every prompt. | Gives the model the "gist" of what happened without requiring it to re-read old messages. |
| **C** | **Context Budgeting:** Track token count and proactively truncate before the model degrades (e.g., cap effective context at 60% of the limit). | Weak models degrade gradually, not abruptly. Don't wait for the cliff. |
| **D** | **Chunked Task Decomposition:** Break large tasks into sub-tasks that fit comfortably within the model's effective context. | Forces multiple short, high-quality interactions rather than one long, degrading one. |

### Recommendation: **A + B Combined**
Aggressive pruning (A) is the hard truth—you must accept weak models cannot use long context well. Running summary injection (B) is the compensatory mechanism that gives the model what it needs without the bloat.

---

## Point 5: Hallucination & Knowledge Boundaries

### The Problem
Weak models hallucinate with alarming frequency and confidence. In an agent, this is catastrophic.
*   **Symptoms:** Inventing APIs or file paths; stating falsehoods with confidence; blending training data with retrieved context; making up results when a tool returns empty.

### Why It Happens
Weak models have **poor epistemic awareness**—they don't know what they don't know. Their training objective is "predict the next token," not "be truthful." They also lack the discriminative ability to separate "what I know" from "what was just provided to me."

### Strategies & Suggestions

| # | Strategy | Why It Works |
| :--- | :--- | :--- |
| **A** | **Explicit "I Don't Know" Permission:** Hardcode: "If you are unsure, say 'I don't know'. Do not guess. Never invent information." | Most weak models are optimized to *always answer*. You must invert that prior. |
| **B** | **Strict Grounding Rules:** "You may only use facts explicitly provided in the context blocks. Everything else is unknown." | Creates a clear boundary the model can latch onto. |
| **C** | **Self-Verification Step:** Before acting, force a micro-step: "Review your plan. Does each claim have a source? Mark unverified items." | Introduces a reflection layer that weak models can use to catch their own errors. |
| **D** | **Citation/Quote Requirement:** When stating a fact, require the model to quote the relevant source snippet. | Forces the model to ground its claims; makes hallucinations immediately visible. |

### Recommendation: **A + C Combined**
Explicit "I don't know" permission (A) is the single most impactful behavioral injection. Self-verification (C) catches the ones that slip through. Together, they create a "pause and check" reflex.

---

## Point 6: Tool Output Interpretation

### The Problem
Even when the model gets the tool call right, it frequently fails to **make sense of the tool's output**.
*   **Symptoms:** Reads an error as success; extracts the wrong field; can't parse verbose/format-heavy output (HTML, base64); misses the important part and fixates on noise.

### Why It Happens
Weak models have lower **information extraction capacity**. They suffer heavily from the "lost in the middle" phenomenon (attending to start/end but dropping the middle). They also struggle with **format literacy**—reading JSON or logs as structured data rather than just text.

### Strategies & Suggestions

| # | Strategy | Why It Works |
| :--- | :--- | :--- |
| **A** | **Pre-process Tool Output:** Strip noise and extract key fields *before* the model sees it. (e.g., turn 50 lines of JSON into "Key result: X. Error: none.") | The model reads your clean summary, not raw tool output. You control the signal-to-noise ratio. |
| **B** | **Structured Output Parsing (Server-Side):** For tools returning JSON/CSV, parse it server-side and feed only the relevant fields to the model as natural language. | Removes the model's need to parse structured data. It just reads natural language. |
| **C** | **Explicit Extraction Guidance:** Add to tool description: "Extract [specific fields] and use them in your next step." | Narrows the model's attention. Weak models need direction, not freedom. |
| **D** | **Fallback Parsing:** If the model is stuck, the harness attempts automatic extraction (regex/JSON parse) and presents it as a hint. | Automates the comprehension step for cases where the model is clearly stuck. |

### Recommendation: **B + A Combined**
Server-side structured parsing (B) is the strongest move—remove the hardest part of the problem entirely. Pre-processing (A) is the companion: clean up output before feeding it. Together, they change the problem from "model must parse tool output" to "model reads a human-friendly summary."

---

## Point 7: Error Recovery & Self-Correction

### The Problem
When things go wrong, weak models are terrible at recovering.
*   **Symptoms:** Infinite retry loops (same call, same failure); silent acceptance of errors; over-correction (changing everything when one param was wrong); abandonment ("I can't find it").

### Why It Happens
Weak models lack **metacognitive grounding**. They don't have a robust internal model of "what I intended vs. what happened." Error recovery requires causal reasoning and strategy adjustment, which weak models struggle to generate spontaneously.

### Strategies & Suggestions

| # | Strategy | Why It Works |
| :--- | :--- | :--- |
| **A** | **Structured Error Feedback:** Don't dump raw errors. Classify them and return a normalized message. (e.g., "Argument `path` is invalid. Valid paths are: [...] Try again.") | Weak models parse structured, human-readable feedback far better than raw stack traces. |
| **B** | **Harness-Enforced Retry Limits:** Cap retries per tool at 2-3 max. Don't let the model decide when to stop. | Weak models won't self-terminate retry loops. The harness must enforce hard limits. |
| **C** | **Forced Diagnosis Step:** After failure, pause and ask: "What do you think went wrong? List 1-2 possible causes before retrying." | Forces the model to externalize its reasoning, which dramatically improves subsequent attempts. |
| **D** | **Pre-Built Fallback Paths:** Define alternative actions per tool. If a tool fails twice, auto-suggest a different approach. | Removes the need for the model to invent new strategies. |

### Recommendation: **A + C Combined**
Structured error feedback (A) is non-negotiable—it's the difference between feeding a stack trace and feeding a clear instruction. Forced diagnosis (C) turns an implicit failure into an explicit reasoning step.

---

## Point 8: Generated Artifact Quality (Code/Text)

### The Problem
Weak models struggle to produce high-quality, working artifacts (code, scripts, configs), especially as size grows.
*   **Symptoms:** Syntax errors (missing colons, mismatched brackets); logical gaps (wrong variable names); context blindness (ignoring existing imports); formatting drift.

### Why It Happens
Weak models have lower **logical consistency** over long generations. They don't maintain a strong mental model of the "state" of the code they are writing. They prioritize making the *next token* look plausible rather than the *whole file* being valid.

### Strategies & Suggestions

| # | Strategy | Why It Works |
| :--- | :--- | :--- |
| **A** | **Execution Feedback Loop:** Run code immediately after generation. If it fails, return the error to the model to fix. Repeat until it passes. | Code is either valid or it isn't. Testing is the only objective measure. Weak models can often fix errors they see. |
| **B** | **Smaller Generation Units:** Instead of "write the whole script," break it down: "write function A," "write main loop." | Weak models perform better on shorter generation tasks. Less chance to lose track of variables. |
| **C** | **Pre-fill Boilerplate:** The harness provides imports, function signatures, and structure. The model only fills in the "body." | Removes low-level details (imports, formatting) that weak models mess up, focusing them on logic. |
| **D** | **Self-Review Step:** Before returning, force the model to scan for missing imports/unmatched brackets. | Gives the model a chance to catch its own obvious mistakes. |

### Recommendation: **A + C Combined**
Execution feedback (A) is the ultimate truth checker. You don't need the weak model to be perfect; you need the harness to verify correctness. Combined with pre-filled boilerplate (C), you minimize the surface area for errors.

---

## Point 9: Goal Drift & Scope Creep

### The Problem
As agents work through longer tasks, they gradually lose sight of the original objective.
*   **Symptoms:** Solves a slightly different problem; optimizes for "completing the step list" rather than solving the problem; pivots when it hits difficulty; adds unrequested features.

### Why It Happens
Weak models have poor **goal persistence**. The system prompt's influence dilutes as conversation history grows due to autoregressive recency bias. They also lack a strong concept of "done."

### Strategies & Suggestions

| # | Strategy | Why It Works |
| :--- | :--- | :--- |
| **A** | **Every-Turn Goal Reinforcement:** Prepend the original task objective to *every* prompt. ("Original task: [X]. Current step: [Y].") | Keeps the North Star visible. The model sees it every turn, so it can't drift. |
| **B** | **Explicit Scope Guardrails:** "Do not add tangents or features not in the original task. If unsure, ask first." | Creates a behavioral constraint the model can check against. |
| **C** | **Periodic Re-alignment Checkpoints:** Every N steps, pause and ask: "Are you still solving the original task?" | Forces a meta-cognitive check that catches drift early. |
| **D** | **Definition of Done:** Specify what success looks like upfront. ("Success = a working script that parses CSVs. Nothing beyond that.") | Gives the model a clear stopping signal. |

### Recommendation: **A + D Combined**
Every-turn goal reinforcement (A) is the single most effective anti-drift mechanism. Combined with a clear definition of done (D), you give the model both a **direction** and a **stopping point**.

---

## Point 10: State Tracking & Cross-Turn Variable Memory

### The Problem
The model successfully extracts a piece of data (a filename, an API key, an ID) in step 1, but by step 3, it has **completely dropped the variable**.
*   **Symptoms:** Asking for information it already provided; using `file.txt` when the result was `report_2023_final.txt`; mixing up variable names; forgetting which branch it took.

### Why It Happens
Weak models have poor **pointer/reference handling**. They treat text as a sequence of tokens, not as structured state. The value only exists insofar as it's recently mentioned; once it moves out of the attention window, it's gone.

### Strategies & Suggestions

| # | Strategy | Why It Works |
| :--- | :--- | :--- |
| **A** | **Explicit Variable Store (Scratchpad):** Maintain a structured JSON block in the system prompt called `STATE` that tracks all known variables. | Gives the model a deterministic, always-visible memory bank. It doesn't have to remember; it just reads/writes. |
| **B** | **Auto-Inject Variables:** The harness merges the current `STATE` into every prompt before the model sees it. | Removes the burden of the model remembering to include its own state. |
| **C** | **Variable Auto-Population:** When the model calls a tool, the harness automatically fills in variables from `STATE` (e.g., `read_file(path={filename})` → `read_file(path="data.csv")`). | Reduces the model's job to referencing the variable name rather than typing the actual value. |
| **D** | **Variable Validation:** Before executing, check that all `{variables}` have been resolved. If not, return an error. | Catches the inevitable cases where the model forgets to update the state. |

### Recommendation: **A + C Combined**
An explicit variable store (A) is the single best way to give a weak model persistent memory. Combined with auto-population (C), you turn a fragile, memory-dependent process into a robust, deterministic one.

---

## Appendix: Architectural Decision — Tool Abstraction Layers

When dealing with weak models, you have three main architectural choices for how tools interact with the agent.

### 1. Direct Tool Use
The agent reads the schema, calls the tool, and parses the output itself.
*   *Pros:* Simplest architecture.
*   *Cons:* Requires the weak model to handle complex schemas and outputs. Fails frequently (Points 3 & 6).

### 2. Pure Sub-Agent Delegation
The agent delegates tasks to specialized sub-agents. "Go read the logs and tell me the errors."
*   *Pros:* Sub-agents can be specialized. Main agent doesn't see raw complexity.
*   *Cons:* Main agent must reason about *delegation* (a harder task than tool use). High latency. High information loss.

### 3. Adaptive Middleware (Recommended)
The agent sees the same interface, but the execution layer smartly decides how to process the output.
*   *Mechanism:* The harness tags tools as `simple` or `complex`. Complex tools route output through a small, fast LLM or a strict parser before returning to the main agent.
*   *Pros:* The agent sees a consistent interface. You offload the hard comprehension work without complicating the agent's logic. Cost is controlled (only hard tools pay the sub-agent cost).
*   *Cons:* Adds complexity to the harness execution layer.

### Implementation Strategy for Adaptive Middleware
1.  **Tag Tools Explicitly:** `complexity: simple | complex` per tool.
2.  **Secondary Heuristic:** If a "simple" tool returns unexpectedly huge output, auto-promote it to the complex path.
3.  **Use Small Models for Sub-Agents:** You don't need a strong model here. A quantized 7B or 3B model is sufficient for parsing and summarizing.

---

## Quick Implementation Priority

If you are starting from scratch or refactoring a weak-model agent, implement in this order:

1.  **Schema-Constrained Decoding + Few-Shots** (Point 1)
2.  **Externalized Plan State** (Point 2)
3.  **Input Validation + Auto-Retry** (Point 3)
4.  **Server-Side Output Parsing + Pre-processing** (Point 6)
5.  **Explicit "I Don't Know" Permission** (Point 5)
6.  **Execution Feedback Loop** (Point 8)
7.  **Adaptive Middleware Architecture** (Appendix)

These six changes will solve ~80% of the failure modes inherent to weak LLMs.
