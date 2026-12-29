---
title: "Ray Tracing in One Weekend, in Kotlin"
date: 2023-09-27
tags: [kotlin, graphics, side-project]
summary: "A giant sphere for the ground, a gradient for the sky and one thread pool job for each sample. How my Kotlin port of Peter Shirley’s first ray tracing book fits together."
---

The ground in this picture is part of a sphere with a radius of 1,000 units. Its centre lies 1,000 units
below the origin. All the camera sees of it is a small cap at the top, which passes for a flat surface.

![Glass, metal and matte spheres on the curved surface of a much larger sphere](https://github.com/mohaqeq/kotlin-raytracer/blob/8445ffff596c9a8a97093838ba22b4fc34573e8b/FirstBookFinalScene.png?raw=true)

Using a giant sphere as the floor is a shortcut I like in Peter Shirley's
[*Ray Tracing in One Weekend*](https://raytracing.github.io/). By the time you need a floor for the
marbles, you already have the code to draw one.

I worked through the first book in [Kotlin](https://github.com/mohaqeq/kotlin-raytracer). Very little
changes in the translation from C++. In `Ray.kt` the calculation for a point along a ray fits on one
line.

```kotlin
fun at(t: Double) = origin + t * direction
```

Kotlin lets me define addition and multiplication for vectors. What I like about this line is the order
of the terms. Put it beside the equation in the book and you can read the two from left to right, term
for term.

## Where a pixel gets its colour

A ray from the camera passes through the gap between two small spheres. If it misses everything behind
them, `Ray.color` blends white into blue according to how far up the ray points. That takes care of the
sky without adding another object to the scene.

For a ray that hits the ground, `Sphere.kt` does exactly the same calculation as for a marble. Of all
the intersections along the ray, the `Hittable` code keeps the closest. The resulting `Collision` holds
the point, the surface normal, the face we hit and the material. From here on we can work from that
record.

A Lambertian surface like the grey ground scatters the ray, and the next ray heads off in a random
direction above it. With metal I can vary the fuzz of the reflection. At a glass surface the ray can
either bounce off or pass through. In `Material.kt`, all three materials implement one shared interface.
This step repeats on each bounce, as `Ray.color` calls itself with one fewer bounce left.

## Half a billion rays from the camera

At 1,200 by 800 pixels, the camera sends out **480 million rays** at 500 samples per pixel, all before
we count a single bounce. Each sample lands at a slightly different position within its pixel. The
camera in `Camera.kt` also samples its aperture, which gives the foreground its blur. Turn down
`pixelSamples` in `Main.kt` and you can see how grainy the picture gets.

A pixel in this renderer needs nothing from its neighbours. It's an embarrassingly parallel problem, and
a natural way to divide up the work would be to give each worker a different part of the picture.

Instead, I split up the work *inside* a pixel. The
[threaded version](https://github.com/mohaqeq/kotlin-raytracer/blob/HEAD/src/main/kotlin/Main.kt) sends
one job per sample to a fixed pool, with the pool size tuned to the available processors. Once all 500
results are back, it averages the colours, applies the gamma correction and writes one RGB triple. It is
only then that the loop moves on to the next pixel.

How much of the render time goes into scheduling those 500 little jobs for every pixel? I'd like to
compare it with a version that gives each worker a whole row. I haven't timed that yet.

```bash
./gradlew run
```

On disk, the result is `image.ppm`, a plain-text image file. Even without a PPM viewer you can open it
and inspect the header and the first few pixels. The original single-threaded loop is in
[`v1.0`](https://github.com/mohaqeq/kotlin-raytracer/releases/tag/v1.0).
