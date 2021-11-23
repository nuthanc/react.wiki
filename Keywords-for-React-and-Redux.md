### Keywords for React and Redux

* JSX(Javascript XML): Allows us to directly write HTML in React(Javascript code)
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
* Updating(when state or props change)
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
    * If second argument is not provided, it gets called on mount and whenever the state changes
    * If second argument is [], it behaves as componentDidMount
    * If there is a value in second argument's array and it changes, it behaves as componentDidUpdate
* Redux: State Management Library
  * Action Creators
  * Actions: Object with type which is mandatory and optional payload
  * Dispatch
  * Reducers: Pure Function which receives initialState and action and updates and returns the state
  * State
* Provider and connect: Provider automatically calls connect upon state change
  * connect's 1st argument is mapStateToProps and 2nd argument is object of action creators
  * connect returns a function and we are gonna invoke that function with Component as argument 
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
  * Header, Switch and Route(shows Component based on path) within the Switch
* Other Components
  * callback passed to Reusable Components
  * callback contains Action Creators to change the state
* Listing Components
  * componentDidMount: Call Action Creator(to fetch the state)
  * connect, mapStateToProps: State passed as props to the Component
  * render: Iterate over the state's list component and display it to the User
    * *Link*s for navigating to Show or Create or Edit or Delete Component's link
* action index.js(Action Creators)
  * return Action object(type and payload) or Function(with dispatch and getState as arguments)
  * In Action creator returning Functions
    * Make API requests using axios or axios created object
    * dispatch action(type and response obtained from API request)
    * Optional redirects using history.push
* Reducers
  * Separate types.js file which exports the constants used in switch case of reducers
  * Based on action type, the appropriate action is done in the matching case statement
    * New object is created using spread operator and other methods
* *Link*(from react-router-dom) and *to* is used instead of anchor tag 
  * anchor tag dumps all previous data
  * Single Page Application
    * Navigation within same HTML document

### Forms in React-Redux(Redux Form)

* Import of Field(Component) and reduxForm(function) from redux-form
* render method will have a form to render
* Field Component requires a prop called *name* which it's going to manage and *component* which specifies the JSX it is going to render
  * The function(value to component prop) returning JSX, receives formProps({ input, label, meta})
* reduxForm is similar to connect function
  * After adding reduxForm, a number of props are available(like handleSubmit)
  * handleSubmit prevents event default propagation and provides formValues to the method it takes as argument
* Single object argument
* That single object contains
  * form property which is the name of the form
  * optional validation function
    * The validation function receives formValues(values of form) as argument
    * If empty object is not returned from validate, then redux form rerenders(i.e when there are keys in error object)
* Form flow
  * Form is initially rendered or User interacts with it
  * validate function gets called with all the values from the form
  * Checks are made with the form values for validity and based on that error object is populated with property names of the corresponding field failing the check
  * If error object is empty, then redux form thinks that the form is valid, else it will rerender each Field with meta(contains error and touched) passed to it

### Modals

* Created outside of div with id root in public.html
  * This is because of Stacking Context(https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Positioning/Understanding_z_index/The_stacking_context)
  * In case of nesting, the Stacking Context will be that of the Parent, therefore it would lose its z-index value wrt to Parent's sibling(Because Parent's z-index is considered)
  * That is why it is made direct child of body
* Uses ReactDOM.createPortal with 1st argument as JSX displaying prop items and second argument querySelector targeting the div outside of id root in public.html
* The JSX contains semantic ui Modal styles(probably z-index greater than 0 etc)

### Topics left to cover

* Context
* Microservices client
* Full README of streams