Lets create CheckBoxes, It is used for question that need more then one answer.

<strong>Checkboxes are a type of input</strong>

each checkboxes can be nested within its own `label` element. By wrapping an input element inside of a label element it will automatically associate the checkbox input with the label element surrounding it.

All related checkbox inputs should have the same name attribute.

Best practice to define relationship between others related by setting match `id` attribute that associated with input element.

Here is an example of checkbox:

`<label for="javascript"><input id="javascript" type="checkbox" name="programming-languange">Java Script</label>`

`<label for="react"><input id="react" type="checkbox" name="programming-languange">React</label>`

