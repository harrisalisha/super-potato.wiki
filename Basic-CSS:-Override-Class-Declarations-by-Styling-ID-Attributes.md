From the lesson above, it tells that browsers read CSS from top to bottom. That means that, in the event of a conflict, the browser will use whichever CSS declaration came last.

Instead of class, remember that we also have id element, lets we try use id. 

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

    <h1 class="hello world" id="yellow-h1">Hello World!</h1>

</code>

We add our h1 id called yellow-h1, this will result overide body and classes and styled h1 into yellow.