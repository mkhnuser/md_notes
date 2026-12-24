# JavaScript DOM API

## DOM Element

`Element` is the base class for all DOM elements.

## Different ways to access DOM elements

1. `document.getElementById("elIdentity")`.

        Return Element if id is present in the document.
        Otherwise, null is returned.

        The selected element is live:
        any changes made to it in the DOM or elsewhere are reflected in the selected object.

2. `document.getElementsByClassName("elsClassName")`.

        Returns a live HTMLCollection of elements.

        Note: elements within this collection are live:
        any change to the element in the DOM is reflected in the HTMLCollection.

        Use Array.from(HTMLCollection) to obtain a useful array.

3. `document.querySelector(".className")`.

        Returns the first element matched by a CSS selector.
        Otherwise, null is returned.

        The selected element is live:
        any changes made to it in the DOM or elsewhere are reflected in the selected object.

4. `document.querySelectorAll(".className")`.

        Returns all elements which are matched by a CSS selector.
        The elements are represented by a static NodeList.

        NodeList collection can be both live and static.

## Useful Element methods

* `Element.closest(".clsName")`.

        Finds the closest element in the dom which satisfies the selector.

* `Element.classList.add("clsName")`.
* `Element.classList.remove("clsName")`.
* `Element.classList.replace("clsToReplace", "clsToReplaceWith")`.
* `Element.setAttribute("id", crypto.randomUUID())`.

        Sets an arbitrary HTML element attribute.

* `Element.removeAttribute("attrName")`.
* `Element.appendChild(elementToBeAppended)`.
