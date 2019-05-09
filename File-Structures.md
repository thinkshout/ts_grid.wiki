## Templates

We customize templates a lot when theming in order to get the markup we need.
When doing so, create directories using the same logic applied to the original
template. Example: `/core/themes/classy/templates/layout/html.html.twig` becomes
`/ts_grid/templates/layout/html.html.twig`. Both files are placed in the same
`layout` directory, however the ts_grid file is the one being overridden and
will ultimately be rendered on the page.

## Sass

**Config** - these files consists of tools that are used globally throughout the
site:

- `_01.vars.scss` - contains global sass variables such as colors, fonts,
  breakpoints, grid and layout specs.
- `_02.mixins.scss` - contains our TS library of common project mixins.
- `_03.extends.scss` - global extends go here. Use sparingly as they can be
  heavy.
- `_04.base.scss` - contains much of the text related styling, such as headers,
  paragraph tags, lists, and wysiwyg elements.
- `_05.buttons.scss` - global button styling can get complex, so it got its own
  file.
- `06.forms.scss` - the same can be said for buttons as can be said for forms.

**Layout** - these files serve to create a framework for the site to be built
upon:

- `_page.scss` - this is where the layout is established. This includes the
  grid, [visual grid helper](https://bit.ly/2Sz9Kpi), non-grid tools (.container
  and .content-side-padding), and establishing the outer limits of the site width.
- `_vertical-spacing.scss` - our designers plan their elements with consistent
  vertical spacing. This is why this file has been created. See the comments in
  the file itself for a better understanding.

**Components** - this is where the bulk of the theming work takes place. For
example, the `global` directory is where all the globally shared files ought to
go. Directories and files are to be organized by component being worked on.
Additional directories can be but are not limited to: `blocks`, `heroes`,
`nodes`, `paragraphs`, and `views`. **Note: any new sass files in here need to be in a child directory that is not components. (`@import "components/*` is not currently possible with the globbing tool: https://github.com/maoberlehner/node-sass-magic-importer/issues/193)