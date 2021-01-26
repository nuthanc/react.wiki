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

# Blog

### App Overview
* Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F11%2Fdiagrams.xml
* Goals: Diagram 2
* Diagram 3: App Overview
* Components: Diagram 02-comp
* Api: From Axios to JSONPlaceholder API
* Doc link: Diagram 05
    * Resources section: We only care about posts and users endpoints
* Installing dependencies
    * npm install redux react-redux axios redux-thunk
* Dependencies: Diagram 7-deps
* Middleware are functions that are going to change the behavior of Redux store

### App Setup
* Create components, reducers and actions dir along with src index.js
* Dummy reducer within index.js of reducers as we still don't know what reducers we will be having
    * So we export default combineReducers with dummy key and arrow function
* Create PostList component

### PostList component
* Create class based PostList component and import in the App
* Hook up semantic ui in public index.html

### Fetching data in Redux
* Diagram 09-loading: **Data Loading Flow**
    * Interesting Notes: Diagram 10-notice

### Action creator integrated to PostList
* fetchPosts in index.js of actions
* Wire the above in PostList component
* 1st argument in connect is given null because we still don't have any state to give it to the component, else it is always mapStateToProps
* In componentDidMount method

### Making request from Action Creator
* Create apis folder within src and have jsonPlaceholder file
* In that, import axios
* To get endpoint, open up posts endpoint from doc and copy that and take out posts
* Then in index.js of actions import the above file
* We will use async await syntax to fetch the response
* Then assign response to payload
* When npm start is issued, we get the following error
    * Error: Actions must be plain objects. Use custom middleware for async actions

### Reason with the error: Diagram 13-reasons
* Code gets converted to ES2015 syntax, so action creator is not returning the action object
* Can check this by copy-pasting the fetchPosts function in babeljs.io(Enable every Preset in Try it Out page)
* Action Creator is not working as expected because of async-await syntax
* **Flow explained**: Diagram 14-flow
    * Using Promise object by removing async-await can be thought of an approach, but this still doesn't work due to the 2nd reason mentioned in the Diagram
* Flow for Promise: Diagram 11-flow
* Time: Diagram 12-time
* Behind the scenes floe: Diagram 13-flow

### Middleware for handling Asynchronous requests
* Diagram 16-async: 
* Flow for Middleware: Diagram 17-cycle
* What is **Middleware in Redux**: Diagram 18-mw
* **Rules with Redux Thunk**: Diagram 19-thu
* **Redux Thunk behind the scenes**: Diagram 20-thu
* Source code of Redux Thunk: Diagram 21-thu

### Wiring Up Redux-thunk
* Import redux-thunk and applyMiddleware in main index.js
* applyMiddleware is used to connect the middleware to the Redux store
* Pass applyMiddleware with thunk as middleware argument to createStore

### Middleware related changes in actions
* Using dispatch directly within the inner function with the action creator
* We can still use async-await syntax as we don't care what the inner function in ES2015 of async-await returns
* We just need to care about the the outer return function which has arguments of dispatch and getState
* We can refactor this further:
    * function can be made into arrow function
    * getState is not used, so it can be removed from the argument next to dispatch
    * When arrow function with argument is used, parenthesis is optional 
    * In the outer function since only return is only expression, the braces and return can be removed 

### Back with original flow: Diagram 9
* But in the diagram, we use middleware to make the api request
* Now we have to define the reducer
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F12%2Fdiagrams.xml
* Diagram 01-data

### Defining Reducers
* Separate file for each Reducer, then import them in index.js and wire them up to the combineReducers
* Diagram 01-reducers
* Create postsReducers within reducers directory and import and wire up in index.js 
* **Rules of Reducers**: Diagram 03-rules
    * Diagram 04-red: When Redux application is first started, each Reducer gets called 1 time automatically
        * 2 arguments received
        * That 1st argument is equivalent to creating an if statement and initializing it
        ```javascript
            const selectedSongReducer = (selectedSong = null, action ) =>

                equivalent to 

            if (selectedSong === undefined){
                selectedSong = null;
            }
        ```
    * 2nd Rule: Diagram 5-next: 2nd time the Reducer gets called
    * 3rd Rule: Diagram 5-pure:
        * No getting DOM elements
        * No making API requests
    * 4th Rule: Misleading because of one corner case
        * We are never taking state and assigning it
        * In js, strings and numbers are immutable values
        * In js, === for objects and arrays is a reference check and not value check
        * Diagram 4-mutation
        * **Behind the scenes of why we must not mutate the state Video 168**
            * Source code of Redux library: github.com/reduxjs/redux/
            * combineReducers Line 192: hasChanged
            * This block of code gets executed when an action is dispatched
            * If the referenced object's value and not the reference object itself changes, redux will think that there is no change
* Mutations: Diagram 13-mutations
    * **Good ways of mutating state object**

#### PostsReducer
* Argument of state and action and since we are dealing with a list of posts, we'll default state to an empty array
* Return state when there is no action of type FETCH_POSTS
* In order to make sure, we handle every action that comes in our Reducer, we use *switch* syntax
* We are now done with all except the last one in Diagram 1-data

### React App rerendered
* To get Redux data into React side, we define mapStateToProps function and then pass it to connect
* **Every single time our reducer is run, mapStateToProps will be called again**
* The return object from mapStateToProps will appear as props to our component

#### Why 2 console.logs are there in Console when there is only one in PostList(Entire flow in React-Redux)
* This is because when our application is **first loaded up inside the browser, all of our Reducers run one initial time**
* Our React side of the application is going to be rendered one time on the screen
* So the PostList component will be displayed one time on the screen, and empty array is console logged
* After the PostList component shows up on the screen, componentDidMount will be called and we will fetch some data from the api
* After some action is dispatched to the reducer, our Reducer sees it's of type 'FETCH_POSTS' and will return the payload
* Since payload is a totally new value, Redux tells React to re-render its application
* mapStateToProps will be called and the component will be re-rendered with the new state

### renderList method in PostList for List Building
* Within the posts map function, we are gonna add classes of semantic-ui
* Call renderList from render method

### Display Users
* Diagram 2-components: Looks of UI: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F11%2Fdiagrams.xml
* In the api link: jsonplaceholder.typicode.com/posts
    * We see the userId which is the user associated with the Post
* We need to make another API request to get the User associated with the Post
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F12%2Fdiagrams.xml
* Diagram 17-posts: User to Post relationship
##### Easy way to do this:
* Diagram 18-easy:
* But this is not done in a real application
* Under the resources section of our API doc, go to Routes section where you can see we can get details of individual records
##### The right way to do:
* Diagram 19-method:
* We will place the UserHeader component with userId within renderList method

### Fetching Singular Records
* Diagram 16-update: Idea
* In action's index.js file, create new action creator
* ES2015 syntax of backticks instead of doing '/users/' + id

### Displaying the User Header
* Create UserHeader component within components folder and wire it to PostList component
* Import connect and action creator within UserHeader component
* Use componentDidMount method to fetch the User
* this.props.userId is obtained as props passed down from PostList component

### Finding Relevant Users
* Diagram 16-update: Create reducer for action FETCH_USER type
* usersReducers is created and since it has to maintain an array of Users, its default state will be an empty array
* Wire it up in Reducer's index.js file by importing it and adding it as key in combineReducers
* Then in UserHeader.js file, define mapStateToProps function
* Then in render method, find is a builtin method in js arrays
* Initially user will empty, so add that check
* Then return user.name if it is not empty
* Also add className of header
* Also pass mapStateToProps in connect function

### Extracting Logic to MapStateToProps
* UserHeader is getting data of all the Users
* UserHeader is not suitable to get the data of all the Users, and its purpose is to show one User on the screen
* mapStateToProps is used to do precalculations
* Rather than finding the appropriate User within the Component, we do it in mapStateToProps function
* mapStateToProps also receives a second argument called ownProps which is a copy which gets sent to the Component

### Issue: Duplicate requests
* Chrome Inspect and go to Network XHR requests
* Repeated API calls to same endpoint

### Memoizing Functions
* Go to Lodash docs and look for memoize function
* Open Chrome Console on lodash.com
* Shift Enter to go to new line without running the code
* fetch function for making network request
``` javascript
function getUser(id) {
fetch(id);
return 'Made a Request!'
}
// Make request by calling getUser(2)

const memoizedGetUser = _.memoize(getUser)
memoizedGetUser(3)

```
* memoize can be called one time with unique argument and if same argument is called, it returns whatever value was returned previously

### Memoization Issues
* In actions' index.js, import lodash
* Just to understand clearly, turning back arrow syntax to function syntax
* Now which of the 2 functions to memoize in fetchUser
* First we will try be memoizing the outer function
    * This doesn't solve the repeated API requests
    * Every single time, this function is called the memoize is gonna return whatever is called the 1st time, which in this case is a function. So memoize is behaving normally
* Now let's try memoizing the inner function
    * Even now, we are making repeated requests
    * Every time fetchUser is called, new function will be created and then memoized

### One Time Memoization
* Define a function outside our Action Creator, which is going to make a request and then dispatch an action
* Memoize outside of the Action Creator
* Define _fetchUser, _ for meaning Private function
* Pass id and dispatch as arguments to _fetchUser and move async to _fetchUser
* After running npm start, we no longer see the duplicate requests

