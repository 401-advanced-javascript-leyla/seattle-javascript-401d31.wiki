* Async Actions:
* When you call an asynchronous API, there are _two crucial moments_ in time: the moment you start the call, and the moment when you receive an answer (or a timeout).

* Each of these two moments usually require a change in the application state; to do that, you need to dispatch normal actions that will be processed by reducers synchronously. Usually, for any API request you'll want to dispatch at least three different kinds of actions:

1. An action informing the reducers that the _request began_.

The reducers may handle this action by toggling an isFetching flag in the state. This way the UI knows it's time to show a spinner.

2. An action informing the reducers that the _request finished successfully_.

The reducers may handle this action by merging the new data into the state they manage and resetting isFetching. The UI would hide the spinner, and display the fetched data.

3. An action informing the reducers that the _request failed_.

The reducers may handle this action by resetting isFetching. Additionally, some reducers may want to store the error message so the UI can display it.

* You may use a dedicated status field in your actions:

`{ type: 'FETCH_POSTS' }`
`{ type: 'FETCH_POSTS', status: 'error', error: 'Oops' }`
`{ type: 'FETCH_POSTS', status: 'success', response: { ... } }`

Or you can define separate types for them:

`{ type: 'FETCH_POSTS_REQUEST' }`
`{ type: 'FETCH_POSTS_FAILURE', error: 'Oops' }`
`{ type: 'FETCH_POSTS_SUCCESS', response: { ... } }`

### Redux Thunk
* By default actions in Redux are dispatched synchronously, which is a problem for any non-trivial app that needs to communicate with an external API or perform side effects. Thankfully though, Redux allows for middleware that sits between an action being dispatched and the action reaching the reducers. There are two very popular middleware libraries that allow for side effects and asynchronous actions: Redux Thunk and Redux Saga
* Redux Thunk is a middleware that lets you call action creators that return a function instead of an action object. That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.
* If you’re curious, a thunk is a concept in programming where a function is used to delay the evaluation/calculation of an operation.

1. Install redux-thunk into the package
2. apply the middleware when creating your apps's store
`import React from 'react';`
`import ReactDOM from 'react-dom';`
`import { createStore, applyMiddleware } from 'redux';`
`import { Provider } from 'react-redux';`
`import thunk from 'redux-thunk';`

`import rootReducer from './reducers';`
`import App from './App';`

`// use applyMiddleware to add the thunk middleware to the store`
`const store = createStore(rootReducer, applyMiddleware(thunk));`

`ReactDOM.render(`
  `<Provider store={store}>`
    `<App />`
  `</Provider>,`
  `document.getElementById('root')`
`);`

* What should we use Redux Thunk for:
The most common use-case for Redux Thunk is for communicating asynchronously with an external API to retrieve or save data. Redux Thunk makes it easy to dispatch actions that follow the lifecycle of a request to an external API.













* Resource:
https://redux.js.org/advanced/async-actions
https://alligator.io/redux/redux-thunk/
https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8/