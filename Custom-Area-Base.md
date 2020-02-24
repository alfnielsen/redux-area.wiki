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
      propertyThatShouldBeOnEveryArea: string,
      loading: false,
      loadingMap: { },
      error: undefined,
      errorMessage: ''
   } as IReduxAreaBaseGlobalState,
   baseFailureAction: (error: Error) => ({ error }),
   baseFailureProducer: ((draft, { error }) => {
      draft.error = error
      draft.errorMessage = error.message
   }),
   baseActionInterceptor: (act: ReduxAreaAnyAction) => ({}),
   interceptRequest: [(draft, { actionName }) => {
      draft.loading = true
      draft.loadingMap[actionName] = true
   }],
   interceptSuccess: [(draft, { actionName }) => {
      draft.loading = false
      draft.loadingMap[actionName] = false
   }],
   interceptFailure: [(draft, action) => {
      draft.loading = false
      draft.loadingMap[action.actionName] = false
   }]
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