### Alternate Overfetching Solution
* * Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F12%2Fdiagrams.xml
* Diagram 18-alt: 
* With this, we still need to have fetchPosts and fetchUser action creators
* We need to have action creators that do little things rather than one big thing
* New action creator fetchPostsAndUsers

#### Action Creators in Action Creators
* fetchPostsAndUsers is the only Action creator we are going to call
* We need make sure to dispatch fetchPosts and fetchUser action creators manually
* Since redux-thunks gets activated whenever we **dispatch** a function(mainly) or action creator
* await before dispatch because we don't want to handle any other logic in fetchPostsAndUsers until that asynchronous API call is done
* Wire the new Action Creator in PostList component and replace fetchPosts with fetchPostsAndUsers

### Finding Unique User Ids
* Diagram 18-alt
* Get list of posts
* This is very easy as 2nd argument redux-thunk calls with is getState 
* We can access posts by getState().posts
* _.map can get only the required parameter by passing it as the 2nd argument
* _.uniq for only the unique userId
* Last thing we need to do is to call fetchUser for each unique userId
* There's no need to put await for fetchUsers because we are not doing any logic after this
* Even if we want to do, it's not possible within forEach
* Alternate way would be to use maps and Promises
```javascript
Promise.all(usersIds.map(id => dispatch(fetchUser(id)))).then
# or
await Promise.all(usersIds.map(id => dispatch(fetchUser(id))))
```
* So after doing this, we can remove componentDidMount and fetchUser action creator in UserHeader.js

### Quick Refactor With Chain in index.js of actions
* Remove userIds with all the logic with chain statement of lodash

### App Wrapup
* Inside of root index.js file, we imported redux-thunk and applied as middleware as 2nd argument in createStore, which is then assigned to store
* By applying that middleware
    * Any time we dispatch an action, the action will be sent to redux-thunk as middleware
    * And then after processing by redux-thunk, it will be sent to all the Reducers
* Then store is passed to Provider as prop
* Action creators within Action creators
* Reducers having state as first argument
* Switch syntax in Reducers and ... syntax to append and create a new state
```js
// src's index.js
import React from 'react';
import ReactDOM from 'react-dom';
import {Provider} from 'react-redux';
import {createStore, applyMiddleware} from 'redux';
import thunk from 'redux-thunk';

import App from './components/App';
import reducers from './reducers';

const store = createStore(reducers, applyMiddleware(thunk));

ReactDOM.render(
    <Provider store={store}>
        <App/>
    </Provider>,
    document.querySelector('#root')
);
```

```js
// apis's jsonPlaceholder.js
import axios from 'axios';

export default axios.create({
    baseURL: 'https://jsonplaceholder.typicode.com'
});
```

```js
// components's PostList.js
import React from 'react';
import { connect } from 'react-redux';
import { fetchPostsAndUsers } from '../actions';
import UserHeader from './UserHeader';

class PostList extends React.Component {
    componentDidMount() {
        this.props.fetchPostsAndUsers();
    }

    renderList(){
        return this.props.posts.map(post => {
            return (
                <div className="item" key={post.id}>
                    <i className="large middle aligned icon user" />
                    <div className="content">
                        <div className="description">
                            <h2>{post.title}</h2>
                            <p>{post.body}</p>
                        </div>
                        <UserHeader userId={post.userId}/>
                    </div>
                </div>
            );
        })
    }

    render(){
        return <div className="ui relaxed divided list">{this.renderList()}</div>;
    }
}

const mapStateToProps = (state) => {
    return { posts: state.posts };
}

export default connect(mapStateToProps, {fetchPostsAndUsers})(PostList);
```

```js
// components's UserHeader.js
import React from 'react';
import { connect } from 'react-redux';

class UserHeader extends React.Component {
    
    render(){
        const { user } = this.props;
        if(!user){
            return null;
        }
        return <div className="header">{user.name}</div>;
    }
}

const mapStateToProps = (state, ownProps) => {
    return { user: state.users.find(user => user.id === ownProps.userId) }
};

export default connect(mapStateToProps)(UserHeader);
```

```js
// components's App.js
import React from 'react';
import PostList from './PostList';

const App = () => {
    return (
    <div className="ui container"><PostList/></div>
    );
};

export default App;
```

```js
// actions's index.js
import _ from 'lodash';
import jsonPlaceholder from '../apis/jsonPlaceholder';

export const fetchPostsAndUsers = () => async (dispatch, getState) => {
    await dispatch(fetchPosts());
    _.chain(getState().posts)
        .map('userId')
        .uniq()
        .forEach(id => dispatch(fetchUser(id)))
        .value(); 
}

export const fetchPosts = () =>  async dispatch => {
    const response = await jsonPlaceholder.get('/posts');
    dispatch({type: 'FETCH_POSTS', payload: response.data });
};

export const fetchUser = (id) => async dispatch => {
    const response = await jsonPlaceholder.get(`/users/${id}`);
    dispatch({type: 'FETCH_USER', payload: response.data});
};

// export const fetchUser = id => dispatch => _fetchUser(id, dispatch);

// const _fetchUser = _.memoize(async (id, dispatch) => {
//   const response = await jsonPlaceholder.get(`/users/${id}`);
//   dispatch({ type: "FETCH_USER", payload: response.data });
// });
```

```js
// reducers's usersReducer.js
export default (state = [], action) => {
    switch(action.type){
        case 'FETCH_USER':
            return [...state, action.payload];
        default:
            return state;
    }
};
```

```js
// reducers's index.js
import { combineReducers } from 'redux';
import postsReducer from './postsReducer';
import usersReducer from './usersReducer';

export default combineReducers({
    posts: postsReducer,
    users: usersReducer
});
```

```js
// reducers's postsReducer.js
export default (state = [], action) => {
    switch(action.type) {
        case 'FETCH_POSTS':
            return action.payload;
        default:
            return state;
    }
};
```
# Clone of twitch.tv
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F13%2Fdiagrams.xml
* Diagram 07-foreward
* How twitch or Video Streaming works: Diagram 00-app
* Components involved:
    * Open Broadcaster Software(OBS): Software for recording and streaming video
    * Real Time Messaging Protocol(RTMP) server
    * Viewer's Browser
* Diagram 01-arch: Architecture
* Diagram 01-mockups:
    * Authentication system and Navigation between Pages
* Difference between twitch and our app: Diagram 08-twitch
* Diagram 08-auth: Auth rules
* App Challenges: Diagram 09-challenges
    * Navigation: React router
    * Authentication: Google oauth
    * Forms in Redux
    * CRUD opearation in React/Redux
    * Error handling

### Project setup
* mkdir streams 
* streams is gonna be the general name of our application
* npx create-react-app client
* Check client's README file# Streams API

### Initial Setup
* Inside api directory
* npm init and Enter for everything
* npm i json-server
* npmjs.com/package/json-server documentation
* Check db.json Example file
* Records automatically stored in db.json file

### Setting Up an API server
* db.json is like a database
* Delete "test" inside scripts of package.json and replace with "start"
* It's gonna start up json-server at port 3001 and watches any changes in db.json
* npm start
* That's the setup of API server
### RTMP Server Setup
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F18%2Fdiagrams.xml
* Diagram 2-vid:
* mkdir rtmpserver and cd into it
* npm init
* Diagram 3-rtmp: https://github.com/illuspas/Node-Media-Server
* In the documentation usage, go for npm version
* npm install node-media-server
* Create index.js and copy the code from Github
* In package.json, replace test with start script
* npm start

### OBS installation
* Diagram 2-vid: Different ports
* 3 processes: 1 for client, 1 for api and the other for client
* Diagram 4-obs: Download from this link
* Start OBS on mac

### OBS Scene Setup
* Create a Scene in OBS by clicking on the + sign
* Scene allows to specify different sources of Video, Audio etc
* Click on Sources + sign and select Display Capture and OK
* Click OK for default Display and Crop
* Make sure the whole picture is in View by adjusting the Red bar
* Add Audio Source by clicking on + and select Audio Input Capture
* Select whatever Microphone you have as Device
* To check, Start and Stop Recording eventually creating a Video file

### Video Player Setup
* Diagram 3-rtmp: https://github.com/illuspas/Node-Media-Server
* Accessing the Live Stream in the above doc
* Using http-flv, take the via flv.js over http-flv code and turn it to React Code
* https://npmjs.com/package/flv.js
* In client directory, npm i flv.js

### Implementing FLV JS
* In StreamShow.js of client, import flv
* In render method's return, create a Video element
* In order to get reference, use refs and pass it to video element
* Also pass style props and controls

### Creating a FLV Player
* FLV downloads the video stream and converts into some kind of file that can be played in the HTML video player
* In StreamShow's componentDidMount, create flvplayer based on the Node-Media-Server documentation link
* https://github.com/illuspas/Node-Media-Server#via-flvjs-over-http-flv
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F18%2Fdiagrams.xml
* Diagram 2-vid:
* From OBS doc link, settings->stream

### Optional Player Building
* Error message becuase we are exiting after the if condition where the stream is not loaded
* buildPlayer helper method
* When there is an update like rerendering, componentDidUpdate will be called

### It Works
* In OBS settings->Stream
* Service: Custom, Server: rtmp://localhost/live
* Stream key: 1(id of the stream viewing in the browser)
* Hit Ok and start Streaming
* I had forgot to npm start all 3(i.e, client, api and rtmpserver)

