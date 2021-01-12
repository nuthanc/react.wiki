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

### Buildings project #YoutubeAPI #VideoPlayer #Iframe #semantic-ui-grid-row-column

* Diagram link: https://app.diagrams.net/?mode=github#HStephenGrider%2FReduxCodeV2%2Fmaster%2Fdiagrams%2F07%2Fdiagrams.xml
* Repo link: https://github.com/nuthanc/react/tree/my_buildings/my_buildings/src/components
* App Mockup: D 2
* App Hierarchy and prop details: D 9
* Components: App contains SearchBar, VideoList and VideoDetail; VideoList contains VideoItem
* Axios making request to Youtube API for videos
* D 6: Youtube API link
* Can restrict the API key by clicking on Restrict key in the youtube api link and select HTTP referrers as Application restrictions
* Then Accept requests from these HTTP referrers
    * Give localhost:3000 for your application
    * Save
```js
// App.js
import React from 'react';
import SearchBar from './SearchBar';
import youtube, { baseParams } from '../apis/youtube';
import VideoList from './VideoList';
import VideoDetail from './VideoDetail';

class App extends React.Component {
  state = { videos: [], selectedVideo: null };

  componentDidMount() {
    this.onTermSubmit('buildings');
  }

  onTermSubmit = async (term) => {
    const response = await youtube.get('/search', {
      params: {
        ...baseParams,
        q: term
      }
    });
    this.setState({
      videos: response.data.items,
      selectedVideo: response.data.items[0]
    });
  };

  onVideoSelect = (video) => {
    this.setState({selectedVideo: video});
  };

  render() {
      return (
        <div className="ui container" style={{ marginTop: "15px" }}>
          <SearchBar onFormSubmit={this.onTermSubmit} />
          <div className="ui grid">
            <div className="ui row">
              <div className="eleven wide column">
                <VideoDetail video={this.state.selectedVideo} />
              </div>
              <div className="five wide column">
                <VideoList
                  onVideoSelect={this.onVideoSelect}
                  videos={this.state.videos}
                />
              </div>
            </div>
          </div>
        </div>
      );
  }
}

export default App;
```
```js
// youtube.js
import axios from 'axios';

const KEY = "AIzaSyCoG1Mx3LBYxKKyoC2T6hBaGbUduFb0jGg";

export const baseParams = {
  part: 'snippet',
  maxResults: 5,
  key: KEY
};

export default axios.create({
  baseURL: "https://www.googleapis.com/youtube/v3"
});
```
```js
// SearchBar.js
import React from 'react';
class SearchBar extends React.Component {
    state = {term: ""}

    onFormSubmit = (event) => {
      event.preventDefault();
      this.props.onFormSubmit(this.state.term);
    }

    render(){
        return (
          <div className="search-bar ui segment">
            <form onSubmit={this.onFormSubmit} className="ui form">
              <div className="field">
                <label>Video Search</label>
                <input
                  type="text"
                  value={this.state.term}
                  onChange={e => this.setState({ term: e.target.value })}
                />
              </div>
            </form>
          </div>
        );
    }
}

export default SearchBar;
```
```js
// VideoList.js
import React from 'react';
import VideoItem from './VideoItem';

const VideoList = ({videos, onVideoSelect }) => {
    const renderedList = videos.map((video) => {
        return <VideoItem key={video.id.videoId} onVideoSelect={onVideoSelect} video={video} />
    });

    return <div className="ui relaxed divided list">{renderedList}</div>;
};

export default VideoList;
```
```js
// VideoItem.js
import './VideoItem.css';
import React from 'react';

const VideoItem = ({video, onVideoSelect }) => {
    return (
      <div onClick={() => onVideoSelect(video)} className="video-item item">
        <img
          className="ui image"
          alt={video.snippet.title}
          src={video.snippet.thumbnails.medium.url}
        />
        <div className="content">
          <div className="header">{video.snippet.title}</div>
        </div>
      </div>
    );
};

export default VideoItem;
```
```css
/* VideoItem.css */
.video-item {
    display: flex !important;
    align-items: center !important;
    cursor: pointer;
}

.video-item.item img {
    max-width: 180px;
}
```
```js
// VideoDetail.js
import React from 'react';

const VideoDetail = ({video}) => {
    if (!video) {
        return <div>Loading...</div>
    }

    const videoSrc = `https://www.youtube.com/embed/${video.id.videoId}`;

    return (
        <div>
            <div className="ui embed">
                <iframe title="video player" src={videoSrc} />
            </div>
            <div className="ui segment">
                <h4 className="ui header">{video.snippet.title}</h4>
                <p>{video.snippet.description}</p>
            </div>
        </div>
    );
};

