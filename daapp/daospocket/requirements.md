# daos pocket — Requirements

## 1. Document ownership

This document is human-owned and serves as the authoritative source of project requirements.

The following rules are mandatory:

1. **Human ownership:** Only a human may create, edit, or modify `requirements.md`.
2. **Read-only for AI:** AI agents may read and reference `requirements.md`, but must never modify, overwrite, rename, or delete it.
3. **AI requirements copy:** Before implementing the project, the AI agent must copy all requirements from `requirements.md` into `agents/llm.md` in the project's own repository.
4. **AI-owned implementation document:** The AI agent may create and maintain `agents/llm.md`. It must contain all requirements from `requirements.md`, preserving their original meaning and intent.
5. **No silent omissions:** The AI must not omit, simplify, reinterpret, or silently change any requirement when creating `agents/llm.md`.
6. **Conflict resolution:** If `requirements.md` and `agents/llm.md` differ, `requirements.md` always takes precedence. The AI must update `agents/llm.md` to match the human-owned document.
7. **Implementation handoff:** Both `requirements.md` and `agents/llm.md` must be included when handing the project to another LLM or AI agent for implementation.

### 1.1 Source of truth

`requirements.md` is the single source of truth for project requirements.

`agents/llm.md` is a project-local copy intended to provide implementation context to AI agents. It does not replace or supersede the original document.

An AI agent must never treat permission to maintain `agents/llm.md` as permission to modify `requirements.md`.