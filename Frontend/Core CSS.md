# Core CSS

## Overview

Here I note CSS fundamentals.

## Cascading

Style sheets are cascading: each next stylesheet overrides the previous one.

1. User-agent stylesheet (browser stylesheet);
2. User-specific stylesheet;
3. Site's author's stylesheet.

## Selector Specificity

Here is a rough order of selector specificity in CSS from highest priority to the lowest:

1. !important;
2. inline style;
3. id;
4. (not all!) pseudo-classes;
5. classes;
6. element selector;
7. universal selector.

If you've got multiple selectors with the same specificity, the last one applies.

## Pseudo Classes and Pseudo Elements

* `:` for classes;
* `::` for elements;

To style links, remember this mnemonic: **L**o**V**e **F**ears **HA**te:
a:link, a:visited, a:focus, a:hover, a:active.

Hover pseudo-class does not work on mobile devices, so use it only for some optional styling.

## CSS Units

Here is a rough recommendation for choosing CSS units:

* Use `%` or `vh`, `vw` for width and height;
* Use `ch` to limit the length of paragraphs on your page.
* Use `rem` and `em` for margins, paddings, and font sizes. Use `px` as a last resort.
* Use `px` for shadows.

Usually, `16px` is the default font size. You can adjust it by using:

    html {
      font-size: 24px;
    }

So, `1rem` becomes `24px`.

## Display Property

Here are three possible values for `display` property:

* inline;
* inline-block;
* block.

`inline` elements only occupy the width and height of their content.
Only horizontal margin applies to inline elements.

`inline-block` elements don't go to a new line,
compared to `block` elements, but can have `width` and `height` set.

## Box Model

Content -> padding -> border -> margin.

Some examples of margins:

* margin: top right bottom left;
* margin: vertical horizontal;
* margin: 2rem auto.

      Centers horizontally.

You can use negative margins, by the way.

## Vertical Margin Collapsing

Remember about vertical (top-bottom) margin collapsing in CSS:
the resulting vertical margin is the biggest one.

Observe: horizontal margins do, in fact, add up.

## Box sizing

Box sizing is important when you set `width` or `height` of an element.
The default box sizing is `content-box`.

Here is how total (rendered width) is calculated with `box-sizing: content-box`:

    left border + left padding + content width + right padding + right border

When `box-sizing: content-box` is used,
`width` and `height` CSS properties set (content width) and (content height).
Therefore, your elements might overflow since the size of padding and border are discarded.
Because of this, you use `box-sizing: border-box`.

When `box-sizing: border-box` is set,
the total (rendered width) takes into account padding and border,
and so the content of an element itself may shrink so that an element fits in a container.

## background-image & background-color

When you use `background-image` or `background-color` properties,
their values occupy a so-called filling area of a given element,
and the filling area is an area calculated as content + padding + border.

## position

`position` property allows you to control how elements are positioned on the page.

## Stacking Context and Z index

Stacking context and Z index allow you to control the layering of elements.
Z indexes are scoped to Stacking Contexts.

## Inheritance

Some properties are inherited and some are not. You can control inheritance.

## visibility and display

`visibility: hidden` hides an element: it still takes up space in the DOM.
`display: none` completely removes an element: it does not take up any space.

## Content layout

To lay out content, one uses float, flexbox, and grid.

## Flexbox

Flexbox has the concept of main-axis and cross-axis.
You can change the direction of these axes.

Props related to the Main Axis (or rows in grid):

* flex-direction;
* justify-*;

Props related to the Cross Axis (or columns in grid):

* align-*;

https://css-tricks.com/snippets/css/a-guide-to-flexbox/

## Grid

Grid only uses column axis and row axis, and you cannot change the direction of those.

https://css-tricks.com/complete-guide-css-grid-layout/

## Adaptive Layout

Use `max-width` property and relative units to achieve responsive layout.

To build responsive layout, you have these three strategies:

1. You adapt your design based on popular devices (iPhone, Samsung Galaxy, etc.);
2. You adapt your design based on screen width ranges;
3. You gradually adapt your design as it breaks.
