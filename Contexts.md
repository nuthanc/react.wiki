### React Context system

* Used for passing data through the Component tree without having to pass props down manually at every level
* To send data
  * Provider and value in provider is the context(it can be value or an object(state))
* To receive data
  * Consumer and within the Consumer fetch the data in arrow function as Parameter
  ```js
  <LanguageContext.Consumer>
          {({ language }) => this.renderSubmit(language)}
  </LanguageContext.Consumer>
  ```
  * Using static contextType and getting the value using this.context
  ```js
  static contextType = LanguageContext;
  render() {
    const text = this.context.language === 'english' ? 'Name' : 'Naam';
  ```


```js
// LanguageContext.js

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

