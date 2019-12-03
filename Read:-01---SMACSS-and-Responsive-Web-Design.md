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
* 


Attribution: from 'Responsive Web Design' by Shay Howe