To create internal link or jump to different section we can use `Anchor` elements.

Hash symbol `#`plus the value of the id attribute for the element that you want to internally link to, usually further down the page. You then need to add the same id attribute to the element you are linking to. An id is an attribute that uniquely describes an element.

Below is an example of an internal anchor link and its target element:

`<a href="#about">About</a>`

`<h2 id="about">About</h2>`

When users click the About link, they'll be taken to the section of the webpage with the About element.

An other to remember is` target="_blank" `attribute if include it will causes the linked document open in a new window tab, it usually for external link.