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