export default VideoDetail;
```
#### Implementation of VideoList and VideoItem

* Create VideoList and wire it to App.js and pass down videos
* Destructure videos property out of props object using ES2015 syntax
* Create VideoItem and wire it to VideoList and pass down videos
* To check what the video prop contains, can go to Network property and then check down the properties
* In VideoItem, thumbnails are also rendered
* Note while rendering, everything is placed within a div

#### Styling the VideoList

* Reference link: https://www.draw.io/?mode=github#HStephenGrider%2FReduxCodeV2%2Fmaster%2Fdiagrams%2F07%2Fdiagrams.xml
* Semantic ui doc: https://semantic-ui.com/elements/list.html
* Diagram 7: Semantic ui class correlation
* Custom CSS required for making the text centered and reducing the size of the image
    * Create VideoItem.css
    * Give classname equal to the component name to root element 
    * !important is used for overriding the style by providing more weight than normal property
    * Initially .video-item img was given but it was getting overridden
    * So even more specific selector was given: .video-item.item img

#### Click to get Detail Window

* Reference link: https://www.draw.io/?mode=github#HStephenGrider%2FReduxCodeV2%2Fmaster%2Fdiagrams%2F07%2Fdiagrams.xml
* Diagram 8: App having another state called selectedVideo
* Diagram 9: Workflow from App to other components
    * New callback reference is passed down to VideoList and VideoItem
    * When video is clicked in VideoItem, that particular video is used for the callback
* In VideoItem, we can't use onClick={onVideoSelect} as this doesn't pass the argument
* So, it is called with an arrow function

#### VideoDetail Component
* setState of selectedVideo and create new Component VideoDetail
* VideoDetail rendering in between SearchBar and VideoList
* nullCheck inside VideoDetail to avoid the Error message

#### Styling the VideoDetail
* ui segment class for nice looking box
* Add title and description in ui header and p respectively

#### Displaying the VideoPlayer
* HTML element: Iframe tag
* Iframe tag is like any other HTML tag
* It attempts to make a request to some outside website
* Implementation done in VideoDetail component
* ui embed for embedded video player in this context
* To show actual working, go to youtube.com and then click on Share and then select Embed
* This gets the details of the iframe element, src and the videoId
* ES2015 template string which are backticks``, then within ${var}

#### Clearing warnings
* Give title to iframe
* alt to img in VideoItem
* key prop to VideoList's VideoItem

#### Styling for showing VideoList to RHS of video
* Using semantic ui's Grid system in App component
* Grid in semantic ui's docs
* ui row to make them in the same line
* The next div is to show themselves next to each other
* 11 and 5 out of 16 col

#### Defaulting Video Selection 
* In App's onTermSubmit, setState of selectedVideo also
* Default video in componentDidMount

### Redux basics

* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F09%2Fdiagrams.xml
* Repo link: https://github.com/nuthanc/react/tree/master/redux
* What is Redux
```txt
State management library
Makes creating complex applications easier
Not required to create a React app
Not explicitly designed to work with React
```
* D 00: Story example
  * Customer->Policy->Company
  * Customer->Claim->Company

#### Diagram 1-ins: Scenario
* Diagram 2: When form is handed to Policies department   
    * Policies department maintains a list of customers
* Diagram 3: Management polling Policies department for customers in the list
    * Now this is tedious
* Diagram 1-ceo: Central repo as solution the above problem
    * When New Form comes to Policies Department, Form Receiver also gives the details of policies from the central repo
    * When the Policies Department is done, it updates the central repo
* Diagram 03-forms: Form filled out by customer has 2 parts
    * Type: Claim
    * Payload: Data of the customer
* Diagram 03-form types: 
    * Create Policy
    * Create Claim
    * Delete Policy
* Diagram 03-claims: 
    * Consider Claims History department
    * It takes the form as well as list of Claims from the central repo
* Diagram 05: Accounting department
    * Same process as Claims
* Diagram 04: Policies department
#### Diagram 10: **Redux cycle with Insurance company**
* Write code in https://codepen.io
    * codepen.js is a replica of code in the above website
    * Settings: 
        * Javascript: Search for redux and select it
    * Code for Redux cycle
        * Action Creator: Function that returns a JS object referred by name 'action'
            * Action is like Form having *Type* and *Payload*
            * One Action Creator for each Form Type
            * By convention, type is all in Uppercase with Underscore as separator
            * Using ES2015, we could have done
                * payload: {name,amount}
            * createPolicy, deletePolicy and createClaim are Action Creators
        * Skipping dispatch as it is part of Redux library
        * Reducers analogous to Departments
            * Parameters
                * Getting oldListOfClaims analogous to fetching from central repo
                * action from the Action Creator
            * claimHistory, accounting and policies are reducers
            * ... refers to take all the elements of the array and add them to a brand new array
            * We could have done oldListOfClaims.push, but this modifies the array
            * We always want to have a new array instead of modifying the existing
            * The very first time, oldListOfClaims will be undefined, so provide a default value of []
            * Diagram 05-acc for reference of Accounting department
            * Filter function produces a new array with values filtered
    * Now wire all the above to a single object called **store**
        * It is essentially a collection of 
            * Action Creators
            * Reducers
        * Use combineReducers and createStore
        * combineReducers
            * Purpose: Wire up all Reducers
            * Keys need not be same as values, but it is by convention
        * This store has a method called **dispatch** which acts like a Form Receiver which makes a copy of the Action and sents it to all the Reducers
        * getState is like Central repo's data 
#### Redux cycle in Action
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F09%2Fdiagrams.xml
* Diagram 21: Code flow
* There is no way to manually reach into the store and modify the data
* The state change can only be made through
    * Action Creators 
    * Dispatch
#### Why Redux?
* Diagram 13 and 14: Why 

```js
// codepen.js

