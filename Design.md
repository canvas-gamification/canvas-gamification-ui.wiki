# Taiga UI Design and Formatting
While implementing components and designs with Taiga-UI, follow these rules when you need to add new components or re-design old ones

Taiga UI Documentation:
[https://taiga-ui.dev](https://taiga-ui.dev)

## Headings:

[https://taiga-ui.dev/typography](https://taiga-ui.dev/typography)

* H1 → `tui-text_h3`
* H2 → `tui-text_h4`
* H3 → `tui-text_h5`
* ...
* Forms → `tui-form__heading`
* Page Headings → `tui-text_h3 tui-space_vertical-10`

## Forms:

[https://taiga-ui.dev/form](https://taiga-ui.dev/form)

## Buttons:

[https://taiga-ui.dev/components/button](https://taiga-ui.dev/components/button)

* Default Size → `m`
* Default appearance → `primary`
* Secondary → `secondary`
* Secondary button but unrelated action → `whiteblock-active`
* To place buttons side by side use the form button classes → `tui-form__button`:

  ```html
  <div class='tui-form__buttons'>
      <button ... class='tui-form__button'>
      ...
  </div>
  <!-- This then allows the buttons to be mobile responsive (They stack and have 100% width when in mobile view) -->
  ```

## Alignments:

[https://taiga-ui.dev/spaces](https://taiga-ui.dev/spaces)

* Left/right auto margin → `tui-space_auto`
* Spacing used between form groups if manually needed → `tui-space_{position}-4`
* Spacing between objects in a component → `tui-space_{position}-4`
* Spacing used between components on pages → `tui-space_{position}-8`

***This is for general spacing, use good judgement if these do not feel correct***

## Dialogs (Modals):

[https://taiga-ui.dev/components/dialog](https://taiga-ui.dev/components/dialog)

* Use these to display information/forms/data that can not fill an entire page
* Options:
  * `closeable` → `false`
* Include closing/resolving buttons at bottom of dialog instead

## Islands (Cards):

[https://taiga-ui.dev/components/island](https://taiga-ui.dev/components/island)

* Use islands to display lists of information in a more user friendly manner
* There are currently two mixins created to work with lists of islands:
  1. The `island-grid()` mixin to place islands in an auto-flowing adjustable grid of minimum `20rem` width
  2. The `island-grid-sm()` mixin to place small versions of islands in an auto-flowing adjustable grid of minimum `10rem` width
* Besides the given classes, use `tui-space_{position-top-or-bottom}-2` to space components like tags that do not have taiga classes
* Use the form buttons classes to place buttons at the bottom of the islands