Most of the time, MMT content stems from building `.mmt` files via the `mmt-omdoc` build target.
But there are some scenarios where you want to construct MMT content (e.g. theories, views, constants) programmatically:

- Importers importing content from other systems (e.g. Coq, Isabelle, Mizar) to MMT
- Diagram operators: effectively these are Scala functions transforming diagrams of MMT theories and views, hence they inherently need to construct new theories and views.
- [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) interfaces using MMT as a knowledge database: these interfaces might contain commands to create new constants and make them known to MMT. Examples include the [FrameIT MMT Server](https://github.com/UniFormal/MMT/tree/devel/src/frameit-mmt), mmt-glf, mmt-interviews.
- Unit tests feeding algorithms sample MMT content as input

There are some subtle patterns to follow and pitfalls to watch out for when creating MMT content programmatically. Ignoring them can lead you to time-consuming debugging journeys. Hence, this page documents those patterns.

- **use `ctrl.add(...)` for almost anything.** It is the central method content needs to go through for being made known throughout all of MMT. For instance, when having a theory `val thy : Theory` and creating a new constant `val c = new FinalConstant(...)`, you might be tempted to just do `thy.add(c)`. Do *not* do this. Instead, do `ctrl.add(c)`. This adds `c` to `thy`, too, and possibly does more. If you only call `thy.add(c)` yourself, you risk getting into an inconsistent change management state of MMT.

- **use Include.assignment(...) for includes in views.** Using the normal `Include(...)` apply methods does not work for includes in views since they set the `isImplicit` flag to `true`. But includes with `isImplicit == true` throw errors in views (because it doesn't make sense there).

- **watch out for names of assignments in views.** If you have a view `v: S -> T` and `c` is a constant in `S` (i.e. its path is `...?S?c`), then an assignment `c := E` in `v` is a FinalConstant with name `LocalName(mpath to ?S) / LocalName(<local name of c>)` (often pretty-printed as `[...?S]?c`). And if you got another constant `d` from `R`, which is included into `S`, then the name of an assignment to it in `v` looks like `LocalName(mpath to ?R) / <local name of c>`