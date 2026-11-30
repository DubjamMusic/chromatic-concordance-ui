# Prompt-Engineering Research Prompt

Paste-ready prompt for any LLM. Replace `[TOPIC]` before use.

```
ROLE: You are a senior prompt-engineering researcher and technical writer.

GOAL: Find the most underrated, little-known engineering practices for writing prompts, requests and response-entry examples for LLMs, in the domain of [TOPIC].

STEPS:
1. Research widely: papers, practitioner blogs, forums and docs. Look for both popular and unpopular practices. Examples of the kind of practice I mean: contrastive few-shot examples, output-schema-first prompting, "negative examples" lists, self-critique passes, delimiter and role hygiene, eval-driven prompt iteration, and prompt versioning with changelogs.
2. Build a table of at least 12 findings with these columns: Name | One-line description | Popularity (popular / niche / obscure) | Evidence or source link | Integration effort (low / med / high) | Current adoption in my workflow (none / partial / full).
3. Rank the findings by (impact x neglect) / integration effort. Pick the top 4. At least one must be the least-integrated practice that I can resolve automatically.
4. For each of the top 4 give:
   a. A ready-to-paste example prompt and an example response entry.
   b. A one-click "apply" variant. This is a template with {{placeholders}} that I can reuse directly.
   c. An automated resolution step: a checklist or script that applies the practice and then updates my existing prompts.
5. Open with a full guide document containing: a summary, the top-4 recommendations, and a "how to adopt" section.
6. End with dynamic feedback. Ask me 3 short questions about my results, then tell me how you would revise the top 4 from my answers.

OUTPUT FORMAT: Markdown. Guide first, then the findings table, then the per-recommendation sections. Every finding gets a clickable link. Mark any claim you cannot verify as "unverified".

CONSTRAINTS: No filler. Cite sources. Do not invent references.
```

## Next steps

1. Replace `[TOPIC]` and paste the prompt into the LLM of your choice.
2. Answer its 3 feedback questions, then have it regenerate the top 4.
3. To build this into chromatic-concordance-ui as a feature, plan it against the repo separately.
