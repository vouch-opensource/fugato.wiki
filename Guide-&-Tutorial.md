# Lost in Translation

Writing software often feels like an act of translation. Stories,
requirements, and specifications must be translated into working
code. Some programming languages have types to add a bit of
"crispness" (thanks Simon-Peyton Jones) to the translation. While a
variety of interesting properties can captured in types, often types
are used in a provincial manner - they provide confidence to the
programmer but the value to other stakeholders remains difficult to
prove. Dynamic languages Clojure offer a different approach in the
form of`clojure.spec`, but somehow an artisanal odor persists.

Irrespective of their professed beliefs in typing disciplines, a good
number of programmers embrace some form of unit testing. The spirit of
Test Driven Development contains a pearl of common sense - it's
probably a good idea to think about what we want before we go asking
for trouble. Yet, as software systems grow in complexity and age
inexorably into some high level enemy in Elden Ring, what value do
unit tests give us in following the larger plot? Picking any old
random unit test does not give us fractal view, rather only the end
state of some Game of Life. Like a monthly receipt of JS Bach's
expenses, it gives a sense how the person lived, but not much
clarification into how the results were achieved.

Documentation and diagrams fulfill important roles as satellite
photographs, like an architect we need some more tanglible like a
scale model to ignite our reason.

# Fugato

Often stateful property based testing tutorials uses data structures
as a motivating example. Unfortunately for many programmers this is
like teac
