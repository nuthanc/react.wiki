### Buildings project #YoutubeAPI #VideoPlayer #Iframe #semantic-ui-grid-row-column

* Diagram link: https://app.diagrams.net/?mode=github#HStephenGrider%2FReduxCodeV2%2Fmaster%2Fdiagrams%2F07%2Fdiagrams.xml
* Repo link: https://github.com/nuthanc/react_udemy/tree/myBuildings/my_buildings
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