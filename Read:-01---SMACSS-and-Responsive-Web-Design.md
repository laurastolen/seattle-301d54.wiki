## Responsive Web Design (RWD)
* The idea that a site should be built to work and be visually pleasing on viewports of all sizes
* Compare to ‘mobile design’: building a site solely for mobile users. (This is less common and responsive sites are preferred)
* Three main aspects to RWD: flexible layouts, media queries, flexible media.
### Flexible layouts
* Layouts should be built with a grid that is flexible and able to resize to any width
* This requires using relative length units (% or em) in declaring values like width, margin, and padding
* CSS3 introduces new length units that are relative to the viewport size: vw, vh, vmin, vmax. Browser support is limited.
* In creating a flexible grid, absolute units like px and inches should be converted to relative units. The formula ‘target / context = result’ can help this conversion
* When a layout becomes too small or too large, things may break or become unreadable. That’s when media queries come in.
### Media Queries
* Allow us to specify style/layouts based on individual browsers, viewports, or device orientation
* Best practice is to have your @media rule in an existing style sheet
* example syntax: `@media all and (min-width: 500px) {...}` (which would allow you to dictate within those curly braces the style rules that will apply to any viewports of 500px width or greater.
* Note that you can use logical operators and, not, and only in media queries. An example would be `@media all and (min-width: 300px) and (max-width:1000px) {...}`, the content of which would execute only if viewport width is between those two values.
* Media queries can determine orientation (landscape vs portrait) based on whether the width or height of the display is greater.
* There are lots of other media features, including pixel ratio to identify high-definition devices, resolution/pixel density, identifying available output colors, and many more.
* Note that media queries are not supported in IE 8 and earlier
* When picking breakpoints, you should go based on when the site breaks or looks bad, and _not_ based on the viewport sizes/resolutions of specific devices.
* The **mobile first** technique involves using smaller viewports as the default, and using media queries to address larger sizes.
    * The idea is that mobile users shouldn't have to load desktop styles and then mobile styles
    * Also, consider that the majority of internet usage is or soon will be done on mobile
* The viewport meta tag in the HTML head is used to detect a device's height and width values
    * Syntax: `<meta name="viewport" content="width=device-width">`
### Flexible Media
* Media like images and video need to scale to fit viewports as well
* An easy way to address this is to set media's max-width to 100%, ensuring that it will scale down to no more than its container's width
* However the max-width fix won't work for iframes or embedded media
    * The workaround is to absolutely position the embedded media in a parent, which is then given a width of 100% and height of 0, and the parent will then scale appropriately.


Attribution: from 'Responsive Web Design' by Shay Howe