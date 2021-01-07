### Basic JSX

```js
// Import the React and ReactDOM libraries
import React from 'react'; // AFter import is the variable, it can be anything. After from is the import file
import ReactDOM from 'react-dom'

function getTime()
{
    return new Date().toTimeString()
}

// Create a React component
const App = () => {
    return (
    <div>
        <div>Current Time</div>
        <h3>{getTime()}</h3>
    </div>
    );
}

// Take the React component and show it on the screen
ReactDOM.render(
    <App />,
    document.querySelector('#root')
);
```

### Basics of Components

* Diagram link: https://app.diagrams.net/?mode=github#HStephenGrider%2FReduxCodeV2%2Fmaster%2Fdiagrams%2F03%2Fdiagrams.xml
* Repo link: https://github.com/nuthanc/react_udemy/tree/components/components/src
* Component Nesting, Reusability and Configuration
* Component Hierarchy in Google Search example
  * Header
  * SearchBar
  * Footer
* Example of props.children
```js
// index.js
import React from 'react';
import ReactDOM from 'react-dom';
import faker from 'faker';
import SegmentCard from './SegmentCard';

const App = () => {
    return (
        <div className="ui container">
            <SegmentCard>
                <div className="ui icon header">
                    <i className="pdf file outline icon"></i>
                    No documents are listed for this customer.
                </div>
                <div className="ui primary button">Add Document</div>
            </SegmentCard>
            <SegmentCard>
                <h4 className="ui header">For your information</h4>
                <p>
                    Lorem ipsum, dolor sit amet consectetur adipisicing elit. 
                    Expedita, minima laborum? Officiis voluptates molestias inventore similique architecto et? 
                    Assumenda asperiores quas similique vero quia reprehenderit obcaecati quo iste fugit explicabo!
                </p>
            </SegmentCard>
        </div>
        
    );
}

ReactDOM.render(
    <App/>,
    document.querySelector('#root')
);
```
```js
// SegmentCard.js

import React from 'react';

const SegmentCard = (props) => {
    return (
        <div className="ui placeholder segment">
            {props.children}
        </div>
    );
}
```

### Functional and Class Components

* Diagram link: https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F04%2Fdiagrams.xml
* Repo link: https://github.com/nuthanc/react_udemy/tree/seasons/seasons
* A component is a **Function** or **Class** that **produces HTML to show the user using JSX** and **handles feedback from the user using Event Handlers**
* How React Used to Be
  * Only Class-based Components had **state** and **lifecycle methods**
* But now, with the introduction of Hooks, even Functional Components have state and lifecycle methods
* Seasons App: D 3-app
* 2 Components: App and SeasonDisplay
```txt
App has code to determine location + month
SeasonDisplay has code to show different text/icons based on props
```
```js
// index.js
import React from 'react';
import ReactDOM from 'react-dom';
import SeasonDisplay from './SeasonDisplay';
import Spinner from './Spinner';

class App extends React.Component {
    state = { lat: null, errorMessage: '' };
    
    componentDidMount(){
        navigator.geolocation.getCurrentPosition(
            (position) => this.setState({ lat: position.coords.latitude }),
            (err) => this.setState({ errorMessage: err.message })
        );
    }
    componentDidUpdate(){
        console.log("My component was re-rendered");
    }

    renderContent() {
        if (this.state.lat && !this.state.errorMessage) {
            return <SeasonDisplay lat={this.state.lat} />;
        }
        if (this.state.errorMessage && !this.state.lat) {
            return <div>Error: {this.state.errorMessage}</div>
        }
        return <Spinner message="Please accept location request" />
    }
    render(){
       return (
           <div className="border red">
               {this.renderContent()}
           </div>
       );
    }
}

ReactDOM.render(
    <App/>,
    document.querySelector('#root')
);
```