console.clear()

// People dropping off a form (Action Creators)
const createPolicy = (name, amount) => {
    // return Action(form)
    return {
        type: 'CREATE_POLICY',
        payload: {
            name: name,
            amount: amount
        }
    };
};

const deletePolicy = (name) => {
    return {
        type: 'DELETE_POLICY',
        payload: {
            name: name
        }
    };
};

const createClaim = (name, amountOfMoneyToCollect) => {
    return {
      type: "CREATE_CLAIM",
      payload: {
        name: name,
        amountOfMoneyToCollect: amountOfMoneyToCollect
      }
    };
};

// Reducers (Departments)

const claimHistory = (oldListOfClaims = [], action) => {
    if(action.type === 'CREATE_CLAIM'){
        // We care about this action (FORM)
        /*
            Example of ES2015 ...
            const numbers = [1,2,3]
            [...numbers, 4] would give [1,2,3,4]
        */
        return [...oldListOfClaims, action.payload];
    }
    //We don't care about this action
    return oldListOfClaims;
};

const accounting = (bagOfMoney = 100, action) => {
    if(action.type === 'CREATE_CLAIM'){
        return bagOfMoney - action.payload.amountOfMoneyToCollect;
    }
    else if(action.type === 'CREATE_POLICY'){
        return bagOfMoney + action.payload.amount;
    }
    return bagOfMoney;
};

const policies = (listOfPolicies = [], action) => {
    if(action.type === 'CREATE_POLICY'){
        return [...listOfPolicies, action.payload.name];
    }
    else if(action.type === 'DELETE_POLICY'){
        /*
            Filter function example
            const numbers = [1,2,3]
            numbers.filter(numb => numb !==2) returns [1,3]
        */
        return listOfPolicies.filter(name => name !== action.payload.name);
    }
    return listOfPolicies;
};

