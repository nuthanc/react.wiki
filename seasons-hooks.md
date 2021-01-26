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
