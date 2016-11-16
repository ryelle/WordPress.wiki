Welcome to the repo for updating Dashicons to SVG. The purpose of this project is to stop using the dashicons font in wp-admin, and instead replace it with SVGs. [Read this post on make/core for more background.](https://make.wordpress.org/core/2016/10/23/converting-dashicons-to-svg/)

## How are we doing this?

- The icons are already created as separate SVG files
- We've created a grunt task to merge these to a single SVG sprite, with named groups for icons
- These icons can be individually displayed using `<use>`, [see css-tricks](https://css-tricks.com/svg-use-with-external-reference-take-2/)
- We will have a new function, currently `wp_icon`, which will display an icon (the exact workings of this function are being discussed still)

## What help do we need?

Everywhere there are icons in core, we need to remove the icon in CSS, and add it into the HTML by using the `wp_icon` function. [See our open issues for places this needs to happen](https://github.com/ryelle/WordPress/labels/%5Btype%5D%20Icon%20Swap), these issues are labeled `[type] Icon Swap`. If you're familiar with HTML & PHP, like in theme files, this is a great task for you 👍 

Once these icons are swapped, the CSS needs to be updated to style them correctly. Sometimes alignment is off, or colors. [We have issues for this too, they're labeled `[type] Style Cleanup`](https://github.com/ryelle/WordPress/labels/%5Btype%5D%20Style%20Cleanup). If you're good at CSS, this is for you 👍 

If you'd like to help out just by testing this out, [you can also _report_ these icon swap or style cleanup issues](https://github.com/ryelle/WordPress/issues/new) by using this repo and screenshotting anything that looks out of place.

### Before contributing any code, please read this page: **[Contributing to The Dashicons SVG Project](https://github.com/ryelle/WordPress/wiki/Contributing-to-The-Dashicons-SVG-Project)**