// console.log(Redux) To checkout the attributes 
const { createStore, combineReducers } = Redux;

const ourDepartments = combineReducers({
    accounting: accounting,
    claimHistory: claimHistory,
    policies: policies
});

const store = createStore(ourDepartments);

const action = createPolicy('Alex', 20);

store.dispatch(action);
store.getState();

store.dispatch(createPolicy('Jim', 30));
store.dispatch(createPolicy('Bob', 40));

store.dispatch(createClaim("Alex", 120));
store.dispatch(createClaim("Jim", 50));

store.dispatch(deletePolicy('Bob'));

console.log(store.getState());

```

### Songs project #React-Redux #semantic-ui-grid-row-col 

* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F10%2Fdiagrams.xml
* Repo link: https://github.com/nuthanc/react/tree/master/songs
* Component details: App contains SongList and SongDetail
* Libraries required: react, react-redux and redux
* D 6: Components and its props(Without Redux)
  * Then this would have been like Buildings project
* D 7: With Redux
* Files: /src -> actions, components, reducers and index.js

#### App Setup
* Create index.js, App.js
* Hookup semantic-ui in public index
* Observe that App.js is a functional component
    * This is because all the state will now be handled by Redux
* Without Redux: Diagram 06
* With Redux: Diagram 07
    * Reducers for each **state** previously in without redux
* Provider: Diagram 08
    * Here SongDetail is not shown, but it applies to that also and is at the same level as SongList
    * Connect is a very special component as it can communicate with the Provider component
        * This communication is not through prop system but context system
        * Context system allows any Parent component to talk to any descendant component even if there are intermediate components between them
        * Diagram 09: Communication between Connect and Provider
* File Organization: Diagram 04
    * index.js in Actions is so called so that in future imports we can only reference using the actions folder without including the file name 
    * webpack automatically does the above addition of the file with index.js

#### index.js of actions
* type is required and payload is optional
* Create **named export** to export many different functions from a single file
    * export before function declaration
* Use curly braces to import a named export
    * import {selectSong} from '../actions'

#### index.js of reducers
* Referencing Diagram 07
* songsReducer is a static list of songs and is an overkill example
* selectedSongReducer is the other Reducer
* Even though we have one Action Creator, considering the future, we still have the if statement
* Import named export **combineReducers**
* export combineReducers

#### index.js of src
* Referencing Diagram 08
* import Provider, createStore and reducers
* Render App component within Provider and use store as prop after createStore of reducers

#### SongList component
* import named export Component or do React.Component and wire it to App.js

#### Connect component
* Reference diagram: Diagram 09-comms
* Connect component is defined directly inside SongList.js
* Because only SongList needs Connect to reach up to Provide to get list of songs
* Any time, the list of songs changes, the Provider automatically notifies the Connect component
* To do this:
    * import connect
    * export default connect()(SongList)
    ```javascript
    function connect() {
        return function() {
            return 'Hi there';
        }
    }
    connect() // Returns the function
    connect()() // Hi there, here function is getting invoked
    ```
    * To Tell connect to get specific data out of redux store
        * Use a function which is by convention called **mapStateToProps**
        * It does some computation to change the State to Props
        * It's argument is state which is the state of the store
        * Now use this function **mapStateToProps** as argument in connect
        * This will make songs appear as props to SongList
        
#### Rendering List of Songs
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F10%2Fdiagrams.xml
* Referencing Diagram 1
* renderList within SongList component
* 2 returns, 1 for map and 1 for returning the list of songs
* JSX referencing semantic-ui within map of songs
    * floated to appear to the Right hand side of each list item
    * First button is written and then content
    * song title in another div with className content
* call renderList within render method
* But after npm start, we see that it's not displaying proper yet
* So, some styling in render method
    * div of className "ui divided list"
    * After this, we see the button floated to the right
    * But now, it's stretching from all the way from left to right
    * So, for this we add the Grid system(not same as CSS Grid System)
* Add some more styling in App component
* Now it looks good

#### Select Song and Update the state by calling Action Creators
* Done in SongList.js 
* import selectSong from actions
* Pass selectSong to connect as 2nd argument to connect function with both key and value as selectSong using ES2015 syntax
* This selectSong can be used as props in SongList component
* Then inside renderList, onClick inside button we call selectSong with the song being selected
* This changes the state and to verify it, check in mapStateToProps
* Every time the state is changed, the mapStateToProps reruns with the newly created state object
* Why go to the extra work of passing selectSong to connect instead of calling directly within SongList
    * Diagram 10: Redux is not magic
    * If not passed to connect, the action creator alone cannot update the reducers
    * **connect** automatically calls **dispatch** function for us for the action creators provided in the argument whenever it is called in the props.actionCreator of the component

#### SongDetail component
* Diagram 11: SongDetail Component 
* Creating functional component that works with connect
* From reducers, you can see that selectedSong can be obtained from state.selectedSong
* key can be given anything in mapStateToProps
* To display it, we need to go to App.js
* Now we can see that App component doesn't really need to provide configs to its child components
* Now redux provides all this config
* Destructuring song property in SongDetail

```js
// index.js
import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import { createStore } from 'redux';
import App from './components/App';
import reducers from './reducers';

