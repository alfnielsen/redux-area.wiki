The setup for a redux store is the same as normal redux:

```ts
// configureStore.ts

import { createStore, combineReducers } from "redux"
import { MyAreaRootReducer, IMyAreaState } from "./MyArea.ts"
import { OtherAreaRootReducer, IOtherAreaState } from "./OtherAreaReducer.ts"
// import { composeWithDevTools } from 'redux-devtools-extension/developmentOnly' // <-- Add for Dev Extention

// Optional create full interface for entire store:
export interface StoreState {
  myArea: IMyAreaState
  otherArea: IOtherAreaState
}

// Combined different areas into the store root reducer
const rootReducer = combineReducers({
  myArea: MyAreaRootReducer,
  otherArea: OtherAreaRootReducer
})

// Normal redux store setup
const configureStore = () => {
  const newStore = createStore(
    rootReducer
    // composeWithDevTools() // <-- Add for Dev Extention
    //applyMiddleware(...middleware),
  )
  return newStore
}
```