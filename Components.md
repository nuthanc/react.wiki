### Components

* Diagram link: https://app.diagrams.net/?mode=github#HStephenGrider%2FReduxCodeV2%2Fmaster%2Fdiagrams%2F03%2Fdiagrams.xml
* Repo link: https://github.com/nuthanc/react_udemy/tree/components/components/src
* Component Nesting, Reusability and Configuration
* Component Hierarchy in Google Search example
  * Header
  * SearchBar
  * Footer
* Example of props.children
```js
            <SegmentCard>
                <div className="ui icon header">
                    <i className="pdf file outline icon"></i>
                    No documents are listed for this customer.
                </div>
                <div className="ui primary button">Add Document</div>
            </SegmentCard>
```
```js
const SegmentCard = (props) => {
    return (
        <div className="ui placeholder segment">
            {props.children}
        </div>
    );
}
```
