In redux-area we will talk about:

- action

This is an `action creator`, a method the generate an redux action, which is a plain object with at least a `type: string` property.

From version 0.3.1, redux-area will also include `actionName: string`

Redux-area calculate the interface for each action by making a union of the result of an action creator and adding the `type` and `actionName` under the hood _(plus the result of action interceptions, if is added to the redux-area)_

- produce (comes from the [immer](https://github.com/immerjs/immer) project).

This is called a `reducer` in normal redux. A reducer takes the current state an and action and return the next state.
A `procuder` takes a proxy of the state an and action and don't return anything. In the producer you can mutate the proxy state called a `draft` and [immer](https://github.com/immerjs/immer) will calculate the next state from the `draft` proxy. ([Immer](https://github.com/immerjs/immer) will also make the next state immutable, ensuring the principles of redux)

- fetch

Redux-area has a specialized `addFetch` method, that generate 3 actions (a request, success and failure).
This is simply to enable less code writing and to group this common functionality, that does servser/api calls.

Combined with 'omitting' and 'interception' this can radically simplify the code needed.