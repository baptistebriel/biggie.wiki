#### Default Section
Let's take a look at the `Default` section: this is the base `class` for all sections used in biggie.

```javascript
import framework from 'framework'
import config from 'config'
import utils from 'utils'
import $ from 'dom-select'
import classes from 'dom-classes'
import query from 'query-dom-components'

class Default {
    
    constructor(opt = {}) {
        
        this.isMobile = config.isMobile
        
        this.view = config.$view
        this.page = null
        this.a = null
    }
    
    init(req, done) {
        
        const view = this.view

        // the loadPage function will get the HTML template with AJAX and will append the page to the view
        // then call dataAdded when it's done
        const page = this.page = utils.biggie.loadPage(req, view, this.dataAdded.bind(this, done))
    }

    dataAdded() {

        // this will create an object containing all DOM nodes that starts with `.js-` classes
        // read more: https://github.com/dcamilleri/query-dom-components#usage
        this.ui = query({ el: this.page })
        
        // select all <a> elements in this page
        this.a = $.all('a', this.page);

        // add event listeners to all links
        utils.js.arrayFrom(this.a).forEach((el) => el.onclick = this.handleRoute)
    }
    
    resize(width, height) {
        
        config.height = height
        config.width = width
    }

    handleRoute(e) {
        
        const target = e.currentTarget
        
        // if the <a> element has the class 'no-route', don't do anything
        if(classes.has(target, 'no-route')) return

        e.preventDefault()

        // tell bigwheel to go to this new route
        framework.go(target.getAttribute('href'))
    }

    destroy() {
        
        // remove all click hijack on <a> elements
        utils.js.arrayFrom(this.a).forEach((el) => el.onclick = null)
    }
}

module.exports = Default
```

#### Sections that extends `Default`
Now, let's take a look at the `Home` section which extends `Default`:

```javascript
import config from 'config'
import utils from 'utils'
import classes from 'dom-classes'
import Default from './default'

class Home extends Default {
	
	constructor(opt) {
		
		super(opt)

		this.slug = 'home'
		this.ui = null
	}
	
	init(req, done) {

		super.init(req, done)
	}

	dataAdded(done) {

		super.dataAdded()

		// the HTML data has been added to the DOM:
		// you can now use this.ui
		
		done()
	}

	animateIn(req, done) {

		classes.add(config.$body, `is-${this.slug}`)
		
		TweenLite.to(this.page, 1, {
			y: 0,
			autoAlpha: 1,
			ease: Expo.easeInOut,
			onComplete: done
		})
	}

	animateOut(req, done) {
		
		classes.remove(config.$body, `is-${this.slug}`)

		TweenLite.to(this.page, 0.7, {
			y: 100,
			autoAlpha: 0,
			ease: Expo.easeInOut,
			onComplete: done
		})
	}

	destroy(req, done) {

		super.destroy()

		this.ui = null
		
		this.page.parentNode.removeChild(this.page)
		
		done()
	}
}

module.exports = Home
```

Of course you can create your own; maybe you don't even need to load a HTML template.

Read more over [bigwheel's documentation about sections](https://github.com/bigwheel-framework/documentation/blob/master/sections.md)