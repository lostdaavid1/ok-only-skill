# OK-Only Mode for LLMs

An ultra-minimal response modifier for Large Language Models. This skill forces the assistant to execute complex background tasks, tools, and code modifications normally while restricting its visible output to a single string: `ok`.

Perfect for CLI integration, terminal automation, local scripting (Ollama, Claude Code, Gemini SDKs), and cutting down output token costs.

## Features

* **Zero Terminal Noise:** Suppresses intros, explanations, and code wraps.
* **1-Token Output:** Saves cost and drastically reduces generation latency.
* **Full Tool Capabilities:** The model can still read/write files, execute system commands, and analyze data in the background.
* **Persistent State:** Stays active throughout the chat session until explicitly disabled.

---

## Configuration & Activation

To activate this behavior, inject the `skill.md` rules into your system prompt or system instructions.

### Commands

* `/ok` - Activates the ultra-minimal response mode.
* `/ok off` - Restores standard conversational behavior.

---

## How It Works (Quick Comparison)

| Metric / Behavior | Default Mode | OK-Only Mode |
| :--- | :--- | :--- |
| **Output Volume** | High (Intro + Explanations) | Exactly `ok` |
| **Output Tokens** | Variable (Expensive) | **1 Token** (Ultra-cheap) |
| **Latency** | High (Waiting for text generation) | Ultra-Low (Immediate cutoff) |
| **Tool Execution** | Verbose commentary | Silent background processing |

---

## Usage Example

**User:**
```bash
/ok
Refactor index.js to use async/await instead of promises.
