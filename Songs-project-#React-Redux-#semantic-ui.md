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
