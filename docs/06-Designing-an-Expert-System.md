[← Expert Systems](../README.md) | [Previous: Build a Small Expert System](05-Build-a-Small-Expert-System.md) | [Next: Strengths and Limitations →](07-Strengths-and-Limitations.md)

# Designing an Expert System

**Level:** Beginner to intermediate. **Read first:** [page 1](01-How-Expert-Systems-Work.md).

The engine is usually the easy part, and you can often download one. The hard part is getting the knowledge right and keeping it right. That work is called **knowledge engineering**.

```mermaid
flowchart LR
    A[1. Choose the problem] --> B[2. Acquire knowledge]
    B --> C[3. Structure it]
    C --> D[4. Build a prototype]
    D --> E[5. Verify and validate]
    E -->|gaps found| B
    E --> F[6. Deploy and maintain]
    F -->|the world changes| B
```

The loops matter more than the boxes. Experts often can't tell you what is missing until they see the system get a case wrong.

## 1. Choose the right problem

A good candidate has most of these properties:

- **It is narrow.** "Diagnose faults in this pump model" is realistic. "Diagnose machinery" isn't.
- **Real experts exist**, and they are clearly better than novices.
- **The experts broadly agree.** If they don't, whose knowledge are you encoding?
- **The knowledge can be put into words.** Recognizing a face can't be explained in steps, so it is a poor fit.
- **It relies on specialist knowledge more than common sense.**
- **It takes a person minutes or hours.** Seconds suggests that it may be too simple or too perceptual, and weeks suggests that it is too broad.
- **An error can be tolerated or caught.**

A quick test is to ask whether an expert could solve the problem over the phone. If they would need to see, touch, or smell something themselves, the system will need another way to get that information.

## 2. Acquire the knowledge

**Knowledge acquisition** means drawing knowledge out of experts, documents, and past cases. It has long been called the **knowledge acquisition bottleneck**, because it is slow and limits everything after it.

It is difficult mainly because expertise is often **tacit**: skilled people act without noticing their own reasoning. Ask an expert for their rules and you tend to get the textbook version. Ask about a real case and you hear what they actually do.

| Technique | How it works | Good for |
| --- | --- | --- |
| Structured interview | Prepared questions about the domain | Vocabulary and the overall picture |
| Case walkthrough | The expert works through real past cases | Finding the real rules |
| Think-aloud protocol | The expert talks while solving a problem | Strategy and the order of steps |
| Critical incidents | Discuss unusual or difficult cases | Exceptions |
| Card sorting | The expert groups concepts and explains the groups | Categories and distinctions |
| Repertory grid | Ask how two of three items are alike and differ from the third | Hidden criteria |
| Document analysis | Read manuals, policies, and logs | Definitions and official rules |

A short exchange shows how questions uncover hidden conditions:

```text
Engineer: When do you suspect root rot?
Expert:   When the leaves go yellow and the soil is wet.
Engineer: Always?
Expert:   Well, not if I watered it an hour ago.
Engineer: So how do you tell?
Expert:   I ask how long it has been wet. More than about a week worries me.
```

See how the rule changes:

```text
First answer:  IF   leaves are yellow AND soil is wet
               THEN root rot is likely

After asking:  IF   leaves are yellow AND soil has been wet for over 7 days
               THEN root rot is likely

Test case:     Yellow leaves, watered an hour ago
               The system should NOT suggest root rot
```

The first answer would have made a bad rule. The exception the expert mentioned also became a test case, which will protect the rule from being broken later. "Always?", "What would change your mind?", and "When was this wrong?" are some of the most useful questions you can ask.

## 3. Structure the knowledge

Before writing rules, agree on:

- **A vocabulary.** Is it "wet", "moist", or "soggy"? Choose terms and define them.
- **The inputs.** What can the user observe reliably? A rule that depends on an unanswerable question is useless.
- **The outputs.** List the possible conclusions, including "I can't tell" and "ask a specialist".
- **The intermediate concepts.** *Roots are waterlogged* is neither an observation nor advice, but it lets several rules share a step.

