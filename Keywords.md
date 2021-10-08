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
* Change state using this.setState({<property>: <value>}) and access using this.state.<property>
* input's onChange and value properties
* In onChange, setState in callback function using e.target.value
* event.preventDefault in form submissions
* Redux: State Management Library
  * Action Creators
  * Actions
  * Dispatch
  * Reducers
  * State