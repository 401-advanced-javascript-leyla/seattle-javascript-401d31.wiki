### setState()
* setState() is the only legitimate way to update state after the initial state setup. Let’s say we have a search component and want to display the search term a user submits.

* The rule of thumb is to never mutate state directly. Always use setState() to change state. Modifying state directly, like the snippet below will not cause the component to re-render.

* You can pass an object or a function to setState()

* Pass a function when you can to update state multiple times

* Do not depend on this.state immediately after calling setState() and make use of the updater function instead.

**Example: **
`handleIncrement = () => {`
  `this.setState((prevState) => ({ count: prevState.count + 1 }))`
  `this.setState((prevState) => ({ count: prevState.count + 1 }))`
  `this.setState((prevState) => ({ count: prevState.count + 1 }))`
`}`

### Functional vs Class-Components in React:
* The simplest way to define a component in React is to write a JavaScript function:

`function Welcome(props) {`
  `return <h1>Hello, {props.name}</h1>;`
`}`

It’s just a function which accepts props and returns a React element.
But you can also use the ES6 class syntax to write components.

* `class Welcome extends React.Component {`
  `render() {`
    `return <h1>Hello, {this.props.name}</h1>;`
  `}`
`}`
Both versions are equivalent and will give you the exact same output.

* Differences between functional and class-Components:
Syntax, State, lifecycle hooks,

* If you need a state in your component you will either need to create a class component or you lift the state up to the parent component and pass it down the functional component via props.

* Pros about using functional components:
1. Functional component are much easier to read and test because they are plain JavaScript functions without state or lifecycle-hooks
2. You end up with less code
3. They help you to use best practices. It will get easier to separate container and presentational components because you need to think more about your component’s state if you don’t have access to setState() in your component
4. The React team mentioned that there may be a performance boost for functional component in future React versions


* You should use functional components if you are writing a presentational component which doesn’t have its own state or needs to access a lifecycle hook. Otherwise you can stick to class components or take a look into the library recompose which allows you to write functional components and enhance them with a state or lifecycle hooks with HOCs!

* Using eventhandler to toggle a className in React:
`class Toggle extends React.Component {`
  `constructor(props) {`
    `super(props);`
    `this.state = {isToggleOn: true};`

    `// This binding is necessary to make `this` work in the callback`
    `this.handleClick = this.handleClick.bind(this);`
  `}`

  `handleClick() {`
    `this.setState(state => ({`
      `isToggleOn: !state.isToggleOn`
    `}));`
  `}`

  `render() {`
    `return (`
      `<button onClick={this.handleClick}>`
        `{this.state.isToggleOn ? 'ON' : 'OFF'}`
      `</button>`
    `);`
  `}`
`}`

`ReactDOM.render(`
  `<Toggle />,`
  `document.getElementById('root')`
`);`

* You have to be careful about the meaning of _this_ in JSX callbacks. In JavaScript, class methods are not bound by default. If you forget to **bind this**.handleClick and pass it to onClick, this will be undefined when the function is actually called.

### Form:

`class NameForm extends React.Component {`
  `constructor(props) {`
    `super(props);`
    `this.state = {value: ''};`

    `this.handleChange = this.handleChange.bind(this);`
    `this.handleSubmit = this.handleSubmit.bind(this);`
  `}`

  `handleChange(event) {`
    `this.setState({value: event.target.value});`
  `}`

  `handleSubmit(event) {`
    `alert('A name was submitted: ' + this.state.value);`
    `event.preventDefault();`
  `}`

  `render() {`
    `return (`
      `<form onSubmit={this.handleSubmit}>`
        `<label>`
          `Name:`
          `<input type="text" value={this.state.value} onChange={this.handleChange} />`
        `</label>`
        `<input type="submit" value="Submit" />`
      `</form>`
    `);`
  `}`
`}`

### The textarea Tag
`class EssayForm extends React.Component {`
  `constructor(props) {`
    `super(props);`
    `this.state = {`
      `value: 'Please write an essay about your favorite DOM element.'`
    `};`

    `this.handleChange = this.handleChange.bind(this);`
    `this.handleSubmit = this.handleSubmit.bind(this);`
  `}`

  `handleChange(event) {`
    `this.setState({value: event.target.value});`
  `}`

  `handleSubmit(event) {`
    `alert('An essay was submitted: ' + this.state.value);`
    `event.preventDefault();`
  `}`

  `render() {`
    `return (`
      `<form onSubmit={this.handleSubmit}>`
        `<label>`
          `Essay:`
          `<textarea value={this.state.value} onChange={this.handleChange} />`
        `</label>`
        `<input type="submit" value="Submit" />`
      `</form>`
    `);`
  `}`
`}`

### Select tag:
`class FlavorForm extends React.Component {`
  `constructor(props) {`
    `super(props);`
    `this.state = {value: 'coconut'};`

    `this.handleChange = this.handleChange.bind(this);`
    `this.handleSubmit = this.handleSubmit.bind(this);`
  `}`

  `handleChange(event) {`
    `this.setState({value: event.target.value});`
  `}`

  `handleSubmit(event) {`
    `alert('Your favorite flavor is: ' + this.state.value);`
    `event.preventDefault();`
  `}`

  `render() {`
    `return (`
      `<form onSubmit={this.handleSubmit}>`
        `<label>`
          `Pick your favorite flavor:`
          `<select value={this.state.value} onChange={this.handleChange}>`
            `<option value="grapefruit">Grapefruit</option>`
            `<option value="lime">Lime</option>`
            `<option value="coconut">Coconut</option>`
            `<option value="mango">Mango</option>`
          `</select>`
        `</label>`
        `<input type="submit" value="Submit" />`
      `</form>`
    `);`
  `}`
`}`


* The file input Tag

`class Reservation extends React.Component {`
  `constructor(props) {`
    `super(props);`
    `this.state = {`
      `isGoing: true,`
      `numberOfGuests: 2`
    `};`

    `this.handleInputChange = this.handleInputChange.bind(this);`
  `}`

  `handleInputChange(event) {`
    `const target = event.target;`
    `const value = target.type === 'checkbox' ? target.checked : target.value;`
    `const name = target.name;`

    `this.setState({`
      `[name]: value`
    `});`
  `}`

  `render() {`
    `return (`
      `<form>`
        `<label>`
          `Is going:`
          `<input`
            `name="isGoing"`
            `type="checkbox"`
            `checked={this.state.isGoing}`
            `onChange={this.handleInputChange} />`
        `</label>`
        `<br />`
        `<label>`
          `Number of guests:`
          `<input`
            `name="numberOfGuests"`
            `type="number"`
            `value={this.state.numberOfGuests}`
            `onChange={this.handleInputChange} />`
        `</label>`
      `</form>`
    `);`
  `}`
`}`










