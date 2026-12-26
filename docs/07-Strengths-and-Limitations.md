[← Expert Systems](../README.md) | [Previous: Designing an Expert System](06-Designing-an-Expert-System.md) | [Next: Related Methods →](08-Related-Methods.md)

# Strengths and Limitations

**Level:** Beginner. **Read first:** [page 1](01-How-Expert-Systems-Work.md).

Expert systems are very good at a particular kind of problem and poor at many others. Most of their pros and cons have the same source: **the knowledge is explicit, and people wrote it**.

## Strengths

| Strength | Why it follows from the design |
| --- | --- |
| **Explainable** | Each step applies a readable rule, so the full chain can be shown |
| **Consistent** | The same facts and rules give the same answer, regardless of the hour or workload |
| **Works without training data** | It needs no large set of past examples (**training data**) to learn from, so it can cover rare cases that an expert knows about |
| **Directly correctable** | If one rule is wrong, you can find it and change it |
| **Auditable** | Rules can be reviewed before use and traced afterwards |
| **Preserves expertise** | Knowledge survives when an expert retires, and it reaches places the expert can't |
| **Cheap to run** | Applying rules needs little computing power, and can often be done offline |

## Limitations

| Limitation | What it looks like in practice |
| --- | --- |
| **Knowledge acquisition bottleneck** | Months of interviews, and experts who can't say how they know |
| **Brittleness** | Good performance inside the domain, and sudden nonsense just outside it |
| **Maintenance burden** | Each new rule can interact with those already there |
| **No learning by default** | The same mistake is repeated until someone edits a rule |
| **No common sense** | It won't notice that the "plant" being described is plastic |
| **Poor with raw perception** | Images, sound, and free text don't reduce easily to hand-written rules |
| **Inherited bias** | The experts' blind spots are encoded, then applied consistently |

### Brittleness, in more detail

People's ability tends to fade gradually at the edge of their knowledge, and they notice: "I'm not sure, this is unusual." A basic expert system has no sense of its own edge. Given a question about a sick *tree*, our plant system would confidently recommend repotting it.

This is **brittleness**: failure that is abrupt rather than gradual. A partial remedy is to write rules that check whether a case is in scope before trying to solve it.

### Why maintenance gets harder

Rules look independent on the page, but they interact through the facts they share. With $n$ rules there are $n(n-1)/2$ pairs that might interact:

| Rules | Possible pairs |
| --- | --- |
| 10 | 45 |
| 100 | 4,950 |
| 1,000 | 499,500 |

Most pairs never affect each other. The difficulty is knowing which ones do. Dividing rules into modules, with few facts shared between them, keeps this manageable.

### Consistent doesn't mean correct

An expert system applies a bad rule just as reliably as a good one. Likewise, a clear explanation shows how the answer was reached, not that it is right. Readable reasoning helps people *find* errors, but only if someone looks.

## Two systems worth knowing

### MYCIN: strong results, but not in routine use

MYCIN was built at Stanford in the 1970s. It used several hundred rules and [backward chaining](03-Inference-and-Explanation.md#backward-chaining-from-a-question-to-evidence) to identify likely bacterial infections and recommend antibiotics.

In [a blinded evaluation published in 1979](https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-31.pdf), eight outside specialists judged treatment recommendations for ten meningitis cases. Some came from MYCIN and others from doctors, and the evaluators couldn't tell which was which. They rated 65% of MYCIN's recommendations acceptable. The five Stanford faculty members scored between 42.5% and 62.5%.

> **Reading the 65% correctly.** This number is often quoted as if MYCIN were "right 65% of the time". It measures how often evaluators found its recommendations *acceptable*, and even the faculty members didn't score higher. It shows how much experts disagreed with one another as well as how well MYCIN did.

Despite this, MYCIN was never used in routine care. Commonly cited reasons include the time a session took, its isolation from hospital records, and unanswered questions about legal responsibility.

**Lesson:** accuracy isn't enough. A system must fit into people's work, and someone must be accountable for its advice.

### XCON: commercial success, and the cost of upkeep

XCON (originally R1) checked and completed customer orders for computers made by Digital Equipment Corporation (DEC). It used [forward chaining](03-Inference-and-Explanation.md#forward-chaining-from-facts-to-conclusions) and went into use in 1980. By the late 1980s it was [reported to save DEC tens of millions of dollars a year](https://en.wikipedia.org/wiki/Xcon). Published figures differ, so treat any exact number with care.

It also grew. After seven years it had [6,200 rules, about half of which changed every year](https://aaai.org/?p=41885), because DEC's products kept changing. It became steadily harder to modify, and DEC created a new rule language with more structure in order to rebuild it.

**Lesson:** maintenance is part of the design. A system that succeeds will grow, so plan its structure early.

## Boom, decline, and quiet survival

- **1960s–1970s: research.** DENDRAL and MYCIN showed that specialist knowledge could give strong performance.
- **1980s: boom.** Companies invested heavily in expert systems, tools, and even special-purpose computers.
- **Late 1980s–1990s: decline.** Costs, brittleness, and inflated expectations led to disappointment, and funding fell. This was part of a wider **AI winter**.
- **Since then: absorbed.** The methods continued under other names, such as *business rules engines*, *decision management*, and *clinical decision support*. Many current systems use these ideas without being called AI.

The lasting lesson is about expectations. The method worked for narrow, stable, explainable problems. It disappointed when it was sold as general intelligence.

## Should you use one?

Two terms in this chart are explained fully on [page 8](08-Related-Methods.md#machine-learning). **Machine learning** finds patterns in examples instead of following rules that people wrote. **Labeled examples** are past cases that come with the right answer, such as leaf photos marked "healthy" or "diseased".

```mermaid
flowchart TD
    A{Can experts state<br/>the knowledge clearly?} -->|No| B{Do you have plenty of<br/>labeled examples?}
    B -->|Yes| C[Machine learning]
    B -->|No| D[Gather knowledge or<br/>data first]
    A -->|Yes| E{Do rules chain, or<br/>change often?}
    E -->|No| F[Decision table or<br/>plain code]
    E -->|Yes| G{Is the input free text,<br/>images, or sound?}
    G -->|No| H[Expert system or<br/>rule engine]
    G -->|Yes| I[Hybrid: a learned model reads<br/>the input, rules decide]
```

| Good fit | Poor fit |
| --- | --- |
| Checking eligibility against published policy | Recognizing faces |
| Diagnosing faults in a known machine | Predicting which film someone will like |
| Configuring products with many compatibility rules | Open-ended conversation |
| Decisions that must be explained to a regulator or customer | Fields where experts disagree or knowledge changes daily |

[Page 8](08-Related-Methods.md) describes the alternatives, and [page 9](09-Modern-Approaches.md) describes hybrids.

## Key takeaways

- Explicit, human-written knowledge gives explanations and control. It also costs effort and limits coverage.
- Brittleness and maintenance, rather than speed, are the main practical problems.
- MYCIN shows that good advice can go unused. XCON shows that success brings upkeep.

## Check your understanding

1. A bank must tell every rejected loan applicant exactly why. Which strength matters most, and which limitation should worry the bank?
2. Why might adding a *correct* rule make a system perform worse?

<details>
<summary>Answers</summary>

1. Explainability matters most. The main worry is inherited bias: a clear explanation can describe an unfair rule perfectly well, so the rules themselves need review.
2. It can interact with existing rules. For example, it may fire earlier than a more suitable rule, or add a fact that triggers another rule in cases nobody considered. This is why regression tests matter.

</details>
