# Expert Systems

A learning guide to **expert systems**: programs that store a specialist's knowledge explicitly and reason with it to solve problems, give advice, and explain their conclusions.

No background in artificial intelligence (AI) is needed. Most code examples use C#, but the text explains each idea, so you can read past the code if you don't program.

The wiki starts simply and gets more technical. Sections marked **Going deeper** are optional on a first read, and unfamiliar words are in the [glossary](docs/10-Glossary-and-Further-Reading.md#glossary).

## What is an expert system?

Imagine phoning a friend who is very good with houseplants. You say, "The leaves are going yellow." They don't answer immediately. They ask, "Is the soil wet? Does the pot have drainage holes?" Then they say, "The roots are probably rotting. Repot it," and if you ask why, they can tell you.

An expert system is a program built to behave like that friend in one narrow area. It has two main parts:

- A **knowledge base**: what the expert knows, written as explicit statements such as "*if* the soil is wet *and* the pot has no drainage, *then* the roots are waterlogged."
- An **inference engine**: a general-purpose program that applies those statements to the case in front of it. **Inference** means deriving new conclusions from things already known.

The defining idea is that these two parts are **separate**. The engine knows nothing about plants. Swap in a different knowledge base and the same engine can help configure computers or check insurance claims.

## What problem does it solve?

Suppose you wrote the plant advice as ordinary code. You don't need to follow every symbol. Just notice how the plant knowledge and the program's structure are mixed together.

**Before: knowledge tangled into the program**

```csharp
if (soilWet && !hasDrainage)
{
    if (leavesYellow) Console.WriteLine("Repot in fresh, dry mix");
    else              Console.WriteLine("Move to a pot with drainage");
}
else if (soilDry && leavesCrispy) Console.WriteLine("Water thoroughly");
// ...hundreds more branches
```

The order of the branches matters, the reasoning is invisible to a plant expert, and the program can't say why it reached an answer. A new piece of knowledge may mean restructuring the branches around it.

**After: knowledge stated on its own**

```text
R1  IF   soil is wet AND pot has no drainage
    THEN roots are waterlogged

R2  IF   roots are waterlogged AND leaves are yellow
    THEN root rot is likely

R3  IF   root rot is likely
    THEN advise: repot in fresh, dry mix
```

Each rule is a separate claim that an expert can read, dispute, and correct. The engine works out which rules apply and in what order, and it can record the ones it used as an explanation.

## Why were they created?

Early AI research in the 1950s and 1960s looked for general problem-solving methods. Those methods worked on puzzles but struggled with real specialist problems.

The [DENDRAL project](https://deepblue.lib.umich.edu/items/dcc77a96-d784-4c85-b1f8-be73c1127fe2), begun at Stanford in 1965, tried something different. It gave a program detailed chemistry knowledge so that it could work out molecular structures from laboratory data. Its success supported what Edward Feigenbaum called the **knowledge-is-power hypothesis**: expert performance comes mainly from specific knowledge, more than from clever general reasoning.

Expert systems followed from that idea. They were also attractive for practical reasons: human experts are scarce, they retire, and they can't be everywhere at once.

## A first example, step by step

Give the three rules above these observations:

```text
soil is wet
pot has no drainage
leaves are yellow
```

The engine then works like this:

1. **R1 matches**, because the soil is wet and the pot has no drainage. The engine records a new fact: *roots are waterlogged*.
2. **R2 now matches.** It couldn't before, because it needed the fact that R1 just produced. New fact: *root rot is likely*.
3. **R3 now matches.** New fact: *advise: repot in fresh, dry mix*. In this small example, advice is stored as just another fact.
4. No rule can add anything else, so the engine stops.

This is called **chaining**: the conclusion of one rule satisfies a condition of the next. Nobody programmed the sequence R1 → R2 → R3. It emerged from the rules and the facts.

Asked *why* it suggests repotting, the system walks back along the chain: "Because root rot is likely (R3), because the roots are waterlogged and the leaves are yellow (R2), because the soil is wet and the pot has no drainage (R1)."

> **A common misunderstanding.** An expert system isn't any program that is good at an expert task. A neural network that recognizes plant diseases from photos may perform very well, but it isn't an expert system in this sense, because its knowledge is spread across numeric weights rather than stated in a form a person can read and edit.

## Pages

**Core ideas**

| Page | What it covers | Level |
| --- | --- | --- |
| [1. How Expert Systems Work](docs/01-How-Expert-Systems-Work.md) | The parts, the people involved, and one consultation from start to finish | Beginner |
| [2. Knowledge Representation](docs/02-Knowledge-Representation.md) | Ways to write knowledge down: rules, frames, networks, and decision tables | Beginner to intermediate |
| [3. Inference and Explanation](docs/03-Inference-and-Explanation.md) | Reasoning forward and backward, rule conflicts, speed, and answering "why?" | Beginner to advanced |
| [4. Reasoning with Uncertainty](docs/04-Reasoning-with-Uncertainty.md) | Handling "probably" and "fairly": certainty factors, probability, and fuzzy logic | Intermediate, some math |

**Putting it into practice**

| Page | What it covers | Level |
| --- | --- | --- |
| [5. Build a Small Expert System](docs/05-Build-a-Small-Expert-System.md) | A complete, working engine in about 60 lines of C# | Intermediate, some programming |
| [6. Designing an Expert System](docs/06-Designing-an-Expert-System.md) | Choosing a problem, interviewing experts, tools and languages, testing, and maintenance | Beginner to intermediate |
| [7. Strengths and Limitations](docs/07-Strengths-and-Limitations.md) | Pros, cons, lessons from two famous systems, and when to use one | Beginner |

**The wider picture**

| Page | What it covers | Level |
| --- | --- | --- |
| [8. Related Methods](docs/08-Related-Methods.md) | How expert systems compare with decision trees, logic programming, machine learning, and others | Beginner to intermediate |
| [9. Modern Approaches](docs/09-Modern-Approaches.md) | Learned rules, and combining rules with neural networks and large language models | Intermediate to advanced |
| [10. Glossary and Further Reading](docs/10-Glossary-and-Further-Reading.md) | Terms in one place, plus sources and projects to try | Reference |

## Where to start

| If you want to... | Read |
| --- | --- |
| Get the basic idea | This page, then [page 1](docs/01-How-Expert-Systems-Work.md) and [page 7](docs/07-Strengths-and-Limitations.md) |
| Learn the subject properly | Pages 1 to 9 in order, skipping **Going deeper** sections the first time |
| Learn by coding | [Page 1](docs/01-How-Expert-Systems-Work.md), [page 3](docs/03-Inference-and-Explanation.md), then [page 5](docs/05-Build-a-Small-Expert-System.md). Page 4 can wait |
| Decide whether to use one at work | [Page 7](docs/07-Strengths-and-Limitations.md), [page 8](docs/08-Related-Methods.md), then [page 6](docs/06-Designing-an-Expert-System.md) |
| See how this relates to today's AI | [Page 9](docs/09-Modern-Approaches.md) |

Pages 1 to 9 end with short questions and hidden answers, so you can check yourself as you go. The plant rules are teaching examples, simplified to show how reasoning works.
