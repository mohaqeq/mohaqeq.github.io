---
title: "A berth planning board as a native web component"
date: 2026-01-04
tags: [typescript, web-components, lit, ui, logistics]
summary: "Drag a vessel sideways and it moves along the quay. Drag it down and it arrives later. How I made those two edits work in a Lit custom element."
---

A ship due to leave at six has to stay until eight. The next ship is due at seven. Is there a problem?

It depends on how much of the quay each ship needs. If you have the
[demo](https://berthing.netlify.app/) open, look across the top for the berths and the bollards, the posts
where the lines are tied. Time runs down the page. Put a finger on seven o'clock and follow that line
across the board. You can see which stretches of quay are still free.

I built [berthing-schedule](https://github.com/mohaqeq/berthing-schedule) so a planner could try a different
arrangement right there on the chart.

## Where a ship can go

In the discrete version of the scheduling problem, a berth number tells you where to put the ship.[^berth]
On the board I wanted to slide a vessel along the same berth. A vessel call has a bollard at each
end. The distance between them gives the box its width, just as the time between arrival and departure
gives it its height. I can use the same coordinates to block off a stretch of quay for maintenance.

Try dragging an unlocked vessel sideways. The component converts the distance your mouse travelled into
metres along the quay and looks up the nearest bollard for each end. Drag down instead and both times move,
rounded to the hour. If the voyage includes times for anchoring, starting work and unberthing, those move
with it.

For the ship that's leaving two hours late, grab the bottom edge. The arrival stays put. Now you can see
whether moving the *next* ship a few bollards along would help.

## The font size matters

Try the demo's zoom slider, which goes from 0.5× to 2×. All `setZoom` does after checking the range
is change the font size. The board measures the quay in `em` per metre and the timeline in `em` per hour.
At 1× the font is 14 pixels and the demo allows two `em` per hour. Dragging 28 pixels down moves a vessel
one hour. Double the zoom and the same hour takes 56 pixels.

The drag handlers read the computed font size. Otherwise the chart would look fine at twice the size
and the ship would move twice as far as the pointer.

## Putting it in a page

The host page uses a single `<berthing-schedule>` element. It supplies the berths, bollards, time range,
calls and lock settings through properties, and listens for events. The demo logs those events as you edit,
scroll or use the keyboard. CSS custom properties control the colours.

I used [Lit](https://lit.dev/) to put the pieces together. The `quay-panel` and `timeline-panel` each follow
one direction of scrolling. The `corner-box` stays still, and the `vessel-box` elements move over the
`grid-lines`. Keeping the headers separate made it much easier to see which panel was out of step.

To run the demo locally, start Vite from the checkout.

```bash
npm install
npm run dev
```

`npm run build` produces the component bundle. The TypeScript target is ES2022.

[^berth]: “In the discrete problem, the quay is viewed as a finite set of berths.”
    Wikipedia contributors, [Berth allocation problem](https://en.wikipedia.org/w/index.php?oldid=1042976528).
