### Mixins

**Font and Line Height** - this helps make text zoom-friendly. For example, if the
`$baseFontSize` is set to 16px, `@include font-line-height(20, 28);` will set
the `font-size` of the element to `1.25rem` and apply the correct ratio for the
`line-height` like so: `line-height: (28/20)` (also represented as
`line-height: 1.75`).

**Combined Active, Focus, and Hover States** - if a hover state is themed,
chances are the focus and active states ought to be themed the same. Here's a
mixin to assist with that.
`@include hocus { // Insert styles here }`

**Hide** - often we are tasked with replacing text with an image. This mixin
allows us to hide the text while still leaving it accessible for screenreaders
and other web accessible tools. Example: `@include hide;`

### Making accessible clickable cards 

_**(ToDo - deprecate this in favor of aria-hidden="true" and tabindex=-1 for duplicate links)**_

This theme provides Javascript which allows you to proxy clicks between
children of a parent element.

This is useful with cards that need their image clickable without duplicating
`a` elements.

To use this feature, add the following attributes to any parent container:

- `data-href-target` - The selector to the child `a` element that contains the
  correct `href` attribute. For example, `.field--name-node-title a` would select
  a node title's `a` element.

- `data-href-trigger` - The selector to the child element that, when clicked,
  will redirect the page to the `data-href-target`'s `href` attribute.

Any valid jQuery selector can be used for `data-href-trigger`, including
multiple selectors separated by commas if you have many clickable elements.

Here's a full example of valid markup that uses this feature:

```html
<div data-href-target=".title a" data-href-trigger=".image">
  <div class="image">
    <img src="cats.png" />
  </div>
  <h2 class="title">
    <a href="/home">Click me</a>
  </h2>
</div>
```
