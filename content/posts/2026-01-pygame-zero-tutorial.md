---
title: "Teaching kids to make games on a phone (in German)"
date: 2026-01-19
tags: [python, teaching, games, pygame-zero, android]
summary: "In Fang den Ball, changing 80 to 40 makes the game harder. It’s one of thirteen Python examples children can edit and play on an Android phone."
---

Open [Fang den Ball](https://github.com/mohaqeq/pygame-zero-tutorial/blob/HEAD/spiele/03_fang_den_ball.py)
and find this line.

```python
faenger_breite = 80
```

Change the 80 to 40. How much harder is it to catch the ball now?

That's the kind of exercise I had in mind when I wrote my
[German Python tutorial](https://github.com/mohaqeq/pygame-zero-tutorial). I wanted a child with an Android
phone to be able to make a guess, change a line and play again. Even on a phone keyboard, typing two digits
is easy enough.

## Try keeping your hands off the screen

A yellow ball drops towards a green rectangle. Tap the screen and the rectangle jumps under your finger.
Catch the ball and you get a point. The next ball falls a little faster. Miss one and you're back to zero.

Now start the game again and don't touch anything. The first ball starts in the middle, right above the
catcher. You get a point for doing absolutely nothing.

Where in the program did we tell the ball to keep falling while we wait for the next tap?

[Pygame Zero](https://pygame-zero.readthedocs.io/) runs the game loop for us.[^loop] In `update()` the ball falls a
few pixels and the game checks for a catch. In `draw()` we paint the new picture. Only the catcher needs
to hear about a tap, which arrives in a function with the slightly odd name `on_mouse_down(pos)`.
There's no mouse on the phone.

## Thirteen small programs

The [first eight](https://github.com/mohaqeq/pygame-zero-tutorial/blob/HEAD/Tutorial_Teil1_Grundlagen.md)
use circles and rectangles. We draw shapes, try touch input and put the two together in *Fang den Ball*.
Then we make a box jump over obstacles and another fly through gaps. Ping pong gets a computer opponent,
Breakout gets bricks, and the last example shows how to draw buttons you can press.

I saved images and sound for [part two](https://github.com/mohaqeq/pygame-zero-tutorial/blob/HEAD/Tutorial_Teil2_Bilder_und_Sound.md).
By then, if a picture fails to load, you already know how to get a moving box on the screen. We revisit
the flying game with a bird, collect coins, make a space shooter, add effects to ping pong and finish
with animation.

To follow along, install [Pydroid 3](https://play.google.com/store/apps/details?id=ru.iiec.pydroid3)
and the Pydroid repository plugin. Open Pip in Pydroid and install `pgzero`. The German instructions
start in `Tutorial_Teil1_Grundlagen.md`, and the programs have German comments too.

One more thing to try in *Fang den Ball*. Set `faenger_breite = WIDTH` and leave the phone on the table.
Can the ball ever fall fast enough to get past the catcher?

Watch the score as the ball speeds up. Even if it jumps past the bottom of the screen in one step,
the game checks for a catch first. With a catcher that wide, every ball scores a point. Now try
swapping the two checks in `update()`.

[^loop]: In the words of the [Wikipedia article on game programming](https://en.wikipedia.org/w/index.php?oldid=1049193917),
    “The game loop allows the game to run smoothly regardless of a user's input or lack thereof.”
