# Adaptive CSS

## Adaptive Layout Strategies

To build responsive layout, you have these three strategies:

1. You adapt your design based on popular mobile devices.
2. You adapt your design based on screen width ranges.
3. You gradually adapt your design as it breaks.

## Adaptive CSS Units

Roughly, here are the units you should use in CSS:

* Use `%` or `vh`, `vw` for an element's width and height.
* Use `ch` to limit the length of text.
* Use `rem` and `em` for margins, paddings, and font sizes; use `px` as a last resort.
* Use `px` for shadows.

## Changing root font size

`16px` is the default font size in most browsers. However, you can adjust it:

    html {
      font-size: 24px;
    }

After that, `1rem` becomes `24px`.

## max-width property

Use `max-width` property to achieve responsive layout more easily.
