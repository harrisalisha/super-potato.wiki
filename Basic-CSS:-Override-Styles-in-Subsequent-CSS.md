In a last challenge, class overide body style, lets we try next, what if put two classes in the same HTML element,

For Example:

<code>
    
    <style>
        body {
          color: pink;
        }
        .hello{
          color: red; 
        }
        .world{
          color: green; 
        }
    </style> 

    <h1 class="hello world">Hello World!</h1>
</code>

Notice that h1 has two classes, forst one is class hello and the second one is class world, world class overide body and hello class, the style css will be green.