### Cleaning Up with ComponentWillUnmount
* VideoPlayer is still attempting to download and process the video even though we are out of that page
* Clean up VideoPlayer in componentWillUnmount
* End of Streamy application

### The Context System
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F19%2Fdiagrams.xml
* Diagram 6:
* Diagram 9-vs:
* Diagram 10-vs:
* D 11-vs:
# Client

### Project Setup
* Add index.js and components directory in src
* Add App.js in components

### Introducing React Router
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F13%2Fdiagrams.xml
* npm install react-router-dom
* Diagram 9-libs
* In App.js, import BrowserRouter and Route
* URL path: Diagram 15-path

### How React Router Works
* Diagram 10-rr: How React Router Works
* BrowserRouter creates a **history** object, which is responsible for keeping track of the address bar(Just the portion after the domain name and the port)
* BrowserRouter listens for changes to history and then based on path shows the content

### How Paths Get Matched
* We can have multiple Route components that match a given url(path)
    * This is by design for deeply nested React components
* Purpose of exact keyword
    * if exact is removed from the first Route, then if navigated to /pagetwo, we see both PageOne and PageTwo components
* What path property does for us
    * Diagram 12-path,Diagram 13-path and Diagram 14-path
    * Adding exact by itself is equivalent to exact={true} and it does an exact match instead of contains

### How to Not Navigate with React Router
* Anchor tags can be used to Navigate between different paths(But this is a Bad approach)
* But that's not how we want to handle Navigation within React-Router App
* Bad Navigation: Diagram 17-link
    * When the browser receives the index.html file, it dumps(erases) all the previous data(including state data)
* To check this Go the Chrome Inspector and check in Network tab
    * JS bundle contains the React code

### Navigating with React Router
* Import Link from react-router-dom
* This Link replaces the anchor tag
* With Link tag, we do not use href but *to*
* npm start and check in Network tab
* We observe we are not reloading the application at all with Link tag
* If we inspect the link, we see that internally it is an anchor tag
* React-router prevents the browser from navigating to the new page
* Diagram 18-link: What We Want
* This is where the term **Single Page App(SPA)** comes from
    * We are loading a single HTML document
    * Even when navigating, they are using the same HTML document

### Different Router Types
* In addition to BrowserRouter, there are other types also
* Diagram 21-ro: Different Router types
* If HashRouter is used and we open localhost:3000, the # symbol is added automatically
* In MemoryRouter, even when links are clicked, the url doesn't change but navigation still occurs
* BrowserRouter is the most complicated Router type to deploy
* Traditional Server
    * Diagram 20-trad: 
        * Server that returns HTML as opposed to React Application
    * Diagram 21-trad: No route
* React Dev Server: npm start Launches this server
    * Diagram 19-br
    * Network tab:
        * bundle.js: dev resources
        * public dir: Inside our application's public dir which can be accessed like localhost:3000/favicon.ico
    * We have nothing defined inside for Page Two
    * The main key of React Dev Server is it returns a **index.html** file instead of 404 Error
    * This is important because all the route definitions are mentioned on the **client(JS) side**
* With HashRouter, since # is added to URL, it ignores everything after the hash and only localhost is considered
    * Anything after the hash is for the client side to handle

### Component Scaffolding
* Diagram 22-com: **Different components and routes**
* Diagram 24-routes: 
* For different components related to streams, create streams folder within components
    * Create 5 files for CRUD and show

### Wiring Up Routes
* In App.js, import the different streams
* Add Route in BrowserRouter
* Diagram 11-c: **Component Hierarchy**

### Connecting the Header
* For the Header to show up all the time, it is kept outside the BrowserRouter in App Component
* Wire up Semantic-ui in public/index.html
* Create Header.js inside the components directory and wire it up in App.js
* We'll add some classes from semantic-ui
* In Header.js Importing only Link from 'react-router-dom' and then npm start
* We see the following error:
    * You should not use **< Link >** outside a < Router >

### Links Inside Routers
* If anytime, we try to use the Link tag outside the Router, we see the previous mentioned error
* Migrate our architecture to what we see in Diagram 12-vis
* Easy solution is to move the Header component within the BrowserRouter

### OAuth based Authentication
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F14%2Fdiagrams.xml
* Diagram 1: auth
* Diagram 3: Auth types
* Scopes with OAuth: Diagram 3
    * How to get access to Users account
    * Go to google oauth scopes list and then search for the particular scope like gmail, profile etc

### OAuth for Servers vs Browser Apps
* Diagram 2: OAuth flow
* Diagram 5: Flow

### Creating OAuth credentials
* Diagram 06-flow: 
    * Create a new project
    * Go to APIs & Services -> OAuth consent screen 
    * Fill the Application name and then Save
    * Go to credentials -> Create Credentials -> OAuth Client Id
    * Select Web Application
    * Put http://localhost:3000 in Authorized JS origins and enter
    * Click on Create
    * Copy the Client ID:1077856755760-ojqjiumtf2og3thd34jj9pl1mmob0afi.apps.googleusercontent.com

#### Wiring Up Google API library
* In public/index.html and inside the head tag, add the script tag
* To verify, go to Browser -> Console and then type gapi
* In components, create GoogleAuth.js
* Hook up GoogleAuth component in Header.js
* Google API is super popular that it is used in many sites
* So they try keep it as small as possible
* To get our required functionality, we need to *load*, in our case gapi.load('client:auth2')
* We check this in our Network tab and execute the above line
* Now, if gapi is typed in console, we see there are some additional properties inside that object
* Then we can *register* on initialize it with our OAuth client Id
* We only want to register one time, so we put that in componentDidMount method
* gapi is a variable available within *window* scope
* Load takes some amount of time, so we register 2nd argument as a callback 
* While initializing, we give the clientId and the scope
* The scope is about Diagram 4-scopes

### Sending a User into OAuth flow
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F14%2Fdiagrams.xml
* Diagram 7: Doc link
* Checkout Authentication section
* In Chrome console
```javascript
const auth = gapi.auth2.getAuthInstance()
auth // To check all the methods
auth.signIn()
auth.isSignedIn.get()
```

### Rendering Authentication Status
* Flow: Diagram 08-googleauth
* init returns a Promise, then chain can be used after initialization is complete
* Update component level state so that App can be re-rendered
* Since we are using component level state, we need to initialize it
* Helper method: renderAuthButton()
* We need to refresh the page to check SignIn and SignOut

### Updating Auth State
* In Chrome console
```javascript
// To check all the methods
gapi.auth2.getAuthInstance().isSignedIn
// We see listen in proto
``` 
* We don't see the get function there, we see __proto__ Object
* This proto object is how we do inheritance in JS
* JS doesn't have classes but prototypes
* Internally, gapi uses inheritance
* So we'll use listen in then chain
* Add onAuthChange as an arrow function so that it's context is bound to the component

### Displaying Sign In and Sign Out Buttons
* Words to Buttons in renderAuthButton

### OnDemand Sign In and Sign Out
* Two helper functions  onSignIn and onSignOut
* Add onClick event handler to button
    * We don't want to add parenthesis to onClick as it will be called when the Component is rendered and not on clicked

### Redux Architecture Design
* **Diagram 9-signin:** Integration with Redux
* Action creators: Successfully signed in or Successfully signed out
* Why we want to Redux?
    * Cause we want the status in a centralized store which any component can access
* This refactoring is kind of awkward for GoogleAuth component as it's state goes to a series of other components before coming back, when in reality we can obtain through one step
* Alternate flow with proper redux convention: Diagram 10-alt, we don't want this as it scatters GoogleAuthentication all over the place

### Redux Setup
* npm install redux react-redux
* Create new folders within src called actions and reducers
* Create index.js within that
* Within reducers' index.js, create dummy reducer within combineReducers
* In root index.js file, import Provider, createStore, reducers
* Wrap App component with Provider passing store as prop

### Connecting Auth with Action Creators
* In index.js of actions dir, create signIn and signOut action creators
* In GoogleAuth file, import connect, signIn and signOut
* At the bottom, wrap the connect call
* The callback function onAuthChange actually gets called with a boolean argument
* Call signIn and signOut within onAuthChange 

### Building the Auth Reducer
* Create authReducer within reducers dir
* We are using object as default value instead of boolean because we will be using one more property
* state will be having a default value of null isSignedIn
* All uppercase syntax, meaning do not modify
* Remember the ... syntax for creating a new state and then overriding the isSignedIn value
* Then in reducers index.js file, import authReducer
* Export the auth reducer as key and value

### Handling Auth Status Through Redux
* In GoogleAuth.js, add mapStateToProps function
* Take off component level state
    * Remove state initialization at the top of the class
    * Dispatch action in 'then' statement and remove setState
    * In renderAuthButton, change state to props

### Fixed Action Types
* New file in actions called types.js
* Using constants to catch the error in case of missed letters
* Then in actions index.js and reducers authReducer.js, import and use those constants

### Recording the Users ID
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F13%2Fdiagrams.xml
* Entire idea of our application: Diagram 01-arch
    * Orange API server that stores the list of all the streams created by our users
    * Diagram 01-mockups
* npm start and in Chrome Console(Make sure you are signed in)
```js
gapi.auth2.getAuthInstance().currentUser

gapi.auth2.getAuthInstance().currentUser.get().getId()
```
* In GoogleAuth component, in onAuthChange()
    * Pass id to Action creator
