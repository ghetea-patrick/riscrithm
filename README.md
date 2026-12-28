# Riscrithm

**Readable macro-assembly. Explicit hardware control. A broader language taking shape.**

Riscrithm began with a straightforward idea: make low-level programming feel less like filling out paperwork, without hiding what the computer is being asked to do.

The next major version takes that idea further. It brings typed values, structures, compile-time lists, clearer memory expressions, function contracts, and a standard library into a more coherent language.

> [!IMPORTANT]
> **This README is a showroom, not the full reference.** For the established v1.0 and v1.1 syntax, examples, and practical guidance, see [`MANUAL.PDF`](./MANUAL.PDF). For a first look at the next major version, see [`TEASER.PDF`](./TEASER.PDF).

## Nearly a year of shaping the language

Nearly a year has passed since I made the first commit. In that time, I kept returning to Riscrithm between other projects and while building out the surrounding software stack. Using it in real work kept exposing things worth rethinking: how values are named, how functions describe their inputs, how memory operations read, and how reusable code should fit into the language.

After a lot of tinkering and a lot of revisions, I reached a point where I could say: this is the direction I want Riscrithm to take.

Version 2.0 is that next step. It is a substantial redesign, not a small update, and it intentionally breaks compatibility with v1.0 and v1.1.

## A glimpse of the new vocabulary

The earlier syntax often began by giving a register a readable nickname:

```text
define egg = x5

breakfast:
    load egg = 3
    egg ++
```

The new direction puts more of the value's meaning directly into its declaration:

```text
egg: W = 3

=>breakfast()
{
    egg++
}
```

This is a taste of the shift: names and types can tell a reader more about the value before they even reach the function body.

## More of the language can describe itself

### Structured values

```text
Box = {egg: B, ham: W}

box: Box = {egg: 42, ham: 37}
```

A structure gives related values one name and a clear shape. Structures can also contain other structures, making it easier to describe data that belongs together.

### Function contracts

```text
process_payment
(
    amount as x1: W -> W
    code as x2: B -> W
    result as x3: =W
)
```

A contract tells the reader what a function expects and what kind of value it leaves behind. It makes changes easier to understand without turning the declaration into a long explanation.

### Standard-library imports

```text
from .return import usermode(), supervisormode(), machinemode()

mode: W = 0

=>main()
{
    if mode == 0: @return::usermode!
    if mode == 1: @return::supervisormode!
    if mode == 2: @return::machinemode!
    <- 0
}
```

The leading dot marks a standard-library path. Functions can be imported individually, grouped together, or accessed through a module alias.

Small output calls can stay expressive too:

```text
if CASH == 1: @print("💶") <- 0
if CARD == 1: @print("💳") <- 0
```

### Lists prepared ahead of time

```text
V.apples: [B] = [0, 1, 2, 3]
V.orange: [W] = [0] * 3
V.cherry: [D] = [item + 3 | item : [2 : 8]]
```

Lists can be written directly, repeated, or created by applying a compact expression to a range. These forms are expanded at compile time, so list construction does not add a runtime loop.

These snippets show only selected parts of the new design. The teaser PDF has more examples of comments, types, strings, structures, function contracts, stack operations, heap access, and imports.

## What is coming

- **Version 2.0:** a deliberate breaking redesign of the language.
- **Standard library:** a more fully equipped set of built-in modules and everyday utilities.
- **Expected release:** Spring 2027.

The v2.0 syntax has been finalized at the design level. The current work is focused on tidying up the language, checking consistency, and developing the compiler and standard library. A few minor details may still change during that pass, although major changes to the overall direction are not expected.

## Where to go next

| Looking for... | Start here |
|---|---|
| v1.0 and v1.1 guide, reference, and practical examples | [`MANUAL.PDF`](./MANUAL.PDF) |
| Selected additions and design direction for v2.0 | [`TEASER.PDF`](./TEASER.PDF) |

Riscrithm is still being built. This is the next chapter, not the last page.
