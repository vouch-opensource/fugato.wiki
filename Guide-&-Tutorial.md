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
photographs, but given must of us are employed as architects and 
engineers and not Cold Ware spies, we need something more tanglible
such as a scale model to ignite our reason.

# A Motivating Example

Often stateful property based testing tutorials uses data structures
as a motivating example. Unfortunately this is akin teaching people to
write via the poems of Emily Dickinson.

A great many software systems are stateful system with uncoordinated
users. A user may take various actions but often those actions
are limited or expanded based on previous actions taken. So we will
start here.

## Defining a Model

Imagine we have a long lived production system and that we would
like to gain some reasoning power over this system. From this vantage
point details like programming languaged, database technology,
user interace matter very little. We simply want to document
how we believe a portion of the system works.

To keep the tutorial short let's imagine the following set
of requirements:

1. There are two users, User A and User B
2. There are two rooms, Room 1 and Room 2
3. There is a key
4. Between the two rooms there is a door
5. The door may be open, closed, or locked
6. Either user can take the key if they are in the room where it lies
7. Once the key is taken by a user it cannot be taken by the other user
8. A user in possession of the key drop the key
9. A user in possession of the key can unlock the door
10. Any user can open an unlocked door regardless of the room they are in
11. Any user can close an open door regardless of the room they
    are in
12. Any user in possession of they can lock a closed door
