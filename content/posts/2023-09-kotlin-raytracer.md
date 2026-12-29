---
title: "Ray Tracing in One Weekend, in Kotlin"
date: 2023-09-27
tags: [kotlin, graphics, side-project]
summary: "The ground is a sphere, the sky is a gradient, and I give the thread pool 500 jobs per pixel. Notes from my Kotlin version of Peter Shirley’s ray tracer."
---

The ground in this picture is a sphere. Its radius is 1,000 and its centre is 1,000 units below the origin.
You can see just enough of the top to mistake it for a flat surface.

![Glass, metal and matte spheres on the curved surface of a much larger sphere](https://github.com/mohaqeq/kotlin-raytracer/blob/8445ffff596c9a8a97093838ba22b4fc34573e8b/FirstBookFinalScene.png?raw=true)

I like this shortcut in Peter Shirley's [*Ray Tracing in One Weekend*](https://raytracing.github.io/).
By the time you need a ground plane, you've already written all the code to draw it.

I followed the first book in [Kotlin](https://github.com/mohaqeq/kotlin-raytracer). The book uses C++, but
very little changes on the page. Here's the whole calculation for a point along a ray in `Ray.kt`.

```kotlin
fun at(t: Double) = origin + t * direction
```

Kotlin lets me define multiplication and addition on vectors. The order of the terms matters to me here.
I can put the equation in the book next to the line in the program and read both from left to right.

## Where the colour comes from

Take a ray from `Camera.kt` and follow it through the gap between two of the little spheres. If it misses
everything, `Ray.color` looks at how far up the ray points and blends white into blue. That's the sky.

If the ray hits the ground, `Sphere.kt` has done the same intersection calculation it would do for a marble.
The `Hittable` code keeps the closest hit. A `Collision` records the point, the surface normal, which face
we hit and the material. From here on, the size of the sphere hardly matters.

The grey ground has a Lambertian material, so the next ray heads off in a random direction above the surface.
Metal reflects it, with a little fuzz if you like. Glass can reflect it or let it through. All three implement
the same interface in `Material.kt`. On each bounce, `Ray.color` calls itself with one fewer bounce left.

## Half a billion samples

At 1,200 by 800 pixels and 500 samples per pixel, the camera sends out **480 million rays** before we count
a single bounce. The samples land at slightly different positions within a pixel. The camera also samples
its aperture to get the blur in the foreground. Turn down `pixelSamples` in `Main.kt` and you can see the
grain that all that averaging removes.

The obvious unit of work here is a pixel. It's even one of the examples in Wikipedia's list of
[embarrassingly parallel problems](https://en.wikipedia.org/w/index.php?oldid=1057796455).

> In computer animation, each frame or pixel may be rendered independently (see parallel rendering).

I split up the work *inside* a pixel. The
[threaded version](https://github.com/mohaqeq/kotlin-raytracer/blob/HEAD/src/main/kotlin/Main.kt) submits
one job per sample to a fixed pool sized to the available processors. It waits for all 500 results, averages
the colours, applies the gamma correction and writes one RGB triple. Only then does it move on to the next pixel.

I wonder how much time goes into scheduling those jobs. A whole row per job would make an interesting
comparison. I haven't timed the two versions.

```bash
./gradlew run
```

The output is `image.ppm`. It's plain text, so even without a PPM viewer you can open it and inspect the
header and the first few pixels. For the original, single-threaded loop, check out
[`v1.0`](https://github.com/mohaqeq/kotlin-raytracer/releases/tag/v1.0).
