I’m starting to discover things about react+redux which makes me understand more about the weirdly awesome aspects of it.

## Reducers modify by copying
What I mean here is that in order to change property ‘name’ on a Person object what you really do is make a new object containing the other properties pointing to the same place, plus the new ‘name’ property.   This is usually done with a trick involving [Object.assign](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) which is the most terse way of doing this as a one-liner. This has three important reasons why it matters:

- By pointing to the root of every state, the redux engine can keep track of every previous state (install redux devtools for chrome, you can see the state transitions and go forward/backward in time)
- state copies are ‘lightweight’ in that most things point to the old object, and only the few things which changed are actually copied. That means most versions of the state tree point the majority of objects into shared objects from other versions of the state tree.
- You can ensure any given ‘level’ of the tree changed by doing an === or a simple pointer compare, you don’t need a deep-equals (recursive equality)

These may be non-obvious why it matters at first but there is a method to the madness, and after reading the rest of this you’ll get a better idea of why.

## Rendering only happens when props change
The connect() function creates a virtual component that wraps your component, and that component implements [`shouldComponentUpdate`](https://facebook.github.io/react/docs/advanced-performance.html#avoiding-reconciling-the-dom) on the outer component. Important thing to note here is that this shouldComponentUpdate only will return true if the props change.  (note it does a shallow comparison using === so it’s a cheap comparison… basically leveraging property #3 above)

This is super super handy, this means that if your components are a function of state,  you can let redux ensure the minimal amount of rendering happens, which is fast.

## use mapStateToProps wisely
Because of the above rendering efficiency rule, it stands to mention that you want to put the minimal amount of state required to render your function into props. So you’ll see mapStateToProps return some piece deep into the tree often.

In other words, if a given Component has mapStateToProps return  state.submission.applications and you submit an action that will modify data inside state.submission.courses, it will not cause the component to re-render, which means react can save a lot of rendering time. This is a lot easier than writing custom state transforms for react stateful components.

## combineReducers is your friend, if you understand it
A lot of times, you don’t need to write a custom reducer, and you can compose together a bunch of ‘standard’ reducers that are reusable like the form reducers. combineReducers simply is a reducer that maps multiple reducers onto keys in an object(dictionary), so it helps you make a nested tree of data, and following the combineReducers helps you understand the ‘shape’ of your data

## Action creators are simply an abstraction (mostly)
For example, this is valid to dispatch:
```
dispatch({type: ‘NEW_APPLICATION’, payload: { ‘application’: { ‘id’: 123, … } } })
```

However, you usually see this:
```
dispatch(newApplication(application))
```

where newApplication is
```
function newApplication(application) {
    return {type: ‘NEW_APPLICATION’, payload: { application: application } }
}
```

This is simply an abstraction to take the actual redux action structure out of your component code and make the action creators more reusable and testable.

because of this, action creators are often abstractions on yet other action creators when there exists a sensible thing. For example:
```
function newApplication(application) {
    return formActions.change(`submission.application.applications[${application.id}]`, application)
}
```

The above simply uses the primitives from react-redux-form to avoid writing more reducers if we don’t have to, but it abstracts `react-redux-form` from the component somewhat.

## Flux Standard Actions
A flux standard action is a redux action where the primary keys are type (a string identifying the action type) and payload which is everything else. The primary reason to make your actions flux standard actions is so that the ‘shape’ is predictable (a lot of reducers check action.type and also the redux web add-on will show action.type in your action tree

A selector is a function which transforms state into a value of importance
Sometimes, the most convenient way to represent state in the state tree is not convenient for working with it in a component. Especially for certain components, like maybe one which needs to show a drop-down list or another situation with ordered data, which also is likely to get a performance boost out of not re-rendering many times.

To deal with that, you can write selectors. Technically, mapStateToProps is a selector, but more commonly things we call selectors do more than simply accessing a property off somewhere, they also do some transform.

There is a library [reselect](https://github.com/reactjs/reselect) which is used for generating efficient selectors. What reselect does is given a specific set of inputs, if the inputs are unchanged, the result of the function based on those inputs is memoized and we don’t have to run the function again.  The equality comparison, similar to react, is the triple-equals, so reselect is therefore a really great companion to redux.

To create a selector, you take any number of input selectors, 1 or more simple functions which tell you based on state input which value is to be used for the selector. These values are checked by reference equality, and if any of them change, then the last function, the ‘expensive function’, is run with the inputs of the input selectors. If the values in question are unchanged, then the selector returns the last computed value without returning the function.

Here’s  a contrived example which returns a sorted list of team members and applications combined, and if either of these collections change, then it rebuilds the sorted list (in a contrived world where team members and applications were lists of names, not objects… needs an additional step to rip the names out if you need more features)
```js
export const sortedPeople = createSelector(
    (state) => state.something.team_members,
    (state) => state.something.applications.data,
    (team_members, applications) => {
        // this function is only run if team_members or applications.data changes.
        let allPeople = [].concat(team_members).concat(applications)
        allPeople.sort()
        return allPeople
    }
)
```
Usage of the above:  people = sortedPeople(state) (or likely used in mapStateToProps)

## Why put loading state into redux?
The standard solution is when you hit a component which needs a data, go load its data. However, sometimes you need to know if something is an empty list because it’s truly empty or because you haven’t loaded it yet, and in an SPA(single-page-app), we don’t necessarily know how many times someone is going to navigate back to the same component,  Furthermore, multiple pages might rely on the same data that is ‘owned’ by a different page, but is the same data across them (like say, the list of all accountabilities, or even the accountability page using team member data. For this reason, the ability to track state about what we have / haven’t loaded is important, to make sure we’re not loading stuff again, and that is the primary rationale behind LoadingMultiState.

I’m still working on my theory for the ‘loader’ pattern to strike a balance between strong coupling and really verbose repetitive wiring of actions and reducers in inter-related pairs, but the general concept of tracking the loading state is still important.

## More topics I intend to write about

- why choosing good keys are important on rendering lists of things