Most of the time, MMT content stems from building `.mmt` files via the `mmt-omdoc` build target.
But there are some scenarios where you want to construct MMT content (e.g. theories, views, constants) programmatically:

- Importers importing content from other systems (e.g. Coq, Isabelle, Mizar) to MMT
- Diagram operators: effectively these are Scala functions transforming diagrams of MMT theories and views, hence they inherently need to construct new theories and views.
- [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) interfaces using MMT as a knowledge database: these interfaces might contain commands to create new constants and make them known to MMT. Examples include the [FrameIT MMT Server](https://github.com/UniFormal/MMT/tree/devel/src/frameit-mmt), mmt-glf, mmt-interviews.
- Unit tests feeding algorithms sample MMT content as input

There are some rules to follow and pitfalls to watch out for when creating MMT content programmatically