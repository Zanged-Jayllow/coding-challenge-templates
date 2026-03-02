# Agentic Coding Challenges

A collection of self-imposed challenges to build something real with an AI coding agent under various constraints — no shortcuts, no pre-loading the agent.

---

## Challenge Formats

### 🕐 1-Hour Challenge
One hour. One agent. Build from scratch. The pressure of a tight deadline forces real-time thinking and efficient prompting.

### ⏱️ 2–3 Hour Challenge
Same rules as the 1-Hour Challenge with extended time. Allows for more ambitious projects while preserving the same real-time, no-preparation spirit.

### 💬 Single Conversation Challenge
One agent conversation only, with a lax time limit — though sessions lasting more than a few hours are too much. The core constraint is the context window: the challenge is to get the most out of a single conversation before hitting the limit.

### 📝 Single Prompt Challenge
Only one instruction prompt is allowed — or one planning prompt followed by one building prompt if the agent supports a planning mode. All subsequent prompts may only be used for debugging or asking clarifying questions. The challenge is to pack as much intent, structure, and foresight into a single prompt as possible.

---

## What Is Allowed Before Any Challenge

- Brainstorming and exploring ideas — written notes may be referenced during the challenge, but must be high-level keywords or ideas only, not structured steps or implementation details
- Researching similar projects or conducting market research
- Debugging issues from *previous* challenges — limited to **identifying** issues (e.g. "feature X doesn't work as intended") and does not include reasoning through or planning solutions
- Updating README metadata — e.g. project title or description — as long as it has no functional impact on the agent

## What Is Not Allowed Before Any Challenge

- Writing, modifying, or adding any code
- Writing prompts or prompt fragments in advance — all planning and prompt writing happens in real time during the challenge
- Copying and pasting code or implementations from other sources
- Embedding functional hints into README files or any other files that would act as shadow prompts for the agent (e.g. pre-written to-do lists, step-by-step instructions, or architecture notes)

---

## During the Challenge

### Internet & External Tools
- Internet access is allowed for both the developer and the agent
- Directly copying and pasting code or pre-written prompts from external sources is not allowed
- Using an external tool (e.g. ChatGPT, Claude) to refine or optimize a prompt in real time **during the challenge** is permitted, including using the resulting prompt verbatim — this is considered part of the real-time prompting process
- Any use of external tools for prompt optimization must be noted in the post-challenge report

### Scaffolding & Templates
- Starter templates and scaffolding tools (e.g. `create-react-app`, boilerplate generators) are allowed
- Their use should be noted in the post-challenge report so viewers can accurately assess what was built during the challenge

### Agent Configuration
- Prompting strategies and agent configurations from previous challenges may be reused
- The same model **and version** must be used throughout the entire challenge (e.g. Claude Sonnet 4.5 and Claude Sonnet 4.6 are considered different models and cannot be mixed)
- If the platform does not allow the user to fix the model version, this restriction is waived
- Thinking and non-thinking variants of the same model are considered different versions and may not be mixed unless version selection is unavailable

### Parallel Sessions
- Multiple parallel agent sessions are allowed, provided the same model and version rule is followed across all sessions
- Token usage must be reported as the **total across all sessions**
- If the platform does not support aggregating tokens across sessions, report an estimate and note which sessions contributed
- *Single Conversation Challenge only:* parallel sessions are not allowed — the constraint is a single, continuous conversation

### Format-Specific Rules

**Single Conversation Challenge**
- Only one agent conversation thread is permitted — no starting fresh if the context gets cluttered
- Time is flexible, but sessions should not extend beyond a few hours
- Switching to a new conversation at any point ends the challenge

**Single Prompt Challenge**
- The first prompt (or first two prompts if using a planning mode) must contain all meaningful direction — feature scope, architecture preferences, constraints, and any other intent
- Subsequent prompts are limited to: reporting bugs, asking what the agent did, or requesting minor clarifications
- Prompts that introduce new features, restructure the approach, or guide implementation strategy are not permitted after the initial prompt(s)
- What counts as "debugging vs. directing" is a judgment call; err on the side of transparency in the post-challenge report

---

## After The Challenge

Where available, the total number of tokens used during the session is recorded and presented alongside the project. This serves as a transparency measure, giving viewers a sense of the scale and efficiency of each build. For timed challenges, the elapsed time is also recorded.

---

## Spirit of the Rules

The goal is to practice **real-time thinking, planning, and prompting** under pressure. Any preparation that gives the agent a head start — even indirectly — violates the spirit of the challenge, even if it falls outside the explicit rules above.

The guiding question: *"Does this make the hour easier for the agent, or easier for the developer to think?"* The former is off-limits; the latter is fair game.
