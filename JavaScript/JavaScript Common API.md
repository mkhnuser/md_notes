# JavaScript Common API

## console object

1. One can group console messages together:

        console.groupCollapsed()
        console.info("")
        console.warn("")
        console.error("")
        console.groupEnd()

2. When you've got an array of objects, you might want to display them nicely:

        console.table(collection)

3. Asserts are possible as well:

        console.assert(condition, message)

4. You can time how long your code executes:

        console.time()
        foobarbaz()
        console.timeEnd()

5. You can examine the stack trace:

        console.trace()

`console.log` is dangerous: when you expand it, it shows the most recent version of the object.
Use `console.log(structuredClone(obj))` to fix the object so that it's no longer live.

https://master.dev/courses/getting-started-javascript-v3/debugging-with-the-console/

## debugger statement

One might use `debugger` statement to do debugging.
Note: you can also set breakpoints on DOM elements and event listeners.

master.dev/courses/getting-started-javascript-v3/source-debugger/
