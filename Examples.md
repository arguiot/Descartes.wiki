# Modular Multiplication Around a Circle
Here, we'll be trying to do something like that:
![MMOC - 6](https://cdn.rawgit.com/arguiot/Descartes/d8abc585/assets/mmoc.png)

Fisrt, let's require all our modules:
```js
const t = require("theorem.js") // importing TheoremJS
const d = require("descartes.js") // importing Descartes
```
After, let's create our image:
```js
d.init(2000, 2000, "png") // create a png image of 2000x2000

d.scale = 800 // zoom 800x

d.center() // will put O in the midle of the image
```

And now, let's just draw everything:

```js
function genMMOC(l, n = 10) {
	const g = t.drawCircularPoints(n)

	const gX = Object.keys(g).map(x => parseFloat(x))
	const gY = Object.values(g).map(x => parseFloat(x))
	d.points(g, 5)

	for (var i = 0; i < n; i++) {
		let p = {}
		p[gX[i]] = gY[i]
		const r = Math.floor((i * l) % n)
		p[gX[r]] = gY[r]
		d.plot(p, 2)
	}

}
genMMOC(6, 500)
d.savefig("out.png")
```