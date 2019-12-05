# Flexbox
* a better way to layout and align items even when their size is dynamic or inconsistent
* is more appropriate for smaller-scale layouts
## Basic Syntax
* the elements to align must be in a container
    * this is then given the property of `display: flex`
    * we also must specify `flex-direction:` to establish whether the main axis is vertical/columns or horizontal/rows
        * possible values are `row` `row-reverse` `column`or `column-reverse`
    * optional is the property of `flex-wrap` if we want to adjust whether all items should fit onto one line. If we don't want that, use the value `wrap` or `wrap-reverse`
    * `justify-content` defines the type of alignment along the main axis, as defined by flex-direction. Options for values include `flex-start` `flex-end` `center` space-between` and `space-around`
    * `align-items` defines how items are placed along the cross axis. Options include `flex-start` `flex-end` `center` and `baseline`
    * `align-content` addresses when there is more than one line of items, and there is extra space in the cross axis.
* the elements themselves (the children) have properties as well
    * `order` can be used to specify the order in which to display items. The default is 0, and items would appear in source order
    *


Attribution: 'A Complete Guide to Flexbox' from CSS-Tricks https://css-tricks.com/snippets/css/a-guide-to-flexbox/