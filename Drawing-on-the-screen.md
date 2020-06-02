Drawing in pSEngine is very easy. All you need is a `draw(drawer)` function in your object's class, which is automatically called by the engine. The `drawer` parameter of the function is an object of class `Drawer` with several member functions that allow us to create basic geometry, handle colors and strokes, and do some more complex operations.

# Basic geometry
Let's talk first about lines and ellipses:
- `line(x0, y0, x1, y1)` draws a line between the points _(x0, y0)_ and _(x1, y1)_. Make sure the `stroke()` option is set, or else you won't be able to see the line (we will talk about `stroke()` later).

# Strokes and colors

# More complex geometry