* Then in action's index.js file, create the payload using the argument in signIn action
* Then in authReducer, add userId to INITIAL_STATE and update the state while returning
* When a user signs out, they don't want to be associated with our application

### Using Redux Dev Tools to Inspect the Store
* Diagram 22-c
* https://github.com/zalmoxisus/redux-devtools-extension
* The above is Chrome extension for debugging Redux store
* Add it to Chrome and then in the github link, scroll down to Advanced store setup
* Then add that in root index.js file and then npm start
* In Chrome, you should the ReduxDevTools being active
* You can use Action history to jump back in time and observe the states

### Debug Sessions with Redux Dev Tools
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F14%2Fdiagrams.xml
* Diagram 12-tools: 
    * By default when Refreshed, all the data is cleared away
    * But when we enable the debug session, data is persisted
    * Also named sessions can be used for different purposes
    * After you are done debugging, remove that query string

### Forms with Redux Form
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F13%2Fdiagrams.xml
* Diagram 22-c: Create Stream form
* npm install redux-form
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F15%2Fdiagrams.xml
* Diagram 01-redux form: Without Redux forms
* Diagram 02: With **Redux form behind the scenes**

### Useful Redux Form Examples
* Documentation link: redux-form.com
* Checkout Examples section: https://redux-form.com/7.4.2/examples/
* Wizard Form, some point in the future

### Connecting Redux Form
* Diagram 02: With **Redux form behind the scenes**
* In reducers index.js, import reducer from redux-form
* Rename reducer by using as
* Assign it to a very particular key called form

### Creating Forms
* npm start and navigate to /streams/new
* In components/streams, refactor StreamCreate.js to class based component
* Import Field(component) and reduxForm(function) from redux-form
* reduxForm will have same functionality as connect function
* reduxForm will return a function and we are gonna call that function using StreamCreate as argument
* reduxForm takes a single object as argument
    * form which is the name of the form which serves the purpose of the form
    * After adding reduxForm, we'll got a ton of props
* Field Component requires a name prop, which is the name of the property that this Field is going to manage
* General form error:
    * Element type is invalid, expected a string (for built-in components) or a class/function (for composite components) but got: undefined
    * The Field component by itself doesn't know how to show the input

### Automatically Handling Events
* The Field is just a part of the form infrastructure
* We need to pass the component prop, to actually show the form element
* Just input tag only isn't a controlled element
    * Need to assign value property and onChange callback handler
* To convert to controlled element, we need to use the formProps passed as argument
* Short JSX syntax in renderInput where everything from formProps.input is added as properties to input element
* Shorten even feature by destructuring formProps

### Customizing Form Fields
* Customizing renderInput
* Adding prop of label to identify
* Props which are not known to the component are by default passed to the component(which is renderInput in this case) and can be received as additional property in renderInput
* className of ui form in render method for proper spacing

### Handling Form Submission
* Helper method onSubmit in StreamCreate
* Print this.props inside render method to check out all the properties
* Add onSubmit prop to the form element
* To onSubmit, usually pass this.onSubmit, but with redux-form, things are a little different
* We pass this.props.handleSubmit(this.onSubmit)
* handleSubmit will automatically take care of event.preventDefault and doesn't pass event to onSubmit 
* But the values of the form will be passed to onSubmit

### Validation of Form Inputs
* Empty object on clicking Submit when none of the Fields are entered
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F15%2Fdiagrams.xml
* **Diagram 04-flow:**
* In StreamCreate.js, outside the StreamCreate class, create validate arrow function which has the argument formValues
* This formValues contains all the values existing within our form(like title and description in our case)
* If **empty object** is returned, redux-form thinks everything is ok, else there is an error

### Displaying Validation Messages
* validate needs to be wired up to redux-form in the reduxForm of StreamCreate
* Since key and value is same, we can reduce
```js
//validate: validate to validate
```
* Redux-form automatically rerenders our form when there are keys in error object
* Redux-form will look at the name property of Field with error object's key
* If it's the same it's gonna pass to the Field component prop(which is renderInput)
* Destructure meta in renderInput method
* Console log meta to check its properties

### Showing Errors on Touch
* When clicked, the blue boundary indicates that the field is focused
* When clicked anywhere outside, that blue boundary disappears
* AutoComplete can be turned off in input field
* Print meta to check its properties
* Our property of interest is *touched*
* When touched is true, the user selected and then deselected
* renderError helper method
* We get some error and this is caused due to context inside JS classes
    * renderInput is a function that we pass to Field component
    * It's called with unknown value of this
    * Fix it by turning renderInput to an arrow function
* npm start and we don't see any Error message after selecting and deselecting
* Open Chrome console, Inspect by clicking the Title Input
* **Semantic UI will by default hide error messages**, as shown in the CSS display panel as display:none

### Highlighting Errored Fields
* Form should have class name of *error* to display error messages
* To highlight errored fields, a classname of error can be given to renderInput div according to some logic

### Creating Streams
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F16%2Fdiagrams.xml
* Diagram 1-arch: **Architecture**
    * Our Application is running inside the Viewer's Browser
* Browser to API server with details of the New Stream
* Diagram 2-arch: Further details of API server
    * Plain list of records

### RESTful Conventions
* Package to help us put together API server: json-server
* npmjs.com/package/json-server
* Diagram 5-rest, 4-crud: REST

### Setting Up an API Server
* Create api directory inside streams and Navigate to it
* npm init and Enter for everything
* npm i json-server
* npmjs.com/package/json-server documentation
* Check db.json Example file
* Checkout README.md in api directory
* In the future, npm start at both **client and api**

### Creating Streams Through Action Creators
* When form is submitted, an Ajax request or Network request to our API 
* In client directory, npm i axios redux-thunk
* Create apis under src directory and create streams.js inside apis
* In actions index.js, import streams from apis
* Create createStreams action creator, which accepts all the formValues
* Asynchronous action creator using redux-thunk
* Check only posting to the api
* Then in StreamCreate.js, import connect and need to hook up connect

### Creating a Stream with REST conventions
* Remove export default in StreamCreate and create formWrapped
* Then in onSubmit, call createStream action creator
* Then in root index.js file, wire up redux-thunk
* npm start in both client and api
* Pull up Network requests in Chrome, filter by XHR
* Error because we didn't bind the callback function onSubmit with an arrow function
* After submitting, we see that entry in api db.json

### Dispatching Actions After Stream Creation
* Complete the await in createStream action creator
* In types.js file, export CREATE_STREAM
* In actions index.js, import CREATE_STREAM and dispatch the action

### Bulk Action Creators
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F16%2Fdiagrams.xml
* Diagram 5-ac: Response column
* Creating all Action creators now due to the RESTful convention
* Create types in types.js file
* Action creators for each one in actions index.js

### ObjectBased Reducers
* Diagram 6-reducer: Reducer structure 1
* Diagram 10-option: Reducer structure 2
* Diagram 7-reducer: Reducer Good practices
    * Updating easy with *object* than with an *array*

### Key Interpolation Syntax
```js
const newState = { ...state };
newState[action.payload.id] = action.payload;
return newState;

//The above 3 can be replaced with
return { ...state, [action.payload.id]: action.payload };
```

### Handling Fetching Creating and Updating
* Create streamReducer.js in reducers
* Diagram 5-ac: Different reducers to different types

### Deleting Properties with Omit
* Diagram 7-reducer: Omit from lodash
* npm install lodash
* In streamReducer import lodash
* action.payload contains only id in case of DELETE_STREAM
* omit creates a new object with the key removed

### Merging Lists of Records
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F16%2Fdiagrams.xml
* Diagram 13-mapkeys:
* mapKeys returns an object
* ... Take key-value pairs from the mapKeys object and add it to the new big object
* Then in reducers index.js file, import streamReducer and add it as property in combineReducers

### Fetching a List of All Streams
* In components StreamList.js, import connect and fetchStreams
* We want componentDidMount lifecycle method, so turning into a class-based component
* mapStateToProps still not added
* At this point, just want to see list in Redux-dev-tools of Chrome
* So, with npm start in api and client, go to Home or Root page and open Redux-dev-tools and open State

### Rendering All Streams
* Diagram Link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F13%2Fdiagrams.xml
* Diagram 01 - mockups:
* Define mapStateToProps in StreamList
    * object to array (Object.values)
* https://stackoverflow.com/questions/31284169/parse-error-adjacent-jsx-elements-must-be-wrapped-in-an-enclosing-tag

### Associating Streams with Users
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F16%2Fdiagrams.xml
* Diagram 9-stream: General strucuture of stream object
* When we return a function from an Action creator, Redux-thunk automatically calls with 2 arguments dispatch and getState
* So in createStream of actions index.js, add getState and destructure userId
* Check redux store if you don't remember the state
* Then npm start and navigate to streams/new

### Conditionally Showing Edit and Delete 
* Streams created by me have buttons on it
* In StreamList.js, expand state of mapStateToProps to get currentUserId
* renderAdmin helper method and call it from renderList
* Test using npm start
* For Edit/Delete Buttons to appear properly, need to move them at the very start of renderList div with className item

### Linking to Stream Creation
* renderCreate helper method in StreaList
* currentUserId can be used, but we already have a specific attribute doing that(isSignedIn)
* Add isSignedIn to mapStateToProps
* For navigating we use Link component instead of anchor tag
* So import Link and use it with to attribute
* To make button on far right-hand side, manually add style property in div
* Call it in render method

