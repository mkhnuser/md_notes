# Browser

## Critical Rendering Path

Critical Rendering Path refers to the process of turning a received HTML file into a page.

https://www.algoexpert.io/frontend/web-dev-fundamentals/how-browsers-render-content

## Critical Rendering Path Steps

1. Parse HTML into DOM and resolve all `img`, `script`, etc. requests.

        This happens in a precisely one thread.
        Also: see how a preload scanner is used in this process.

2. Parse CSS into CSS object model: CSSOM tree.
3. Combine DOM and CSSOM into a render tree.

        All head elements are not in this tree.
        All elements which are hidden are not in this tree.
        Every element of this tree contains its styling information.

4. Layout the render tree on a user's screen.
5. Paint the render tree.

https://www.algoexpert.io/frontend/web-dev-fundamentals/how-browsers-render-content

## Preload Scanner

Preload scanner scans an HTML document and makes necessary network requests for:

* `script`.
* `img`.
* `link`.

By the time the main HTML parser encounters these tags,
their content is or will be available because of the preload scanner.

https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work#preload_scanner
https://www.algoexpert.io/frontend/web-dev-fundamentals/how-browsers-render-content
