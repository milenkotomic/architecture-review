# Vocabulary

The words every candidate is described in. Use them exactly; a review that
says "module" in one card and "service" in the next cannot be compared card
to card.

## Terms

**Module**: anything with an interface and an implementation, at any size: a
function, a class, a package, a slice that spans tiers. Not "unit",
"component" or "service".

**Interface**: everything a caller must know to use the module correctly.
The signature, and also the invariants, the order calls must come in, the
ways it fails, the configuration it needs and how it performs. Not "API" or
"signature", which name only the typed surface.

**Implementation**: the code inside the module.

**Depth**: how much behaviour a caller or a test gets per piece of interface
they have to learn. A module is **deep** when a lot of behaviour sits behind
a small interface, and **shallow** when the interface is nearly as
complicated as what it hides. Depth is not a ratio of line counts: padding
the inside does not make a module deeper.

**Seam**: the place where a module's interface sits, where behaviour can be
changed without editing the code on either side. Where a seam goes is its own
decision, separate from what is behind it. Not "boundary".

**Adapter**: a concrete thing that satisfies an interface at a seam. The word
describes the slot it fills, not its size: a Postgres repository and an
in-memory fake are both adapters for the same seam.

**Leverage**: what callers get from depth. One implementation serves many
call sites and many tests.

**Locality**: what maintainers get from depth. A change, a bug and the
knowledge needed to fix it sit in one place, not spread over the callers.

## Principles

- **Depth belongs to the interface.** A deep module can be built from small
  replaceable parts inside; they are simply not part of its interface. It can
  have internal seams, used by its own tests, next to the external one.
- **The deletion test.** Imagine the module gone. If the complexity is gone
  too, it only passed things along. If the complexity comes back in every
  caller, it was earning its place.
- **The interface is the test surface.** Callers and tests cross the same
  seam. Wanting to test past the interface means the module has the wrong
  shape.
- **One adapter is a guess, two are a seam.** Do not add a seam unless
  something really varies across it, usually production and tests.

## Dependencies

What a module depends on decides how it is tested once it is made deeper.
Name the kind on every candidate.

1. **In process**: computation and in-memory state, no I/O. Merge the
   modules and test through the new interface. No adapter.
2. **Local stand-in**: a dependency with a faithful local replacement (an
   embedded database, an in-memory file system). Test with the stand-in
   running. The seam stays internal.
3. **Remote, owned**: your own services across a network. Put a port at the
   seam; the logic lives in the module, the transport is an injected
   adapter. Tests use an in-memory adapter, production an HTTP, gRPC or queue
   one.
4. **External**: a third party you do not control. The module takes it as an
   injected port; tests give a fake adapter.

## Tests after the refactor

- Tests go at the new interface and check outcomes a caller can see, not
  internal state.
- Old tests on the shallow modules that the new tests cover are deleted, not
  kept next to them: replace, do not layer.
- A test that must change when only the implementation changes is testing
  past the interface.

## Making an interface smaller

- Can a method go, or two become one?
- Can a parameter be decided inside?
- Can the module take its dependencies as arguments instead of creating
  them, and return results instead of changing what it was given?

## Wording for candidates

Write "the order intake module is shallow: its interface nearly matches its
implementation", "pricing leaks across the seam", "one interface, one place
to test". Name gains as leverage or locality ("locality: pricing bugs land in
one module"), never as "cleaner" or "easier to maintain".

The terms and the deletion test follow John Ousterhout's "A Philosophy of
Software Design" and Michael Feathers's use of "seam", in the form used by
the codebase-design skill in mattpocock/skills (MIT).
