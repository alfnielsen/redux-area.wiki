This is a command list for being up and running with a new project in minutes:

> You need to have [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), [npm](https://www.npmjs.com/get-npm) and [Yarn](https://classic.yarnpkg.com/en/docs/install/#mac-stable) installed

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


## Standard file:
**config/configureStore.ts**
```ts
import { combineReducers, createStore } from "redux"
import { composeWithDevTools } from 'redux-devtools-extension/developmentOnly'

import { MyAreaRootReducer, MyAreaState } from "../logic/MyArea"

// Define Store State
export interface IStoreState {
   myArea: MyAreaState
}

// Combine different areas into the store root reducer
export const storeState = {
   myArea: MyAreaRootReducer
}

// Normal redux store setup
export const configureStore = () => {
   const newStore = createStore(
      combineReducers(storeState),
      composeWithDevTools()
   )
   return newStore
}
```

**index.ts**

> It recommended to use an overlay for css like `Sass` (yarn add node-sass) or `styled-components` (yarn add styled-components)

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

**config/AppAreaBase.ts**
```ts
import AreaBase, { ActionCreatorInterceptorOptions } from 'redux-area'

export const AppAreaBase = new AreaBase({
   baseNamePrefix: "@@MyApp",
   addNameSlashes: true,
   addShortNameSlashes: true,
   baseState: {
      loading: false,
      loadingMap: {} as { [key: string]: boolean },
      errorMap: {} as { [key: string]: { current: number, total: number, lastTime: number, message: string, error?: Error } },
   },
   baseFailureAction: (error: Error) => ({ error }),
   baseFailureProducer: ((draft, { error, actionName }) => {
      if (!draft.errorMap[actionName]) {
         draft.errorMap[actionName] = { current: 0, total: 0, lastTime: 0, message: '', error: undefined }
      }
      draft.errorMap[actionName].error = error
      draft.errorMap[actionName].message = error.message
      draft.errorMap[actionName].current++
      draft.errorMap[actionName].total++
      draft.errorMap[actionName].lastTime = (new Date()).getTime()
   }),
   baseActionsIntercept: ({ actionName }: ActionCreatorInterceptorOptions) => ({
      actionName
   }),
   baseInterceptors: {
      "Request": [(draft, { actionName }) => {
         draft.loading = true
         draft.loadingMap[actionName] = true
      }],
      "Success": [(draft, { actionName }) => {
         draft.loading = false
         draft.loadingMap[actionName] = false
         if (draft.errorMap[actionName]) {
            draft.errorMap[actionName].current = 0
         }
      }],
      "Failure": [(draft, { actionName }) => {
         draft.loading = false
         draft.loadingMap[actionName] = false
      }]
   }
})
```

**logic/MyArea.ts**
```ts
import { useCreateArea } from "react-redux-action-dispatchers-hook"

import { AppAreaBase } from "../config/AppAreaBase"
import { IStoreState } from "../config/configureStore"

let area = AppAreaBase.CreateArea({
   namePrefix: 'MyArea',
   state: {
      name: ''
   }
})
//
export const loadName = area
   .addFetch('loadName')
   .successAction((name: string) => ({ name }))
   .successProduce((draft, { name }) => {
      draft.name = name
   })
   .baseFailure()
//

export const setName = area
   .add('setName')
   .action((name: string) => ({ name }))
   .produce((draft, { name }) => {
      draft.name = name
   })

export const useMyArea = () =>
   useCreateArea(
      {
         loadNameRequest: loadName.request,
         loadNameSuccess: loadName.success,
         setName
      },
      (state: IStoreState) => state.myArea
   )

export type MyAreaState = typeof area.initialState
export const MyAreaRootReducer = area.rootReducer()
```