```js
// SeasonDisplay.js
import './SeasonDisplay.css'
import React from 'react';
const seasonConfig = {
    summer: {
        text: "Let's hit the beach",
        iconName: 'sun'
    },
    winter: {
        text: "Burr, it is chilly",
        iconName: 'snowflake'
    }
}
const getSeason = (lat, month) => {
    if(month > 2 && month <9){
       return lat > 0 ? 'summer' : 'winter';
    }
    else{
        return (lat < 0)? 'summer' : 'winter';
    }
}

const SeasonDisplay = (props)=> {
    const season = getSeason(props.lat, new Date().getMonth());
    const { text, iconName } = seasonConfig[season];
    return (
    <div className={`season-display ${season}`}>
        <i className={`icon-left massive ${iconName} icon`} />
        <h1>{text}</h1>
        <i className={`icon-right massive ${iconName} icon`} />
    </div>
    );
};

export default SeasonDisplay;
```
* **Flow diagram of state**: D 11
```txt
What does it mean when a component mounts?

It might be helpful to understand some of the React vocabularies a little better. When a component is mounted it is being inserted into the DOM. This is when a constructor is called. componentWillMount is pretty much synonymous with a constructor and is invoked around the same time. componentDidMount will only be called once after the first render.

componentWillMount --> render --> componentDidMount
```
* Writing the below is equivalent to writing in a constructor
```js
class App extends React.Component {
  state = { lat: null, errorMessage: '' };
```
* **Component Lifecycle**: D 13
  * Before componentDidUpdate, render method will be called. It's not shown in Diagram
* D 15: Purpose of using different Lifecycle methods
  * Main are componentDidMount, componentDidUpdate, componentWillUnmount
  * Best practice to do data loading is in componentDidMount rather than constructor
* D 14: Rarely used Lifecycle methods

### Pics project #Grid #callback #event #bind #ref #async-await

* Get search term from the user and show the fetched images on the screen in a list
* Diagram link: https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F05%2Fdiagrams.xml
* Repo link: https://github.com/nuthanc/react_udemy/tree/pics/pics
* Components: 
  * App -> Showing SearchBar and ImageList
  * SearchBar
  * ImageList -> Showing ImageCard
  * ImageCard
* D 3: App preview
* Structuring by adding **components** directory within src
* Event Listeners: onChange in input, onSubmit in form
* * Some HTML elements don't support every callback. For e.g, onChange and onSubmit cannot be used on a div, but you can use onClick on a div
* Prevent Default action using event.preventDefault()
  * Default behavior of form input's ENTER is to submit to backend server
* **Callback** of onSearchSubmit **passed to SearchBar from App**
  * For this, we need App to be Class based since we are passing this.onSearchSubmit as prop, where onSearchSubmit is a method of App
```js
// App.js
import React from 'react';
import unsplash from '../api/unsplash';
import SearchBar from './SearchBar';
import ImageList from './ImageList';

class App extends React.Component {
  state = { images: [] };

  onSearchSubmit = async (term) => {
      const response = await unsplash.get("/search/photos", {
        params: { query: term }
      });  
      this.setState({ images: response.data.results });
  }

  render(){
      return(
        <div className="ui container" style={{ marginTop: "10px" }}>
          <SearchBar onSubmit={this.onSearchSubmit}/>
          <ImageList images={this.state.images}/>
        </div>
      );
  }
}

export default App;
```
```js
import React from 'react';

class SearchBar extends React.Component {
    state = { term: '' };

    onFormSubmit = (event) => {
        event.preventDefault();
        this.props.onSubmit(this.state.term);
    }

    render(){
        return (
            <div className="ui segment">
                <form onSubmit={this.onFormSubmit} className="ui form"> 
                    <div className="field">
                        <label>Image Search</label>
                        <input type="text" value={this.state.term} onChange={(e) => this.setState({term: e.target.value})}/>
                    </div>
                </form>
            </div>
        );
    }
}

export default SearchBar;
```
* **Controlled element** in SearchBar
```js
// Previously uncontrolled when value was not provided(Data coming from DOM: uncontrolled) or hard-code value
<input type="text" value={this.state.term} onChange={(e) => this.setState({term: e.target.value})}/>
```
* By doing this, certain operations become very easy like **User entering text in Uppercase, even though they enter lowercase**
* For determining **this**, you don't look at the function, but look at where it is called, i.e, see the lefthand side of dot
* Each child in a list should have a unique "key" prop
  * return <ImageCard key={image.id} image={image}/>;
* Using display of **grid** in ImageList.css

