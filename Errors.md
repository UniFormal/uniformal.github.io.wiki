Solutions are marked by "⇨", optionally also with a target audience:
  - MMT shell: for users of the shell interface, i.e. of `java -jar mmt.jar`
  - API: for users of the API. There's a [quickstart tutorial for API users](https://uniformal.github.io/doc/tutorials/applications/getting-started) if you haven't read that yet.

## "no backend available that is applicable to <path>"

Common reasons:

The archive declaring the element referenced by <path>…

  - … has not been loaded
    - ⇨ MMT shell: `archive add <archive-path>`
    - ⇨ API: `ctrl.addArchive(…)`, see the [tutorial](https://uniformal.github.io/doc/tutorials/applications/getting-started#iii-a-basic-example-listing-all-theories-of-an-archive)
  - … has not been built before
    - ⇨ MMT shell: `archive add <archive-path>`, `build archiveID scala-bin`, `build archiveID mmt-omdoc`.<br>
        Where does the archiveID come from? Link to other documentation explaining it, the [tutorial](https://uniformal.github.io/doc/tutorials/applications/getting-started#iii-a-basic-example-listing-all-theories-of-an-archive) has an explanatory comment in the source Code. Maybe expand that as a page on its own?
    - ⇨ API: TODO???
  - … has been built, but with errors (or errors from transitive dependencies)
     - ⇨ MMT shell: closely inspect the errors, start with the first one!
     - e.g. if you <path> references `theory X { a: N }` where `N` is not (obviously) not found.
     - e.g. if you <path> references `theory Y { include X }` where `X` had errors building
  - … has been built with another commit/branch/version of MMT
     - ⇨ MMT shell: build as above in step "has not been built before". If you want to be double sure, clean via `build archiveID -Scala-bin` and `build archiveID -mmt-omdoc` before the equivalent commands without `-`.
  - … has been built with another Scala version than the current one
     - ⇨ rebuild as above.<br>
       TODO How to be sure which Scala version is in use?