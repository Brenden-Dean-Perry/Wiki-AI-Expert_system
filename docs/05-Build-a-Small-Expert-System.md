[← Expert Systems](../README.md) | [Previous: Reasoning with Uncertainty](04-Reasoning-with-Uncertainty.md) | [Next: Designing an Expert System →](06-Designing-an-Expert-System.md)

# Build a Small Expert System

**Level:** Intermediate, with some programming. **Read first:** [page 3](03-Inference-and-Explanation.md). You don't need page 4.

This page builds a working engine with forward chaining, explanations, and backward chaining. It is small enough to read in full, and it has the same structure as the diagram on [page 1](01-How-Expert-Systems-Work.md#the-components).

To run it, put the code blocks from steps 1 to 5 into one file called `PlantDoctor.cs`, in order. With the .NET 10 SDK or later, you don't need a project file:

```bash
dotnet run PlantDoctor.cs
```

If you don't program, read the text and the output in step 5. They tell the same story as the code.

**How the code maps to the components:**

| Component | In the code |
| --- | --- |
| Knowledge base | The `rules` array |
| Working memory | `memory` in forward chaining, `known` in backward chaining |
| Inference engine | `ForwardChain` and `Prove` |
| Explanation facility | `Explain` |
| User interface | `ask`, and the lines that print to the console |

**C# notation used here**, if you know another language:

| Code | Meaning |
| --- | --- |
| `r => r.Then` | A small unnamed function: given `r`, return `r.Then` |
| `.Where(...)`, `.First()` | Keep the items that pass a test, and take the first item |
| `.Any(...)`, `.All(...)` | Is the test true for at least one item, or for every item? |
| `Rule?` | Either a `Rule` or `null`, meaning no value |

## Step 1: the knowledge base

Each rule has an identifier, a list of conditions, and one conclusion. Facts are plain strings, which keeps the example short.

```csharp
Rule[] rules =
[
    new("R1", ["soil is wet", "pot has no drainage"], "roots are waterlogged"),
    new("R2", ["roots are waterlogged", "leaves are yellow"], "root rot is likely"),
    new("R3", ["root rot is likely"], "advise: repot in fresh, dry mix"),
    new("R4", ["soil is dry", "leaves are crispy"], "plant is underwatered"),
    new("R5", ["plant is underwatered"], "advise: water thoroughly"),
];
```

Everything about plants is in this one array. The rest of the program never mentions them, except for the test cases.

## Step 2: forward chaining

`memory` is the working memory. It maps each fact to the rule that produced it, or to `null` if the user supplied it. That extra detail is what makes explanations possible.

```csharp
Dictionary<string, Rule?> ForwardChain(params string[] observed)
{
    var memory = observed.ToDictionary(fact => fact, _ => (Rule?)null);

    while (true)
    {
        // Match: every condition is known, and the conclusion would be new.
        var conflictSet = rules
            .Where(r => r.If.All(memory.ContainsKey) && !memory.ContainsKey(r.Then))
            .ToList();

        if (conflictSet.Count == 0) return memory;

        // Resolve: prefer the most specific rule. Ties keep the order above.
        Rule chosen = conflictSet.OrderByDescending(r => r.If.Length).First();

        // Act: add the conclusion, and remember which rule produced it.
        memory[chosen.Then] = chosen;
        Console.WriteLine($"  {chosen.Id} fired: {chosen.Then}");
    }
}
```

The three comments mark the match–resolve–act cycle. Skipping rules whose conclusion is already known does the job of [refraction](03-Inference-and-Explanation.md#forward-chaining-from-facts-to-conclusions). The loop always ends, because each pass adds one new fact and the rules contain a limited number of conclusions.

## Step 3: explanation

To explain a fact, find the rule that produced it, then explain each of that rule's conditions in the same way. This is **recursion**: the method calls itself on smaller questions until it reaches facts that the user supplied.

```csharp
void Explain(string fact, Dictionary<string, Rule?> memory, int depth = 1)
{
    string indent = new(' ', depth * 2);

    if (memory[fact] is not Rule rule)
    {
        Console.WriteLine($"{indent}{fact} (you told me)");
        return;
    }

    Console.WriteLine($"{indent}{fact} (by {rule.Id}, because:)");
    foreach (string condition in rule.If)
        Explain(condition, memory, depth + 1);
}
```

## Step 4: backward chaining

`Prove` starts from a goal. If a rule concludes the goal, it tries to prove that rule's conditions. If no rule does, the only option left is to ask.

```csharp
bool Prove(string goal, Dictionary<string, bool> known, Func<string, bool> ask)
{
    if (known.TryGetValue(goal, out bool answer)) return answer;

    var candidates = rules.Where(r => r.Then == goal).ToList();

    bool result = candidates.Count == 0
        ? ask(goal)
        : candidates.Any(r => r.If.All(condition => Prove(condition, known, ask)));

    known[goal] = result;   // Never work out, or ask, the same thing twice.
    return result;
}
```

`Any` and `All` stop as soon as the result is settled, so the engine doesn't ask unnecessary questions.

## Step 5: try it

```csharp
Console.WriteLine("Forward chaining:");
var facts = ForwardChain("soil is wet", "pot has no drainage", "leaves are yellow");

Console.WriteLine("How did you reach that?");
Explain("advise: repot in fresh, dry mix", facts);

Console.WriteLine("Backward chaining: is root rot likely?");
string[] truth = ["soil is wet", "leaves are yellow"];   // This pot does have drainage.

bool likely = Prove("root rot is likely", [], question =>
{
    bool reply = truth.Contains(question);
    Console.WriteLine($"  {question}? {(reply ? "yes" : "no")}");
    return reply;
});
Console.WriteLine($"  Conclusion: {(likely ? "yes" : "not shown")}");

record Rule(string Id, string[] If, string Then);
```

The `Rule` type is on the last line because C# requires type declarations to come after top-level statements.

Output:

```text
Forward chaining:
  R1 fired: roots are waterlogged
  R2 fired: root rot is likely
  R3 fired: advise: repot in fresh, dry mix
How did you reach that?
  advise: repot in fresh, dry mix (by R3, because:)
    root rot is likely (by R2, because:)
      roots are waterlogged (by R1, because:)
        soil is wet (you told me)
        pot has no drainage (you told me)
      leaves are yellow (you told me)
Backward chaining: is root rot likely?
  soil is wet? yes
  pot has no drainage? no
  Conclusion: not shown
```

In the last part, the engine never asks about the leaves. Once it learns that the pot has drainage, R1 can't succeed, so R2 can't either.

The program says "not shown" rather than "no". It failed to *prove* root rot with the rules it has, which isn't the same as showing that the plant is healthy. This is the [closed-world question](03-Inference-and-Explanation.md#what-not-means) from page 3 in practice.

## What this version leaves out

| Limitation | Why it matters | What real engines do |
| --- | --- | --- |
| Facts are fixed strings | A spelling mistake silently disables a rule, and one rule can't cover many plants | Structured facts and variables |
| Every rule is rechecked each cycle | Slow with many rules and facts | Rete or a similar algorithm |
| `Prove` never ends on circular rules | `IF a THEN b` with `IF b THEN a` recurses until the program crashes | Track the goals in progress |
| Facts are never withdrawn | Can't handle changing situations | Retraction and truth maintenance |
| Answers are only yes or no | "I don't know" is treated as "no" | A separate unknown state, or degrees of certainty |

For production work in .NET, start with an existing engine rather than extending this one. [Page 6](06-Designing-an-Expert-System.md#choose-a-tool) lists some options.

## Exercises

1. **Add knowledge.** Add rules for spider mites, which leave fine webbing and speckled leaves, ending in advice to isolate and rinse the plant. You should only need to edit the array in step 1.
2. **Catch spelling mistakes.** Write a check that lists every condition that no rule concludes. Those must be questions for the user, so any odd-looking entry is probably a typo.
3. **Answer WHY.** Make `Prove` pass along the rule it is working on, so that the user can ask why a question is being asked.
4. **Prevent infinite loops.** Give `Prove` a set of goals in progress, and treat a repeated goal as not provable along that path.
5. **Add certainty.** Give each rule a certainty factor, and combine results using the formulas on [page 4](04-Reasoning-with-Uncertainty.md#certainty-factors).

<details>
<summary>Hint for exercise 5</summary>

`ForwardChain` skips a rule when its conclusion is already known. With certainty factors, a second rule supporting the same conclusion should *strengthen* it, so that test no longer works. Track which rules have fired instead (refraction). Order now matters as well: a rule should wait until all the evidence for its conditions has been combined.

</details>

## Check your understanding

1. Which line of the program would you change to make rule order the only conflict resolution strategy?
2. If the user supplies no facts at all, what does `ForwardChain` do?

<details>
<summary>Answers</summary>

1. The one that sets `chosen`. Replacing it with `Rule chosen = conflictSet.First();` picks the first matching rule in the array.
2. The conflict set is empty on the first pass, because every rule has at least one condition. It returns an empty working memory straight away.

</details>
