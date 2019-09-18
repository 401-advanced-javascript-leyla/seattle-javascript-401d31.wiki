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

* Differences between functional and class-Components