ReactDOM.render(
  <Provider store={createStore(reducers)}>
    <App />
  </Provider>,
  document.querySelector("#root")
);
```
```js
import React from 'react';
import SongList from './SongList';
import SongDetail from './SongDetail';

const App = () => {
    return (
      <div className="ui container grid">
        <div className="ui row">
          <div className="column eight wide">
            <SongList />
          </div>
          <div className="column eight wide">
            <SongDetail />
          </div>
        </div>
      </div>
    );
};

export default App;
```
```js
// SongList.js
import React, { Component } from 'react';
import { connect } from 'react-redux';
import { selectSong } from "../actions";

class SongList extends Component {
    renderList() {
        return this.props.songs.map((song) => {
            return (
                <div className="item" key={song.title}>
                    <div className="right floated content">
                        <button 
                        className="ui button primary"
                        onClick={() => this.props.selectSong(song)}
                        >
                            Select
                        </button>
                    </div>
                    <div className="content">
                        {song.title}
                    </div>
                </div>
            );
        }
        );
    }

    render(){
        return <div className="ui divided list">{this.renderList()}</div>;
    }
}

const mapStateToProps = (state) => {
    return {songs: state.songs};
}

export default connect(mapStateToProps, {selectSong})(SongList);
```
```js
// SongDetail.js
import React from 'react';
import { connect } from 'react-redux';

const SongDetail = ({song}) => {
    if(!song){
        return <div>Select a Song</div>
    }
    return (
      <div>
        <h3>Details for:</h3>
        <p>
            Title: {song.title}
            <br/>
            Duration: {song.duration}
        </p>
      </div>
    );
};

const mapStateToProps = (state) => {
    return { song: state.selectedSong};
}; 

export default connect(mapStateToProps)(SongDetail);
```
```js
// Action's index.js
// Action Creator
export const selectSong = (song) => {
    // Return an Action
    return {
        type: 'SONG_SELECTED',
        payload: song
    };
};
```
```js
// Reducer's index.js
import { combineReducers } from 'redux';


const songsReducer = () => {
    return [
        { title: 'No Scrubs', duration: '4:05' },
        { title: 'Macarena', duration: '2:25' },
        { title: 'All Star', duration: '3:20' },
        { title: 'I Want It That Way', duration: '4:45' },
    ];
};

const selectedSongReducer = (selectedSong=null, action) => {
    if(action.type === 'SONG_SELECTED'){
        return action.payload;
    }

    return selectedSong;
};

export default combineReducers({
    songs: songsReducer,
    selectedSong: selectedSongReducer
});
```
### Redux exercise
* Done in branch redux_exercise
* In exercise, reducer should have one more argument other than action, if action modifies that argument.
* Otherwise, you will find type of undefined error
