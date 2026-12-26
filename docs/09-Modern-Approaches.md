[← Expert Systems](../README.md) | [Previous: Related Methods](08-Related-Methods.md) | [Next: Glossary and Further Reading →](10-Glossary-and-Further-Reading.md)

# Modern Approaches

**Level:** Intermediate to advanced. **Read first:** [page 3](03-Inference-and-Explanation.md) and [page 8](08-Related-Methods.md).

Classic expert systems had well-known weaknesses. Much modern work can be understood as an answer to one of them.

Three terms from [page 8](08-Related-Methods.md) come up throughout:

- **Symbolic** methods work with readable statements and rules, as expert systems do.
- **Neural networks** learn patterns from examples and store them as numbers.
- **Large language models (LLMs)** are neural networks trained on text, which can read and write ordinary language.

| Classic weakness | Modern response |
| --- | --- |
| Writing rules by hand is slow | [Learn rules from data](#learning-rules-from-data), or [draft them with a language model](#pattern-3-the-llm-helps-write-the-rules) |
| Weak handling of uncertainty | [Probabilistic models](#probabilistic-and-logical-models-combined) |
| Knowledge is isolated in one system | [Knowledge graphs and shared ontologies](#knowledge-graphs-and-ontologies) |
| Can't handle images or free text | [Neuro-symbolic systems](#neuro-symbolic-ai) and [LLM hybrids](#combining-rules-with-large-language-models) |
| Hard to maintain | [Better engineering practice](#better-engineering) |

## Learning rules from data

Instead of interviewing an expert, an algorithm can propose rules from past cases. This is **rule induction**, and it goes back a long way: Meta-DENDRAL was learning chemistry rules in the 1970s.

Here, a decision tree learns from eight invented plants:

```python
from sklearn.tree import DecisionTreeClassifier, export_text

# Each row: [soil is wet, pot has drainage, leaves are yellow]
plants = [
    [1, 0, 1], [1, 0, 1], [1, 0, 0], [1, 1, 1],
    [1, 1, 0], [0, 0, 1], [0, 1, 1], [0, 1, 0],
]
has_root_rot = ["yes", "yes", "no", "no", "no", "no", "no", "no"]

tree = DecisionTreeClassifier(random_state=0).fit(plants, has_root_rot)
print(export_text(tree, feature_names=["soil_wet", "has_drainage", "leaves_yellow"]))
```

Output:

```text
|--- has_drainage <= 0.50
|   |--- leaves_yellow <= 0.50
|   |   |--- class: no
|   |--- leaves_yellow >  0.50
|   |   |--- soil_wet <= 0.50
|   |   |   |--- class: no
|   |   |--- soil_wet >  0.50
|   |   |   |--- class: yes
|--- has_drainage >  0.50
|   |--- class: no
```

The `<= 0.50` tests simply separate 0 from 1. Follow the path to `yes`, and you get a rule:

```text
IF   pot has no drainage AND leaves are yellow AND soil is wet
THEN plant has root rot
```

The algorithm has found the combined effect of R1 and R2 from [page 3](03-Inference-and-Explanation.md) without being told either.

Notice what it did **not** find. The idea of *waterlogged roots* is missing. The tree learned a shortcut from observations to answer, with no intermediate concept and no reason. An expert would also question whether eight plants are enough.

Cynthia Rudin has [argued](https://arxiv.org/abs/1811.10154) that for high-stakes decisions we should build models that are readable from the start, rather than train an opaque one and try to explain it later. Algorithms such as **CORELS** search for the best short list of if–then rules for a dataset. The result looks like a small expert system, but it was learned.

A sound workflow combines both sources: algorithms propose rules, and experts accept, edit, or reject them.

## Probabilistic and logical models combined

> **Going deeper.** You can skip this section on a first read. The main point is that rules and probability can be joined on a sound footing.

[Page 4](04-Reasoning-with-Uncertainty.md) showed that rules handle uncertainty awkwardly, while Bayesian networks handle it well but describe a fixed set of variables. **Probabilistic logic programming** and **statistical relational learning** join the two: you write general rules, as in logic, and attach probabilities with a consistent meaning.

For example, **ProbLog** extends Prolog so that facts and rules can hold with a stated probability. **Markov logic networks** attach a weight to each logical formula, so that breaking a rule makes a situation less likely instead of impossible.

These achieve what certainty factors aimed for, on firmer foundations. The cost is computation, since exact answers can be very expensive on large problems.

## Knowledge graphs and ontologies

A **knowledge graph** stores facts as linked statements of the form *subject – relationship – object*, such as *Fern – is a – Houseplant*. It is the modern, large-scale form of the [semantic network](02-Knowledge-Representation.md#semantic-networks-and-ontologies).

Compared with a classic knowledge base:

- **It can be shared.** Common identifiers let separate organizations link their data.
- **It is mostly facts.** Rules or an ontology can be added on top, so that a **reasoner** derives new facts and detects contradictions.
- **It scales** to very large numbers of facts, partly because the reasoning is kept simpler.

A graph can also supply checked facts to a rule engine or to a language model.

## Neuro-symbolic AI

**Neuro-symbolic AI** combines neural networks, which are good at perception and intuition, with symbolic reasoning, which is good at precise, checkable steps.

A simple form is a pipeline: a neural network looks at a photo and reports "yellow leaves, 92%", and rules take over from there.

[**AlphaGeometry**](https://www.nature.com/articles/s41586-023-06747-5), published in 2024, uses a closer partnership to solve olympiad geometry problems:

```mermaid
flowchart LR
    P([Problem]) --> S[Symbolic engine:<br/>derive everything it can]
    S --> Q{Solved?}
    Q -->|Yes| R([Readable proof])
    Q -->|No| N[Language model: suggest<br/>a new point or line]
    N --> S
```

The symbolic engine is recognizably a forward chainer: it applies geometry rules, along with some algebra, until nothing new follows. When it gets stuck, the neural model suggests a new construction to add to the diagram. It solved 25 of 30 test problems, while the previous best method solved 10.

The division of labor is what matters. The neural part makes **suggestions**, which may be wrong. The symbolic part makes **deductions**, which can be checked. A bad suggestion wastes time but can't produce a false proof.

## Combining rules with large language models

LLMs read and write ordinary language well, but they may state falsehoods confidently. Rules are reliable but can't read an email. There are four common ways to combine them.

In practice, the connection is often made through **tool calling** (also called function calling): the LLM can request that a separate program, such as a rule engine, be run, and it receives the result.

### Pattern 1: the LLM is the interface

The LLM turns free text into structured facts. The rule engine decides. The LLM may then put the result into friendly words.

```mermaid
flowchart LR
    U(["My fern is going yellow and<br/>the soil is always soggy"]) --> L1[LLM extracts facts]
    L1 --> C[Check facts and<br/>confirm with the user]
    C --> E[Rule engine decides]
    E --> L2[LLM words the answer]
    L2 --> O([Reply])
    E --> T[(Trace of rules used)]
```

The extracted facts might look like this:

```json
{
  "leaves are yellow": true,
  "soil is wet": true,
  "pot has no drainage": null
}
```

The `null` is important. The customer never mentioned drainage, so the system should **ask** rather than let the model guess.

This pattern addresses the classic input problem while leaving the decision explainable. The new weak point is extraction: a perfect rule applied to a misread fact still gives a wrong answer. Restrict the model to a fixed list of facts, and confirm the important ones.

### Pattern 2: the LLM translates, and a solver reasons

Here the LLM writes the *problem itself* in a formal language, and a symbolic solver works out the answer.

In [Logic-LM](https://arxiv.org/abs/2305.12295) (2023), the solver's error messages were sent back to the model so that it could repair its translation. Across five logical reasoning datasets, the authors reported an average improvement of 39.2% over the language model alone with standard prompting, and 18.4% over step-by-step ("chain-of-thought") prompting. Those figures reflect the models of that time, and the gap may differ with newer ones.

The reasoning step is dependable **if the translation is right**. A solver will faithfully solve the wrong problem.

### Pattern 3: the LLM helps write the rules

This targets the knowledge acquisition bottleneck. An LLM drafts rules from manuals or from its own training, and experts review them. [Recent work](https://arxiv.org/abs/2507.13550) has explored generating Prolog knowledge bases this way, with a narrow domain, structured prompts, and human validation.

The approach is promising because reviewing a draft is often faster than starting from nothing. It also carries a specific risk: drafted rules read well even when they are wrong, so reviewers may relax. Require a **source** for each rule, and test drafts against real cases, as with any other rule.

### Pattern 4: rules act as guardrails

The LLM does the main work, and rules check its output or limit its actions before they take effect:

```text
IF   the assistant proposes a refund
AND  the amount is above the approval limit
THEN require human approval
```

This is common in **AI agents**, which are LLM-based programs that can take actions such as sending messages or updating records. The hard limits live outside the model, so persuasive wording can't argue them away. This only works if the rule checks the *real* amount in the refund request, not the amount the model says it is.

### Choosing a pattern

| Your situation | Pattern |
| --- | --- |
| Clear rules, messy input | 1. LLM as interface |
| Logic puzzles, planning, or formal checks described in words | 2. LLM as translator |
| Many documents, no rule base yet | 3. LLM as drafting assistant |
| Open-ended tasks with a few firm limits | 4. Rules as guardrails |

One principle runs through all four: **decide which component has the final say, and make it the one you can check.**

Retrieval-augmented generation (RAG) is related, but it isn't a form of rule-based reasoning. **RAG** finds relevant documents and adds them to the LLM's prompt. That improves the facts available to the model, but the model still does the reasoning.

## Better engineering

Some of the most useful improvements aren't about AI. They bring ordinary software practice to rules:

- **Rules as versioned files**, with reviews and automated tests.
- **Decision tables with automatic checks** for gaps and overlaps, as supported by tools for the DMN standard.
- **Small decision services.** Several focused rule sets replace one huge rule base.
- **Monitoring**, to spot rules that never fire or are often overridden.
- **Policy as code**, which applies the same idea to security and infrastructure rules.

For many organizations, these matter more than a change of algorithm.

## Open problems

- **Translation.** Turning language into formal facts reliably is still the weak link in many hybrids.
- **Knowing the limits.** Rule systems and LLMs can both be confidently wrong outside their competence.
- **Scale against rigor.** Richer reasoning costs more computation.
- **Evaluation.** Hybrid systems need testing at each stage as well as end to end, because one component can hide another's errors.

## Key takeaways

- Modern methods often keep the inference engine and change where the knowledge or the input comes from.
- Hybrids work best when a flexible component proposes and a checkable component decides.
- LLMs ease the input and drafting problems. They don't remove the need for expert validation.

## Check your understanding

1. In pattern 1, the LLM reports "pot has no drainage: true", although the customer never mentioned it. Which safeguards would catch this?
2. Why can AlphaGeometry tolerate a language model that is often wrong, when a medical chatbot can't?

<details>
<summary>Answers</summary>

1. Allowing `null` for facts that weren't mentioned makes the error less likely. Confirming important facts with the user would catch it. You could also require the model to quote the words that support each fact, so that an unsupported one stands out.
2. In AlphaGeometry, every suggestion goes through a symbolic engine that only accepts valid deductions, so a bad suggestion can't become a false proof. A chatbot's answer goes straight to the user with no equivalent check.

</details>
