# Predefined Area Bases

The `SimpleAreaBase` and `FetchAreaBase` is a predefined standard area factories.

You can also create your own custom base (See the bottom of the article)

## SimpleAreaBase

The `SimpleAreaBase` provide the minimum base for an area.

```ts
// Inside the Redux-area module

export var SimpleAreaBase = (baseName = "App") => new BaseArea({
   baseNamePrefix: "@@" + baseName,
   addNameSlashes: true,
   addShortNameSlashes: true,
   baseState: {}
})

```

## FetchAreaBase

The `FetchAreaBase` includes base functionality for fetch areas.

The main goal for it is to provide a simple base, that enable following loading of fetch actions.

```ts
// Inside the Redux-area module

export interface IFetchAreaBaseState {
   loading: boolean,
   loadingMap: { [key: string]: boolean },
   error?: Error,
   errorMessage: string,
}

export var FetchAreaBase = (baseName = "App") => new AreaBase({
   baseNamePrefix: "@@" + baseName,
   addNameSlashes: true,
   addShortNameSlashes: true,
   baseState: {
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

To use the `FetchAreaBase` you simple have to get it form the import of redux-area:

```ts
import { FetchAreaBase } from 'redux-area'

export interface IMyLocalAreaState {
   readonly name: string,
}

let area = FetchBaseGlobal("MyApp").CreateArea({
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
      request: AreaAction<IReduxFetchAreaBaseState, IMyLocalAreaState, EmptyAction<any>, any>,
      success: AreaAction<IReduxFetchAreaBaseState, IMyLocalAreaState, EmptyAction<any>, any>,
      failure: AreaAction<IReduxFetchAreaBaseState, IComponentState, (error: Error) => { error: Error; }, any>,
      actionName: 'loadName'
}
```

The `EmptyAction` is auto created because you omitted `action` and `successAction` from the `addFetch`.

In a real app you most likely would have added the `succesAction` and `succesProduce`.

The `failure` is created from the `baseFailure` defined in `FetchBaseArea`.


You can follow the loading from the loadingMap also defined in `FetchAreaBase`:

```ts
state.loadingMap[loadName.actionName] // a boolean (or undefined)
```

## Custom Base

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
