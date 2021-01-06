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

### Pics project

* Get search term from user and show the fetched images on the screen in a list
