# JavaScript Browser API

## window object

Every browser window, tab and iframe gets its own window object.

# TODO: Examine window.open method deeper.

## Event propagation

Event propagation happens in three stages:

1. Capture.

        An event flows from outer elements to the target.

2. Target.

        A target is located.

3. Bubbling.

        The event bubbles up and triggers outer elements' event listeners for the event.

By default, event listeners are fired only during the bubbling phase.
If you want to fire event listeners during the capture phase, pass `{capture: true}`.
One can also use `e.stopPropagation()` during the capture phase.

## Why is there event propagation?

Event propagation lets you define an event listener once on an outside container,
which greatly reduces code duplication.

## Multiple listeners of the same type on an element

One element may have multiple event listeners of the same type attached,
and they will be called in order of their attachment: A -> B -> C -> D -> ...:

    const paymentButton = document.querySelector(".paymentButton")
    paymentButton.addEventListener("click", displayPaymentInfo)
    paymentButton.addEventListener("click", makePayment)
    paymentButton.addEventListener("click", sendPaymentAnalytics)
    /* So, the button has three click event, and they will be executed in order. */

## Preventing event propagation

`Event.stopPropagation` prevents the event propagation to all other elements.
Note: other event listeners attached to the element for that event will execute.

`Event.stopImmediatePropagation` behaves the same as `Event.stopPropagation`,
but also exits in-order event listener evaluation which are defined on the element.

## Event default behavior

* A form submission `submit` event will reload a page upon a form submission.
* A `click` event on an `a` tag navigates to a page specified in `href=`.

You can prevent the default behavior in your applications.

## Preventing event default behavior

`Event.preventDefault` is used for preventing the browser's event default behavior.

Some events can't be cancelled,
which can be checked via `Event.cancelable`,
and hence `Event.preventDefault` simply has no effect on them.

## setTimeout API

Use `setTimeout()` if you want to invoke some code after some time only once.
Note: the behavior of this API differs between a browser and a server.
