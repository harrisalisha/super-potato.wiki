There's some times HTML element recieved multiple css style that conflict with one another.

For example, see below h1 element can't be both pink and red at the same time.

<code>
    
    <style>

        body {

            color: pink;

        }

       .hello{

            color: red;

       }
    


    </style>

    <h1 class="hello">Hello World!</h1>
</code>

When conflict happened as above, class override the body element's.

As result h1 will have color red.