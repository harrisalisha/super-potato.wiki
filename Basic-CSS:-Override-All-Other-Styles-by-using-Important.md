So inline styles will override all the CSS declarations in our style element.

But, there's one last way to override CSS and it is the most powerful method of all.

Why we want to overide css? many situations we will use CSS libraries. These may accidentally override our own CSS. So when you absolutely need to be sure that an element has specific CSS, we can use `!important`

we go to our code and try we put !important. Remember that our body class was overridden by subsequent class declarations, id declarations, and inline styles.now we are going to put one of our class with ! important.

<code>

   <style>
    body {
      color: pink;
    }
    .hello{
      color: red !important; 
    }
   .world{
     color: green; 
   }
   #yellow-h1{
     color: yellow; 
   }
</style> 

`<h1 class="hello world" id="yellow-h1" style="color: silver;">Hello World!</h1>`
    
</code>

Look at the code above, we put !important in our .hello, this overide of all, and as result h1 turn into red.
