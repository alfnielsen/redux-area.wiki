This is a command list for being up and running with a new project in minutes:

> You need to have [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), [Npm](https://www.npmjs.com/get-npm) and [Yarn](https://classic.yarnpkg.com/en/docs/install/#mac-stable) installed

_(You can omit `yarn` and use `npm i <command>` instead)_

Add create react app with typescript template (this take a minute or two)
```
>> yarn create react-app my-app --template typescript
```
Add typescript and test
```
>> yarn add typescript @types/node @types/react @types/react-dom @types/jest
```
Add redux packages including redux-area
```
>> yarn add redux react-redux @types/react-redux redux-area
```
Note for testing redux-area version 0.4.0 you need to add @next: `redux-area@next`

Now add redux devtools (You need to install the [Browser extension](http://extension.remotedev.io/) as well)
```
>> yarn add -D redux-devtools-extension
```




This is you can now start you project, happy hacking!


### Standard file:
**config/configureStore.ts**
```ts
import { combineReducers, createStore } from "redux"
import { composeWithDevTools } from 'redux-devtools-extension/developmentOnly'

import { IMyAreaState, MyAreaRootReducer } from "../logic/MyArea"

// Optional create full interface for entire store:
export interface StoreState {
   myArea: IMyAreaState
}

// Combine different areas into the store root reducer
const rootReducer = combineReducers({
   myArea: MyAreaRootReducer
})

// Normal redux store setup
const configureStore = () => {
   const newStore = createStore(
      rootReducer,
      composeWithDevTools()
   )
   return newStore
}
```

**index.ts**
```ts
import React from "react"
import ReactDOM from "react-dom"
import { Provider } from "react-redux"

import App from "./App"
import { configureStore } from "./config/configureStore"
import * as serviceWorker from "./serviceWorker"

import "./index.css"

const store = configureStore()

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById("root")
)

// If you want your app to work offline and load faster, you can change
// unregister() to register() below. Note this comes with some pitfalls.
// Learn more about service workers: https://bit.ly/CRA-PWA
serviceWorker.unregister()
```

