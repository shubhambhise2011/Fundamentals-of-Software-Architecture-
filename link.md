# Links

## Architectural Decision Records (page 391)

- ADRs: https://adr.github.io
- Michael Nygard's 2011 blog post: https://oreil.ly/yDcU2
- Thoughtworks Technology Radar: https://oreil.ly/0nwHw
- AsciiDoc: http://asciidoc.org
- Markdown: https://markdownguide.org
- ADR Tools by Nat Pryce: https://oreil.ly/6d8LN
- ADR Tools examples by Micha Kops: https://oreil.ly/OgBZK

## Checking architectural decisions automatically (near Figure 21-3)

These tools check that the code follows an architectural decision. You write the rule as a unit test, and the test fails if someone breaks the rule. The book calls this kind of test a fitness function.

- ArchUnit, for Java: https://archunit.org
  - Checks rules about packages, classes, and layers. For example, the book tests that all shared services are in the services layer.
- NetArchTest, for C# and other .NET code: https://oreil.ly/0J5fN
  - Does the same kind of job for .NET, and was inspired by ArchUnit. For example, it can check that presentation classes do not depend directly on the data layer.

## Diagramming software architecture (page 401)

- C4 Model by Simon Brown: https://c4model.com
  - A simple way to draw a software system at four levels of detail: system context, containers, components, and code.
- ArchiMate by The Open Group: https://oreil.ly/gbNQG
  - A standard modelling language for enterprise architecture. It shows how business processes, applications, and infrastructure relate to each other.
