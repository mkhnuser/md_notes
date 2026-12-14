# JavaScript Browser API

## Event propagation

...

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

# TODO: Understand a difference between immediate and plain stop propagation better.
Consider the usage of `Event.stopPropagation` to prevent an event from bubbling up.
One may use `Event.stopImmediatePropagation` to exit in-order event invocation of the same type.

## Event default behavior

* A form submission `submit` event will reload a page upon a form submission.
* A `click` event on an `a` tag navigates to a page specified in `href=`.

You can prevent the default behavior in your applications.

## Preventing event default behavior

`Event.preventDefault` is used for preventing the browser's event default behavior.

Some events can't be cancelled,
which can be checked via `Event.cancelable`,
and hence `Event.preventDefault` simply has no effect on them.
