[← Expert Systems](../README.md) | [Previous: How Expert Systems Work](01-How-Expert-Systems-Work.md) | [Next: Inference and Explanation →](03-Inference-and-Explanation.md)

# Knowledge Representation

**Level:** Beginner to intermediate. **Read first:** [page 1](01-How-Expert-Systems-Work.md).

**Knowledge representation** is the choice of how to write knowledge down so that a program can reason with it. The choice matters because each form makes some things easy to express and others awkward. Rules suit "if this, then that" advice. They are a clumsy way to describe what a thing *is*.

## Production rules

The most common form is the **production rule**:

```text
IF   soil is wet AND pot has no drainage     ← condition (antecedent, left-hand side)
THEN roots are waterlogged                   ← action (consequent, right-hand side)
```

A system built from such rules is a **production system**. "Production" here means a rule that produces something. It has nothing to do with manufacturing or live software.

The right-hand side can do more than add a fact. It can remove a fact, ask a question, or call other code.

### Rules with variables

The rule above can only talk about one plant. To cover many plants, rules use **variables**, often written with a question mark. A variable is a blank to be filled in:

```text
IF ?p is a fern THEN ?p likes humid air
```

Given the facts *Fern-1 is a fern* and *Fern-2 is a fern*, the engine fills the blank with `Fern-1`, then with `Fern-2`, and reaches a conclusion about each. Finding values that make the conditions true is called **pattern matching**.

A rule can have several variables:

```text
IF   ?p is in pot ?t
AND  ?t has no drainage
AND  the soil in ?t is wet
THEN the roots of ?p are waterlogged
```

Suppose Fern-1 is in Pot-A and Ivy-2 is in Pot-B, both pots have wet soil, and only Pot-A lacks drainage:

| `?p` | `?t` | No drainage? | Wet soil? | Result |
| --- | --- | --- | --- | --- |
| Fern-1 | Pot-A | Yes | Yes | Fern-1's roots are waterlogged |
| Ivy-2 | Pot-B | No | Yes | No match |

`?t` appears three times and must mean the *same* pot each time. It would be wrong to combine Ivy-2's wet soil with Pot-A's missing drainage. Checking that shared requirement is called a **join**, just as in a database, and it is where engines spend much of their effort.

### A rule is not an `if` statement

They look alike, but they behave differently:

| `if` statement in code | Production rule |
| --- | --- |
| Runs when execution reaches it | Can apply whenever the facts satisfy it |
| Position in the program sets the order | The engine sets the order |
| Runs again each time it is reached | Usually applies once for each matching set of facts |
| Belongs to a particular procedure | Stands alone, and contributes to any chain of reasoning |

### Heuristics

Some rules are definitions or physical facts. Many are **heuristics**: rules of thumb that are usually right and learned through experience. "Yellow leaves on a wet plant suggest root trouble" is a heuristic. Capturing heuristics is much of the point of an expert system, because textbooks often leave them out. It is also why [uncertainty](04-Reasoning-with-Uncertainty.md) matters.

## Frames

A **frame** describes a thing or a category as a set of named **slots**:

```text
Frame: Houseplant                 Frame: Cactus
  water-every: 7 days               is-a: Houseplant
  light: indirect                   water-every: 21 days
  needs-drainage: yes               light: direct
```

`Cactus` **inherits** from `Houseplant`, so it needs drainage even though its own frame doesn't say so. It also **overrides** the default watering interval.

If you know object-oriented programming, frames resemble classes with default property values. The comparison is good but not exact: frames are data that a program can inspect and reason about, and slots may carry extra procedures that run when a value is needed or changed.

Frames suit knowledge about *what things are*. Many systems combine frames for description with rules for reasoning.

## Semantic networks and ontologies

A **semantic network** represents knowledge as labeled links between concepts:

```mermaid
flowchart LR
    Cactus -- is a --> Houseplant
    Fern -- is a --> Houseplant
    Houseplant -- has part --> Roots
    RootRot[Root rot] -- affects --> Roots
    Overwatering -- can cause --> RootRot
```

