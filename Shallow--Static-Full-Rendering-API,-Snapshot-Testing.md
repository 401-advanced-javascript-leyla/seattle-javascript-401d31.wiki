### Shallow Rendering API
* Shallow rendering is useful to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components.
`import { shallow } from 'enzyme';`
`import sinon from 'sinon';`
`import Foo from './Foo';`

`describe('<MyComponent />', () => {`
  `it('renders three <Foo /> components', () => {`
    `const wrapper = shallow(<MyComponent />);`
    `expect(wrapper.find(Foo)).to.have.lengthOf(3);`
  `});`

  `it('renders an `.icon-star`', () => {`
    `const wrapper = shallow(<MyComponent />);`
    `expect(wrapper.find('.icon-star')).to.have.lengthOf(1);`
  `});`

  `it('renders children when passed in', () => {`
    `const wrapper = shallow((`
      `<MyComponent>`
        `<div className="unique" />`
      `</MyComponent>`
    `));`
    `expect(wrapper.contains(<div className="unique" />)).to.equal(true);`
  `});`

  `it('simulates click events', () => {`
    `const onButtonClick = sinon.spy();`
    `const wrapper = shallow(<Foo onButtonClick={onButtonClick} />);`
    `wrapper.find('button').simulate('click');`
    `expect(onButtonClick).to.have.property('callCount', 1);`
  `});`
`});`

### Static Rendering API
* Use enzyme's render function to generate HTML from your React tree, and analyze the resulting HTML structure.

* render returns a wrapper very similar to the other renderers in enzyme, mount and shallow; however, render uses a third party HTML parsing and traversal library **Cheerio**. We believe that Cheerio handles parsing and traversing HTML extremely well, and duplicating this functionality ourselves would be a disservice.

Example Usage:
`import React from 'react';`
`import { render } from 'enzyme';`
`import PropTypes from 'prop-types';`

`describe('<Foo />', () => {`
  `it('renders three `.foo-bar`s', () => {`
    `const wrapper = render(<Foo />);`
    `expect(wrapper.find('.foo-bar')).to.have.lengthOf(3);`
  `});`

  `it('rendered the title', () => {`
    `const wrapper = render(<Foo title="unique" />);`
    `expect(wrapper.text()).to.contain('unique');`
  `});`

  `it('renders a div', () => {`
    `const wrapper = render(<div className="myClass" />);`
    `expect(wrapper.html()).to.contain('div');`
  `});`

  `it('can pass in context', () => {`
    `function SimpleComponent(props, context) {`
      `const { name } = context;`
      `return <div>{name}</div>;`
    `}`
    `SimpleComponent.contextTypes = {`
      `name: PropTypes.string,`
    `};`

    `const context = { name: 'foo' };`
    `const wrapper = render(<SimpleComponent />, { context });`
    `expect(wrapper.text()).to.equal('foo');`
  `});`
`});`

### Full Rendering API (mount(...))

* Full DOM rendering is ideal for use cases where you have components that may interact with DOM APIs or need to test components that are wrapped in higher order components.

* Full DOM rendering requires that a full DOM API be available at the global scope. This means that it must be run in an environment that at least “looks like” a browser environment. If you do not want to run your tests inside of a browser, the recommended approach to using mount is to depend on a library called jsdom which is essentially a headless browser implemented completely in JS.
* unlike shallow or static rendering, full rendering actually mounts the component in the DOM, which means that tests can affect each other if they are all using the same DOM. Keep that in mind while writing your tests and, if necessary, use .unmount() or something similar as cleanup.

Example Usage:
`*import { mount } from 'enzyme';`
`import sinon from 'sinon';`
`import Foo from './Foo';`

`describe('<Foo />', () => {`
  `it('calls componentDidMount', () => {`
    `sinon.spy(Foo.prototype, 'componentDidMount');`
    `const wrapper = mount(<Foo />);`
    `expect(Foo.prototype.componentDidMount).to.have.property('callCount', 1);`
  `});`

  `it('allows us to set props', () => {`
    `const wrapper = mount(<Foo bar="baz" />);`
    `expect(wrapper.props().bar).to.equal('baz');`
    `wrapper.setProps({ bar: 'foo' });`
    `expect(wrapper.props().bar).to.equal('foo');`
  `});`

  `it('simulates click events', () => {`
    `const onButtonClick = sinon.spy();`
    `const wrapper = mount((`
      `<Foo onButtonClick={onButtonClick} />`
    `));`
    `wrapper.find('button').simulate('click');`
    `expect(onButtonClick).to.have.property('callCount', 1);`
  `});`
`});`

### Snapshot Testing:

* Snapshot tests are a very useful tool whenever you want to make sure your UI does not change unexpectedly.

* A typical snapshot test case for a mobile app renders a UI component, takes a snapshot, then compares it to a reference snapshot file stored alongside the test. The test will fail if the two snapshots do not match: either the change is unexpected, or the reference snapshot needs to be updated to the new version of the UI component.

* Snapshot Testing with Jest
A similar approach can be taken when it comes to testing your React components. Instead of rendering the graphical UI, which would require building the entire app, you can use a test renderer to quickly generate a serializable value for your React tree. Consider this example test for a simple Link component:

`import React from 'react';`
`import Link from '../Link.react';`
`import renderer from 'react-test-renderer';`

