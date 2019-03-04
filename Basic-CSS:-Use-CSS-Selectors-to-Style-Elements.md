THere are three ways to include CSS, in code, 

First is inline CSS/ cascading style sheets, which is inside code html.

Example: `<h2 style="color: blue;"></h2>`

Second is internal CSS, which is in placed in the `head` between html code.

We must write inside between opening and closing `<style></style>`

Example:

<!DOCTYPE html>

   <html>

         <head>
             <style>
                h2{color: blue;}
             </style>
         </head>
         <body></body>

    </html>

Third is External CSS
An external style sheet is used to define the style for many HTML pages.

With an external style sheet, you can change the look of an entire web site.

To use an external style sheet, add a link to it in the <head> section of the HTML page:

Example :

`<!DOCTYPE html>`

`<html>`

      <head>

         <link rel="stylesheet" href="styles.css">

      </head>

      <body>

        <h1>This is a heading</h1>

        <p>This is a paragraph.</p>

    </body>

`</html>`

An external style sheet can be written in any text editor. The file must not contain any HTML code, and must be saved with a `.css` extension.

Here is how the "styles.css" looks:

`h1 {color: blue;}`

`p {color: red;}`