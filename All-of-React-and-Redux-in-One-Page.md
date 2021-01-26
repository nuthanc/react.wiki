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