### Outer Containers & Grid Layout

This project uses CSS Grid Layout with a Polyfill to support IE. The grid has
been designed to be mostly 12 columns across, with the exceptions of 16 columns
at a min-width of 1441px, and 4 columns at a max-width of 401px. Please see the
Sketch file for more details.

![image](https://bit.ly/2E1gdBt)

- The **pink** area indicates the `<html>` area, i.e. the full width of the
  browser screen.
- The **light orange** area dictates where the `<body>` tag starts and ends from
  left to right. This is often a limitation set by the designer specifying the
  max-width for the project itself. This width can be set via the
  `$site-max-width` variable.
- Since left and right padding between content and the edge of the browser
  must be present at all times, particularly for mobile devices, the
  `.content-side-padding` class (in **green**) was created to do just that. Just
  be sure to nest it within a `.container` wrapper (**green and blue**), like in
  the example below. **Note: not needed if adding the grid parent wrapper**
- The **blue** area indicates where the grid exists. 4-columns on mobile,
  12-columns from phablet on up to extra large screens, and 16-columns and the
  largest screens.
- Full-width blocks are very common with ThinkShout designs. They often
  consist of either a background color/image with content that needs to fit
  within the x-column grid, but also allow side padding for mobile devices.
  Here's an example of what that markup would look like in order to achieve this:

      * No grid necessary:
      ```
      <div class="full-site-width-element"> // Set background image/color here.
        <div class="container"> // Sets the site's content container.
          <div class="content-side-padding"> // Allows side padding for mobile.
            <p>Full Site Width</p> // Apply grid columns styles on child items.
          </div>
        </div>
      </div>
      ```
      * Grid necessary:
      ```
      <div class="full-site-width-element"> // Set background image/color here.
        <div class="grid"> // Set the grid w/ built in content-side-padding.
          <p>Full Site Width</p> // Apply grid columns styles on child items.
        </div>
      </div>
      ```

- Centered elements are quite common as well. The mixin `center-columns` was
  created to make centering grid elements easy peasy. Here's an example of what
  that looks like:

```
.item-to-be-centered {
  @include center-columns(8, 12); // Item centered 8-col wide on a 12-col grid.
}
```

**Note: The "12" in the instance above should be replaced with the corresponding
`$grid-columns` variable.**

- Here's an example of when to use elements are not centered. This uses the
  `column-width` mixin that assigns a `grid-column` property that is also IE
  compliant. To use this, simply specify which child elements go where and they'll
  know what to do - example:

```
.sidebar {
    @include column-width(1,4); // Starts at beginning of 1 and ends before 4.
}

.content-with-sidebar {
    @include column-width(4,13); // Starts at beginning of 4 and ends before 12.
}
```

- If you'd like to create a grid of similar elements inside of the `.grid`
  class, use the mixin `grid-equal-items($items-in-row)`. Simply indicate how many
  items make up a row in the grid you're creating. Here's an example:

```
// 2-Up
  .field--name-field-ctas.x-up-items-2 {
    @include grid-equal-items(2);
  }
  // 3-Up
  .field--name-field-ctas.x-up-items-3 {
    @include grid-equal-items(3);
  }
```

- If you don't want the grid gaps, just add the class `no-gaps` to the same
  container as the `grid` class.

### Visual grid helper

The TS Custom `ts-grid-checker` template file has been created in order to
provide Grid guidelines while theming. To turn it on, simply add `?show-grid=1`
to the end of your project's url.

## Center aligned grid elements with Flexbox

In the case where a themer is asked to center-align remaining grid row elements,
flexbox is the way to go. Using the grid mixins above are great if the goal is
to left-align remaining odd row items. Here's an example of a time to use these
flexbox mixins:

![image](https://bit.ly/2TYuGSJ)

The `flex-grid-wrapper()` mixin is to be applied on the parent wrapper to the
grid items and takes two parameters: 1. $justify (justify-content) and 2. 
$bp-start which determines when to apply `display: flex`.

```
// Example:
.items-container {
    @include flex-grid-wrapper(center, $ph);
    
    .items {
         @include flex-grid-item();
    }
}
```


`flex-grid-wrapper` uses another mixin called `margin-gutter` which handles the
spaces between these elements and takes three parameters: 1. $side which side of
the element to apply the gutter, 2. $half if the themer wants to cut the
$grid-gutter px value in half, and 3. $minus which allows for negative margin
application.

If adding padding between the flexed items, use the `flex-grid-item()` mixin as
is. All the parameters for this mixin are breakpoints, which can be altered if
necessary, but should be standard to our designers visions out-of-the-box. This
mixin uses the `padding-gutter` mixin to keep items from getting to close to
each other.

All of these mixins can be found in the
[`_02.mixins.scss`](https://bit.ly/2DhfVVm).
