Welcome to the FAST-DNA developer documentation!

## Core objectives
FAST-DNA is an accelerator for anyone using the distributed NPM packages. In order to be successful there must be some key objectives around standards and best practices.

* Compliance in WCAG 2.0 AA and [Microsoft Accessibility Standards](https://github.com/Microsoft/fast-dna/wiki/accessibility)
* [Internationalized](https://github.com/Microsoft/fast-dna/wiki/localization) across 194 global markets and 15 regions
* Cross-browser compatibility in all modern browsers
* [Progressively enhanced](https://en.wikipedia.org/wiki/Progressive_enhancement) responsive and adaptive designs
* Machine-readable [HTML Microdata](https://en.wikipedia.org/wiki/Microdata_%28HTML%29)
* Self-described, documented, and validated components with [JSON Schemas](http://json-schema.org)
* Scalable and [Semantic HTML](https://en.wikipedia.org/wiki/Semantic_HTML), JSS, and JavaScript

## Dependencies
Dependencies are purposely limited to simplify the upgrade cycle. Due to the constantly changing nature of web technologies, it’s imperative to update more frequently with less friction and without customer impact.

The dependencies only apply to the design language packages. For example, [FAST components react msft](https://github.com/Microsoft/fast-dna/tree/master/packages/fast-components-react-msft).
* [modernizr.min.js](https://modernizr.com) for browser feature detection.

### Suggested Dependencies

#### Picturefill
FAST-DNA makes use of browser-native [responsive image](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images) features, which tailor the delivery of image sources to best suit the image’s position in a layout, as well as the user’s viewport size and display densities.

These markup patterns may not be supported in all browsing contexts—most notably, IE 11. The native fallback pattern built into these markup patterns (rendering the inner `img` element’s `src`, in the event that the `picture` element and/or `srcset` attribute aren’t recognized by the browser) ensures these users will receive a representative image, though not one optimized to conserve bandwidth and improve rendering performance.

To ensure efficient delivery of image assets to older browsing contexts, we recommend use of the [Picturefill](https://scottjehl.github.io/picturefill/) polyfill.


## Component building blocks
Building blocks include all the parts (patterns, layouts, and components) used to construct Web site and application experiences. Components include default styles and behaviors applied regardless of where on the page the component is located. 

## Additional resources
More complex behaviors can be implemented using the [FAST Animation library](https://github.com/microsoft/fast-animation).