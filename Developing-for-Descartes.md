# How to create plugins?
Descartes can support plugins. There is the `.fn` function that will help create plugins.

Here is how to use it:

```js
const d = require("descartes.js")

d.fn.myCoolFunction = function(args) {
   this.ctx // access to the canvas context
   this.canvas // canvas element
   this.width // frame width
   this.height // frame height
   this.mainVector // mainVector
}

module.exports = d
```