### When to Navigate Users
* npm start and Chrome Network requests XHR in /streams/new page
* Unexpected behaviour of not navigating/notification after Stream was created
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F16%2Fdiagrams.xml
* Diagram 16-intent: Programmatic Navigation
* Diagram 17-soon: 
* Diagram 18-time:
* Navigate from createStream Action creator after a successful api response

### History Preferences
* Diagram 14-nav: 
* Diagram 16-arch:
* Internally, *BrowserRouter creates the History object*
* When BrowserRouter renders some Component, BrowserRouter passes the history object passes as prop to the Component
* But we need history object inside Action Creator and not Component which is actually difficult
* Diagram 17-ac: Pass history from Component to Action creator
    * But this is not ideal
* **Diagram 15-hist:** Plain router with history creation
* History object: Everything after the port or domain

### Creating a Browser History Object
* Create new file called history.js in src directory
* history package automatically installed with react-router-dom
* And only 2 statements, that's it
* In components App.js file, replace BrowserRouter with Router

### Implementing Programmatic Navigation
* In actions index.js, import history
* In createStream action, history push the new route we want to navigate to

### Manually changing API records
* Navigate to api directory
* Remove the entries from db.json file

### URLBased Selection
* Diagram 24-url:
* Diagram 22-e:
* Diagram 23-url:

### Wildcard Navigation
* In StreamList component, update renderAdmin with Link instead of button
* In App.js file, :id in StreamEdit Route
* After the colon can be anything, but we reference the same variable within the Component prop

### More on Route Params
* In StreamEdit component, add props and console log it to check
* All props are coming from React-router-dom
* StreamEdit rendered by Route

### Selecting Records from State
* Import connect and wire up mapStateToProps in StreamEdit
* ownProps has the same reference to props within StreamEdit
* Check console.log of props after mapStateToProps is defined
* stream shows as undefined
* When directly the StreamEdit page is loaded, it appears as if there is no data, but when coming from StreamList to StreamEdit, we see that stream is defined now

### Component Isolation with React Router
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F16%2Fdiagrams.xml
* **Diagram 25-path:**
* Obey this rule in Diagram 26-fetch:

### Fetching a Stream for Edit Stream
* In StreamEdit component, refactor to Class based component
* import fetchStream and pass it to connect and access it in componentDidMount to fetch the streams

### Real Code Reuse
* From App mockup Diagram, we see that CreateStream and EditStream is same except the data and the Action creator
* Diagram 21-edit:
* Create StreamForm in components->streams
* Copy everything from StreamCreate and copy to StreamForm
* No need to pass Action Creator in connect, in fact no need of connect function at all
* onSubmit is passed as prop

### Refactoring Stream Creation
* In StreamCreate, no need of Field and Redux form
* Import StreamForm and delete renderError, renderInput, validate and formWrapped
* All JSX removed from render

### Setting Initial Values
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F16%2Fdiagrams.xml
* Diagram 22-edit: **Redux-form wrapped StreamForm**
* In StreamEdit, import editStream also from actions
* Import StreamForm
* Define onSubmit function
* Return appropriate JSX in render method
* Pass editStream to connect
* Pass special property called initialValues to StreamForm
* Second set of parenthesis for object
* title and description should be same as what is defined in StreamForm Field
* Pass this.props.stream to initialValues which has title and description as properties

### Avoiding Changes to Properties
* Technicality problem as id and userId was also passed
* formValues must only contain properties that are supposed to change in the form
* The real issue is we are putting the entire stream in initialValues
* So, to handle this import lodash and use pick
* pick creates a new object
* Check in ReduxDev tools form->streamForm->values

### Edit Form Submissions
* In StreamEdit, need to change onSubmit
* In actions index.js, need to navigate to root directory after successful edit
* npm start and test it
* But after edit, the buttons disappear

### PUT vs PATCH Requests
* To checkt the previous error, Chrome console-> Network tab in root page
* Check GET streams
* Since userId is missing, the buttons don't appear
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F16%2Fdiagrams.xml
* Diagram 5-ac:
* PUT request has a side effect as it replaces
* So in editStreams action creator, make a patch request instead of put request

### Why Use Portals
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F17%2Fdiagrams.xml
* Diagram 1-mocks: DeleteStream
* Show a Modal window to the User
* Diagram 2-nesting: **Traditional React layout**
* Diagram 3-modal:
* Create modal.html in public directory
* Access this modal inside the browser using localhost:3000/modal.html

### More on Using Portals
* Outer div of modal serves as grey background
* Inner div of modal-body represents the white window with the contents
* But this alone won't suffice as it will be obscured behind Sidebar
* Diagram 4-modal: **z-index**
    * CSS rule what element should be rendered on top of another element
* Wrench into the plan where modal is deeply nested within other components which have a lot of styling applied to it
* Diagram 5-modal: **Stacking Context**
* Sidebar compared against Positioned
* Whenever z-index is same, whichever appears later is displayed on top
* Diagram 6-sol:
* Make Modal direct child of body

### Creating a Portal
* Create Modal.js in components dir
* Notice we are importing react-dom which we do only in the root component(index.js) file
* createPortal takes 2 arguments
* If directly attached to body, it will replace all the contents in the body
* So create another div
* Inside public/index.html, after div id root add id of modal
* Then in Modal.js, add modal selector as second argument to createPortal
* In StreamDelete component, return Modal component
* Where we use Portals: Modal, Django, Java application

### Hiding a Modal
* Semantic UI->modules->Modal
* In Modal.js, use the above document
* Click on background to make the modal go away
* This is done by programmatic navigation
* Issue of Event propagation
    * If child element doesn't handle the event, it will bubble up to the parent element
* So add a click event handler to modal as well and stop propagation

### Making the Modal Reusable
* Props to Modal in StreamDelete.js
* Use those props in Modal.js

### React Fragments
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F17%2Fdiagrams.xml
* Diagram 7-fragment:
* Multiple jsx to variable not allowed, so wrapped within div
* Diagram 8-fragment:
* In StreamDelete, replace div with React fragment
* React fragment can also be shortened to the below
```js
<>
</>
```
* Some linters think that the above may be error, so we explicityly mention that

### OnDismiss From the Parent
* Remove history.push to root dir in Modal.js
* Call props.onDismiss in Modal.js
* onDismiss as props in StreamDelete

### Reminder on Path Params
* In App.js, :id in Route
* In StreamList.js, add Link element for Delete

### Fetching the Deletiom Stream
* StreamDelete to class based component
* Add componentDidMount
* Import connect for wiring up Action creator

### Conditionally Showing Stream Details
* Define mapStateToProps in StreamDelete
* Helper method of renderContent instead of just Loading text
* Pass that as props

### Deleting a Stream
* In StreamDelete, import Link
* Use Link instead of button for Cancel
* For Delete, add actionCreator of deleteStream
* Use arrowFunction instead of directly calling because of id
```js
const id = this.props.match.params.id;
//to
const { id } = this.props.match.params;
```
* In actions index.js, add history.push to root dir

### Viewing a Stream
* In App.js, streams/show to streams/:id in Route
* In StreamList, Link element to stream title

### Switches with ReactRouter
* /streams/new, we see both StreamCreate and StreamShow
* :id is taking new, so it's showing StreamShow
* Import Switch in App.js and wrap all the routes within it
* Switch shows only the 1st Route that gets matched

### Showing a Stream
* In StreamShow, import connect and fetchStream

### RTMP Server Setup
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F18%2Fdiagrams.xml
* Diagram 2-vid:
* mkdir rtmpserver and cd into it
* npm init
* Diagram 3-rtmp: Docs
* More in rtmpserver's README




```js
// src's index.js
import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import { createStore, applyMiddleware, compose } from 'redux';
import reduxThunk from 'redux-thunk';

import App from './components/App';
import reducers from './reducers';

const composeEnhancers = window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ || compose;
const store = createStore(reducers, composeEnhancers(applyMiddleware(reduxThunk)));

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.querySelector('#root')
);

```

```js
// src's history.js
import { createBrowserHistory } from 'history';

export default createBrowserHistory();
```

```js
// apis's streams.js
import axios from 'axios';

export default axios.create({
  baseURL: 'http://localhost:3001'
});
```

```js
// components's Header.js
import React from 'react';
import { Link } from 'react-router-dom';
import GoogleAuth from './GoogleAuth';

const Header = () => {
  return (
    <div className="ui secondary pointing menu">
      <Link to="/" className="item">
        Streamy
      </Link>
      <div className="right menu">
        <Link to="/" className="item">
          All Streams
        </Link>
        <GoogleAuth />
      </div>
    </div>
  );
};

export default Header;

```

