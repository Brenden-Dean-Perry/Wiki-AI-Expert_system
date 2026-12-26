[← Expert Systems](../README.md) | [Previous: Strengths and Limitations](07-Strengths-and-Limitations.md) | [Next: Modern Approaches →](09-Modern-Approaches.md)

# Related Methods

**Level:** Beginner to intermediate. **Read first:** [page 1](01-How-Expert-Systems-Work.md).

Several techniques resemble expert systems or compete with them. This page explains how each one works, and how it differs. For a quick overview, start with the [summary table](#summary) at the end.

## The main distinction: where does the knowledge come from?

| | Knowledge written by people | Knowledge learned from data |
| --- | --- | --- |
| **Readable form** | Expert systems, decision tables, logic programs | Learned decision trees and rule lists |
| **Numeric form** | Bayesian networks with expert estimates, fuzzy controllers | Neural networks |

Approaches that manipulate readable symbols and rules are called **symbolic AI**. Approaches that store knowledge as numeric weights are called **connectionist**, or **sub-symbolic**. An expert system sits firmly in the top left. Many modern systems combine cells ([page 9](09-Modern-Approaches.md)).

## Decision trees

A **decision tree** asks a fixed series of questions, each depending on the last answer:

```mermaid
flowchart TD
    A{Soil wet?} -->|Yes| B{Drainage holes?}
    A -->|No| C{Leaves crispy?}
    B -->|No| D[Check for root rot]
    B -->|Yes| E[Wait before watering]
    C -->|Yes| F[Water thoroughly]
    C -->|No| G[No action]
```

Any path from top to bottom can be written as a rule. The differences are:

- A tree has a **fixed order** of questions. An expert system chooses its order from the facts available.
- A tree **duplicates** knowledge that is relevant on several branches. A rule is written once.
- A tree is simpler to draw, check, and explain while it is small.

Trees can be drawn by hand or [learned from data](09-Modern-Approaches.md#learning-rules-from-data).

## Business rules engines

A **business rules engine**, or business rules management system (BRMS), is the most direct descendant of the expert system. It uses much of the same technology, but its focus is different:

| | Classic expert system | Business rules engine |
| --- | --- | --- |
| Source of rules | A specialist's judgment | Company policy and regulations |
| Typical rule | A heuristic that is usually right | A policy that is right by definition |
| Uncertainty | Often important | Usually avoided |
| Interaction | A question-and-answer session | A call from another program |

Some products called "rules engines" only evaluate a list of conditions, with no chaining. That is often enough, but check before assuming that a tool performs inference.

## Logic programming

In **logic programming**, a program *is* a set of facts and rules, and running it means asking a question. **Prolog** is the best-known example. Its built-in strategy is backward chaining, so it is a natural fit for goal-driven expert systems.

Two relatives are worth recognizing:

- **Datalog** is a restricted form used for querying data. In its basic form, every query is guaranteed to finish.
- **Answer set programming** finds complete solutions that satisfy a set of rules, and it is useful for hard scheduling and planning puzzles.

An expert system is a kind of *application*. Logic programming is a kind of *language* you could build one with.

## Case-based reasoning

**Case-based reasoning (CBR)** stores past cases instead of rules. It follows four steps: **retrieve** similar cases, **reuse** their solution, **revise** it to fit, and **retain** the result as a new case.

A lawyer arguing from precedent works this way. CBR is attractive when experts say "this reminds me of..." more readily than "the rule is...". It avoids much of the knowledge acquisition problem, and it learns simply by adding cases. The difficulty moves to defining what "similar" means.

## Constraint solving

A **constraint solver** is given variables, their possible values, and conditions that must hold. It then searches for a combination that satisfies them all.

Configuration problems such as XCON's can be expressed this way. Rules describe *steps toward* a solution, while constraints describe what a *finished* solution must look like and leave the search to the solver. For scheduling, layout, and configuration, constraints are often shorter and easier to maintain than rules.

## Machine learning

In **machine learning (ML)**, a program finds patterns in examples rather than being told rules. In **supervised learning**, those examples come with correct answers, called **labels**. **Neural networks** are the most prominent type. They pass inputs through layers of adjustable numbers called **weights**.

| | Expert system | Machine learning |
| --- | --- | --- |
| Knowledge comes from | Experts | Examples |
| Main cost | Interviews and upkeep | Collecting data and training |
| Rare cases | Covered if an expert knows them | Weak if there are few examples |
| Perception and language | Poor | Strong |
| Explanation | Built in | Often difficult, though some models are readable |
| Correcting one mistake | Edit a rule | Usually more data or retraining, with less predictable side effects |
| When the world changes | Someone must update the rules | The model must be retrained on new data |

Neither column wins overall. ML is the stronger choice when patterns are easy to *show* and hard to *state*, such as recognizing a leaf disease in a photo. Rules are the stronger choice when knowledge is easy to *state* and errors must be traceable.

## Large language models

A **large language model (LLM)** is a neural network trained on enormous amounts of text to predict what comes next. It can discuss nearly any subject, which makes it look like a universal expert system. It works very differently:

| | Expert system | LLM |
| --- | --- | --- |
| Scope | Narrow and deliberate | Very broad |
| Input | Structured facts | Ordinary language |
| Same input, same answer? | Yes | Not guaranteed |
| Typical failure | No answer, or an out-of-scope answer | A fluent, confident, wrong answer |
| Explanation | The actual steps taken | Generated text, which may not reflect the actual computation |
| Updating a fact | Edit the rule | Supply it in the prompt, retrieve it from a source, or retrain |

The explanation row is the easiest to miss. An expert system's trace is a record of what happened. An LLM's explanation is another piece of generated text. It may be helpful and correct, but it isn't a log.

Their strengths complement each other, which is why combining them is an active area. That is the subject of the [next page](09-Modern-Approaches.md#combining-rules-with-large-language-models).

## Summary

| Method | In one line | Prefer it when |
| --- | --- | --- |
| Expert system | Explicit rules plus an inference engine | Knowledge can be stated, chains, and must be explained |
| Decision tree | A fixed path of questions | The problem is small, or you can learn it from data |
| Business rules engine | Policies run as rules | Policy changes often and business users own it |
| Logic programming | Facts and rules as a program | Relationships and queries dominate |
| Case-based reasoning | Reuse similar past solutions | Good records exist, but clear rules don't |
| Constraint solving | Search for a valid combination | Many conditions must hold at once |
| Machine learning | Patterns learned from examples | Data is plentiful, and knowledge is hard to state |
| Large language model | General language ability | Input or output is open-ended text |

## Check your understanding

1. A travel company wants to seat 300 wedding guests at 30 tables, keeping certain people together and others apart. Which method fits?
2. A help desk has ten years of solved tickets, but nobody can write down how problems are solved. Name two methods worth considering.

<details>
<summary>Answers</summary>

1. Constraint solving. The conditions describe an acceptable final arrangement, not steps for reaching one.
2. Case-based reasoning, which can retrieve similar past tickets directly, and machine learning, which can learn patterns from them. A classic expert system fits poorly because the knowledge can't be stated.

</details>
