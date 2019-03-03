Next lets create Radio buttons, for multiple option answer or choice, we can use radio buttons.

****Radio buttons are a type of input.****

Each of your radio buttons can be nested within its own `label` element. By wrapping an input element inside of a label element it will automatically associate the radio button input with the label element surrounding it.

To make radio buttons in group, we should have the same `name` attribute.

By selecting any single radio button will automatically deselect the other buttons within the same group ensuring only one answer is provided by the user.

Here's an example of a radio button:

`<label> `
  `<input type="radio" name="javascript-react">javascript`
`</label>`

`<label> `
  `<input type="radio" name="javascript-react">react`
`</label>`

It is considered best practice to set a `for` attribute on the label element, with a value that matches the value of the `id` attribute of the `input` element. This allows assistive technologies to create a linked relationship between the label and the child input element. 


