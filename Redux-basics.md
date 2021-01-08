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