# HTML

## anchor tag with a permalink

`a` tag may point to an element with a specific id.

      <a href="#docs">Project Documentation</a>

## script tag

You usually put the script tag in the head of the document.
By default, the script tag will block the DOM construction:

      <script src="script.js"></script>

The browser will literally pause DOM construction and execute the file.
Note: you can move the script tag at the bottom of the body.

https://master.dev/courses/getting-started-javascript-v3/loading-javascript-in-the-browser/

## script tag and defer boolean option

The script tag with defer will download the script in the background,
without blocking DOM construction:

      <script defer src="script.js"></script>

The script will be executed as soon as the DOM is formed.

Understand: deferred scripts preserve execution order:

      <script defer src="one.js"></script>
      <script defer src="two.js"></script>
      <script defer src="three.js"></script>

In the example above, first the script `one.js` is run, then `two.js`, then `three.js`.

https://master.dev/courses/getting-started-javascript-v3/loading-javascript-in-the-browser/

## script tag and async boolean option

The script tag with defer will download the script in the background,
without blocking DOM construction:

      <script async src="script.js"></script>

The script is executed as soon as it's downloaded,
so the DOM construction is blocked as soon as the script is ready.

Async scripts don't preserve execution order.

https://master.dev/courses/getting-started-javascript-v3/loading-javascript-in-the-browser/
