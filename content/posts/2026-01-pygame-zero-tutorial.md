---
title: "Teaching kids to make games on a phone (in German)"
date: 2026-01-19
tags: [python, teaching, games, pygame-zero, android]
summary: "Thirteen German Pygame Zero examples for children with an Android phone, including a game where changing one digit makes the ball harder to catch."
---

Open
[Fang den Ball](https://github.com/mohaqeq/pygame-zero-tutorial/blob/HEAD/spiele/03_fang_den_ball.py)
and look for this line.

```python
faenger_breite = 80
```

You can shrink the catcher by changing the 80 to 40. It's not so easy to guess how much harder the ball
gets to catch, so try it and see.

I wrote my [German Python tutorial](https://github.com/mohaqeq/pygame-zero-tutorial) with this kind of
small experiment in mind. I wanted a child with an Android phone to be able to make a guess, change a
line and play again. Even on a phone keyboard, replacing an 8 with a 4 is easy.

## The ball moves on its own

In the game, a yellow ball drops towards a green rectangle. Tap the screen and the rectangle jumps under
your finger. Each catch adds a point and makes the next ball fall a little faster. Each miss sends the
score back to zero.

You can now restart the game and keep your hands off the screen. The first ball starts in the middle,
right above the catcher. You get a point without lifting a finger.

Which part of the program tells the ball to keep falling while we wait for the next tap?

The answer is [Pygame Zero](https://pygame-zero.readthedocs.io/), a framework that runs the game loop
for us. The loop keeps going between taps. To move the ball, `update()` changes its position by a few
pixels from one frame to the next and checks for a catch. The loop relies on our `draw()` function to
paint the new picture. Only the catcher needs to know about a tap. The function that handles a tap has
a curious name for a phone game. It’s called `on_mouse_down(pos)`.

## Thirteen programs in two parts

The
[first eight](https://github.com/mohaqeq/pygame-zero-tutorial/blob/HEAD/Tutorial_Teil1_Grundlagen.md)
programs use plain circles and rectangles in place of images. Part one begins with shapes and touch
input, which come together in *Fang den Ball*. The same shapes later become a box that jumps over
obstacles and another that flies through gaps. In ping pong we give the computer a paddle of its own. In
Breakout we add bricks. The last example draws buttons you can press.

I saved images and sound for
[part two](https://github.com/mohaqeq/pygame-zero-tutorial/blob/HEAD/Tutorial_Teil2_Bilder_und_Sound.md).
By that point, you already know how to get a moving box on the screen, even if a picture fails to load.
As the examples grow, the flying game comes back with a bird, and we collect coins, make a space
shooter, add effects to ping pong and finish with animation.

Once [Pydroid 3](https://play.google.com/store/apps/details?id=ru.iiec.pydroid3) and the Pydroid
repository plugin are installed, open Pip in Pydroid and install `pgzero`. For the instructions, start
in `Tutorial_Teil1_Grundlagen.md`, which is in German, as are the comments in the programs.

One last experiment in *Fang den Ball*. Set `faenger_breite = WIDTH` and leave the phone on the table.
Can the ball get fast enough to slip past the catcher?

Watch the score as the ball speeds up. Even when the ball jumps past the bottom of the screen in one
step, the game checks for a catch first. With the catcher as wide as the screen, every ball scores a
point. Try swapping the two checks in `update()` and see what happens.
