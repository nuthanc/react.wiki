### Keywords for React and Redux

* Components: Function or Class which imports react and renders JSX
  * Block of JSX with a purpose which is reusable and configurable using props
* Use {} to call JS related things in JSX
* Render: Show it to the screen
* State and LifeCycle methods to update content on screen and run code at specific points in time respectively
* Mounting: Placing the component into the DOM
  * constructor
  * getDerivedStateFromProps
  * render
  * componentDidMount
* Updating
  * getDerivedStateFromProps
  * shouldComponentUpdate
  * render
  * getSnapShotBeforeUpdate
  * componentDidUpdate
* Unmounting: When the Component is removed from the DOM
  * componentWillUnmount
* Change state using this.setState({property: value}) and access using this.state.property
* input's onChange and value properties
* In onChange, setState in callback function using e.target.value
* event.preventDefault in form submissions
* React Hooks: State and Lifecycle methods in Functional Components
  * useState and useEffect
  * useEffect acts as componentDidMount and componentDidUpdate based on the second argument passed to useEffect
* Redux: State Management Library
  * Action Creators
  * Actions: Object with type which is mandatory and optional payload
  * Dispatch: Pure Function which receives initialState and action and updatesand returns the state
  * Reducers
  * State
* Provider and connect: Provider automatically calls connect upon state change
  * connect's 1st argument is mapStateToProps and 2nd argument is object of action creators
* Redux-thunk for Async Action Creators
  * Actions Creators return Function or Action object
  * If Function is returned, then it gets called with dispatch and getState, thereby can dispatch at a later time when response is obtained

### Format in React Apps

* App.js
  * callback and passing down callbacks to Child components
  * Updating state in callbacks

### Format in React-Redux Apps

* State is changed from Action Creators in React-Redux Apps
* index.js
  * Calls App with Provider as parent and store as props to Provider
  * store takes reducers as argument and applyMiddleware as second argument(redux-thunk)
* App.js
  * Router component with history object passed as props
    * Generally history object is required for redirection in Action creators
    * But here, Router listens to history object for changes to the URL
  * Header, Switch and Route within the Switch
* Other Components
  * callback passed to Reusable Components
  * callback contains Action Creators to change the state