# After MVC: views as watchers, instance-first development, and prototypes done right

Model-view-controller is how most user interfaces are still described, forty-odd years after it
was named at Xerox PARC. Between 2011 and 2018 Don Hopkins asked Alan Kay, and later Brian Harvey,
Jens Mönig and Bret Victor, what should come after it, and wrote about it on Hacker News. This page
gathers what they said: views that only watch, a controller nobody can define, constraints instead
of hand-written tracking, development that starts from instances, and prototypes without classes in
disguise. These are the ideas MOOLLM's object system and the webtop build on.

## The people

- **[Alan Kay](https://en.wikipedia.org/wiki/Alan_Kay)** led the group at PARC that made Smalltalk
  and its MVC, and later Etoys at Viewpoints Research.
  ([WWSFF](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/alan-kay))
- **[David Temkin](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/david-temkin)** founded Laszlo Systems in 2000 and led the creation of
  OpenLaszlo, with Henry Minsky, Oliver Steele and Don among its developers; in 2026 he made
  Declare, its successor.
- **[Oliver Steele](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/oliver-steele)**, a Lisp hacker who worked on Dylan at Apple, was an
  architect of OpenLaszlo and named instance-first development.
- **[Brad Myers](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/brad-myers)**
  made Garnet at Carnegie Mellon, a constraint-based user interface system in Common Lisp, on whose
  internals Don worked.
- **[Brian Harvey](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/brian-harvey)**
  of Berkeley and **[Jens Mönig](https://github.com/SimHacker/WillWrightShowForFood/tree/main/characters/jens-monig)**
  make Snap!.
- **Henry Lieberman**, at MIT, wrote the 1986 paper on prototypes and delegation that Brian
  credits.

## MVC: good philosophy, too much machinery

In October 2011 Don asked Alan about MVC and Morphic. Alan's answer:

> Things seem to hang on in computing just because they work a little bit. MVC was originally done
> at PARC almost 40 years ago. The good part was philosophical - the idea to adapt the notion of
> "cameras" and "worlds" in the original 3D graphics stuff I participated in at Utah 45 years ago.
> The bad part of MVC was how we implemented it - much too much machinery, etc.

His groups had not thought about MVC since. The "cameras and worlds" go back further: Ivan
Sutherland and Bob Sproull's viewports, which Alan describes in the
[window history in WWSFF](https://github.com/SimHacker/WillWrightShowForFood/blob/main/packages/cabinet/sparcstation/X11-AND-WINDOW-MANAGERS.md#where-windows-came-from).

## Views as watchers

> I like to do views as "watchers" which do not affect what they are viewing. There are lots of
> ways to do this. Similarly, I like to also use "watchers" (context sensitive to the views) to
> catch needed inputs. We have never done a really satisfactory automatic inverter for dealing with
> the loss of "dimensions" that happen when a view is made (but we have done some experimental
> ones).

And the criterion that matters most: "for end-users of all kinds to be able to easily make their
own views in a very powerful ad hoc way via construction", for which adaptations of HyperCard had
worked "well (enough)".

## What's a controller, anyway?

Don's view, in his reply:

> It's always seemed to me that the "controller" was just extra baggage, because the view knew the
> most about drawing the model, and naturally would also know what it needed to reverse that
> projection back from user input back to manipulating the model.

On Reddit the same week, his summary was that MVC means something different on web servers, and
that "nobody can agree on what a controller is, anyway, except that it's the dumping ground for all
the brittle junk and dependencies that none of the other well defined classes wanted." The old
argument is on C2's wiki.

- [C2: What's a Controller, Anyway?](http://c2.com/cgi/wiki?WhatsaControllerAnyway)

Alan's "automatic inverter" is that reverse projection, done by the system instead of by hand. Don
connected it to Ben Shneiderman's direct manipulation, "continuous representation of objects of
interest, and rapid, reversible, incremental actions and feedback", which is usually implemented
ad hoc, in tracking code in the view.

- [Direct manipulation](https://en.wikipedia.org/wiki/Direct_manipulation_interface)

## Maintaining constraints, not interpreting gestures

Don's example: two fingers on a map. The user's model is that while their fingers touch the map,
the points under them stay under them, so the map pans, zooms and rotates at once to keep it so.
Apps that let you zoom or pan but not both were "thinking about it in terms of 'interpreting mouse
gestures' instead of 'maintaining constraints'". A map app that drops rotation has thrown away a
dimension: Alan's projection, again.

## Constraints: Garnet and OpenLaszlo

The alternatives to MVC Don had used and loved were constraints, data binding, and events and
delegates. Garnet, Brad Myers's system at Carnegie Mellon, had "pull" constraints on a frame
system in Common Lisp, with live widgets inheriting from live parents, made to work by macros and
bookkeeping, "just the kind of stuff Lisp is great for". OpenLaszlo, an XML and JavaScript system
for Flash and the browser, had "push" constraints built on events, wired up by its compiler, which
parsed each constraint expression and connected its dependencies.

- [Garnet (archived)](http://web.archive.org/web/20260905023642/http://www.cs.cmu.edu/afs/cs.cmu.edu/project/garnet/www/garnet-home.html)
- [OpenLaszlo](https://en.wikipedia.org/wiki/OpenLaszlo)

## Instance-first development

Oliver Steele's name for how OpenLaszlo was meant to be used. You start with an instance, put more
instances inside it, configure them, add methods, wire them together with constraints, events and
data binding, and tweak until they work. Only when you need another one, and know the shape of the
solution, do you "decide where to draw the bubble and where to mount the plugs", hiding tightly
coupled parts inside one class.

What makes it work is the instance substitution principle: "an instance of a class can be replaced
by the definition of the instance, without changing the program semantics." Don, in 2014: "Like
tacking against the wind, first exploring by creating instances, then refactoring into reusable
building block classes, then exploring further with those."

- [Oliver Steele, "Classes and Prototypes" (archived)](http://web.archive.org/web/20250219055120/https://blog.osteele.com/2004/03/classes-and-prototypes/)
- [Oliver Steele, "Rethinking MVC" (archived)](http://web.archive.org/web/20250317143103/https://blog.osteele.com/2003/08/rethinking-mvc/)

## Svelte, the closest today

In 2020 Don wrote that of the frameworks he knew, Svelte was the most like OpenLaszlo
philosophically: both have a JavaScript-to-JavaScript compiler that wires up reactive dependencies
automatically. What Svelte lacks is an instance syntax parallel to its class syntax, so the
instance substitution principle doesn't hold. The Machine Room and the webtop are built on Svelte.

- [Instance-First Development, on Hacker News (2020)](https://news.ycombinator.com/item?id=22048896)

## Declare: OpenLaszlo's successor

In November 2026 David Temkin, who founded Laszlo Systems and led OpenLaszlo, launched Declare, "a
UI language for you and your AI". It is a small language for layout, styling, motion, interaction
and data, with TypeScript for logic, and no HTML, CSS or React. Its FAQ calls it "a
from-the-ground-up modern successor to OpenLaszlo", which "had the core ideas remarkably early:
interfaces declared as trees, attributes connected by live constraints, declarative data binding,
compiled applications running in the browser".

What it adds is a compiler that checks the constraints. It reads each constraint's dependencies
itself, through the methods it calls, and when it can't follow a read it refuses to compile:

> A constraint reads specific things, and the compiler must be able to follow every one. When it
> cannot, that is a blocking compile error — DECLARE7001, the residue, meaning the part of an
> expression no static reading can name — rather than a silent fallback.

That is the answer to the AI question. A small language with one strict rule, and a compiler that
says what to change, is something a model can act on; React's dependency arrays are lists kept by
hand that nothing checks. Declare's own page is written in Declare, its demos include a zooming
calendar, a desktop with real windows and a million-issue tracker, and each opens for editing in
the browser.

David also ported the original OpenLaszlo compiler to TypeScript, as OpenLaszlo 5.0, and it
compiles the old LZX programs, byte for byte against 4.9, in the browser.

- [Declare](https://davidtemkin.github.io/declarelang/)
- [Declare on Hacker News (2026)](https://news.ycombinator.com/item?id=50622854)
- [OpenLaszlo 5.0, running](https://davidtemkin.github.io/openlaszlo-5.0/)

## Prototypes done right

In May 2018 Brian Harvey wrote that "even Self doesn't get prototyping OOP right", and that he had
talked Jens into prototypes only after reading Henry Lieberman's paper on how simple they are,
"if you don't try to turn it into class/instance in sheep's clothing":

> Every object can have both methods and local state variables. Instantiation and subclassing are
> exactly the same. This way, you can tinker interactively; you can make a dog sprite and putz
> around with it on the stage, giving it doglike behaviors, and then you can clone it to get
> another dog.

A clone can override some behaviors, a rottweiler rather than a cocker spaniel, and be cloned in
turn. In Snap!, if you want a class, you hide a sprite and it becomes the class of its clones.

- [Henry Lieberman, "Using Prototypical Objects to Implement Shared Behavior" (1986)](https://web.media.mit.edu/~lieber/Lieberary/OOP/Delegation/Delegation.html)

Don's answer described NeWS's object system, Owen Densmore's, where classes and instances are
PostScript dictionaries on the dictionary stack and properties move between class and instance at
run time, and HyperLook's object warehouse of scripted prototypes to copy from. Both were still
class-based underneath, with no live inheritance from prototypes, as Garnet and Apple's SK8 had.

## Tiles

When Don proposed Blockly for Micropolis in 2018, "Blockropolis", Alan pointed out that the blocks
editors had "sprouted from the original one I designed for Etoys more than 20 years ago now",
followed up mostly by Jens Mönig in Snap!. His advice: come up with "a special kid's oriented
language for your SimCity/Metropolis system and then render it in 'blocks'", and later, "For a
system like SimCity - especially with visible 'rules' - I think there is a better design that can
be thought up - with tiles but in a different form."

- [Etoys](https://en.wikipedia.org/wiki/Etoys_(programming_language))
- [GP Blocks (archived)](http://web.archive.org/web/20261021193506/https://gpblocks.org/)
- [Snap! in the Machine Room, driving Micropolis](https://hyperties.org/machine/applications/snap-micropolis/)

## Where MOOLLM stands

| Idea | In MOOLLM |
|---|---|
| Views as watchers that don't change what they view | [inside-out COM](../DIRECTORY-AS-IUNKNOWN.md#inside-out-com): interfaces are views onto visible state |
| Instance first, abstract later | [SELF-AND-MOOLLM.md](SELF-AND-MOOLLM.md): copy an object, change what differs |
| Prototypes without classes in disguise | [SELF-AND-MOOLLM.md](SELF-AND-MOOLLM.md), [LATENT-SPACE-INHERITANCE.md](LATENT-SPACE-INHERITANCE.md) |
| Users making their own views by construction | the webtop's views, and HyperCard's lesson |

↑ [object-system](README.md) · [COM-AND-ITS-FAMILY.md](COM-AND-ITS-FAMILY.md)
