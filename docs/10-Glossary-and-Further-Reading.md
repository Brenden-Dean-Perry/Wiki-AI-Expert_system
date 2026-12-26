[← Expert Systems](../README.md) | [Previous: Modern Approaches](09-Modern-Approaches.md)

# Glossary and Further Reading

## Glossary

| Term | Meaning | Page |
| --- | --- | --- |
| **Agenda** | The ordered list of rules ready to fire | [3](03-Inference-and-Explanation.md#when-several-rules-match-conflict-resolution) |
| **Backward chaining** | Reasoning from a goal back to the facts needed to prove it | [3](03-Inference-and-Explanation.md#backward-chaining-from-a-question-to-evidence) |
| **Bayesian network** | A graph of variables and the probabilities linking them | [4](04-Reasoning-with-Uncertainty.md#bayesian-networks) |
| **Brittleness** | Sudden failure just outside the area a system was built for | [7](07-Strengths-and-Limitations.md#brittleness-in-more-detail) |
| **Case-based reasoning** | Solving a problem by adapting the solution of a similar one | [8](08-Related-Methods.md#case-based-reasoning) |
| **Certainty factor** | A number from −1 to +1 for how strongly evidence supports a conclusion | [4](04-Reasoning-with-Uncertainty.md#certainty-factors) |
| **Chaining** | Using the conclusion of one rule as a condition of another | [README](../README.md#a-first-example-step-by-step) |
| **Closed-world assumption** | Treating anything not known to be true as false | [3](03-Inference-and-Explanation.md#what-not-means) |
| **Conflict resolution** | Choosing which of several matching rules fires first | [3](03-Inference-and-Explanation.md#when-several-rules-match-conflict-resolution) |
| **Conflict set** | All the rules that are ready to fire at a given moment | [3](03-Inference-and-Explanation.md#when-several-rules-match-conflict-resolution) |
| **Decision table** | A table listing combinations of conditions and the result for each | [2](02-Knowledge-Representation.md#decision-tables) |
| **Domain** | The subject area a system covers | [1](01-How-Expert-Systems-Work.md#the-people-involved) |
| **Expert system shell** | An inference engine supplied without any knowledge | [1](01-How-Expert-Systems-Work.md#why-separate-knowledge-from-the-engine) |
| **Explanation facility** | The part that shows how a conclusion was reached | [1](01-How-Expert-Systems-Work.md#the-components) |
| **Fire** | To apply a rule | [3](03-Inference-and-Explanation.md#forward-chaining-from-facts-to-conclusions) |
| **Forward chaining** | Reasoning from known facts to whatever follows | [3](03-Inference-and-Explanation.md#forward-chaining-from-facts-to-conclusions) |
| **Frame** | A description of a thing as named slots, with inherited defaults | [2](02-Knowledge-Representation.md#frames) |
| **Fuzzy logic** | Reasoning with degrees of membership in vague categories | [4](04-Reasoning-with-Uncertainty.md#fuzzy-logic) |
| **Heuristic** | A rule of thumb that is usually, but not always, right | [2](02-Knowledge-Representation.md#heuristics) |
| **Inference engine** | The program that applies knowledge to facts | [1](01-How-Expert-Systems-Work.md#the-components) |
| **Inference** | Deriving new conclusions from things already known | [README](../README.md#what-is-an-expert-system) |
| **Knowledge acquisition bottleneck** | The slow, difficult work of getting knowledge out of experts | [6](06-Designing-an-Expert-System.md#2-acquire-the-knowledge) |
| **Knowledge base** | The stored general knowledge | [1](01-How-Expert-Systems-Work.md#the-components) |
| **Knowledge engineer** | The person who captures and structures expert knowledge | [1](01-How-Expert-Systems-Work.md#the-people-involved) |
| **Large language model (LLM)** | A neural network trained on text that can read and write ordinary language | [8](08-Related-Methods.md#large-language-models) |
| **Machine learning** | Finding patterns in examples rather than following hand-written rules | [8](08-Related-Methods.md#machine-learning) |
| **Neural network** | A model that stores learned patterns as adjustable numbers called weights | [8](08-Related-Methods.md#machine-learning) |
| **Neuro-symbolic AI** | Combining neural networks with symbolic reasoning | [9](09-Modern-Approaches.md#neuro-symbolic-ai) |
| **Ontology** | A formal definition of categories, relationships, and constraints | [2](02-Knowledge-Representation.md#semantic-networks-and-ontologies) |
| **Pattern matching** | Finding values for variables that make a rule's conditions true | [2](02-Knowledge-Representation.md#rules-with-variables) |
| **Prior** | How likely something is before considering new evidence | [4](04-Reasoning-with-Uncertainty.md#bayesian-probability) |
| **Production rule** | An IF–THEN statement used by an inference engine | [2](02-Knowledge-Representation.md#production-rules) |
| **Refraction** | Not firing the same rule again on the same facts | [3](03-Inference-and-Explanation.md#forward-chaining-from-facts-to-conclusions) |
| **Rete** | A matching algorithm that remembers partial matches between cycles | [3](03-Inference-and-Explanation.md#staying-fast-the-rete-algorithm) |
| **Salience** | A priority number assigned to a rule | [3](03-Inference-and-Explanation.md#when-several-rules-match-conflict-resolution) |
| **Subgoal** | Something that must be proved on the way to a larger goal | [3](03-Inference-and-Explanation.md#backward-chaining-from-a-question-to-evidence) |
| **Symbolic AI** | AI that works with readable symbols and rules | [8](08-Related-Methods.md#the-main-distinction-where-does-the-knowledge-come-from) |
| **Truth maintenance** | Withdrawing conclusions when their supporting facts are withdrawn | [3](03-Inference-and-Explanation.md#what-not-means) |
| **Working memory** | The facts about the current case | [1](01-How-Expert-Systems-Work.md#the-components) |

## Projects to try

| Level | Project | What it teaches |
| --- | --- | --- |
| Starter | Write 10 rules on paper for something you know well, and let a friend follow them literally | How much knowledge you leave unstated |
| Starter | Do the [exercises on page 5](05-Build-a-Small-Expert-System.md#exercises) | How an engine works |
| Intermediate | Interview someone about a skill using the [techniques on page 6](06-Designing-an-Expert-System.md#2-acquire-the-knowledge), then encode it | Knowledge acquisition |
| Intermediate | Rebuild the plant example in CLIPS or NRules, using variables so that it handles several plants | Pattern matching |
| Advanced | Solve one problem with both hand-written rules and a learned decision tree, and compare where each fails | The trade-offs on [page 8](08-Related-Methods.md) |
| Advanced | Add a language model that turns a free-text description into facts for your engine, and measure how often it extracts them correctly | [Hybrid systems](09-Modern-Approaches.md#pattern-1-the-llm-is-the-interface) |

Good subjects are narrow and low-risk: board game advice, bicycle repair, recipe substitutions, or choosing a statistical test.

## Further reading

### Start here

- Bruce Buchanan and Edward Shortliffe (editors), *Rule-Based Expert Systems: The MYCIN Experiments* (1984). A detailed and honest account of building one. Chapters are free online, including the [evaluation](https://people.dbmi.columbia.edu/shortliffe/Buchanan-Shortliffe-1984/Chapter-31.pdf).
- Joseph Giarratano and Gary Riley, *Expert Systems: Principles and Programming*. A textbook that teaches with CLIPS.
- Stuart Russell and Peter Norvig, *Artificial Intelligence: A Modern Approach*. Covers logic, inference, and probability in depth.

### Classic systems

- Lindsay, Buchanan, Feigenbaum, and Lederberg, [DENDRAL: a case study of the first expert system for scientific hypothesis formation](https://deepblue.lib.umich.edu/items/dcc77a96-d784-4c85-b1f8-be73c1127fe2) (1993).
- William Clancey, [Extensions to Rules for Explanation and Tutoring](https://people.dbmi.columbia.edu/~ehs7001/Buchanan-Shortliffe-1984/Chapter-29.pdf). Why MYCIN's rules were hard to teach from.
- [XCON-in-RIME](https://aaai.org/?p=41885). DEC's account of XCON's maintenance problem and its response.
- Virginia Barker and Dennis O'Connor, [Expert Systems for Configuration at Digital: XCON and Beyond](https://doi.org/10.1145/62065.62067) (1989). Lessons from about a decade of use.

### Techniques

- Charles Forgy, [Rete: A Fast Algorithm for the Many Pattern/Many Object Pattern Match Problem](https://www.csl.sri.com/users/mwfong/public_html/Technical/RETE%20Match%20Algorithm%20-%20Forgy%20OCR.pdf) (1982).
- David Heckerman, [The Certainty-Factor Model](https://www.microsoft.com/en-us/research/uploads/prod/2016/11/The-Certainty-Factor-Model.pdf). A short, critical summary.

### Modern work

- Cynthia Rudin, [Stop Explaining Black Box Machine Learning Models for High Stakes Decisions and Use Interpretable Models Instead](https://arxiv.org/abs/1811.10154) (2019).
- Trinh and others, [Solving olympiad geometry without human demonstrations](https://www.nature.com/articles/s41586-023-06747-5) (2024). The AlphaGeometry paper.
- Pan and others, [Logic-LM: Empowering Large Language Models with Symbolic Solvers for Faithful Logical Reasoning](https://arxiv.org/abs/2305.12295) (2023).
- Garrido-Merchán and Puente, [GOFAI meets Generative AI: Development of Expert Systems by means of Large Language Models](https://arxiv.org/abs/2507.13550) (2025).