```js
// components's GoogleAuth.js
import React from 'react';
import { connect } from 'react-redux';
import { signIn, signOut } from '../actions';

class GoogleAuth extends React.Component {
  componentDidMount() {
    window.gapi.load('client:auth2', () => {
      window.gapi.client
        .init({
          clientId:
            '1077856755760-ojqjiumtf2og3thd34jj9pl1mmob0afi.apps.googleusercontent.com',
          scope: 'email'
        })
        .then(() => {
          this.auth = window.gapi.auth2.getAuthInstance();
          this.onAuthChange(this.auth.isSignedIn.get());
          this.auth.isSignedIn.listen(this.onAuthChange);
        });
    });
  }

  onAuthChange = isSignedIn => {
    if (isSignedIn) {
      this.props.signIn(this.auth.currentUser.get().getId());
    } else {
      this.props.signOut();
    }
  };

  renderAuthButton() {
    if (this.props.isSignedIn === null) {
      return null;
    } else if (this.props.isSignedIn) {
      return (
        <button onClick={this.onSignOutClick} className="ui red google button">
          <i className="google icon" />
          Sign Out
        </button>
      );
    } else {
      return (
        <button onClick={this.onSignInClick} className="ui red google button">
          <i className="google icon" />
          Sign In with Google
        </button>
      );
    }
  }

  onSignInClick = () => {
    this.auth.signIn();
  };

  onSignOutClick = () => {
    this.auth.signOut();
  };

  render() {
    return <div>{this.renderAuthButton()}</div>;
  }
}

const mapStateToProps = state => {
  return { isSignedIn: state.auth.isSignedIn };
};

export default connect(mapStateToProps, { signIn, signOut })(GoogleAuth);

```

```js
// components's Modal.js
import React from 'react';
import ReactDOM from 'react-dom';

const Modal = (props) => {
  return ReactDOM.createPortal(
    <div onClick={props.onDismiss} className="ui dimmer modals visible active">
      <div onClick={(e) => e.stopPropagation()}className="ui standard modal visible active">
        <div className="header">{props.title}</div>
        <div className="content">
          {props.content}
        </div>
        <div className="actions">
          {props.actions}
        </div>
      </div>
    </div>,
    document.querySelector('#modal')
  )
};

export default Modal;

```

```js
// components's App.js
import React from 'react';
import { Router, Route, Switch } from 'react-router-dom';
import StreamCreate from './streams/StreamCreate';
import StreamEdit from './streams/StreamEdit';
import StreamDelete from './streams/StreamDelete';
import StreamShow from './streams/StreamShow';
import StreamList from './streams/StreamList';
import Header from './Header';
import history from '../history';

const App = () => {
  return (
    <div className="ui container">
      <Router history={history}>
        <div>
          <Header />
          <Switch>
            <Route path="/" exact component={StreamList} />
            <Route path="/streams/new" exact component={StreamCreate} />
            <Route path="/streams/edit/:id" exact component={StreamEdit} />
            <Route path="/streams/delete/:id" exact component={StreamDelete} />
            <Route path="/streams/:id" exact component={StreamShow} />
          </Switch>
        </div>
      </Router>
    </div>
  );
};

export default App;

```

```js
// streams's StreamForm.js
import React from 'react';
import { Field, reduxForm } from 'redux-form';

class StreamForm extends React.Component {
  renderError = ({ error, touched }) => {
    if (touched && error) {
      return (
        <div className="ui error message">
          <div className="header">{error}</div>
        </div>
      );
    }
  };

  renderInput = ({ input, label, meta }) => {
    const className = `field ${meta.error && meta.touched ? 'error' : ''}`;
    return (
      <div className={className}>
        <label>{label}</label>
        <input {...input} autoComplete="off" />
        {this.renderError(meta)}
      </div>
    );
  };

  onSubmit = (formValues) => {
    this.props.onSubmit(formValues);
  };

  render() {
    return (
      <form
        onSubmit={this.props.handleSubmit(this.onSubmit)}
        className="ui form error"
      >
        <Field name="title" component={this.renderInput} label="Enter Title" />
        <Field
          name="description"
          component={this.renderInput}
          label="Enter Description"
        />
        <button className="ui button primary">Submit</button>
      </form>
    );
  }
}

const validate = (formValues) => {
  const errors = {};
  if (!formValues.title) {
    errors.title = 'You must enter a title';
  }

  if (!formValues.description) {
    errors.description = 'You must enter a description';
  }

  return errors;
};

export default reduxForm({
  form: 'streamForm',
  validate,
})(StreamForm);


```

```js
// streams's StreamDelete.js
import React from 'react';
import { connect } from 'react-redux';
import { Link } from 'react-router-dom';
import Modal from '../Modal';
import history from '../../history';
import { fetchStream, deleteStream } from '../../actions';

class StreamDelete extends React.Component {
  componentDidMount() {
    this.props.fetchStream(this.props.match.params.id);
  }

  renderActions() {
    const { id } = this.props.match.params;
    return (
      <>
        <button
          onClick={() => this.props.deleteStream(id)}
          className="ui button negative"
        >
          Delete
        </button>
        <Link to="/" className="ui button">
          Cancel
        </Link>
      </>
    );
  }

  renderContent() {
    if (!this.props.stream) {
      return 'Are you sure you want to delete this stream?';
    }
    return `Are you sure you want to delete the stream with title: ${this.props.stream.title}`;
  }

  render() {
    return (
      <Modal
        title="Delete Stream"
        content={this.renderContent()}
        actions={this.renderActions()}
        onDismiss={() => history.push('/')}
      />
    );
  }
}

const mapStateToProps = (state, ownProps) => {
  return { stream: state.streams[ownProps.match.params.id] };
};

export default connect(mapStateToProps, { fetchStream, deleteStream })(
  StreamDelete
);

```

```js
// streams's StreamCreate.js
import React from 'react';
import { connect } from 'react-redux';
import { createStream } from '../../actions';
import StreamForm from './StreamForm';

class StreamCreate extends React.Component {
  onSubmit = (formValues) => {
    this.props.createStream(formValues);
  };

  render() {
    return (
      <div>
        <h3>Create a Stream</h3>
        <StreamForm onSubmit={this.onSubmit} />
      </div>
    );
  }
}

export default connect(null, { createStream })(StreamCreate);

```

```js
// streams's StreamShow.js
import React from 'react';
import flv from 'flv.js';
import { connect } from 'react-redux';
import { fetchStream } from '../../actions';

class StreamShow extends React.Component {
  constructor(props) {
    super(props);

    this.videoRef = React.createRef();
  }
  componentDidMount() {
    const { id } = this.props.match.params;

    this.props.fetchStream(id);
    this.buildPlayer();
  }

  componentDidUpdate() {
    this.buildPlayer();
  }

  componentWillUnmount() {
    this.player.destroy()
  }

  buildPlayer() {
    if (this.player || !this.props.stream) {
      return;
    }
    const { id } = this.props.match.params;

    this.player = flv.createPlayer({
      type: 'flv',
      url: `http://localhost:8000/live/${id}.flv`,
    });
    this.player.attachMediaElement(this.videoRef.current);
    this.player.load();
  }

  render() {
    if (!this.props.stream) {
      return <div>Loading...</div>;
    }
    const { title, description } = this.props.stream;
    return (
      <div>
        <video ref={this.videoRef} style={{ width: '100%' }} controls />
        <h1>{title}</h1>
        <h5>{description}</h5>
      </div>
    );
  }
}

const mapStateToProps = (state, ownProps) => {
  return { stream: state.streams[ownProps.match.params.id] };
};

export default connect(mapStateToProps, { fetchStream })(StreamShow);

```

```js
// streams's StreamList.js
import React from 'react';
import { connect } from 'react-redux';
import { Link } from 'react-router-dom';
import { fetchStreams } from '../../actions';

class StreamList extends React.Component {
  componentDidMount() {
    this.props.fetchStreams();
  }

  renderAdmin(stream) {
    if (stream.userId === this.props.currentUserId) {
      return (
        <div className="right floated content">
          <Link to={`/streams/edit/${stream.id}`} className="ui button primary">
            Edit
          </Link>
          <Link
            to={`/streams/delete/${stream.id}`}
            className="ui button negative"
          >
            Delete
          </Link>
        </div>
      );
    }
  }

  renderList() {
    return this.props.streams.map((stream) => {
      return (
        <div className="item" key={stream.id}>
          {this.renderAdmin(stream)}
          <i className="large middle aligned icon camera" />
          <div className="content">
            <Link to={`/streams/${stream.id}`} className="header">{stream.title}</Link>
            <div className="description">{stream.description}</div>
          </div>
        </div>
      );
    });
  }

  renderCreate() {
    if (this.props.isSignedIn) {
      return (
        <div style={{ textAlign: 'right' }}>
          <Link to="/streams/new" className="ui button primary">
            Create Stream
          </Link>
        </div>
      );
    }
  }

  render() {
    return (
      <React.Fragment>
        <h2>Streams</h2>
        <div className="ui celled list">{this.renderList()}</div>
        {this.renderCreate()}
      </React.Fragment>
    );
  }
}

const mapStateToProps = (state) => {
  return {
    streams: Object.values(state.streams),
    currentUserId: state.auth.userId,
    isSignedIn: state.auth.isSignedIn,
  };
};

export default connect(mapStateToProps, { fetchStreams })(StreamList);

```

```js
// streams's StreamEdit.js
import _ from 'lodash';
import React from 'react';
import { connect } from 'react-redux';
import { fetchStream, editStream } from '../../actions';
import StreamForm from './StreamForm';

class StreamEdit extends React.Component {
  componentDidMount() {
    this.props.fetchStream(this.props.match.params.id);
  }

  onSubmit = (formValues) => {
    this.props.editStream(this.props.match.params.id, formValues);
  };

  render() {
    if (!this.props.stream) {
      return <div>Loading...</div>;
    }
    return (
      <div>
        <h3>Edit a Stream</h3>
        <StreamForm
          initialValues={_.pick(this.props.stream, 'title', 'description')}
          onSubmit={this.onSubmit}
        />
      </div>
    );
  }
}

