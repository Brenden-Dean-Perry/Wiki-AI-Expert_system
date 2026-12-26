[← Expert Systems](../README.md) | [Previous: Inference and Explanation](03-Inference-and-Explanation.md) | [Next: Build a Small Expert System →](05-Build-a-Small-Expert-System.md)

# Reasoning with Uncertainty

**Level:** Intermediate, with some math. **Read first:** [page 3](03-Inference-and-Explanation.md).

Experts rarely say "always". They say "that usually means" or "I'd be surprised if". This page covers the main ways to handle that in an expert system.

The formulas here need only multiplication, addition, and division, and each has a worked example. If you'd rather come back to this page later, read the first section and the key takeaways, then carry on. Page 5 doesn't depend on it.

## Three different kinds of "not sure"

| Kind | Example | Suitable tool |
| --- | --- | --- |
| **Uncertainty**: it is true or false, but we don't know which | "The plant may have root rot" | Probability, certainty factors |
| **Vagueness**: the word itself has no sharp boundary | "The soil is fairly wet" | Fuzzy logic |
| **Ignorance**: we have little or no evidence | "Nobody has checked the roots" | Dempster–Shafer theory, or simply asking |

Mixing these up leads to the wrong tool. "70% likely to be wet" and "70% wet" are different statements.

## Certainty factors

MYCIN's designers wanted experts to attach a simple strength to each rule. A **certainty factor (CF)** is a number from −1 to +1. Positive values mean that the evidence supports the conclusion, negative values mean that it counts against it, and 0 means that it says nothing either way. The further from 0, the stronger the evidence.

```text
R2   IF roots are waterlogged AND leaves are yellow  THEN plant has root rot   (CF 0.8)
R2b  IF soil smells sour                             THEN plant has root rot   (CF 0.5)
```

The conclusion no longer says "likely". The number now does that job.

**Step 1: apply one rule.** Multiply the rule's CF by the certainty of its weakest condition. For conditions joined by AND, that is the minimum:

$$
CF_{\text{conclusion}} = CF_{\text{rule}} \times \min(CF_{\text{conditions}})
$$

If we are 0.9 sure that the roots are waterlogged and 0.75 sure that the leaves are yellow, R2 gives $0.8 \times 0.75 = 0.6$.

**Step 2: combine rules that support the same conclusion.** For two positive values $a$ and $b$:

$$
CF_{\text{combined}} = a + b(1 - a)
$$

If the soil certainly smells sour, R2b gives 0.5. Together: $0.6 + 0.5 \times (1 - 0.6) = 0.8$.

In words, the second piece of evidence closes part of the *remaining gap* to certainty. Two supporting rules make the conclusion stronger than either alone, but the total never goes above 1. Evidence *against* the conclusion has a negative CF and pulls the total down, using slightly different formulas.

### A certainty factor is not a probability

> **Going deeper.** You can skip this section on a first read. The main point is that a CF of 0.8 does *not* mean an 80% chance.

