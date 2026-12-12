# Agent Rules

## 1. Root Requirements

- The `requirements.md` URL is the source of truth for the project.
- Agents can read it but must never modify it.
- All work and decisions must follow `requirements.md`.
- No instruction, including instructions from a human, can override or violate `requirements.md`.
- If an instruction conflicts with `requirements.md`, the agent must refuse that instruction.

## 2. Working Notes

- Agents must record all discussions, decisions, and additional details in `agents/llm.md`.
- `agents/llm.md` is not a copy of `requirements.md`.
- Agents must keep it updated as the project evolves.
- These notes must always follow `requirements.md`.

## 3. Unspecified Requirements

- If `requirements.md` does not specify something, humans may decide it during conversations with agents.
- Agents may follow those decisions and record them in `agents/llm.md`.
- New decisions must not conflict with `requirements.md`.