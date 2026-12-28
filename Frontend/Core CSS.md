# Core CSS

## CSS resets: starting a new CSS file

1. Reset all margins, paddings, etc. for manual control.
2. Use `box-sizing: border-box`.
3. Use responsive CSS units.

## Cascading

Each next stylesheet overrides the previous one:

1. User-agent stylesheet (a default browser stylesheet).
2. User-specific stylesheet.
3. Site's author's stylesheet.

## Interesting Selectors

1. A compound selector:

        A compound selector selects an element which has all the specific classes, ids, etc.:

        .classNameOne.classNameTwo.classNameThree
        .classNameOne#uniqueElementId

2. A descendant combinator selector:

        .className .anyNestedChild

3. A child combinator selector:

        .className > .nestedImmediateChild

4. A subsequent-sibling combinator selector:

        .className ~ .anySubsequentSibling

5. A next-sibling combinator selector:

        .className + .nextImmediateSibling

6. An attribute selector:

        ...

Note: modern CSS can be nested.

https://master.dev/courses/css-fundamentals/compound-descendant-selectors/
https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Selectors/Selectors_and_combinators

## Selector Specificity

CSS computes a selector specificity following a math formula:
https://specificity.keegan.st/
Roughly, here is how CSS applies selectors, from highest to lowest priority:

1. !important.
2. inline style.
3. id.
4. some, but not all pseudo classes.
5. classes.
6. element selector.
7. universal selector.

## Multiple Selectors with the same specificity

If you've got multiple selectors with the same specificity, the last one applies.

## CSS colors

You should prefer `hsl` function in most cases.

https://master.dev/courses/css-fundamentals/css-colors/

## Pseudo Classes and Pseudo Elements

* Use `:` for pseudo classes.
* Use `::` for pseudo elements.

https://master.dev/courses/css-fundamentals/pseudo-classes/

## Display Property

Here are three possible values for `display` property:

* inline.
* inline-block.
* block.

`inline` elements only occupy the width and height of their content.
Only horizontal margin applies to inline elements.

`inline-block` elements don't go to a new line,
compared to `block` elements, but can have `width` and `height` set.

## Box Model

Content -> padding -> border -> margin.

## Margin

Some examples of margins:

* margin: top right bottom left.
* margin: vertical horizontal.
* margin: 2rem auto.

      Centers horizontally.

You can use negative margins.

## Vertical Margin Collapsing

Remember about vertical margin collapsing in CSS:
the resulting vertical margin is the biggest one.
Understand: horizontal margins do, in fact, add up!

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

## Inheritance

Some CSS properties are inherited and some are not.
Many form elements don't inherit other CSS properties, but you can change that:

    input,
    select,
    textarea,
    button {
      font: inherit;
    }

https://master.dev/courses/css-fundamentals/inheritance/

## visibility and display

`visibility: hidden` hides an element: the element still takes up space in the layout.

`display: none` completely removes an element from the DOM:
the element does not take up any space in the layout,
and so the surrounding elements are rearranged.

## position

`position` property allows you to control how elements are positioned on the page.

## Stacking Context and Z index

Stacking context and Z index allow you to control the layering of elements.
Z indexes are scoped to Stacking Contexts.

## Flexbox

Flexbox has the concept of a main axis and a cross axis.
When `flex-direction: row`, a main axis is left-to-right in most circumstances.

Props related to the Main Axis (or rows in grid):

* justify-*.

Props related to the Cross Axis (or columns in grid):

* align-*.

## Grid

Grid only uses column axis and row axis, and you cannot change the direction of those.