#### CSS Grids
* grid-template-columns creates a set number of columns
* auto-fill: automatically decide how many columns to insert
* minmax: Each columns has a minimum of 250px wide and atmost 1 fr(Max. allocation of space, in this context: every column equally sized)
* Adding grid-auto-rows: 150px in .image-list shrinks the height but if the image is bigger than that, it will exceed that boundary
* Another style is grid-row-end: span 3; this gives 3 cell's space. But even this is a problem
* This is where React comes into play
```css
.image-list {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 0 10px;
    grid-auto-rows: 10px;
}

.image-list img {
    width: 250px;
    grid-row-end: span 2;
}
```
#### React solving grid issue
```js
import React from 'react';

class ImageCard extends React.Component {
    constructor(props){
        super(props);
        this.state = {spans: 0};
        this.imageRef = React.createRef();
    }

    componentDidMount(){
        this.imageRef.current.addEventListener('load', this.setSpans);

    }

    setSpans = () => {
        const height = this.imageRef.current.clientHeight;
        const spans = Math.ceil(height/10);
        this.setState({ spans });
    }

    render(){
        const { description, urls } = this.props.image;

        return (
            <div style={{ gridRowEnd: `span ${this.state.spans}` }}>
                <img ref={this.imageRef} src={urls.regular} alt={description} />
            </div>
        );
    }
}

export default ImageCard;
```
* Link: https://www.draw.io/#Uhttps://raw.githubusercontent.com/StephenGrider/redux-code/master/diagrams/06/diagrams.xml
* Create a new Component called ImageCard
* The purpose is to show one image by itself
* D 12: render
* We get the height in vanilla js like document.querySelector('img').clientHeight
* But in React, we do it by using 'ref'
* React Refs: D 13
* Refs provide a way to access DOM nodes or React elements created in the render method.
* We are not assigning to state because it's not going to change over time
* We need to assign Ref to instance variable
* The img tag within render is a jsx tag and it gets eventually converted to a DOM element
* We don't have handle to this jsx tag, so we create refs

#### Why clientHeight is 0, when imageRef.current.clientHeight is console logged
* When the component first renders, the instant after it renders, we are logging the imageRef height. But the image itself is not actually loaded, i.e. it is still downloading and loading the image from unsplash
* It is essentially a order of operations thing
* The easy fix is to add event listener
* If identical key and value is there, we can shorten to only one of them in setState
* Fine grain detail when row height or grid-auto-rows is set to 10px along with reducing the gap


#### Solution for common cannot read property state of undefined:
* One way is bind the function to the object in the constructor like, this.drive = this.drive.bind(this);
* Convert onFormSubmit to arrow function. They automatically bind the value of 'this' for all the code inside the function
* Third way is within onSubmit use a callback as shown in SearchBar component's onFormSubmit
* In general we use the arrow function

#### Loading data to React Application
* Diagram Link: https://www.draw.io/#Uhttps://raw.githubusercontent.com/StephenGrider/redux-code/master/diagrams/06/diagrams.xml
* D 1: Request and Response
* Link to unsplash: https://unsplash.com/developers
* React App -> Ajax Client -> Unsplash API -> Ajax Client -> React App
* libraries: axios and fetch
  * axios: 3rd party package
  * fetch: function built into modern browsers
* axios is preferred
* Unsplash documentation: Location to get the link, Authorization section for auth
* D 04 - async

#### Getting notification after request is complete
* One of the way is Promise, an object that is returned whenever axios call is done
* Then it is called some point in the future when response is obtained
* Another way which is much more easier is async and await
* async on the function
* await on whatever is taking time

### Pics project #Grid #callback #event #bind

* Get search term from the user and show the fetched images on the screen in a list
* Diagram link: https://app.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F05%2Fdiagrams.xml
* Repo link: https://github.com/nuthanc/react_udemy/tree/pics/pics
* Components: 
  * App -> Showing SearchBar and ImageList
  * SearchBar
  * ImageList -> Showing ImageCard
  * ImageCard
* D 3: App preview
* Structuring by adding **components** directory within src
* Event Listeners: onChange in input, onSubmit in form
* * Some HTML elements don't support every callback. For e.g, onChange and onSubmit cannot be used on a div, but you can use onClick on a div
* Prevent Default action using event.preventDefault()
  * Default behavior of form input's ENTER is to submit to backend server
* **Callback** of onSearchSubmit **passed to SearchBar from App**
  * For this, we need App to be Class based since we are passing this.onSearchSubmit as prop, where onSearchSubmit is a method of App
