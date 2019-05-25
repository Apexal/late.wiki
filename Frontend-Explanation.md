## a. Structure
The frontend of LATE is a VueJS server, displayed as a single page application (SPA), that grabs data from the LATE API and displays it in a modular view. Since it is a single page application, pages are split up into separate template vue files and displayed as needed without needing to reload the page. 

The frontend server interprets and mashes together the relevant HTML, SASS (CSS), and Webpack JavaScript from each of the template files and serves it up to the user as a single HMTL page. Very elegant!

![Rough drawing of structure](https://i.imgur.com/tLip9kt.png)

The frontend files can be found in the `/src` folder and is organized into subfolders.
- [`/server`](https://github.com/Apexal/late/tree/dev/src)
	- [`/assets`](https://github.com/Apexal/late/tree/dev/src/assets)
		- [`/style.scss`](https://github.com/Apexal/late/tree/dev/src/assets/style.scss) Defines the global website styling. Any styles defined in the module files will overwrite these.
		- [`/image`] Images used in LATE.
	- [`/mixins`](https://github.com/Apexal/late/tree/dev/src/mixins)
		- [`/mixin.js`](https://github.com/Apexal/late/tree/dev/src/mixins/mixin.js) Script files that are loaded up and called when needed.
	- [`/store`](https://github.com/Apexal/late/tree/dev/src/store)
		- [`/modules`](https://github.com/Apexal/late/tree/dev/src/mixins/modules)
			- [`/module name.js`] Script modules that run globally
		- [`/index.js`](https://github.com/Apexal/late/tree/dev/src/mixins/index.js) The main global JavaScript file used by LATE
	- [`/views`](https://github.com/Apexal/late/tree/dev/src/views)
		- [`/page name`] Main Vue components for each of the individual pages
		- [`/components`](https://github.com/Apexal/late/tree/dev/src/views/components)
			- [`/page name`] Modular Vue files used by each page
			- [`/component.vue`] Modular Vue files used globally
		- [`/component.vue`] Vue modules used globally
	- [`/api.js`](https://github.com/Apexal/late/blob/dev/src/api.js) Sets up frontend API.
	- [`/App.vue`](https://github.com/Apexal/late/blob/dev/src/App.vue) The container Vue file
	- [`/main.js`](https://github.com/Apexal/late/blob/dev/src/main.js) Defines scripts used throughout the website
	- [`/router.js`](https://github.com/Apexal/late/blob/dev/src/router.js) Defines how modules are loaded and interact with one another
	- [`/utils.js`](https://github.com/Apexal/late/blob/dev/src/utils.js) TBD
