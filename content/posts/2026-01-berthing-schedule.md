---
title: "A berth planning board as a native web component"
date: 2026-01-04
tags: [typescript, web-components, lit, ui, logistics]
summary: "A Lit custom element for berth planning, with distance across the page and time down it. Changing the font size scales both axes."
---

A ship due to leave at six now has to stay until eight, and the next ship is due at seven. Can they both
be there at seven?

It depends on how much of the quay each ship takes up. In the [demo](https://berthing.netlify.app/),
time runs down the page. Across the top are the berths and the bollards, the posts to which the ships
are tied. Follow the line for seven o'clock across the board to see which stretches of quay are free.

I built [berthing-schedule](https://github.com/mohaqeq/berthing-schedule) so that a planner can try a
different arrangement right there on the chart.

## Where a vessel sits on the quay

If you divide the quay into fixed slots, a berth number tells you where to put the ship. On the board, I
wanted to be able to slide a vessel along the same berth. A vessel call has a bollard at each end, which
fixes where the ship sits along the quay. The width of each box shows the distance between those two
bollards, just as its height shows the time from arrival to departure. I use the same coordinates to
block off a stretch of quay for maintenance.

As a first test, drag an unlocked vessel sideways. The component turns the distance your mouse travelled
into metres along the quay and then finds the nearest bollard for each end. A downward drag shifts both
arrival and departure, rounding each to the hour. The voyage can also carry times for anchoring,
starting work and unberthing, and those move with it.

For the ship leaving two hours late, drag just the bottom edge. Its arrival stays put. Now you can see
whether moving the *next* ship a few bollards along would help.

## Zoom is a font size

The demo also has a zoom slider, which runs from 0.5× to 2×. After checking the range, `setZoom` changes
just one thing, the font size. The board measures the quay in `em` per metre and the timeline in `em`
per hour. At 1×, the font is 14 pixels and the demo allows two `em` per hour. Because of this, a drag of
28 pixels down moves a vessel by one hour. At double the zoom, the same hour takes 56 pixels.

The drag handlers read the computed font size too. Without that step, the chart would look fine at twice
the size, and the ship would move twice as far as the pointer.

## The element in a host page

The host page holds a single `<berthing-schedule>` element, which draws the whole board. The page sets
the berths, bollards, time range, calls and lock settings through properties, and listens for the events
that come back. The demo also logs those events as you edit, scroll or use the keyboard. The colours
come in through CSS custom properties.

I put the pieces together with [Lit](https://lit.dev/). The `quay-panel` and `timeline-panel` each track
one direction of scrolling. In the corner, the `corner-box` stays still, while the `vessel-box` elements
move over the `grid-lines`. I kept the headers separate, because that made it much easier to see which
panel was out of step.

The demo runs locally on Vite, which you start from the checkout.

```bash
npm install
npm run dev
```

Run `npm run build` to produce the component bundle. The TypeScript target is ES2022.
