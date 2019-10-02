### What should we keep in mind when designing forms?
* Easy to read/scan
* Easy for human to understand
* Easy for human to fill

### React forms
* The form’s structure is similar to those of the usual HTML forms. However, each input element gets a component of its own, which we call dumb components. The container component is responsible for maintaining the state. The difference is, we're using a callback function to handle form events and then using the container’s state to store the form data. This gives your component better control over the form control elements and the form data.

* There is another technique, popularly known as uncontrolled components, for creating input forms. This is more like traditional HTML forms because the input form data is stored inside the DOM and not within the component. Elements like <input>and <textarea> maintain their own state, which they update when the input values change. You can query the DOM for the value of an input field using a ref.

Example:
`class NameForm extends Component {`
  `constructor(props) {`
    `super(props);`
    `this.handleSubmit = this.handleSubmit.bind(this);`
  `}`

  `handleSubmit(e) {`
    `alert('The value is: ' + this.input.value);`
    `e.preventDefault();`
  `}`

  `render() {`
    `return (`
      `<form onSubmit={this.handleSubmit}>`
        `<label>`
          `Name:`
          `<input type="text" ref={(input) => this.input = input} />`
        `</label>`
        `<input type="submit" value="Submit" />`
      `</form>`
    `);`
  `}`
`}`

Here, the <input> component is responsible for storing its state. The ref attribute creates a reference to the DOM node accessible and you can pull this value when you need it — when you're about to submit the form in the example.

* Controlled vs refs
React recommends using controlled components over refs to implement forms. Refs offer a backdoor to the DOM, which might tempt you to use it to do things the jQuery way. Controlled components, on the other hand, are more straightforward — the form data is handled by a React component. However, if you want to integrate React with a non-React project, or create a quick and easy form for some reason, you can use a ref.

### Structuring a Form
React's composition model lets you organize your React components into smaller reusable code. Each component exists as an independent functional unit and an hierarchy of components can be used to represent a specific feature. This structure works particularly well with forms. You can create custom components for <_input>, <textarea>, <select>_, etc. and reuse them to compose a FormContainer component.
You can also use a form library however it is harder to add custom behavior and validation. So it would be better to build a reusable form component from scratch.

* **FormContainer** is a container component that renders all of the form elements and handles all of the business logic. We call it a container component because it takes care of updating the state of the form, handling form submission, and making API calls/dispatching Redux actions. The **dumb components or presentational components** are concerned with how things look and contain the actual DOM markup. These components receive data and callbacks exclusively as props.