```js
// App.js
import React from 'react';
import unsplash from '../api/unsplash';
import SearchBar from './SearchBar';
import ImageList from './ImageList';

class App extends React.Component {
  state = { images: [] };

  onSearchSubmit = async (term) => {
      const response = await unsplash.get("/search/photos", {
        params: { query: term }
      });  
      this.setState({ images: response.data.results });
  }

  render(){
      return(
        <div className="ui container" style={{ marginTop: "10px" }}>
          <SearchBar onSubmit={this.onSearchSubmit}/>
          <ImageList images={this.state.images}/>
        </div>
      );
  }
}

export default App;
```
```js
import React from 'react';

class SearchBar extends React.Component {
    state = { term: '' };

    onFormSubmit = (event) => {
        event.preventDefault();
        this.props.onSubmit(this.state.term);
    }

    render(){
        return (
            <div className="ui segment">
                <form onSubmit={this.onFormSubmit} className="ui form"> 
                    <div className="field">
                        <label>Image Search</label>
                        <input type="text" value={this.state.term} onChange={(e) => this.setState({term: e.target.value})}/>
                    </div>
                </form>
            </div>
        );
    }
}

export default SearchBar;
```
* **Controlled element** in SearchBar
```js
// Previously uncontrolled when value was not provided(Data coming from DOM: uncontrolled) or hard-code value
<input type="text" value={this.state.term} onChange={(e) => this.setState({term: e.target.value})}/>
```
* By doing this, certain operations become very easy like **User entering text in Uppercase, even though they enter lowercase**
* For determining **this**, you don't look at the function, but look at where it is called, i.e, see the lefthand side of dot
* Each child in a list should have a unique "key" prop
  * return <ImageCard key={image.id} image={image}/>;
* Using display of **grid** in ImageList.css

#### CSS Grids
* grid-template-columns creates a set number of columns
* auto-fill: automatically decide how many columns to insert
* minmax: Each columns has a minimum of 250px wide and atmost 1 fr(Max. allocation of space, in this context: every column equally sized)
* Adding grid-auto-rows: 150px in .image-list shrinks the height but if the image is bigger than that, it will exceed that boundary
* Another style is grid-row-end: span 3; this gives 3 cell's space. But even this is a problem
* This is where React comes into play
```css
.image-list {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 0 10px;
    grid-auto-rows: 10px;
}

.image-list img {
    width: 250px;
    grid-row-end: span 2;
}
```
#### React solving grid issue
```js
import React from 'react';

class ImageCard extends React.Component {
    constructor(props){
        super(props);
        this.state = {spans: 0};
        this.imageRef = React.createRef();
    }

    componentDidMount(){
        this.imageRef.current.addEventListener('load', this.setSpans);

    }

    setSpans = () => {
        const height = this.imageRef.current.clientHeight;
        const spans = Math.ceil(height/10);
        this.setState({ spans });
    }

    render(){
        const { description, urls } = this.props.image;

        return (
            <div style={{ gridRowEnd: `span ${this.state.spans}` }}>
                <img ref={this.imageRef} src={urls.regular} alt={description} />
            </div>
        );
    }
}

export default ImageCard;
```
* Link: https://www.draw.io/#Uhttps://raw.githubusercontent.com/StephenGrider/redux-code/master/diagrams/06/diagrams.xml
* Create a new Component called ImageCard
* The purpose is to show one image by itself
* D 12: render
* We get the height in vanilla js like document.querySelector('img').clientHeight
* But in React, we do it by using 'ref'
* React Refs: D 13
* Refs provide a way to access DOM nodes or React elements created in the render method.
* We are not assigning to state because it's not going to change over time
* We need to assign Ref to instance variable
* The img tag within render is a jsx tag and it gets eventually converted to a DOM element
* We don't have handle to this jsx tag, so we create refs

#### Why clientHeight is 0, when imageRef.current.clientHeight is console logged
* When the component first renders, the instant after it renders, we are logging the imageRef height. But the image itself is not actually loaded, i.e. it is still downloading and loading the image from unsplash
* It is essentially a order of operations thing
* The easy fix is to add event listener
* If identical key and value is there, we can shorten to only one of them in setState
* Fine grain detail when row height or grid-auto-rows is set to 10px along with reducing the gap


#### Solution for common cannot read property state of undefined:
* One way is bind the function to the object in the constructor like, this.drive = this.drive.bind(this);
* Convert onFormSubmit to arrow function. They automatically bind the value of 'this' for all the code inside the function
* Third way is within onSubmit use a callback as shown in SearchBar component's onFormSubmit
* In general we use the arrow function

#### Loading data to React Application
* Diagram Link: https://www.draw.io/#Uhttps://raw.githubusercontent.com/StephenGrider/redux-code/master/diagrams/06/diagrams.xml
* D 1: Request and Response
* Link to unsplash: https://unsplash.com/developers
* React App -> Ajax Client -> Unsplash API -> Ajax Client -> React App
* libraries: axios and fetch
  * axios: 3rd party package
  * fetch: function built into modern browsers
* axios is preferred
* Unsplash documentation: Location to get the link, Authorization section for auth
* D 04 - async

#### Getting notification after request is complete
* One of the way is Promise, an object that is returned whenever axios call is done
* Then it is called some point in the future when response is obtained
* Another way which is much more easier is async and await
* async on the function
* await on whatever is taking time