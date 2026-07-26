# Unit 2.5 — Teaching Notes

## Suggested pacing (~5 periods of 1hr)

1. **Period 1:** Classes and objects — the blueprint/instance distinction, using a very concrete,
   relatable class first (e.g. `Student`) before anything abstract.
2. **Period 2:** Encapsulation — private attributes, why direct access is restricted, implementation
   independence framed via a "what if we changed how balance is stored?" thought experiment.
3. **Period 3:** Inheritance — `super()`, attribute/method reuse, contrasted directly with
   duplicating code across unrelated classes.
4. **Period 4:** Polymorphism — same method name, different behaviour, code generalisation benefit.
5. **Period 5:** Class diagrams — drawing convention, inheritance arrows; consolidation and
   self-assessment.

## Common student misconceptions

- **Class vs object confusion.** Very common early on — students say "the object Student" or "the
  class alex" interchangeably. Correct immediately and consistently; this vocabulary precision is
  explicitly assessed (self-assessment Q1 is a very typical exam opener for this unit).
- **Thinking encapsulation just means "using underscore names."** The double-underscore convention
  is a Python mechanism, not the concept itself — always connect back to *why* (implementation
  independence, controlled access) rather than just the syntax.
- **Attempting method overloading.** Students familiar with other languages (or general tutorials)
  sometimes try to define a method twice with different parameters, expecting Python/9569-style
  overloading — remind them this is explicitly excluded from the syllabus and Python doesn't support
  it the way some languages do (later definitions simply override earlier ones).
- **Inheritance arrow direction in class diagrams.** Students often draw the arrow from superclass
  down to subclass. Drill it as "the arrow points to what it is" (a Car *is a* Vehicle, so the arrow
  points up to Vehicle).

## Board-work tips

- Introduce inheritance with a clear real-world hierarchy first (Animal → Dog/Cat, or Vehicle →
  Car/Motorbike) before touching more abstract examples — the "is-a" relationship should feel
  obvious before formalising it in code.
- For polymorphism, physically act it out: have several students each play a different "class"
  (each responds differently to the same instruction, e.g. "make a sound") to make the "same
  interface, different behaviour" idea land before showing code.

## Assessment/delivery notes

- Class diagram questions are a distinct skill from writing the code — some students who code OOP
  well still struggle to draw the diagram correctly (and vice versa). Practice both directions:
  diagram → code, and code → diagram.
- This unit closes Section 2. Before moving to Section 3, do a short review connecting Sections 1–2:
  ask students to reimplement a Section 1 data structure (e.g. a stack) as a proper class with
  encapsulated internal storage, tying the whole section together.
