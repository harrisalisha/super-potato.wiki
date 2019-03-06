So far we have learned `class` and `id` attributes to style elements, these are known as Id ans Class selectors. 

There are other CSS Selectors we can use to select custom groups of elements to style, it is `[attr='value']`.

The selector must matches with specific attribute value. 

For example we have form where it has radio button selections, we can do this:

<code>

    <form action="/submit-job-application-form" id="application-form">
    <label><input type="radio" name="employed-unemployed" checked>Employed</label>
    <label><input type="radio" name="employed-unemployed">Unemployed</label><br>
    <button type="submit">Submit</button>
  </form>
 
</code>

<code> 

    <style>
        [style='radio']{
             margin: 20px 0px 20px 0px;
        }
    </style>

</code>

