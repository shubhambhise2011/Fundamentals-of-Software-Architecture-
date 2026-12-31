# Links

## Architectural Decision Records (page 391)

- ADRs: https://adr.github.io
- Michael Nygard's 2011 blog post: https://oreil.ly/yDcU2
- Thoughtworks Technology Radar: https://oreil.ly/0nwHw
- AsciiDoc: http://asciidoc.org
- Markdown: https://markdownguide.org
- ADR Tools by Nat Pryce: https://oreil.ly/6d8LN
- ADR Tools examples by Micha Kops: https://oreil.ly/OgBZK

## Checking architectural decisions automatically (near Figures 21-3 and 26-2)

These tools check that the code follows an architectural decision. You write the rule as a unit test, and the test fails if someone breaks the rule. The book calls this kind of test a fitness function. It also recommends these tools for keeping the source code in line with the logical architecture.

- ArchUnit, for Java: https://archunit.org
  - Checks rules about packages, classes, and layers. For example, the book tests that all shared services are in the services layer.
- ArchUnitNet, for C# and other .NET code: https://oreil.ly/qgPAf
  - The .NET version of ArchUnit.
- NetArchTest, for C# and other .NET code: https://oreil.ly/0J5fN (the book also gives https://oreil.ly/2ZX8p)
  - Does the same kind of job for .NET, and was inspired by ArchUnit. For example, it can check that presentation classes do not depend directly on the data layer.
- PyTestArch, for Python: https://oreil.ly/NmRZI
  - Checks rules about which modules are allowed to import each other.
- TSArch, for TypeScript and JavaScript: https://oreil.ly/4Z8Ze
  - Checks architecture rules as part of your unit tests.

## Diagramming software architecture (page 401)

- C4 Model by Simon Brown: https://c4model.com
  - A simple way to draw a software system at four levels of detail: system context, containers, components, and code.
- ArchiMate by The Open Group: https://oreil.ly/gbNQG
  - A standard modelling language for enterprise architecture. It shows how business processes, applications, and infrastructure relate to each other.

## In-memory replicated caching (page 471)

With this kind of cache, each service instance keeps a copy of the data in its own memory, and the caching product keeps all the copies in sync. In the book's example, Order Placement reads stock counts from its own copy instead of calling the Inventory service each time.

- In-memory replicated cache: https://oreil.ly/LQNe4
  - A lesson by Mark Richards, one of the book's authors, on how a replicated cache works and how it differs from a distributed cache. It uses Apache Ignite as the example.
- Apache Ignite: https://ignite.apache.org
  - A distributed database that works in memory and on disk. The book lists it as a product you can use for this kind of cache.
- Hazelcast: https://hazelcast.com
  - A platform that combines an in-memory data store with real-time stream processing. The book lists it for the same purpose.

## Moving from one architecture to another (process and engineering practices)

The book mentions these two techniques for migrating a system in small steps. They suit Agile teams, who get feedback quickly.

- Strangler Pattern: https://oreil.ly/ZRpCc
  - An article by Martin Fowler. You build new parts next to the old system and move work over piece by piece, until the old system is no longer needed. This is less risky than rewriting everything at once.
- Feature toggles: https://oreil.ly/dqpyK
  - Feature toggles, also called feature flags, let you switch a feature on or off without changing the code. The book's link opens the home page of a site about trunk-based development. The page on toggles is https://trunkbaseddevelopment.com/feature-flags/

## Generative AI and architecture (page 484 onwards)

- Langfuse: https://langfuse.com
  - An open source tool for monitoring and testing applications that use large language models (LLMs). It records each prompt and result, and helps you compare quality, cost, and speed. The book suggests it for checking how accurate an LLM is and for comparing one LLM with another.
- Copilot: https://oreil.ly/kaEdv
  - Microsoft's AI assistant. The book gives it as an example of an LLM that can write source code for small, specific problems.
- Haiven by Thoughtworks: https://oreil.ly/7gW6M
  - An AI assistant for software teams. The book's link now opens a general Thoughtworks page that does not mention Haiven. The project itself is at https://github.com/tw-haiven/haiven

### What is Haiven?

Most AI tools for developers help with writing code. Haiven helps a team with the work around the code, such as planning, design, and looking for security risks.

It has three main parts:

- **A web app** that the team runs in its own environment.
- **An LLM** that the team chooses, from Azure, Google, or AWS.
- **A knowledge pack**, which holds the team's own prompts and information about its domain. This lets the AI give answers that fit the team, not just general ones.

**How it helps an architect:** the book says Haiven can read a picture of an architecture diagram and describe the whole architecture. You do not have to convert the diagram into a format such as XML first. You can then ask questions about it.

For example, with the [Going, Going, Gone diagram](going-going-gone.md) (my own example, not from the book):

1. You give Haiven the diagram.
2. It describes the services, the queues, and how they connect.
3. You ask, "Where could this slow down if many auctions end at once?"
4. A useful answer would point to Payment, because it handles payments more slowly than they arrive.

**Keep in mind:**

- Thoughtworks calls Haiven a sandbox for trying out AI, not a finished product.
- The authors found that LLMs rarely choose the right architecture style. Every choice is a trade-off, and an LLM does not know enough about your situation. Use a tool like this to understand and question a design, and make the decision yourself.

## Practising architecture (Parting Words of Advice)

- Architecture katas: https://oreil.ly/EPop7
  - Practice exercises from the authors, on the book's companion website. They are modelled on the examples in the book, and you use them to practise designing an architecture. There is no answer guide, because architecture has no right or wrong answers, only trade-offs. When you work through one, write down why you chose a design as well as what it looks like.
  - The site describes them as an exercise for groups of 3 to 5 people. Each group gets a project, asks questions to find the missing requirements, sketches a solution, and then presents it to the other groups. The page has the rules, a list of katas, and a button that picks one at random.
