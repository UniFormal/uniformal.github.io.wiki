# Common Patterns of writing MMT theories and views

## Include/Structure Patterns

Consider the theories below. The goal is to map `a = u` and `b = v` *somehow*. We discuss several options in the following.

```mmt
theory R = ❚

theory S =
  include ?R ❙
  a ❙
  b ❙
❚

theory T =
  include ?R ❙
  u ❙
  v ❙
❚
```

### Option 1: a view

```mmt
view v : ?S -> ?T =
  include ?someInclude ❙
  a = u ❙
  b = v ❙
❚
```

### Option 2: implicit view

Like option 1, but with `implicit view ...`.

### Option 3: a realize

```mmt
theory T =
  include ?R ❙
  u ❙
  v ❙

  realize ?S ❙
  a = s ❙
  b = t ❙
❚
```

### Option 4: a structure

```mmt
theory T =
  include ?R ❙
  u ❙
  v ❙
  
  total structure s : ?S =
    include ?someInclude ❙
    a = u ❙
    b = v ❙
  ❚
❚
```

### Option 5: view + defined include

```mmt
theory T =
  include ?S = ?v ❙
❚
```

### Discussion

|                   | Constants from S?                                    | Allowed Partiality                | Partiality Semantics                                     |
|-------------------|------------------------------------------------------|-----------------------------------|----------------------------------------------------------|
| view              | translatable via view (not supported so far)         | only dependency-closed partiality | unassigned constants cannot be mapped                    |
| implicit view     | implicitly translated                                | ^                                 | ^                                                        |
| T + `realize`     | translatable by induced view and duplicate constants | none                              | N/A                                                      |
| `T` + `structure` |                                                      | arbitrary partiality              | unassigned constants get copied over to a qualified copy |