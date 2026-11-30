# Issue #18817 — the badge of a tangent constraint, before and after

The design is the one in the issue (`tái hiện tiếp tuyến.sc`): a rectangle on XY, a line `l5`
from the origin to the rectangle's top-right corner, and a circle `c1` resting on that line.
The line touches the circle at the point `p2`, which is held on both curves by the two
point-on-curve constraints `k5` and `k6`. The tangency `k7` ties the two curves.

The pictures are the app's own window, with the design open, `Sketch1` in edit and the view
straight down at the sketch plane (the top view), so the badges can be compared.

## Before (the pull request)

The badge of the tangency `k7` is drawn on the middle of each of its two curves, so it is
nowhere near the place where the line touches the circle: the circle's badge sits on the
circle's middle, on the horizontal line at the left of the circle, and the line's badge
sits on the middle of the diagonal line. The contact point itself carries only the two
point-on-curve badges.

- `before-window.png`: the whole window.
- `before-zoom.png`: the same window, cropped around the circle and magnified three times.

The engine says the same thing: `sketch.glyphs` reports the tangency at
`(52.358799101542026, 53.950912782545244)`, which is 15.167 mm from the contact point
`(65.84426454175502, 47.00912106516154)`.

## After (the pull request)

The tangency has one badge, on the point where the two curves touch, with the point-on-curve
badges around it.

- `after-window.png`: the whole window.
- `after-zoom.png`: the same window, cropped around the circle and magnified three times.

The engine says the same thing: `sketch.glyphs` reports the tangency at
`(65.84426454175502, 47.00912106516154)`, the contact point.
