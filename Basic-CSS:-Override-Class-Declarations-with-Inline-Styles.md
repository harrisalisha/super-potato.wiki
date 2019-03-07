****Note**** `id` declarations override class declarations, regardless of where they are declared in your style element CSS.
But, there are other way to overide id declaration, it is using CSS Inline styles.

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
       #yellow-h1{
         color: yellow; 
       }
    </style> 

    <h1 class="hello world" id="yellow-h1" style="color: silver;">Hello World!</h1>
</code>

We added our h1 inline style, this will overide id and as result turn h1 into silver colour.