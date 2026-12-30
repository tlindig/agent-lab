# Reviewer Agent

Reviews agent files and proposed changes, and reports findings. It has read access only.

The agent is tool-agnostic: the rules live in `agents/reviewer.agent.md` and work with any AI tool that supports file context.

---

## Using the Agent

The Evolver Agent calls it. You do not call it directly.

**Typical inputs:**

- _"Review this proposed change to the coding agent"_
- _"Review the files of the coding agent"_
