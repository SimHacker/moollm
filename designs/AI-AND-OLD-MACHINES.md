# AI and old machines: where I stand

Don Hopkins, December 2026, after watching
[Does AI Belong in Retro Game Development?](https://www.youtube.com/watch?v=K7wx1vioCN0), hosted by
Asaf Saar, with Adam Wacławski, Jonathan Adar and Javier A. Rivera.

**AI belongs in this hobby when somebody answers for the result.** Say what you used it for. Credit
the people whose work it came from. Test it before you hand it to anyone. Then let people judge the
thing itself. And any community can decide what it wants to accept.

## What I use it for

In 1969 Heinz Lemke, Neil Wiseman and John Hiles made PIXIE, a drawing program for the PDP-7 at
Cambridge, with one of the earliest radial menus. I've been working on pie menus since the 1980s, so
I wanted to try theirs. Heinz had saved a listing from 1972. I didn't have a PDP-7, so Claude and I
wrote an emulator that runs in the browser, and got his program running on it.

Heinz tried it, and told me that pointing with a mouse is much slower than his light pen was. None of
our tests could have told me that. He could, because he was there.

Heinz is 85, and still busy running [CARS](https://cars-int.org/), the international congress on
computer assisted radiology and surgery, which meets in Berlin next June. Javier said on the panel
that [we're on borrowed time](https://www.youtube.com/watch?v=K7wx1vioCN0&t=2996s), and he wants to
enjoy a game now, "not after I'm dead". I'm with him. We're all mortal, and we want what we loved
and worked hard on to be there for the people who come after us. He wants to hand on his
["information and love to other generations"](https://www.youtube.com/watch?v=K7wx1vioCN0&t=4948s),
and so do I.

That's why I'm in a hurry: I want people to have their software back while they can still use it and
tell us what we got wrong.

I learned PDP-7 assembly along the way, and fell in love with the machine. Then Mitch Bradley, who
created Open Firmware, wrote a Forth for it with Claude. In
[his talk](https://www.youtube.com/watch?v=k2pwJ294r8o&t=595s) he tells how Claude looked at his own
Forths for ideas and wrote tests to check its work, while he made the decisions.

## Where I agree with the critics

- **Ordering a pizza doesn't make you a chef.** Adam's right. I say that as somebody who worked on
  pizza ordering software at Sun, and has spent decades on the best way to slice a pie. If Claude did
  the cooking, say so.
- **Untested ports are a chore for everybody else.** Jonathan tried some from a batch of fifty, found
  they didn't work, and took the post down. I would have too. Making something got cheap. Checking it
  didn't, and that's the part you owe people.
- **Learning how the machine works is the fun of it.** If you use AI to skip that, you're missing the
  best part. I use it to get there. Jonathan's using it to relearn 6502 assembly.
- **Who agreed to the training, and who got paid?** That's a fair question, and my answer only covers
  my own work. I published pie menus instead of patenting them because I wanted everybody to use them.
  I can't make that choice for anyone else.

## Where I don't

Jonathan told [a story](https://www.youtube.com/watch?v=K7wx1vioCN0&t=3048s) about an Apple II
programmer who wrote his own language, and wrote a game in it, and had the whole thing called slop
because the ad had AI art. If you've seen the ad, review the ad. What did you learn about the
language?

"AI slop" is a fine verdict on something you've looked at. Playing it counts as looking. So does
reading the source: you don't have to run a program to find a bug in it.

I got this wrong myself. I commented on the panel before I'd watched it, and told people not to
criticize what they hadn't tried.

## What would change my mind

If people who use AI on these machines end up knowing less about them, and the people who know them
best quit, then it's hurting the thing I love. That's worth finding out instead of arguing about.

Here's a small test. In the discussion after the panel, somebody typed twenty bytes of 6502 machine
code from memory:

```
300: A9 DE 20 DA FD A9 AD 20 DA FD A9 BE 20 DA FD A9 EF 20 DA FD
```

Give a beginner those bytes and an AI to ask. Then take the AI away. Can they say what it prints,
change it to print something else, and tell you why the address looks backwards? If they can, it
taught them something. If they can't, it didn't.

## What I'd like to know

- **Adam:** what rules would make an AI-assisted demo competition worth watching?
- **Jonathan:** what would have to come with a port for you to be glad to see it?
- **Javier:** when your old floppies still worked in that IIc, what came back to you?
- **Asaf:** what did flying your helicopter yourself tell you that the tests didn't?
- **Anyone who says no:** what have you seen done with AI that came closest to changing your mind?

## Look for yourself

- [PIXIE and Forth on the PDP-7](https://www.youtube.com/watch?v=lo8kdY-5i6c)
- [My demo for Forth Day](https://www.youtube.com/watch?v=I-Rf3XP_D0g)
- [Mitch Bradley's talk and mine](https://www.youtube.com/watch?v=k2pwJ294r8o)

Tell me what's wrong with any of it. I'd rather hear it from somebody who looked.

*I used Claude to draft this from my notes and what I've said about it before. I answer for it.*
