# Hallucinations and Reliability

Hallucinations are often seen as random model failures.

In production systems, they are rarely random.

They usually appear when:
- Inputs lack sufficient context
- Prompts are ambiguous
- Output expectations are unclear

The model is not “making things up” maliciously.
It is attempting to be helpful with incomplete instructions.

Reliability improved significantly when:
- Prompts explicitly stated what not to assume
- Outputs were constrained to known categories
- Results were validated before downstream use

The key takeaway:

👉 Hallucinations are best addressed through system design, not model upgrades.