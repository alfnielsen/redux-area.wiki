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


This Custom AreaBase includes an ErrorMap:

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


### @next version only: 

This is in preview and will most likely be added to redux-area soon.

you can try it you by installing the next: npm i redux-area@next


AreaBase with `trackingMap` using new action trackingUuid.
This enabled you to follow fetches, by holding on the the trackingUuid from your first action.

This enables an easy way of promise like handling of server call, but keeping full redux tracking.


```ts
// AreaBase.ts
import AreaBase, { ActionCreatorInterceptorOptions } from 'redux-area'

export enum ActionTracking {
  requested,
  succeeded,
  failed,
}
export interface IAppAreaBaseState {
  loading: boolean
  loadingMap: { [key: string]: boolean }
  trackingMap: { [key_uuid: string]: ActionTracking }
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
    loadingMap: {},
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
  baseActionsIntercept: ({
    actionName,
    trackingUuid,
  }: ActionCreatorInterceptorOptions) => ({
    actionName,
    trackingUuid,
  }),
  baseInterceptors: {
    Request: [
      (draft, { actionName, trackingUuid }) => {
        draft.loading = true
        draft.loadingMap[actionName] = true
        draft.trackingMap[actionName + trackingUuid] = ActionTracking.requested
      },
    ],
    Success: [
      (draft, { actionName, trackingUuid }) => {
        draft.loading = false
        draft.loadingMap[actionName] = false
        draft.trackingMap[actionName + trackingUuid] = ActionTracking.succeeded
        if (draft.errorMap[actionName]) {
          draft.errorMap[actionName].currentCount = 0
        }
      },
    ],
    Failure: [
      (draft, { actionName, trackingUuid }) => {
        draft.loading = false
        draft.loadingMap[actionName] = false
        draft.trackingMap[actionName + trackingUuid] = ActionTracking.failed
      },
    ],
  },
})

```