const mapStateToProps = (state, ownProps) => {
  return { stream: state.streams[ownProps.match.params.id] };
};

export default connect(mapStateToProps, { fetchStream, editStream })(
  StreamEdit
);

```

```js
// actions's types.js
export const SIGN_IN = 'SIGN_IN';
export const SIGN_OUT = 'SIGN_OUT';
export const CREATE_STREAM = 'CREATE_STREAM';
export const FETCH_STREAM = 'FETCH_STREAM';
export const FETCH_STREAMS = 'FETCH_STREAMS';
export const DELETE_STREAM = 'DELETE_STREAM';
export const EDIT_STREAM = 'EDIT_STREAM';

```

```js
// actions's index.js
import streams from '../apis/streams';
import history from '../history';
import {
  SIGN_IN,
  SIGN_OUT,
  CREATE_STREAM,
  FETCH_STREAM,
  FETCH_STREAMS,
  DELETE_STREAM,
  EDIT_STREAM,
} from './types';

export const signIn = (userId) => {
  return {
    type: SIGN_IN,
    payload: userId,
  };
};

export const signOut = () => {
  return {
    type: SIGN_OUT,
  };
};

export const createStream = (formValues) => async (dispatch, getState) => {
  const { userId } = getState().auth;
  const response = await streams.post('/streams', { ...formValues, userId });

  dispatch({ type: CREATE_STREAM, payload: response.data });
  history.push('/');
};

export const fetchStreams = () => async (dispatch) => {
  const response = await streams.get('/streams');

  dispatch({ type: FETCH_STREAMS, payload: response.data });
};

export const fetchStream = (id) => async (dispatch) => {
  const response = await streams.get(`/streams/${id}`);

  dispatch({ type: FETCH_STREAM, payload: response.data });
};

export const editStream = (id, formValues) => async (dispatch) => {
  const response = await streams.patch(`/streams/${id}`, formValues);

  dispatch({ type: EDIT_STREAM, payload: response.data });
  history.push('/');
};

export const deleteStream = (id) => async (dispatch) => {
  await streams.delete(`/streams/${id}`);

  dispatch({ type: DELETE_STREAM, payload: id });
  history.push('/');
};

```

```js
// reducers's streamReducer.js
import _ from 'lodash';
import {
  FETCH_STREAM,
  FETCH_STREAMS,
  EDIT_STREAM,
  CREATE_STREAM,
  DELETE_STREAM,
} from '../actions/types';

export default (state = {}, action) => {
  switch (action.type) {
    case FETCH_STREAMS:
      return { ...state, ..._.mapKeys(action.payload, 'id') }
    case FETCH_STREAM:
      return { ...state, [action.payload.id]: action.payload };
    case CREATE_STREAM:
      return { ...state, [action.payload.id]: action.payload };
    case EDIT_STREAM:
      return { ...state, [action.payload.id]: action.payload };
    case DELETE_STREAM:
      return _.omit(state, action.payload)
    default:
      return state;
  }
};

```

```js
// reducers's index.js
import { combineReducers } from 'redux';
import { reducer as formReducer } from 'redux-form';
import authReducer from './authReducer';
import streamReducer from './streamReducer';

export default combineReducers({
  auth: authReducer,
  form: formReducer,
  streams: streamReducer
});

```

```js
// reducers's authReducer.js
import { SIGN_IN, SIGN_OUT } from '../actions/types';

const INITIAL_STATE = {
  isSignedIn: null,
  userId: null
};

export default (state = INITIAL_STATE, action) => {
    switch(action.type) {
      case SIGN_IN:
        return { ...state, isSignedIn: true, userId: action.payload };
      case SIGN_OUT:
        return { ...state, isSignedIn: false, userId: null }
      default:
        return state;
    }
};

```
# The Context System
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F19%2Fdiagrams.xml
* Diagram 6:
* Diagram 9-vs:
* Diagram 10-vs:
* D 11-vs:

### An App with Context
* D 1-mock:
* D 2-mock: Components
* D 2-props: Using Props system
* D 2-context: Using Context system
* npx create-react-app translate

### App Generation
* Create index.js in src after deleting the previous files
* Create App.js in components
* Add semantic-ui in public index.html

### Selecting a Language
* In App.js, add state object
* Add onClick prop to i tags

### A Touch More Setup
* Create UserCreate.js, Field.js and Button.js in components
* Import UserCreate in App.js

### Getting Data Out of Context
* D 14-context: Pipe in which data is sent
* D 13-context: Data Into the pipe
* D 15-context:

### Creating Context Objects
* New folder of contexts inside src dir
* Create LanguageContext.js inside it, so that it can be imported only where it is required
* createContext creates the context
* Default value can be provided to the createContext call
* In Button.js, import LanguageContext
* D 13-parts: contextType to link Button to Context object
* *contextType* is a special property name
* static because attaching property directly to the class
* It can also be set by the following
```js
Button.contextType = LanguageContext
```
* Not only strings but any kind like object, arrays etc in context object is possible

### Consuming the Context Value
* Get the context value in text for Button and Field

### The Context Provider
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F19%2Fdiagrams.xml
* D 15-context:
* In App, import LanguageContext and wrap UserCreate with LanguageContext.Provider
* Provide *value* prop(special name) to Provider

### Gotchas Around Providers
* console log createContext in LanguageContext.js
* D 16-pro:
* The value prop doesn't have to be a state property
* It can be any other value
* D 20-flow:
* D 21-hard:
* D 22-diff:
* Provider is creating a separate pipe of info every time we use it

### Accessing Data with Consumers
* In Button.js, contextType is not required when Consumer is used
* We always provide one Child to the Consumer which is a function
* The function will be called with whatever value is inside the pipe

### Pulling From Multiple Contexts
* Consumer is used when there are multiple Contexts
* D 24-m:
* Create ColorContext.js in contexts dir
* We don't have to provide a default value to createContext
* Import this in App.js
* It doesn't matter if we wrap ColorContext outside of LanguageContext or inside of it
* In Button.js, import ColorContext and wrap button with it
* Move code within ColorContext to helper function

### Replacing Redux with Context
* D 29-r:
* D 28: Redux vs Context
* D 27:
* Create LanguageSelector.js inside components
* Cut and paste div from App.js to LanguageSelector
* Pass onLanguageChange as prop to LanguageSelector in App.js after importing it

### Creating a Store Component
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F20%2Fdiagrams.xml
* D 6-cont: 
  * state withing App.js is kind of *business logic*
  * Inside the render method is *view logic*
* D 3-hier:
  * LanguageStore to contain all the business logic

### Implementing a Language Store
* D 3-hier:
* In LanguageContext.js, store createContext in Context(note the capital C) and create LanguageStore
  * Components need to have a capital letter, else React assumes it is a normal jsx or html
* We need to make sure that all of the other components be wrapped with Context.Provider to get the context
```js
<LanguageStore>
  <div>
    <form>
    </form>
    <LanguageSelector />
  </div >
</LanguageStore>

//The above jsx and component will be available in this.props.children
```
* Only export is for named export

### Rendering the Language Store
* In App.js, import LanguageStore and remove unnecessary items

### Connecting the Selector to the Store
* In LanguageSelector, import LanguageContext and console log this.context to check the state and callback being sent

### Connecting the Field and Button to the Store
* In Field.js, use this.context.language
* In Button.js, destructure language property in LanguageContext Consumer

### Context vs Redux Recap
* Diagram link: https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F20%2Fdiagrams.xml
* D 4-context:

### Introducing Hooks
* https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F21%2Fdiagrams.xml
* D 00-now:
* D 1-hooks:
* D 2-share: Why functional when Class based is present

### App Overview
* D 2-mock:
* D 3-json:
* npx create-react-app hooks-simple
```js
// src's index.js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './components/App';

ReactDOM.render(<App />, document.querySelector('#root'));

```

```js
// contexts's LanguageContext.js
import React from 'react';

const Context = React.createContext('english');

export class LanguageStore extends React.Component {
  state = { language: 'english' };

  onLanguageChange = (language) => {
    this.setState({ language });
  };

  render() {
    return (
      <Context.Provider
        value={{ ...this.state, onLanguageChange: this.onLanguageChange }}
      >
        {this.props.children}
      </Context.Provider>
    );
  }
}

export default Context;

```

```js
// contexts's ColorContext.js
import React from 'react';

export default React.createContext();
```

```js
// components's LanguageSelector.js
import React from 'react';
import LanguageContext from '../contexts/LanguageContext';

class LanguageSelector extends React.Component {
  static contextType = LanguageContext;

  render() {
    return (
      <div>
          Select a Language:
          <i
            className="flag us"
            onClick={() => this.context.onLanguageChange('english')}
          />
          <i
            className="flag nl"
            onClick={() => this.context.onLanguageChange('dutch')}
          />
        </div>
    )
  }
}

export default LanguageSelector;
```

```js
// components's Field.js
import React from 'react';
import LanguageContext from '../contexts/LanguageContext'

class Field extends React.Component {
  static contextType = LanguageContext;
  render() {
    const text = this.context.language === 'english' ? 'Name' : 'Naam';
    return (
      <div className="ui field">
        <label>{text}</label>
        <input />
      </div>
    )
  }
}

export default Field;
```

```js
// components's UserCreate.js
import React from 'react';
import Field from './Field';
import Button from './Button';

