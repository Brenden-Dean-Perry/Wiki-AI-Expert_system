[← Expert Systems](../README.md) | [Previous: Knowledge Representation](02-Knowledge-Representation.md) | [Next: Reasoning with Uncertainty →](04-Reasoning-with-Uncertainty.md)

# Inference and Explanation

**Level:** Beginner to advanced. **Read first:** [page 1](01-How-Expert-Systems-Work.md), and [production rules](02-Knowledge-Representation.md#production-rules) on page 2.

The inference engine turns stored knowledge into conclusions. This page covers the two main directions of reasoning, how the engine chooses between rules, how it stays fast, and how it explains itself. If you are new to this, the first four sections and the one on explanation matter most.

The examples use these rules:

```text
R1  IF soil is wet AND pot has no drainage          THEN roots are waterlogged
R2  IF roots are waterlogged AND leaves are yellow  THEN root rot is likely
R3  IF root rot is likely                           THEN advise: repot in fresh, dry mix
R4  IF soil is dry AND leaves are crispy            THEN plant is underwatered
R5  IF plant is underwatered                        THEN advise: water thoroughly
```

## Forward chaining: from facts to conclusions

**Forward chaining** starts with the known facts and applies every rule it can until nothing new appears. It is **data-driven**.

Starting facts: *soil is wet*, *pot has no drainage*, *leaves are yellow*.

| Cycle | Rules whose conditions hold | Rule applied | Fact added |
| --- | --- | --- | --- |
| 1 | R1 | R1 | roots are waterlogged |
| 2 | R1, R2 | R2 | root rot is likely |
| 3 | R1, R2, R3 | R3 | advise: repot in fresh, dry mix |
| 4 | R1, R2, R3 | none left to apply | stop |

To **fire** a rule is to apply it, carrying out its right-hand side.

R1's conditions stay true in every cycle, so why doesn't it keep firing? Because engines normally don't let a rule fire again on the same facts. This is called **refraction**, and without it an engine could repeat R1 forever.

## Backward chaining: from a question to evidence

**Backward chaining** starts with a **goal**, or hypothesis, and looks for facts that would prove it. It is **goal-driven**.

Goal: *is root rot likely?*

```mermaid
flowchart TD
    G["Goal: root rot is likely"] -->|"R2 concludes this"| A["Subgoal: roots are waterlogged"]
    G --> B["Subgoal: leaves are yellow"]
    A -->|"R1 concludes this"| C["soil is wet"]
    A --> D["pot has no drainage"]
    B --> Q3{{"No rule concludes this: ask the user"}}
    C --> Q1{{"Ask the user"}}
    D --> Q2{{"Ask the user"}}
```

1. R2 concludes the goal, so its conditions become **subgoals**.
2. R1 concludes *roots are waterlogged*, so its conditions become subgoals too.
3. No rule concludes *soil is wet*, so the engine asks the user.
4. If the answer is "no", then R1 fails, so R2 fails, and the engine **never asks** about drainage or leaves.

That last step is why backward chaining feels like talking to an expert: every question has a purpose. MYCIN, the medical system on [page 7](07-Strengths-and-Limitations.md#mycin-strong-results-but-not-in-routine-use), was built around backward chaining.

Notice that the rules themselves are the same in both directions. Only the way the engine uses them has changed.

## Which direction should you use?

| | Forward chaining | Backward chaining |
| --- | --- | --- |
| Starts from | Available facts | A goal or hypothesis |
| Natural question | "What follows from this?" | "Is this true?" |
| Suits | Monitoring, configuration, planning | Diagnosis, checking eligibility |
| Best when | Data arrives by itself, and many conclusions matter | Facts are costly to collect, and few conclusions matter |
| Main risk | Deriving many irrelevant facts | Pursuing many goals that lead nowhere |

A detective offers a useful comparison. Collecting every clue and seeing where it leads is forward chaining. Picking a suspect and looking for the evidence that would prove guilt is backward chaining. Real detectives mix the two, and so do many modern engines.

## When several rules match: conflict resolution

The rules that are ready to fire at a given moment form the **conflict set**, often managed as an ordered **agenda**. **Conflict resolution** decides which fires first. Common strategies are:

| Strategy | Prefers | Reasoning behind it |
| --- | --- | --- |
| **Salience** (priority) | The rule with the highest assigned number | The author knows best |
| **Specificity** | The rule with more conditions | A specific case should beat a general one |
| **Recency** | The rule using the newest facts | Follow the current line of thought |
| **Order** | The rule written first | Simple and predictable |

Consider these two:

```text
W1  IF soil is dry
    THEN advise: water now

W2  IF soil is dry AND plant is a cactus AND season is winter
    THEN advise: do not water
```

For a cactus in winter, both match. Specificity picks W2 first.

> **Order is not exclusion.** Choosing W2 first doesn't stop W1. On the next cycle W1 is still waiting, so it fires too, and the user gets contradictory advice. To prevent this, W2 must change something that W1 depends on, or W1 must state its exception (`AND NOT the plant is a cactus in winter`). This is one of the most common errors in rule-based systems.

Use salience sparingly. A few priority levels are fine, but if every rule has a carefully tuned number, you are writing a procedure in disguise, and it will be harder to follow than ordinary code.

## What "not" means

Suppose a rule says `IF NOT pests are present THEN ...` and working memory says nothing about pests. Is the condition true?

- Under the **closed-world assumption**, anything not known to be true is treated as false, so the condition is satisfied. Prolog and most rule engines work this way. The technique is called **negation as failure**.
- Under the **open-world assumption**, a missing fact is simply unknown. Ontology languages such as OWL work this way.

The difference has real consequences. "No allergy recorded" doesn't mean "no allergy". In a high-stakes system, use three explicit states (yes, no, unknown), and ask when the answer is unknown.

**Withdrawing conclusions.** There is a second complication. If a conclusion rested on "no pests" and pests are found later, the conclusion should be withdrawn. Reasoning in which new information can overturn earlier conclusions is **non-monotonic**. A **truth maintenance system** supports it by recording which facts depend on which, so that everything resting on a withdrawn fact can be withdrawn too.

## Staying fast: the Rete algorithm

> **Going deeper.** You can skip this section on a first read. The main point is that engines avoid repeating work by remembering partial results.

The simplest engine rechecks every rule against every fact on each cycle. With 1,000 rules of 3 conditions each and 10,000 facts, that is 30 million basic checks per cycle, before considering combinations. Yet firing one rule typically changes only a few facts, so nearly all of that work repeats the previous cycle.

The **Rete algorithm**, [published by Charles Forgy in 1982](https://www.csl.sri.com/users/mwfong/public_html/Technical/RETE%20Match%20Algorithm%20-%20Forgy%20OCR.pdf), avoids this repetition. "Rete" is Latin for "net". It compiles the rules into a network and uses two ideas:

1. **Remember partial matches.** The network stores which facts satisfy which conditions. When a fact is added, only the affected parts are updated.
2. **Share common conditions.** If 50 rules test whether the soil is wet, the network tests it once.

```mermaid
flowchart TD
    F([New fact]) --> A1["Test: soil is wet"]
    F --> A2["Test: pot has no drainage"]
    F --> A3["Test: leaves are yellow"]
    A1 --> M1[(Alpha memory)]
    A2 --> M2[(Alpha memory)]
    A3 --> M3[(Alpha memory)]
    M1 --> J1{Join}
    M2 --> J1
    J1 --> B1[("Beta memory: wet + no drainage")]
    B1 --> R1[/"Activates a rule needing both"/]
    B1 --> J2{Join}
    M3 --> J2
    J2 --> R2[/"Activates a rule needing all three"/]
```

Follow one fact through the network. Suppose the engine already knows that the soil is wet and the pot has no drainage, so that pair is waiting in the beta memory. Now *leaves are yellow* arrives:

1. It passes the "leaves are yellow" test and is stored below it.
2. The second join combines it with the pair that is already waiting.
3. The rule needing all three conditions becomes ready to fire.

The soil and drainage conditions were never rechecked. That is the saving.

**Alpha memories** hold facts that pass a single test. **Beta memories** hold combinations that satisfy several conditions so far. A cook who chops the onions once for three dishes is using the same principle.

The price is memory. Rete trades space for speed, and a badly ordered rule can create enormous numbers of partial matches. A practical guideline is to **put the most restrictive conditions first**, so that fewer combinations survive. Later algorithms refine the idea. The engine in Drools, for example, uses one called PHREAK, which delays matching work until a rule might actually fire.

## Explanation

Since the engine records which rules it fired, it can answer two classic questions:

| Question | When it is asked | How it is answered |
| --- | --- | --- |
| **How** did you reach that? | After a conclusion | Walk back through the rules that produced it |
| **Why** are you asking? | During questioning | Show the goal and rule currently being pursued |

```text
System: Does the pot have drainage holes?
User:   WHY?
System: I am trying to find out whether root rot is likely.
        Rule R2 needs to know whether the roots are waterlogged,
        and rule R1 can show that if the pot has no drainage.
```

### A trace is not a justification

A rule trace shows *what* the system did. It doesn't show why the rule itself is right. If you ask why wet soil and yellow leaves suggest root rot, a trace can only repeat the rule. The real answer is that roots need oxygen, waterlogged soil has little, and dying roots can't supply the leaves. That causal knowledge isn't in the rules.

William Clancey met this problem when he tried to use MYCIN's rules to teach medical students. The rules could reach good answers, but the reasoning strategy and the medical justification behind them [had been left implicit](https://people.dbmi.columbia.edu/~ehs7001/Buchanan-Shortliffe-1984/Chapter-29.pdf). If explanation matters to your users, store the rationale and source beside each rule ([page 6](06-Designing-an-Expert-System.md#write-rules-that-last)).

## Key takeaways

- Forward chaining asks "what follows?" Backward chaining asks "can I prove this?"
- Conflict resolution sets the order of rules. It doesn't cancel the rules that lose.
- Rete is fast because it remembers partial matches between cycles.
- A trace explains the system's steps, not the truth of its rules.

## Check your understanding

1. A system watches 200 sensors and raises alerts. Which direction of chaining fits, and why?
2. Using R1 to R5, backward chain on *advise: water thoroughly*. If the soil is not dry, how many questions does the engine ask?
3. *(Going deeper)* Why does Rete help less when most facts change on every cycle?

<details>
<summary>Answers</summary>

1. Forward chaining. The data arrives without being asked for, and any of many conclusions could matter.
2. One. The goal leads to R5, then to R4, whose first condition is *soil is dry*. The answer "no" makes R4 fail, so the engine never asks about crispy leaves.
3. Rete saves work by keeping earlier partial matches. If most facts change, most of those stored matches are out of date and must be rebuilt, so the engine pays for the bookkeeping without the benefit.

</details>