A certainty factor expresses a *change* in belief caused by evidence, not the final chance that something is true. David Heckerman [showed](https://arxiv.org/abs/1304.3419) that the original definition was inconsistent with the functions MYCIN used to combine the numbers, and that a consistent reading requires [strong independence assumptions](https://www.microsoft.com/en-us/research/uploads/prod/2016/11/The-Certainty-Factor-Model.pdf) that are often inaccurate in practice.

Independence is easy to violate. If "soil smells sour" and "soil is soggy" both come from the same overwatering, counting them as separate evidence counts one cause twice.

## Bayesian probability

Probability theory gives a consistent way to update a belief when evidence arrives. It is easiest to see by counting.

**Counting first.** Using invented numbers, imagine 100 plants brought to a clinic. 10 of them have root rot. Yellow leaves appear on 80% of the plants with root rot, and on 20% of the plants without it.

| | Yellow leaves | Not yellow | Total |
| --- | --- | --- | --- |
| Root rot | 8 | 2 | 10 |
| No root rot | 18 | 72 | 90 |
| **Total** | **26** | **74** | **100** |

Your plant has yellow leaves, so it is one of the 26. Only 8 of those have root rot, so the chance is 8 out of 26, or about 31%.

That surprises many people. Yellow leaves are strongly linked to root rot, but root rot is uncommon to begin with, so most yellow plants have something else. Overlooking this is the **base-rate fallacy**. A certainty factor model has no explicit place for how common a problem is, so it can hide the mistake.

**The same thing as a formula.** **Bayes' theorem** does this calculation for any numbers:

$$
P(H \mid E) = \frac{P(E \mid H)\,P(H)}{P(E \mid H)\,P(H) + P(E \mid \lnot H)\,P(\lnot H)}
$$

Read $P$ as "the probability of", $\mid$ as "given", and $\lnot$ as "not".

| Symbol | Meaning | Value here |
| --- | --- | --- |
| $H$ | The hypothesis: the plant has root rot | |
| $E$ | The evidence: the leaves are yellow | |
| $P(H)$ | The **prior**: how common root rot is before looking at this plant | 0.1 |
| $P(E \mid H)$ | How often leaves are yellow when there is root rot | 0.8 |
| $P(E \mid \lnot H)$ | How often leaves are yellow when there isn't | 0.2 |
| $P(H \mid E)$ | The **posterior**: the updated belief | To be calculated |

$$
P(H \mid E) = \frac{0.8 \times 0.1}{0.8 \times 0.1 + 0.2 \times 0.9} = \frac{0.08}{0.26} \approx 0.31
$$

The top is the yellow plants with root rot (8 of 100). The bottom is all the yellow plants (26 of 100).

### Bayesian networks

> **Going deeper.** You can skip this section on a first read. The main point is that several causes can be handled together, not one at a time.

Real problems have many variables that influence each other. A **Bayesian network** draws those influences as a graph and stores a small probability table for each variable:

```mermaid
flowchart TD
    O[Overwatering] --> W[Waterlogged roots]
    D[Poor drainage] --> W
    W --> R[Root rot]
    R --> Y[Yellow leaves]
    N[Low nitrogen] --> Y
```

The arrows show which variables depend *directly* on which. That structure means far fewer numbers are needed than listing every combination.

Bayesian networks can also **explain away** evidence. If the leaves are yellow and you then learn that nitrogen is low, root rot becomes less likely, because the yellowing now has another explanation. Independent rules with certainty factors handle this badly, because each rule only sees its own conditions.

Networks of this kind became the main successor to certainty factors. They can be used by a program with no rules at all, and are often called *probabilistic expert systems* when an expert supplies the structure.

## Fuzzy logic

Is soil at 58% moisture "wet"? A strict cutoff at 60% treats 59% and 61% as opposites. **Fuzzy logic** uses a **degree of membership** from 0 to 1 instead.

| Moisture | Degree of "moist" | Degree of "wet" |
| --- | --- | --- |
| 40% | 1.0 | 0.0 |
| 50% | 0.67 | 0.33 |
| 60% | 0.33 | 0.67 |
| 70% | 0.0 | 1.0 |

At 50%, the soil is partly in both categories. A fuzzy system fires both sets of rules to matching degrees and blends the results into a single output, a step called **defuzzification**. For example, if "moist" suggests 100 ml of water and "wet" suggests none, a weighted average gives $0.67 \times 100 + 0.33 \times 0 = 67$ ml.

The result changes smoothly, which is why fuzzy rules have been widely used in **control** problems such as appliances and temperature regulation.

> **Fuzzy degree is not probability.** "Wet to degree 0.7" means that the soil is somewhat wet, and we know exactly how wet. "70% chance of being wet" means that it is either wet or not, and we don't know which.

## Dempster–Shafer theory

> **Going deeper.** You can skip this section on a first read. The main point is that "we don't know" can be represented directly.

Probability must divide all belief among the possible answers. If you know nothing about two options, the usual choice is 50/50, which looks the same as strong evidence that they are equally likely.

**Dempster–Shafer theory** lets belief be assigned to a *set* of answers. You could assign 0.4 to "root rot" and leave 0.6 on "root rot *or* underwatering", meaning "undecided".

For root rot, this gives two numbers:

- **Belief** is 0.4: the evidence that points specifically to root rot.
- **Plausibility** is 1.0: everything that doesn't rule root rot out, which here is $0.4 + 0.6$.

The gap between them, 0.6, shows how much is still unknown. The theory's drawbacks are computational cost, and results that can be counterintuitive when sources conflict strongly.

## Comparison

| Method | Strength | Weakness | Use when |
| --- | --- | --- | --- |
| No uncertainty | Simple and easy to audit | Can't express "probably" | Rules are policy or definitions |
| Certainty factors | Easy to add to rules | Weak foundations, hidden independence assumptions | Rough ranking is enough |
| Bayesian networks | Consistent, handles interacting causes | Needs many probabilities, harder to build | Accuracy matters, and you have data or careful estimates |
| Fuzzy logic | Handles vague terms smoothly | Doesn't represent likelihood | Control and grading problems |
| Dempster–Shafer | Represents ignorance directly | Costly, and harder to interpret | Combining incomplete sources |

A caution applies to all of them: a precise-looking number may still be a guess. Compare the system's confidence with real outcomes. If it says "80%" on many cases, about 80% of them should turn out to be right. A system that passes this check is **well calibrated**.

## Key takeaways

- Likelihood and vagueness are different problems.
- Certainty factors are practical, but they aren't probabilities.
- Bayes' theorem makes you state the base rate, which intuition tends to skip.

## Check your understanding

1. Three rules each support the same conclusion with CF 0.5. What is the combined certainty?
2. In the clinic example, suppose 50 of the 100 plants have root rot instead of 10. What is the chance that a yellow plant has it?
3. "The customer is fairly tall." Is this uncertainty or vagueness?

<details>
<summary>Answers</summary>

1. Combine two: $0.5 + 0.5 \times 0.5 = 0.75$. Add the third: $0.75 + 0.5 \times 0.25 = 0.875$.
2. Of the 50 with root rot, 40 are yellow. Of the 50 without it, 10 are yellow. That gives 40 out of 50, or 80%. The evidence is the same, but a different prior gives a very different answer.
3. Vagueness. We may know the height exactly, but "tall" has no sharp boundary.

</details>
