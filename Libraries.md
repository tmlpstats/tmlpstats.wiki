# NPM Libraries

A brief explanation of the libraries we're using, what they're good for, and how to use them.

## Ponyfill/Polyfill

These add ECMAscript 5/6 features to browsers which are missing them, primarily IE/safari and mobile browsers.
Ponyfills do so in a 'safer' way by not editing the original class object but simply providing an alternate method.

### array-find
Adds [`Array.prototype.find`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find) - missing in IE9-11

Usage: 
```javascript
import { arrayFind } from '../reusable/ponyfill'

var a = [1, 2, 7, 3]

arrayFind(a, (x) => x > 2) // returns 7, which is the first element found which matches the candidate function
```

### object-assign
Adds [`Object.assign`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) - missing in IE9-11 and mobile.

This is used often in Redux reducers to avoid mutating an object.

Usage:
```javascript
import { objectAssign } from '../reusable/ponyfill'
const obj1 = {x: 11}
var foo = objectAssign({}, obj1, {a: 9})
```

### es6-promise
Provides the [`Promise`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) builtin for IE9-11. Required by fetch and also for some other code working with promises.

### fetch-ponyfill
Adds the [`fetch`](https://developer.mozilla.org/en-US/docs/Web/API/GlobalFetch/fetch) builtin and also `Request` and `Response` classes - Currently a [WhatWG spec](https://fetch.spec.whatwg.org/) and not available in most browsers natively. Think `jQuery.ajax` but built in with intention of cross-compatibility across node and browsers


## General Utilities

### lodash
This is a big toolkit of general utilities for working with arrays and objects, provides things like getters, mapping, pruning, filtering, and such based on candidate functions or arrays. Too many things to list here, but think of it as similar to all the utility stuff that is in jQuery minus the DOM selectors and minus ajax

An important facet of lodash is that you can import only the functions from lodash you want, rather than the whole kit & caboodle - lets us keep our distribution size small.

```javascript

import objectPick from 'lodash/pick'

const x = {a: 9, b: 10, c: 11, d: 12}
objectPick(x, ['a', 'b'])  // returns a copy of x with only properties 'a' and 'b'
```

### normalizr

Takes nested resources (single child and one-to-many) and turns them into references to the IDs, and normalizes/deduplicates the child resources into a dictionary keyed by the ID.

```javascript

import { Schema, arrayOf } from 'normalizr'

export const TeamMember = Schema('team_members')
export const Person = Schema('people')
export const Center = Schema('centers', {idAttribute: 'abbreviation'})

Center.define({
  team_members: arrayOf(TeamMember)
})

TeamMember.define({
  person: Person
})

/// Maybe in another file
import { normalize } from 'normalizr'
import { Center } from './data'

const v = { 
  id: 123,
  abbreviation: 'CN', 
  name: 'City Name',
  team_members: [
      { id: 1, name: 'Bob'},
      { id: 2, name: 'Joe'},
      { id: 3, name: 'Anne'},
  ]
}

var n = normalize(v, Center)
/*
Above returns something like:

{ 
  entities: {
      team_members: {
         1: { id: 1, name: 'Bob'},
         2: { id: 2, name: 'Joe'},
         [...]
      },
      centers: {
        'CN': {
          id: 123,
          abbreviation: 'CN', 
          name: 'City Name',
          team_members: [1, 2, 3]
        }
     }
   }
}
*/
```
Normalizr is very handy for taking JSON responses from the API and turning them into more redux-friendly objects for managing a collection.

### reselect

Reselect works well with Redux, but is not attached to redux either. It lets you memoize the result of expensive data transformation on some input data in a different format, often in your `mapStateToProps` function but also sometimes in components and reducers as well.

## Redux Enhancers/Middleware

These help make either the redux experience more usable or add some functionality to the store.

### redux-thunk

These allow you to turn any action creator into a "thunk" - Basically a thunk is a function that will be called with a pointer to dispatch and the getState, and can dispatch more actions, even after the thunk is done executing (allowing you to do asynchronous calls, for example).  

Furthermore, the result of a thunk is also returned to the caller of `dispatch`, which we typically use to pass a `Promise` back out that the caller can chain onto.

### redux-responsive

This adds the `browser` object to the redux store, which will key off of browser transitions across given size boundaries. This allows you to write responsive code using browser.greaterThan and lessThan.

```javascript

// This is assuming you mapped state.browser in mapStateToProps
class MyComponent {
  render() {
    const { browser } = this.props
    if (browser.greaterThan.large) {
      return <div>LARGE</div>
    } else {
      return <div>not large</div>
    }
  }
}
```

### react-router-redux

This dispatches actions whenever the URL changes, so that the state of react-router is held within redux, and subsequently URL changes are visible to react reducers