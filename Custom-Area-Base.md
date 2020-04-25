You can create custom base for areas in your application.

You can make one for all part of the app or create different for different part of your application.

```ts
// AreaBase.ts
import AreaBase from 'redux-area'

// Some base file that you will import into the files,
// where your need your custom base.

export const myCustomBase = new AreaBase({
   baseNamePrefix: "@@MyApp",
   addNameSlashes: true,
   addShortNameSlashes: true,
   baseState: {
      propertyThatShouldBeOnEveryArea: string, // Define props for all area's
      loading: false,
      loadingMap: { },
      error: undefined,
      errorMessage: ''
   } as IFetchAreaBaseState,
   baseFailureAction: (error: Error) => ({ error }),
   baseFailureProducer: ((draft, { error }) => {
      draft.error = error
      draft.errorMessage = error.message
   }),
   baseActionsIntercept: ({ actionName, actionsTags }: ActionCreatorInterceptorOptions) => ({
      actionName,
      actionsTags // In this custom Base we want to add the actionsTags to all actions!
   }),
   baseInterceptors: {
      "Request": [(draft, { actionName }) => {
         draft.loading = true
         draft.loadingMap[actionName] = true
      }],
      "Success": [(draft, { actionName }) => {
         draft.loading = false
         draft.loadingMap[actionName] = false
      }],
      "Failure": [(draft, { actionName }) => {
         draft.loading = false
         draft.loadingMap[actionName] = false
      }]
   }
})
```

You can then use your custom base like the `SimpleAreaBase` and `FetchAreaBase`

```ts
import { myCustomBase } from './AreaBase'
 
let area = myCustomBase.CreateArea({
   namePrefix: 'MyArea',
   state: {
      name: ''
   } as IMyLocalAreaState
})

```


### This Custom AreaBase includes an ErrorMap:

```ts
import AreaBase from "redux-area"

interface IAppAreaBaseState {
   loading: boolean,
   loadingMap: { [key: string]: boolean },
   error?: Error,
   errorMessage: string,
   errorMap: { [key: string]: { error: Error, message: string, count: number } },
}

export var AppAreaBase = new AreaBase({
   baseNamePrefix: "@@App",
   addNameSlashes: true,
   addShortNameSlashes: true,
   baseState: {
      loading: false,
      loadingMap: {},
      error: undefined,
      errorMap: {},
      errorMessage: ''
   } as IAppAreaBaseState,
   baseFailureAction: (error: Error) => ({ error }),
   baseFailureProducer: ((draft, { error, actionName }) => {
      draft.error = error
      draft.errorMessage = error.message
      draft.errorMap[actionName] = {
         error,
         message: error.message,
         // We can use error count for re-try pattern or logging.
         count: draft.errorMap[actionName] ? draft.errorMap[actionName].count + 1 : 1
      }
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
            draft.errorMap[actionName].count = 0 // reset count on success
         }
      }],
      "Failure": [(draft, { actionName }) => {
         draft.loading = false
         draft.loadingMap[actionName] = false
      }]
   }
})

```


### This Custom AreaBase includes an ErrorMap and a trackingMAp

This uses the `Clear` tag (`.clear` is added to `addFetch` from 0.4.12):

```ts
import AreaBase, { ActionCreatorInterceptorOptions } from 'redux-area'

export enum ActionTracking {
  Requested = 'Requested',
  Succeeded = 'Succeeded',
  Failed = 'Failed',
}
export interface IAppAreaBaseState {
  loading: boolean
  trackingMap: { [actionName: string]: ActionTracking }
  error?: Error
  errorMessage: string
  errorMap: {
    [key: string]: {
      error: Error
      message: string
      count: number
      currentCount: number
    }
  }
}

export const AppAreaBase = new AreaBase({
  baseNamePrefix: '@@Comcare',
  addNameSlashes: true,
  addShortNameSlashes: true,
  baseState: {
    loading: false,
    trackingMap: {},
    error: undefined,
    errorMap: {},
    errorMessage: '',
  } as IAppAreaBaseState,
  baseFailureAction: (error: Error) => ({ error }),
  baseFailureProducer: (draft, { error, actionName }) => {
    draft.error = error
    draft.errorMessage = error.message
    draft.errorMap[actionName] = {
      error,
      message: error.message,
      count: draft.errorMap[actionName]
        ? draft.errorMap[actionName].count + 1
        : 1,
      currentCount: draft.errorMap[actionName]
        ? draft.errorMap[actionName].count + 1
        : 1,
    }
  },
  baseActionsIntercept: ({ actionName }: ActionCreatorInterceptorOptions) => ({
    actionName,
  }),
  baseInterceptors: {
    Request: [
      (draft, { actionName }) => {
        draft.loading = true
        draft.trackingMap[actionName] = ActionTracking.Requested
      },
    ],
    Success: [
      (draft, { actionName }) => {
        draft.loading = false
        draft.trackingMap[actionName] = ActionTracking.Succeeded
        if (draft.errorMap[actionName]) {
          draft.errorMap[actionName].currentCount = 0
        }
      },
    ],
    Failure: [
      (draft, { actionName }) => {
        draft.loading = false
        draft.trackingMap[actionName] = ActionTracking.Failed
      },
    ],
    Clear: [
      (draft, { actionName }) => {
        delete draft.trackingMap[actionName]
      },
    ],
  },
})

```

This will make it easy to track a server call, and display the tracking in view:

```ts
  // EX: Code in view. 
  // The 'trackingMap' is the in the action area in the redux store
  // 'undefined' if no tracking has started (or the '.clear' method has been called)
  const trackCatalogRequest = trackingMap[myFetchAction.actionName] 
  if(trackCatalogRequest) { /* This main: requested | succeeded | failed */ }
  if(trackCatalogRequest === ActionTracking.requested ) { /* Show loading icon */ }
  if(trackCatalogRequest === ActionTracking.succeded) { /* display succes and or maybe call myFetchAction.clear() */ }
  if(trackCatalogRequest === ActionTracking.failed) { /* show error */ }

```


