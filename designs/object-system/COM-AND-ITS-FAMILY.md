# COM and its family: what it was, what it grew into, and what it teaches

Microsoft's Component Object Model (COM) is a way for programs written in different languages to
make and use each other's objects. Don Hopkins has explained it on Hacker News several times since
2016: what it is, where it came from, how it compared with IBM's SOM, how Netscape's and Marimba's
Java toolkits answered it, and how Mozilla cloned it and then took the clone back out. This page
gathers those explanations, refined and brought up to date, with links to the originals.

MOOLLM's object system takes one idea from COM, objects with several interfaces, and implements
it differently. How is at the end.

## What COM is

COM is a formal way of using C++ vtables from C and other languages, so you can create and consume
components in any language, and call back and forth between them. It expresses a rational subset
of how C++ classes work and lay out in memory, in a way other languages can implement.

- [Virtual method table](https://en.wikipedia.org/wiki/Virtual_method_table)
- [Component Object Model](https://en.wikipedia.org/wiki/Component_Object_Model)

It was the outcome of the C / C++ / Visual Basic language wars at Microsoft.

## Born of a success disaster: VBX

Visual Basic versions 1 through 3, 16-bit, had a plug-in mechanism called VBX, Visual Basic
Extensions ([Visual Basic (classic)](https://en.wikipedia.org/wiki/Visual_Basic_(classic))). VBXs
were extremely popular and became a victim of their own success. A whole industry grew up around
them; people used them for things they weren't intended for, and wanted them from other languages
and frameworks, like Borland's. Microsoft had to do something about the success disaster of VBX,
so they invented COM.

Microsoft was moving from Win16 to Win32 at the time, so the 32-bit COM controls became OCXs, or
OLE Controls, later renamed ActiveX: because COM was so hard to search for, and to take the
spotlight away from Java with a new buzzword. Twenty years later, the question that started the
2016 thread was what COM is, because it is hard to search for.

## Macros in C, classes in C++

Microsoft brewed up ugly C macrology that let C programmers (or Visual Studio wizards) define COM
interfaces in header and implementation files that just happened to lay out memory exactly like
the vtables of C++ pure virtual classes. C++ programs used other ugly macros to declare actual C++
classes implementing COM interfaces. And Visual Basic programmers would ... do whatever it was
that Visual Basic programmers did.

## QueryInterface, aggregation and tear-offs

`IUnknown::QueryInterface` is essentially C++'s `dynamic_cast`: ask an object at run time whether
it supports an interface, and get that interface back. COM adds aggregation, which composes several
sub-objects into one instead of using monolithic inheritance, and tear-off interfaces, which create
an aggregated sub-object lazily, on demand, useful for callback interfaces.

- [IUnknown::QueryInterface](https://learn.microsoft.com/en-us/windows/win32/api/unknwn/nf-unknwn-iunknown-queryinterface(refiid_void))
- [dynamic_cast](https://learn.microsoft.com/en-us/cpp/cpp/dynamic-cast-operator)
- [Aggregation](https://learn.microsoft.com/en-us/windows/win32/com/aggregation)

## MFC and ATL

MFC, the Microsoft Foundation Classes, is a set of C++ wrappers around Win32, plus a huge framework
for GUI widgets and dialogs, and for wrapping rube-goldbergesque OLE Automation interfaces around
C++ classes. For some time it was the main way of implementing COM in C++, infamous for its
complexity: ugly macros, Hungarian notation and bizarre conventions.
([MFC](https://en.wikipedia.org/wiki/Microsoft_Foundation_Class_Library))

The Active Template Library, ATL, came later. C++ only, still necessarily quite ugly, but a more
elegant and powerful way of writing COM components without MFC, and with no baggage of supporting
C. It was popular for all kinds of Internet Explorer plug-ins.
([ATL](https://en.wikipedia.org/wiki/Active_Template_Library))

## OLE: the glue for Visual Basic

OLE is a layer of COM interfaces on top of COM, described in MIDL, the Microsoft Interface
Definition Language. It adds `IDispatch`, for looking up and invoking methods and properties by
name at run time, and variants: tagged unions for Visual Basic's data types, passed as parameters
to `IDispatch`. ([Variant type](https://en.wikipedia.org/wiki/Variant_type_(COM)))

OLE was the glue for putting COM components into the Visual Basic runtime, so it supported Visual
Basic's data types, calling conventions, and semantics such as indexed properties. Its IDL compiles
into binary type libraries, which generate C and C++ boilerplate and are served at run time for
reflection. It also had persistence, and a lot of user interface machinery: plugging components
and dialogs together, property sheets, editing and configuring controls.

## Dual interfaces: a fast path and a slow path

MIDL could declare dual interfaces: one component offering both an `IDispatch` interface taking
variants, and a lower-level COM interface taking primitive types. Visual Basic knew how to bind to
the fast typed interface when it could, instead of going through the slow, generic, dynamic one.
([Dual interfaces and ATL](https://learn.microsoft.com/en-us/cpp/atl/dual-interfaces-and-atl))

## DCOM: off the deep end

IDL also described DCOM's interfaces, for remote procedure calls in process and across the
network, parameter marshalling, and all kinds of other bizarre stuff. DCOM is where COM went off
the deep end.

- [Distributed COM](https://en.wikipedia.org/wiki/Distributed_Component_Object_Model)
- [Marshalling](https://en.wikipedia.org/wiki/Marshalling_(computer_science))

At its core COM was a simple and ingenious idea that elegantly solved real problems. It grew into
something extremely complex that tried to solve many unrelated problems, needed a massive amount of
tooling, and depended on Visual Studio and Win32.

## COM vs SOM

IBM's System Object Model, SOM, was COM's rival, from OS/2 and OpenDoc. IBM published a comparison
of the two, last updated in July 1994, which was somewhat misleading. Don Box answered it with
"The Component Object Model and Some Other Model: a comparison of technologies revisited yet
again", archived in January 1999. Box also wrote *Essential COM*, of which Charlie Kindel at
Microsoft said "Nobody explains COM better than Don Box."

- [IBM's comparison (1994)](https://web.archive.org/web/19990117055950/http://www.developer.ibm.com/library/ref/SOM_vs_COM_Summ.html)
- [Don Box's answer](https://web.archive.org/web/19990127184653/http://www.develop.com/dbox/COM_vs_SOM_Summ.htm)
- [IBM System Object Model](https://en.wikipedia.org/wiki/IBM_System_Object_Model)
- [Don Box](https://en.wikipedia.org/wiki/Don_Box)

This isn't advocacy for COM. It's interesting and useful to know where it came from, how it
evolved, what layers were built on it, and how it compared with the alternatives when it was
designed. It is still widely used, and probably will never go away.

## 1996: plug-ins, IFC and Bongo

At Interval Research in 1996, Don surveyed the component, plug-in, toolkit and framework technology
of the time. The survey's "Somebody Else's Problems" page lists what others were solving: the
component object framework (OpenDoc, OLE, COM), distributed objects (CORBA, Electric Communities),
application frameworks, languages, multimedia libraries, garbage collection, window system
toolkits, and the pointless standard problem (VRML, COSE).

- [An Overview of Plug-In Technology, circa March 1996](https://donhopkins.com/home/interval/pluggers)
- [Somebody Else's Problems](https://donhopkins.com/home/interval/pluggers/problems.html)
- Notes on [Win32](https://donhopkins.com/home/interval/pluggers/win32.html),
  [COM](https://donhopkins.com/home/interval/pluggers/com.html),
  [OLE](https://donhopkins.com/home/interval/pluggers/ole.html),
  [OLE Controls](https://donhopkins.com/home/interval/pluggers/olecontrols.html) and
  [ActiveX](https://donhopkins.com/home/interval/pluggers/activex.html)

1996 was the year Sun announced JavaBeans as its answer to ActiveX, and Netscape said it would
rewrite Navigator in Java. Netscape's Internet Foundation Classes, IFC, were written by former NeXT
developers and resembled NeXTStep. Marimba, founded by members of the original Java team, made
Bongo, a user interface editor like HyperCard for Java, written by Arthur van Hoff, who wrote AWT,
and before Java wrote HyperLook for NeWS, in PostScript. Don's comparison of the two also takes in
ActiveX, OLE, COM and MIDL, and the JavaBeans, J++, CORBA and OpenDoc politics.

- [IFC vs Bongo (1996)](https://donhopkins.com/home/interval/ifc-vs-bongo.html)
- [HyperLook, the Machine Room's emulated NeWS workstation](https://hyperties.org/machine/systems/news-workstation/)

## ActiveX on the Mac

Microsoft ported ActiveX to the Mac with ATL and Metrowerks CodeWarrior to build Internet Explorer
for Mac, which was by far the best browser on the Mac at the time. Few third parties used ActiveX
on the Mac, except Don and a few other crazy people.
([Internet Explorer for Mac](https://en.wikipedia.org/wiki/Internet_Explorer_for_Mac))

## The knock-offs: MOA and XP/COM

It became fashionable to make portable COM knock-offs that solved some (hopefully fewer) of the
same problems but were incompatible with COM and its tooling, which rather missed COM's main
points. Macromedia made MOA, the Macromedia Open Architecture, the plug-in mechanism of Director's
Xtras. Mozilla made XP/COM, for components in Mozilla, Firefox and XULRunner, written in C++ or
JavaScript, with its own IDL and tooling and many of COM's problems.

- [MOA (archived)](http://web.archive.org/web/20130403065655/http://www.adobe.com:80/support/xtras/info/moa.html)
- [XPCOM](https://en.wikipedia.org/wiki/XPCOM)

## DeCOMtamination and outparamdelling

Don's unpublished Medium draft of 31 May 2018, "PONE is COMPONENT without COM or NT", carries a Programmer General's
Warning: "Use of Microsoft COM or Derivatives Like Mozilla XPCOM May Lead to Chronic
OverCOMplexity, and Require Treatment by a Strict Regimen of DeCOMification, DeCOMtamination and
Outparamdelling!" In his words, "At first, Mozilla was quite COMpassionate, but they
overCOMpensated, and later became quite COMophobic."

The cost was real. XPCOM adds a lot of code for marshalling, and in the Netscape era it was used
for internal interfaces that didn't need it. That bloat was a key reason Apple forked KHTML rather
than Gecko in 2001 to make WebKit, for Safari. COM, as Don puts it, permeates a code base "with well
intentioned but inconvenient COMventions about data types, parameter passing, return values, error
codes, exceptions, interface definition languages, and Rube Goldberg-esque heaps of tooling",
requiring "yet another IYakShavingFactoryManagerEnumeratorRepository".

Mozilla's meta-bug 105431, "DeCOMtamination tasks", tracked seventeen years of removing interface
layers that weren't needed.

**Why outparamdelling.** A COM method must return an error code, so anything else it returns has
to come back through a pointer argument, an "out param". Outparamdelling deletes the out param and
returns the result directly, which became possible once Firefox's code could use exceptions and
`nsresult` methods could return `void`. Hence "the joyous act": it frees a programmer from the
"stifling restrictions of COMformity".

- [Bug 105431, DeCOMtamination tasks](https://bugzilla.mozilla.org/show_bug.cgi?id=105431)
- [Outparamdel, on MozillaWiki](https://wiki.mozilla.org/Outparamdel)
- [Ars Technica's interview with Scott Collins of Mozilla (2004), on XPCOM's overuse](https://arstechnica.com/information-technology/2004/06/collins-interview/2/)
- [CNET, "Apple snubs Mozilla" (2003, archived)](http://web.archive.org/web/20150610215606/http://news.cnet.com/2100-1023-980492.html)
- [Ars Technica, why Mozilla is committed to Gecko (2008)](https://arstechnica.com/information-technology/2008/09/mozilla-committed-to-gecko/)
- [Mozilla's deCOMification bugs](https://bugzilla.mozilla.org/buglist.cgi?query_format=specific&order=relevance+desc&bug_status=__all__&product=&content=decomify&comments=0&comments=1)
- [Taras Glek, "Outparams, take 2" (2007, archived)](https://web.archive.org/web/20160416213350/http://taras.glek.net/blog/2007/08/06/outparams-take-2/)
- [Exceptions in Gecko, on MozillaWiki](https://wiki.mozilla.org/Exceptions)

Mozilla didn't go nearly as far down the rabbit hole as Microsoft, and later backtracked, in an
effort with two terms of art: deCOMification, or deCOMtamination, removing XP/COM interfaces from
Gecko's internals, and outparamdelling, turning COM-style out parameters back into return values.
Since then, Firefox 57 (2017) dropped the legacy add-ons that were built on XPCOM and XUL, in favor
of WebExtensions.

- [Gecko:DeCOMtamination](https://wiki.mozilla.org/Gecko:DeCOMtamination)
- [An example of outparamdelling, bug 455943](https://bugzilla.mozilla.org/show_bug.cgi?id=455943)
- [Taras Glek's deCOMtamination posts](https://blog.mozilla.org/tglek/category/decomtamination/)

## WebAssembly is on the same road

In 2016 Don's conclusion was: "At this point in history, I think it's best to skip the 'component
technology' middleman and integrate extensions directly into the JavaScript engine itself." In
2019 he added that WebAssembly was going through a similar evolution, and might benefit from the
lessons of COM and SOM. It now has a component model of its own, with an interface language (WIT),
interface types and canonical ways to pass values across: the same problems, met again.

- [The WebAssembly Component Model](https://component-model.bytecodealliance.org/)

## What it inspired in MOOLLM

MOOLLM takes COM's central idea: an object has several interfaces, a caller asks for the one it
wants, and the interfaces share the object's state. The bar in an adventure is a room and also a
business, and both read the same inventory, the way COM's aggregated interfaces share one object.

The mechanism is different, and so is how interface, state and representation are divided:

- **COM hides the state.** An interface is a table of functions in memory; the implementation
  class behind it keeps its data private, reached only through those functions.
- **MOOLLM shows the state.** An object is a directory, its state is the files in it, and an
  interface is a file that says what the directory is (ROOM.yml, CHARACTER.yml, SKILL.md).
  QueryInterface is asking whether the file is there. Interfaces are views onto visible state:
  inside-out COM.
- **The representation is text.** YAML and Markdown, read by programs and by a model alike,
  versioned in git, inspected with `ls` and `cat`. There are no vtables, GUIDs, registry or IDL
  compiler, because those tooling dependencies are what sank COM.
- **Parents, not classes.** Objects inherit as in Self, by copying prototypes and delegating to
  parents, some of which are names the model already knows, rather than from COM's classes.

| From COM | Where it lands |
|---|---|
| `QueryInterface`, aggregation over inheritance, tear-offs | [DIRECTORY-AS-IUNKNOWN.md](../DIRECTORY-AS-IUNKNOWN.md#comole-background) |
| Dual interfaces: a fast typed path and a slow dynamic one, from one declaration | [DIRECTORY-AS-IUNKNOWN.md](../DIRECTORY-AS-IUNKNOWN.md#dual-interfaces-a-fast-path-and-a-slow-path-from-one-declaration) |
| Several interfaces sharing state; the directory as the object, inside out | [DIRECTORY-AS-IUNKNOWN.md](../DIRECTORY-AS-IUNKNOWN.md#inside-out-com), [SELF-AND-MOOLLM.md](SELF-AND-MOOLLM.md) |
| VBX to DCOM: how a simple idea grows too complex | [DIRECTORY-AS-IUNKNOWN.md](../DIRECTORY-AS-IUNKNOWN.md#how-com-grew-too-complex-and-the-limit-that-sets-for-moollm) |
| Skip the middleman, integrate into the JavaScript engine | [SELFISH-COM-IMPLEMENTATION.md](../../kernel/SELFISH-COM-IMPLEMENTATION.md#why-javascript-not-wasm) |
| The cost of tooling: MIDL, type libraries, GUIDs, the registry | [DIRECTORY-AS-OBJECT.md](../../kernel/DIRECTORY-AS-OBJECT.md#what-we-skip) |
| A name you can't search for can't be found | [sources/2016-com-synopsis.md](sources/2016-com-synopsis.md#the-name-defeated-two-attempts-to-fix-it) |

## The originals on Hacker News

| Date | Thread | Comment |
|---|---|---|
| 17 November 2016 | Visual Studio for Mac Preview | [What COM is](https://news.ycombinator.com/item?id=12975257), archived verbatim in [sources/2016-com-synopsis.md](sources/2016-com-synopsis.md) |
| 6 May 2019 | Netscape's Internet Foundation Classes (1996) | [IFC, Bongo and the 1996 survey](https://news.ycombinator.com/item?id=19837817) |
| 24 June 2019 | COM vs SOM (1999) | [Don Box, IBM, and the lessons for WebAssembly](https://news.ycombinator.com/item?id=20266627) |
| 28 March 2020 | Is there any code in Firefox that comes from Netscape Navigator? | [deCOMification and outparamdelling](https://news.ycombinator.com/item?id=22708241) |

↑ [object-system](README.md)