Then choose a [representation](02-Knowledge-Representation.md#choosing-a-representation) and a [direction of reasoning](03-Inference-and-Explanation.md#which-direction-should-you-use).

### Write rules that last

- **One idea per rule.** If a rule is hard to name, split it.
- **State exceptions openly** instead of relying on rule order.
- **Name intermediate concepts** instead of repeating the same four conditions in ten rules.
- **Keep changeable values out of the rules.** Put prices and thresholds in data.
- **Record where each rule came from.**

That last habit costs little and pays off for years:

```text
Rule:      R2
IF         roots are waterlogged AND leaves are yellow
THEN       root rot is likely
Rationale: Waterlogged soil holds little oxygen, so roots die and leaves yellow
Source:    Interview with the greenhouse manager
Owner:     Plant care team
Reviewed:  2026-03-14
```

Without a rationale, nobody dares to delete a rule, so the rule base only grows.

## 4. Build a prototype

Take one narrow slice, perhaps 10 to 30 rules, and carry it all the way from questions to explanation. Show it to the expert early. Watching a system make a specific mistake prompts better knowledge than any interview question.

### Choose a tool

| Tool | What it is | Consider it when |
| --- | --- | --- |
| [CLIPS](https://clipsrules.net/) | A classic, public-domain expert system language written in C, first developed at NASA | You are learning, or embedding an engine in C or C++ |
| [Drools](https://kie.apache.org/docs/10.1.x/drools/drools/introduction/) | A Java engine with forward and backward chaining, and DMN decision tables | You work in Java, or business users maintain decisions |
| [NRules](https://github.com/NRules/NRules) | An open-source .NET engine based on Rete, with rules written in C# | You work in .NET |
| [SWI-Prolog](https://www.swi-prolog.org/) | A logic programming language with built-in backward chaining | The problem is mostly about relationships and queries |
| A decision table or plain code | No engine at all | You have a few dozen rules that don't chain |

The last row deserves serious thought. Rules **chain** when the conclusion of one is a condition of another. An inference engine earns its place when rules **chain** and **change often**. If neither is true, simpler code is easier to test and debug.

### Languages you will see mentioned

Books and papers about expert systems use a few languages again and again. This wiki uses C# so that you can concentrate on the ideas, but it helps to recognize the names:

| Language | Why it comes up |
| --- | --- |
| **Lisp** | The main language of early AI research. MYCIN was written in it, and other rule languages borrowed its bracketed style |
| **Prolog** | The standard logic programming language. Its natural strategy is backward chaining |
| **OPS5** | An influential forward-chaining rule language, used for XCON |
| **CLIPS** | The usual teaching language for rule-based systems. Its style follows the OPS family, and it mainly uses forward chaining |
| **Jess** | A Java rule engine with a language very close to CLIPS |
| **DRL** | The Drools Rule Language, common in Java business software |

If you want to learn one, CLIPS is the most direct route into classic expert systems, and Prolog is the best way to understand backward chaining.

## 5. Verify and validate

These words are often used interchangeably, but they ask different questions:

- **Verification**: did we build the system right? Is the rule base internally sound?
- **Validation**: did we build the right system? Does it agree with reality and with experts?

### Verification: look for structural faults

| Fault | Example |
| --- | --- |
| **Conflict** | The same conditions lead to "water now" and "do not water" |
| **Redundancy** | Two rules say the same thing in different words |
| **Subsumption** | A general rule makes a more specific one pointless |
| **Circularity** | A implies B, and B implies A |
| **Unreachable rule** | A condition that can never be true, often because of a typo |
| **Gap** | A possible situation that no rule covers |

Tools can find many of these automatically, particularly in decision tables. Exhaustive testing has limits, though: 10 yes/no inputs give 1,024 combinations, and 20 give more than a million.

### Validation: test against real cases

1. Collect past cases with known outcomes, and **keep some aside** that the rule authors never see.
2. Compare the system with **several** experts, because experts disagree with each other too.
3. Hide which answers came from the system. [MYCIN's evaluation](https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-31.pdf) did this, and it remains a good model.
4. Look at the **type** of errors as well as the number. A missed serious problem and a false alarm aren't equally bad.
5. Test the edges: missing answers, contradictory answers, and cases outside the domain.

Keep every case as an automated **regression test**. Any rule change can then be checked against everything the system used to get right.

## 6. Deploy and maintain

Knowledge goes out of date. Plan for that from the start:

- Give every rule an owner and a review date.
- Keep rules in version control, and review changes as you would review code.
- Log the facts, the rules fired, and the rule base version for each decision, so that it can be reconstructed later.
- Record when users override the advice. Those cases show you where knowledge is missing.
- Make the boundaries visible. The system should say when a case is outside its scope.

Design for the person using it, too. People can over-trust confident software, which is known as **automation bias**. Show the reasoning and the uncertainty, and be clear about who makes the final decision and who is responsible for it.

## Key takeaways

- Choose a narrow problem with real experts who can explain themselves.
- Use real cases to draw out knowledge, because people describe their own rules poorly.
- Verification checks the rules against each other. Validation checks them against the world.
- Budget for maintenance. It lasts as long as the system does.

## Check your understanding

1. Which is the better candidate for an expert system: (a) checking whether a building plan meets fire regulations, or (b) judging whether a painting is beautiful?
2. Two rules have identical conditions, but one recommends approval and the other rejection. Is this a verification problem or a validation problem?

<details>
<summary>Answers</summary>

1. (a). The knowledge is written down, experts mostly agree, and each decision needs an explanation. For (b), there is no agreed standard, and the judgment is hard to put into words.
2. Verification. You can find the conflict by examining the rules alone. Deciding which rule is *correct* is then a question for the expert.

</details>
