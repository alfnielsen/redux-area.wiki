## FetchBaseArea

The `FetchBaseArea` is a predefined standard area factory, that includes base functionality for fetch areas.

The main goal for it is to provide a simple base, that enable following loading of fetch actions.

```ts
// Inside the Redux-area module
export var FetchBaseArea = (baseName = "App") => new AppArea({
   baseNamePrefix: "@@" + baseName,
   addNameSlashes: true,
   addShortNameSlashes: true,
   baseState: {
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

To use the FetchBaseArea you simple have to get it form the import of redux-area:

```ts
import { FetchBaseArea } from 'redux-area'
export interface IMyLocalAreaState {
   readonly name: string,
}

let area = FetchBaseGlobal("MyApp").AddArea({
   namePrefix: 'MyArea',
   state: {
      name: ''
   } as IMyLocalAreaState
})

export const loadName = area
   .addFetch("loadName")
   .baseFailure()

```

Your `area` now has the following state:

```ts
{
      loading: false,
      loadingMap: { },
      error: undefined,
      errorMessage: '',
      name: ''
}
```

Your new action `loadName` has the following properties:

```ts
{
      request: AreaAction<IReduxAreaBaseGlobalState, IMyLocalAreaState, EmptyAction<any>, any>,
      success: AreaAction<IReduxAreaBaseGlobalState, IMyLocalAreaState, EmptyAction<any>, any>,
      failure: AreaAction<IReduxAreaBaseGlobalState, IComponentState, (error: Error) => { error: Error; }, any>,
      actionName: 'loadName'
}
```

The `EmptyAction` is auto created because you omitted `action` and `successAction` from the `addFetch`.

In a real app you most likely would have added the `succesAction` and `succesProduce`.

The `failure` is created from the `baseFailure` defined in `FetchBaseArea`.


You can follow the loading from the loadingMap also defined in `FetchBaseArea`:

```ts
state.loadingMap[loadName.actionName] // a boolean (or undefined)
```

