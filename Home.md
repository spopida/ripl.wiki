# Welcome to the ripl wiki!

Pronounced like the English word "ripple", ripl stands for **r**ead and **i**nsert **p**ersistence **l**ibrary.  I am writing it as an experimental project to explore the implementation of entity persistence based on the following concepts and architectural styles:
- Domain Driven Design (DDD), especially the concept of Aggregate Root entities
- Command Query Responsibility Segregation (CQRS)
- Event Sourcing
- Insert-only Databases

I started using the approach exemplified in ripl on an earlier project, but at that time I hadn't crystalised it into a set of re-usable classes. As I followed some common patterns, a large amount of duplication emerged within the different microservices and entities that I implemented, so I decided to try to condense the approach into a re-usable library.

I do not claim that this is the best or only way to approach these concepts.  I'm sure improvements can be made and I welcome constructive comments on how this library can be improved.  Having written the first incarnation I intend to use the library on real projects and see how it feels.  I will probably fully open-source this library, although I haven't yet done that.

In my experience, the styles bulleted above are natural bedfellows which, when combined, are complimentary and produce a very powerful set of features.

*Adrian Hall, Q4 2022*