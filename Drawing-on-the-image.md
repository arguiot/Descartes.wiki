# `.points()`
```
.points(points, size=5, color = "black")
  points: All points in a JSON object like { x1: y1, x2: y2, ... }
  size: The size of each point in pixels
  color: The color of the points.
```
This will draw given points on the graph.
## Example
```js
d.points({
  1: 2,
  3: 4
})
```
# `.plot()`
```
.plot(points, width=5, color = "black")
  points: All points in a JSON object like { x1: y1, x2: y2, ... }
  width: The width of the line in pixels
  color: The color of the line.
```
This is pretty similar to `.points()`, but instead of points, it will draw a line.

> ⚠️ If you want to plot a TheoremJS function, use `.plotF()` instead
## Example
```js
d.plot({
  1: 1,
  2: 4,
  3: 9
})
```

# `.plotF()`
```
.plotF(f, width = 2, color = "black")
  f: The TheoremJS function object
  width: The width of the line
  color: The color of the line
```
This will plot a TheoremJS function.
## Example
```js
d.plotF(t.f("x ** 2"), 2, "white")
```
# `.clear()`
```
.clear()
```
It will basically clear the entire canvas.
## Example
```js
d.clear()
```