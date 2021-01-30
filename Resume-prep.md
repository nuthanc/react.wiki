### Streams project Explanation:

* Check Resume for details
* Publishing Live Stream: OBS app is used for this
  * In Settings->Stream, Stream Type: Custom Streaming Server, URL: rtmp://localhost/live, Stream key: STREAM_NAME
* RTMP Server in Node using Node-Media-Server

### React Rendering process
* Virtual DOM, Diff, and then change in the Actual DOM
* Virtual DOM is the virtual representation of the real DOM in memory
* React uses 2 Virtual DOMs, one storing the current state of the objects and the other to store the previous state of the objects
* Whenever the virtual DOM gets updated, React compares the 2 Virtual DOMs and gets to know about which virtual DOM objects were updated
* After knowing which objects were updated, React renders only those objects inside the real DOM instead of rendering the complete real DOM
* Mounting is when the Component is loaded into the DOM and is visible on the screen
* constructor -> render -> componentDidMount

### Side-effects
* Anything that affects something outside of the scope of the current function that's being executed(e.g, Network requests, pushing an element to an array that was passed as a parameter to the function etc) 
* Antonym for this are Pure functions

### Why Redux-Thunk middleware
* For asynchronous action creators
* Redux-Thunk gives control to Action creators about when to dispatch actions
* Without this, Action creators gets called and action gets dispatched without the data being fetched

### Single Page Application
* We are loading a single HTML document
* Even when navigating, we are not reloading the Page but just rerendering
* React-Router, history object plays a huge role in this

### Why Redux-Form
* Without this, we should do setState in onChange and state in value of inputs
* With Redux-Form, reducers, action creators and props are automatically wired up for us
* We just need to use them in onChange and value of inputs