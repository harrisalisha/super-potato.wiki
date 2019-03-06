Most operating systems support font, we can also specify non-standard, custom web fonts for use on our website. 
There are various sources for web fonts on the internet you can use, but one the most used is Google Fonts,

Google Fonts is a free library of web fonts that you can use in your CSS by referencing the font's URL, to import and apply a Google font, means we must put the link of URL in the head of HTML, copy and paste the code.

Here is an example:

`<link href="https://fonts.googleapis.com/css?family=Lobster" rel="stylesheet" type="text/css">`

To import Lobster font in our CSS, we copy paste the link of Lobster link font.
NOTe that Family name is case sensitive, as we mention on previous page, we need to wrapped in quote if it has space in the name, example `"Open Sans"` but not in `Lobster` font family.

there are two type name for Font family

* Family name
* Generic name

Use Family name before Generic name, when server could not find it i will go to the next font available, remember to put comma to separate it.
font-family: FAMILY_NAME, GENERIC_NAME;.