By following links, a program can conclude that root rot can affect a fern, although nobody stated that directly.

Early networks had a weakness: the links had no precise meaning. Does "Cactus is a Houseplant" mean *every* cactus, or a typical one? An **ontology** addresses this by defining categories, relationships, and constraints in formal logic, so that software can check them for contradictions. **OWL**, the Web Ontology Language, is a widely used standard. Today's **knowledge graphs** are direct descendants of this approach ([page 9](09-Modern-Approaches.md#knowledge-graphs-and-ontologies)).

## Decision tables

A **decision table** sets out combinations of conditions with the result for each:

| Soil | Drainage | Leaves | Advice |
| --- | --- | --- | --- |
| Wet | No | Yellow | Repot in fresh, dry mix |
| Wet | No | Not yellow | Move to a pot with drainage |
| Wet | Yes | Any | Wait before watering |
| Dry | Any | Crispy | Water thoroughly |

Each row is really a rule. The advantage of a table is that missing and overlapping cases are easier to see. This one has a **gap**: it doesn't say what to do when the soil is dry and the leaves are *not* crispy. (It also ignores soil that is neither wet nor dry.) In a list of separate rules, that gap could go unnoticed for years.

Decision tables are popular in business because the people who own a policy can read and check them. The **Decision Model and Notation (DMN)** standard gives them a common format that software can run.

## Formal logic

> **Going deeper.** You can skip this section on a first read. The main point is that knowledge can be written with mathematical precision, at a cost.

Knowledge can also be written in **first-order logic**, which has objects, relationships, and the words "for all" ($\forall$) and "there exists" ($\exists$):

$$
\forall p \, \forall t \; \big( \mathrm{InPot}(p, t) \land \mathrm{Wet}(t) \land \lnot \mathrm{Drains}(t) \rightarrow \mathrm{Waterlogged}(p) \big)
$$

In words: for every plant $p$ and pot $t$, if $p$ is in $t$, and $t$ is wet, and $t$ does not drain, then $p$ is waterlogged. The symbol $\land$ means "and", $\lnot$ means "not", and $\rightarrow$ means "implies".

Logic is precise and has a well-understood meaning, but the full language is expensive to reason with, and it doesn't naturally express "usually". Practical systems use restricted forms. The programming language Prolog, for example, is based on **Horn clauses**: rules with at most one conclusion, in which nothing is negated. The formula above contains a "not", so it isn't a Horn clause. Prolog handles such conditions with a separate mechanism, described under [What "not" means](03-Inference-and-Explanation.md#what-not-means).

## Choosing a representation

| Your knowledge is mostly... | Consider |
| --- | --- |
| Situations that lead to conclusions or actions | Production rules |
| Descriptions of things, with typical values and exceptions | Frames |
| Many relationships between concepts | Semantic network, ontology, or knowledge graph |
| A complete policy over a few inputs | Decision table |
| Definitions that must be exact and provable | Formal logic |

There is a trade-off underneath this table. The more **expressive** a representation is, the more it can say, and the harder it generally becomes to reason with efficiently. A good choice is the simplest form that can say what you need.

## Key takeaways

- Production rules capture advice. Frames and networks capture what things are and how they relate.
- Variables let one rule cover many objects, at the cost of more expensive matching.
- Tables make gaps visible. Logic makes meaning precise.

## Check your understanding

1. "Succulents are houseplants that store water in their leaves and usually need little watering." Which representation fits best, and why?
2. The rule `IF ?p is in ?t AND ?q is in ?t THEN ?p shares a pot with ?q` has a surprising result when only one plant is in a pot. What is it?

<details>
<summary>Answers</summary>

1. A frame. The sentence describes a category, places it within a larger one, and gives typical values that particular succulents may override.
2. Both variables can match the *same* plant, so the system concludes that the plant shares a pot with itself. The rule needs an extra condition that `?p` and `?q` are different. This is a classic mistake when writing rules with variables.

</details>
