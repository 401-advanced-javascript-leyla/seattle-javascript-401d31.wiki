### JSX:
   It is a syntax extension to JavaScript. It is normally used with React to describe what the UI should look like. It comes with the full power of JS.
   JSX produces React 'elements'. We will render them to the DOM.

* React allows you use markup and logic in the same files by separating concerns with losely coupled units called 'components' that contain both.

* React doesn't require using JSX but most people find it helpful as a visual aid when working with UI inside the JS code. It also allows React to show more useful error and warning messages.

* You can put any valid JavaScript expression inside the curly braces in JSX. For example, 2 + 2, user.firstName, or formatName(user) are all valid JavaScript expressions.

* you can use JSX inside of if statements and for loops, assign it to variables, accept it as arguments, and return it from functions.

* Since JSX is closer to JavaScript than to HTML, React DOM uses camelCase property naming convention instead of HTML attribute names.

* Don’t put quotes around curly braces when embedding a JavaScript expression in an attribute. You should either use quotes (for string values) or curly braces (for expressions), but not both in the same attribute.

* By default, React DOM escapes any values embedded in JSX before rendering them. Thus it ensures that you can never inject anything that’s not explicitly written in your application. Everything is converted to a string before being rendered. This helps prevent XSS (cross-site-scripting) attacks.

* Element:
An element describes what you want to see on the screen:

`const element = <h1>Hello, world</h1>;`

* Unlike browser DOM elements, React elements are plain objects, and are cheap to create. React DOM takes care of updating the DOM to match the React elements.

* React elements are immutable. Once you create an element, you can’t change its children or attributes. An element is like a single frame in a movie: it represents the UI at a certain point in time.

  With our knowledge so far, the only way to update the UI is to 
  create a new element, and pass it to ReactDOM.render().
  In practice, most React apps only call ReactDOM.render() once.

*React only update what is necessary 
React DOM compares the element and its children to the previous one, and only applies the DOM updates necessary to bring the DOM to the desired state.