const UserCreate = () => {
  return (
    <div className="ui form">
      <Field/>
      <Button/>
    </div>
  )
}

export default UserCreate;
```

```js
// components's Button.js
import React from 'react';
import LanguageContext from '../contexts/LanguageContext';
import ColorContext from '../contexts/ColorContext';

class Button extends React.Component {
  renderSubmit(language) {
    return language === 'english' ? 'Submit' : 'Voorleggen';
  }

  renderButton(color) {
    return (
      <button className={`ui button ${color}`}>
        <LanguageContext.Consumer>
          {({ language }) => this.renderSubmit(language)}
        </LanguageContext.Consumer>
      </button>
    );
  }

  render() {
    return (
      <ColorContext.Consumer>
        {(color) => this.renderButton(color)}
      </ColorContext.Consumer>
    );
  }
}

export default Button;

```

```js
// components's App.js
import React from 'react';
import UserCreate from './UserCreate';
import { LanguageStore } from '../contexts/LanguageContext';
import ColorContext from '../contexts/ColorContext';
import LanguageSelector from './LanguageSelector';

class App extends React.Component {

  render() {
    return (
      <div className="ui container">
        <LanguageStore>
          <LanguageSelector/>

          <ColorContext.Provider value="red">
            <UserCreate />
          </ColorContext.Provider>
        </LanguageStore>
      </div>
    );
  }
}

export default App;

```
### Introducing Hooks
* https://www.draw.io/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FStephenGrider%2Fredux-code%2Fmaster%2Fdiagrams%2F21%2Fdiagrams.xml
* D 00-now:
* D 1-hooks:
* D 2-share: Why functional when Class based is present

### App Overview
* D 2-mock:
* D 3-json:
* npx create-react-app hooks-simple

### Building Stateful Class Components
* Create index.js inside src
* Create components dir inside src and create App.js
* D 5-hier:
* Create class based component first in App.js

### The UseState Hook
* D 6-hooks: 
* Import useState in App.js
* Change from Class based to Functional Component
* useState and assign to Array
* npm start

### UseState in Detail
* useState with **Array Destructuring**
```js
const colors = ['red', 'green']
const [colorOne, colorTwo] = colors;
//colorOne is red
//colorTwo is green
```
* D 9-useState:
* D 10-same: Individual values instead of an object

### Building the ResourceList
* D 5-hier:
* D 11-app:
* Create ResourceList.js in components
* Import ResourceList in App.js and call that component and pass resource as prop

### Fetching a Given Resource
* jsonplaceholder.typicode.com and scroll down to Resources
* Checkout posts and todos endpoints
* npm i axios
* npm start
* In ResourceList, import axios
* Use componentDidMount lifecycle method to make Network request
* Check in Networks tab of browser for xhr requests
* Async for Waiting until response is fetched
* On clicking todos, we are not getting 200 or changes in the Network tab

### ComponentDidUpdate vs ComponentDidMount
* D 12-flow: componentDidMount gets called one single time
* So, we need to use componentDidUpdate
* Not recommended step in componentDidUpdate
```js
async componentDidUpdate() {
    const response = await axios.get(`http://jsonplaceholder.typicode.com/${this.props.resource}`);

    this.setState({ resources: response.data })
  }
```
* componentDidUpdate gets called whenever the parent component rerenders itself or setState inside the particular component(ResourceList)
* componentDidUpdate keeps running endlessly because of this
* A little check to componentDidUpdate can be applied
* npm start
* It works now
* But class based components have this nasty duplicate logic and additional check

### Refactoring a Class to a Function
* Import useState and useEffect
* Save and npm start to see if it renders without any Error messages

### Lifecycles with UseEffect
* Receive props as argument in ResourceList
* Destructure resource
* D 13-useEffect:
  * First argument: callback function
  * Second argument: Empty array
* npm start and check in Network tab
* While clicking on Todos nothing happens

### Updates with UseEffect
* Same issue as componentDidUpdate
* Place resource inside the array in useEffect's 2nd argument
* npm start and check
* It works
* If same button is clicked again and again, there is no request in the Network tab
* D 16:
* D 17-call:
  * Only when there is a change, useEffect calls the arrow function

### Does It Get Called
* D 15-arr:
  * When the 2nd argument to useEffect is not passed, it gets called non-stop 
  * With empty array, it gets invoked the 1st time(every time), but the 2nd time it doesn't get called: Identical to *componentDidMount*
  
### Quick Gotcha with UseEffect
* useEffect cannot use async or promise function as 1st argument
* Alternatively we can define an invoke an arrow function as 1st argument
```js
const fetchResource = async (resource) => {
    const response = await axios.get(
      `http://jsonplaceholder.typicode.com/${resource}`
    );

    setResources(response.data);
  };

  useEffect(() => {
    fetchResource(resource);
  }, [resource]);

  // The below is used

useEffect(() => {
  (async resource => {
    const response = await axios.get(
      `http://jsonplaceholder.typicode.com/${resource}`
    );
    setResources(response.data);
  })(resource);
}, [resource]);

//This is similar to 
const hi = () => console.log('hi')
hi()
hi

(() => console.log('hi'))()
```

### Rendering a List
* Change length to multi-line JSX

### Actual Code Reuse
* D 1-hooks:
* D 2-share:
* D 18-reuse:
* Extracting hook related logic to a separate function
* useResources is that function

### Code Reuse with Hooks
* Create a separate file called useResources.js inside components dir
* Files that export a function are lowercase
* Cut that useResources function and paste it here
* Import useResources in ResourceList
* Actual reuse case for users endpoint
* Create UserList.js in components dir
* Import UserList in App.js
* UserList is making code reuse
  * Zero Code Logic in UserList

```js
// src's index.js
import React from 'react';
import ReactDOM from 'react-dom';
import App from './components/App';

ReactDOM.render(<App />, document.querySelector('#root'));

```

```js
// components's useResources.js
import { useState, useEffect } from 'react';
import axios from 'axios';

const useResources = (resource) => {
  const [resources, setResources] = useState([]);

  useEffect(() => {
    (async (resource) => {
      const response = await axios.get(
        `http://jsonplaceholder.typicode.com/${resource}`
      );
      setResources(response.data);
    })(resource);
  }, [resource]);

  return resources;
};

export default useResources;
```

```js
// components's UserList.js
import React from 'react';
import useResources from './useResources';

const UserList = () => {
  const users = useResources('users');

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
};

export default UserList;
```

```js
// components's App.js
import React, { useState } from 'react';
import ResourceList from './ResourceList';
import UserList from './UserList';

const App = () => {
  const [resource, setResource ] = useState('posts')
  return (
    <div>
      <UserList />
      <div>
        <button onClick={() => setResource('posts')}>
          Posts
        </button>
        <button onClick={() => setResource('todos')}>
          Todos
        </button>
      </div>
      <ResourceList resource={resource} />
    </div>
  );
};

export default App;

```

```js
// components's ResourceList.js
import React from 'react';
import useResources from './useResources';

const ResourceList = ({ resource }) => {
  const resources = useResources(resource);

  return (
    <ul>
      {resources.map((record) => (
        <li key={record.id}>{record.title}</li>
      ))}
    </ul>
  );
};

export default ResourceList;

```
### App Overview
* npm install
* npm start

### Refactoring a Class to a Function
* Import useState and useEffect
* Define new functional component called App and cherry-pick from class based component
* [](empty array) meaning run only 1 time in useEffect
* Update setState and the states

### Extracting Reusable Logic
* Create useLocation.js inside src
* Put the state and effect logic there and return lat and errorMessage
* Import useLocation in index.js
```js
// src's SeasonDisplay.js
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

```js
// src's useLocation.js
import { useState, useEffect } from 'react';

export default () => {
  const [lat, setLat] = useState(null);
  const [errorMessage, setErrorMessage] = useState('');

  useEffect(() => {
    navigator.geolocation.getCurrentPosition(
      (position) => setLat(position.coords.latitude),
      (err) => setErrorMessage(err.message)
    );
  }, []);

  return [lat, errorMessage];
}
```

```js
// src's index.js
import React, { useState, useEffect } from 'react';
import ReactDOM from 'react-dom';
import SeasonDisplay from './SeasonDisplay';
import Spinner from './Spinner';
import useLocation from './useLocation';

const App = () => {
  const [lat, errorMessage] = useLocation();

  let content;
  if (errorMessage) {
    content = <div>Error: {errorMessage}</div>;
  } else if (lat) {
    content = <SeasonDisplay lat={lat} />;
  } else {
    content = <Spinner message="Please accept location request" />;
  }

  return <div className="border red">{content}</div>;
};

ReactDOM.render(<App />, document.querySelector('#root'));

```

```js
// src's Spinner.js
import React from 'react';

const Spinner = (props) => {
    return (
        <div className="ui active dimmer">
            <div className="ui big text loader">{props.message}</div>
        </div>
    );
}

Spinner.defaultProps = {
    message: 'Loading...'
}

export default Spinner;
```

```css
// src's SeasonDisplay.css
.icon-left {
    position: absolute;
    top: 10px;
    left: 10px;
}

.icon-right {
    position: absolute;
    bottom: 10px;
    right: 10px;
}

.season-display.winter i {
    color: blue;
}

.season-display.summer i {
    color: red;
}

.season-display {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

.winter {
    background-color: aliceblue;
}

.summer {
    background-color: orange;
}
```
