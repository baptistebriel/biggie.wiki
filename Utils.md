## Utils functions

<sup>`/assets/js/utils.js`</sup>

### CSS

- `getRect(top, right, bottom, left)`

Returns the CSS rect string with clip values

```js
const rect = utils.css.getRect(0, 300, 10, 0)
div.style.clip = rect
```

### JS

- `arrayFrom(opt)`

Returns a new Array from an argument (usually a `NodeList`)

```js
const els = document.querySelectorAll('.el')
const arr = utils.js.arrayFrom(els)

// arr.forEach(...)
```

- `clamp(min, value, max)`

Returns a clamped value between min and max values

```js
const min = 0
const max = 200
const value = e.deltaY
const clamped = utils.js.clamp(0, value, 200)
```

- `scrollTop`

Returns either `pageYOffset` or `document.documentElement||document.body.scrollTop`, based on your browser

```js
const scrollY = utils.js.scrollTop()
```

### Biggie

- `loadPage(req, view, options, done)`

This function is used on all sections that `extends` de default one `/assets/js/sections/default.js`  
- 1) retrieve the slug of the current route, from the `req` parameter  
- 2) create an HTML element and append it to the view  
- 3) retrieve the HTML content using AJAX, or from biggie's cache if this route already has been resolved

```js
init(req, done, options) {

  const opts = options || { cache: true, sub: false }
        
  const view = this.view
  const ready = this.dataAdded.bind(this, done)
  const page = this.page = utils.biggie.loadPage(req, view, opts, ready)
}
```