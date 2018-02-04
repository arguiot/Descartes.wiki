# `.init()`
```
.init(width, height, type)  
  width: Int  
  height: Int  
  type: png, jpg, svg, pdf
```  


The `init` function will create a canvas 2d context that will be used to draw everything.

> ⚠️ For `svg` and `pdf`, make sure you installed `cairo` with `--enable-svg=yes` or `--enable-pdf=yes`

## Example
```js
d.init(2000, 2000, "png") // creates a canvas of width 2000px and height 2000px, and will render the image as a PNG
```
# `.scale`
This is a global Descartes variable. Basically, it will zoom in (or out) by a given integer.

## Example
```js
d.scale = 800 // zoom 800x
```
# `.grid()`
```
.grid(unit=1, color="grey")
  unit: Square width (in Descartes unit)
  color: The grid color
```
Will draw a grid
## Example
```js
d.grid(10, "black")
```

# `.drawAxis()`
```
.drawAxis(x="auto", y="auto", color="black")
  x: Will set the X value of the mainVector variable, if set to auto, will take the center
  y: Will set the Y value of the mainVector variable, if set to auto, will take the center
  color: The axis color
```
Will draw axis on the plane, and will set the `mainVector` variable to a given point.
## Example
```js
d.drawAxis("auto", "auto", "white")
```
# `.center()`
```
.center()
```
Will center the image by setting the `mainVector` to half of the width, and half of the height.  
Similar to `.drawAxis("auto", "auto", "black")`, but without drawing the axis