`it('renders correctly', () => {`
  `const tree = renderer`
    `.create(<Link page="http://www.facebook.com">Facebook</Link>)`
    `.toJSON();`
  `expect(tree).toMatchSnapshot();`
`});`

* The first time this test is run, Jest creates a snapshot file that looks like this:

`exports[`renders correctly 1`] = ``
`<a`
  `className="normal"`
  `href="http://www.facebook.com"`
  `onMouseEnter={[Function]}`
  `onMouseLeave={[Function]}`
`>`
  `Facebook`
`</a>`
``;`

* Updating Snapshots
It's straightforward to spot when a snapshot test fails after a bug has been introduced. When that happens, go ahead and fix the issue and make sure your snapshot tests are passing again. Now, let's talk about the case when a snapshot test is failing due to an intentional implementation change.

* To resolve this, we will need to update our snapshot artifacts. You can run Jest with a flag that will tell it to re-generate snapshots:

`jest --updateSnapshot`
Go ahead and accept the changes by running the above command. You may also use the equivalent single-character -u flag to re-generate snapshots if you prefer. This will re-generate snapshot artifacts for all failing snapshot tests. If we had any additional failing snapshot tests due to an unintentional bug, we would need to fix the bug before re-generating snapshots to avoid recording snapshots of the buggy behavior.

If you'd like to limit which snapshot test cases get re-generated, you can pass an additional --testNamePattern flag to re-record snapshots only for those tests that match the pattern.

* Inline Snapshots
Inline snapshots behave identically to external snapshots (.snap files), except the snapshot values are written automatically back into the source code. This means you can get the benefits of automatically generated snapshots without having to switch to an external file to make sure the correct value was written.


* Example:

* First, you write a test, calling .toMatchInlineSnapshot() with no arguments:

`it('renders correctly', () => {`
  `const tree = renderer`
    `.create(<Link page="https://prettier.io">Prettier</Link>)`
    `.toJSON();`
  `expect(tree).toMatchInlineSnapshot();`
`});`
`The next time you run Jest, tree will be evaluated, and a snapshot will be written as an argument to toMatchInlineSnapshot:`

`it('renders correctly', () => {`
  `const tree = renderer`
    `.create(<Link page="https://prettier.io">Prettier</Link>)`
    `.toJSON();`
  `expect(tree).toMatchInlineSnapshot(``
`<a`
  `className="normal"`
  `href="https://prettier.io"`
  `onMouseEnter={[Function]}`
  `onMouseLeave={[Function]}`
`>`
  `Prettier`
`</a>`
``);`
`});`
That's all there is to it! You can even update the snapshots with _--updateSnapshot_ or using the u key in _--watch mode_.

* Property Matchers
Often there are fields in the object you want to snapshot which are generated (like IDs and Dates). If you try to snapshot these objects, they will force the snapshot to fail on every run:

`it('will fail every time', () => {`
  `const user = {`
    `createdAt: new Date(),`
    `id: Math.floor(Math.random() * 20),`
    `name: 'LeBron James',`
  `};`

  `expect(user).toMatchSnapshot();`
`});`

`// Snapshot`
`exports[`will fail every time 1`] = ``
`Object {`
  `"createdAt": 2018-05-19T23:36:09.816Z,`
  `"id": 3,`
  `"name": "LeBron James",`
`}`
``;`

* For these cases, Jest allows providing an asymmetric matcher for any property. These matchers are checked before the snapshot is written or tested, and then saved to the snapshot file instead of the received value:

`it('will check the matchers and pass', () => {`
  `const user = {`
    `createdAt: new Date(),`
    `id: Math.floor(Math.random() * 20),`
    `name: 'LeBron James',`
  `};`

  `expect(user).toMatchSnapshot({`
    `createdAt: expect.any(Date),`
    `id: expect.any(Number),`
  `});`
`});`

`// Snapshot`
`exports[`will check the matchers and pass 1`] = ``
`Object {`
  `"createdAt": Any<Date>,`
  `"id": Any<Number>,`
  `"name": "LeBron James",`
`}`
``;`

* Tests should be deterministic
Your tests should be deterministic. Running the same tests multiple times on a component that has not changed should produce the same results every time. You're responsible for making sure your generated snapshots do not include platform specific or other non-deterministic data.

For example, if you have a Clock component that uses Date.now(), the snapshot generated from this component will be different every time the test case is run. In this case we can mock the Date.now() method to return a consistent value every time the test is run:

`Date.now = jest.fn(() => 1482363367071);`
Now, every time the snapshot test case runs, Date.now() will return 1482363367071 consistently. This will result in the same snapshot being generated for this component regardless of when the test is run.

* Does snapshot testing replace unit testing?
Snapshot testing is only one of more than 20 assertions that ship with Jest. The aim of snapshot testing is not to replace existing unit tests, but to provide additional value and make testing painless. In some scenarios, snapshot testing can potentially remove the need for unit testing for a particular set of functionalities (e.g. React components), but they can work together as well.

2063255725




















Resources:
https://airbnb.io/enzyme/docs/api/shallow.html
https://airbnb.io/enzyme/docs/api/render.html
https://airbnb.io/enzyme/docs/api/mount.html
https://jestjs.io/docs/en/snapshot-testing
https://medium.com/@jeffreyrussom/react-continuous-deployments-with-aws-codepipeline-f5034129ff0e
https://medium.com/@kyle.galbraith/how-to-continuously-deploy-a-static-website-in-style-using-github-and-aws-3df7ecb58d9c

