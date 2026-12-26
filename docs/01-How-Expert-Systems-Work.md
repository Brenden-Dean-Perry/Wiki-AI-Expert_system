[← Expert Systems](../README.md) | [Next: Knowledge Representation →](02-Knowledge-Representation.md)

# How Expert Systems Work

**Level:** Beginner. **Read first:** the [README](../README.md).

This page introduces the parts of an expert system and follows one consultation through them.

## The components

The diagram has two paths. Along the bottom, an expert's knowledge goes into the knowledge base before anyone uses the system. The rest is what happens when a user brings a case: the engine sits in the middle, combining general rules with the facts of that case.

```mermaid
flowchart LR
    U([User]) <--> UI[User interface]
    UI <--> IE[Inference engine]
    IE <--> WM[(Working memory<br/>facts about this case)]
    KB[(Knowledge base<br/>general rules)] --> IE
    IE --> EX[Explanation facility]
    EX --> UI
    E([Domain expert]) --> KA[Knowledge acquisition]
    KA --> KB
```

| Component | What it holds or does | In the plant example |
| --- | --- | --- |
| **Knowledge base** | General knowledge, true across many cases | "If the soil is wet and the pot has no drainage, the roots are waterlogged" |
| **Working memory** | Facts about the current case, both observed and derived | "The soil is wet" |
| **Inference engine** | Matches knowledge against facts and derives new facts | Notices that R1 applies, and applies it |
| **Explanation facility** | Shows how a conclusion was reached | "Because of R1 and R2..." |
| **User interface** | Asks questions and presents results | "Does the pot have drainage holes?" |
| **Knowledge acquisition** | Tools and activities for adding and correcting knowledge | A rule editor, or interviews with a botanist |

### Knowledge base and working memory are different

These two are easy to confuse because both store "things the system knows".

- The **knowledge base** is long-lived and general. It changes when the expert's understanding changes.
- The **working memory** is short-lived and specific. It starts nearly empty for each case and fills up as the engine reasons.

A court is a helpful comparison. The law is the knowledge base, and the evidence in today's trial is the working memory. The same law applies to tomorrow's trial with completely different evidence.

> **A note on terms.** Usage varies. Lasting general facts, such as "cacti are succulents", also belong in the knowledge base. In logic and Prolog, "knowledge base" often means *all* the facts and rules together. This wiki uses the narrower meaning in the table.

## Why separate knowledge from the engine?

Because the parts are separate:

- **Knowledge can change without changing the program.** Correcting a rule doesn't require rewriting the reasoning code.
- **The engine can be reused.** An engine sold or shared without any knowledge in it is called an **expert system shell**. An early example was EMYCIN ("Empty MYCIN"), made by removing the medical knowledge from the MYCIN system.
- **Knowledge can be inspected.** An expert can review the rules without reading the engine.
- **Explanations come almost free.** The engine applies one explicit piece of knowledge at a time, so it can keep a record.

This is an example of **declarative** design. You state *what* is true and leave the engine to decide *how* to use it. In **procedural** code, you specify the steps yourself. SQL is a familiar declarative language: you describe the rows you want, and the database plans how to find them.

> **Where this ideal breaks down.** Rules are never completely independent of the engine. Real rule bases often contain rules written to control the order of reasoning, and these depend on how the engine picks its next rule. [Page 3](03-Inference-and-Explanation.md#when-several-rules-match-conflict-resolution) explains why.

## The people involved

| Role | Responsibility |
| --- | --- |
| **Domain expert** | Has the specialist knowledge. The **domain** is the subject area, such as plant care |
| **Knowledge engineer** | Draws the knowledge out of the expert and expresses it in a form the system can use |
| **User** | Brings the cases. May be a novice, or another expert who wants a second opinion |
| **Maintainer** | Keeps the knowledge correct after release. Often forgotten in planning, and often the largest long-term cost |

## A consultation from start to finish

Here is the plant system handling one case, using the rules from the README:

```text
System: Is the soil wet?                    User: Yes
System: Does the pot have drainage holes?   User: No
System: Are the leaves yellow?              User: Yes
System: Repot the plant in fresh, dry mix.
```

Working memory grows line by line:

| What happens | Fact added to working memory | Source |
| --- | --- | --- |
| First answer | soil is wet | User |
| Second answer | pot has no drainage | User |
| Third answer | leaves are yellow | User |
| R1 matches and is applied | roots are waterlogged | Derived |
| R2 matches and is applied | root rot is likely | Derived |
| R3 matches and is applied | advise: repot in fresh, dry mix | Derived |

The user never mentioned waterlogged roots. The system worked that out, then used it to reach the advice.

In general, a consultation goes like this:

1. **Start.** Working memory is empty.
2. **Gather facts.** The user reports yellow leaves, or the system asks about them.
3. **Match.** The engine compares the facts with the conditions of the rules.
4. **Select.** If several rules apply, the engine chooses one.
5. **Act.** The chosen rule adds a fact, asks a question, or recommends something.
6. **Repeat** steps 3 to 5 until the goal is reached or no rule can contribute.
7. **Report and explain.** The system gives its conclusion and, if asked, its reasoning.

Steps 3 to 5 are the **recognize–act cycle**, also called match–resolve–act. It is the heartbeat of a rule-based expert system. Some systems gather all the facts first, as here. Others ask questions only when a rule needs the answer. [Page 3](03-Inference-and-Explanation.md) explains both.

## What expert systems are used for

Classic applications tend to fall into a few kinds of task:

| Task | Question it answers | Example |
| --- | --- | --- |
| Diagnosis | What is causing these symptoms? | MYCIN: infectious diseases |
| Interpretation | What does this data mean? | DENDRAL: chemical structure from mass spectrometry |
| Configuration | Which parts work together? | XCON: complete computer orders |
| Monitoring | Is this situation abnormal? | Alarms in industrial equipment |
| Eligibility and compliance | Do the rules allow this? | Benefits, lending, or insurance checks |

[Page 7](07-Strengths-and-Limitations.md) looks at what MYCIN and XCON achieved and where they ran into trouble.

## Key takeaways

- An expert system separates **what is known** from **how to reason with it**.
- The knowledge base is general and lasting. Working memory is specific to one case.
- The engine repeats a match, select, act cycle until it has nothing useful left to do.

## Check your understanding

1. A pharmacy system contains the statement "Patient 4182 is allergic to penicillin." Does this belong in the knowledge base or in working memory?
2. A team wants to reuse its plant engine to diagnose printer faults. What must change, and what can stay?

<details>
<summary>Answers</summary>

1. Working memory. It is a fact about one case. "Do not give penicillin to a patient who is allergic to it" is general, so it belongs in the knowledge base.
2. The knowledge base must be replaced, and the questions shown to the user will change with it. The inference engine and the explanation mechanism can stay, because neither contains any knowledge of plants.

</details>
