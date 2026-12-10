# How Korz reached me

*The longer story behind
[Promethean: Self stole fire, Korz stole lightning](promethean-fire-and-lightning.md#how-the-idea-reached-me):
what I argued at Laszlo in 2006, and the road from Forth to objects to Korz. Part of the
[Korz cauldron](README.md).*

## What JavaScript missed: Laszlo, 2006

In August 2006 David Ungar showed me a Self demo at Laszlo Systems: factorial running, a live edit
to multiplication so it multiplied by 1,000,000, and the system recompiling what depended on it.
I argued that JavaScript had taken Self's prototypes and missed three things:

- **Its compilability.**
- **Its dynamic multiple inheritance.** JavaScript gave each object one prototype. A Self object
  can have several parent slots, and they're ordinary slots, assigned while it runs as an
  approved technique. With several parents, an object can swap one of them, such as the parent
  that holds its current mode or state, and keep the rest. JavaScript only standardized changing
  a prototype in 2015, with `Object.setPrototypeOf`, and
  [MDN warns](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/setPrototypeOf)
  that it's "a very slow operation in every browser and JavaScript engine".
- **Its simplicity.** That's the word in the title of David and Randall Smith's first paper on Self,
  *[Self: The Power of Simplicity](https://bibliography.selflanguage.org/self-power.html)*, and
  it's the handle programmers grasp Self by.

David said JavaScript could be compiled efficiently if you were "really devious enough". V8
shipped two years later
([the letter](https://github.com/SimHacker/WillWrightShowForFood/blob/main/characters/david-ungar/sources/2006-08-21-don-to-tom-lord-ungar-at-laszlo.md)).

## Unlearning objects

A way of thinking has to be learned, and Korz asks you to unlearn something first.
Object-oriented programming has been drilled into most of us until it's water to a fish.

It took me a long way to get my head around objects in the first place. I came from Forth.
PostScript looked to me like Forth with separate operand, execution and dictionary stacks.

Then came a concrete realization, from Owen Densmore's `class.ps` for NeWS
([the PostScript and NeWS era](../../examples/adventure-4/characters/real-people/README.md#-the-postscriptnews-era-1984-1992)).
A dictionary stack and name lookup were the essential primitive you need to implement
object-oriented programming. `class.ps` had single inheritance first, and multiple inheritance
later.

On top of that, I worked on user interface widgets, toolkits and GUI builders: many variations
of pie menus, tabbed windows, TNT (Sun's OPEN LOOK toolkit for NeWS), and HyperLook.

## Months with Korz

It took me months to get my head around Korz. I read the Onward! paper, the FOOL position paper
and the MODULARITY '15 paper, and watched the Lang.NEXT talk *Dancing with Symmetry*. My notes
and questions are in [korz-notes.md](korz-notes.md) and [ask-david.md](ask-david.md).

Once it sank in, I started seeing things from its perspective. Much of what I had worked on, and
had thought of procedurally or as objects, was more elegantly expressed in Korz.

↑ [Promethean](promethean-fire-and-lightning.md) · [Korz cauldron](README.md)
