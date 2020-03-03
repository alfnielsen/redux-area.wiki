When creating a [Custom Area Base](https://github.com/alfnielsen/redux-area/wiki/Custom-Area-Base)
there are a lot of options to define how the base should be. 

For examples on how to create a [Custom Area Base](https://github.com/alfnielsen/redux-area/wiki/Custom-Area-Base), see the [Predefined Area Bases](https://github.com/alfnielsen/redux-area/wiki/Predefined-Area-Bases)

All options area listed here:

| Option                  | *Description* |
|:--------------------------|---------------|
| *addNameSlashes*        | Should there be added slashes between name(type) part. (See baseNamePrefix) |
| *addShortNameSlashes*   | Should there be added slashes between actionName part. (See baseNamePrefix) |
| *baseNamePrefix*        | Action names (`type` and `actionName`) are created as a combination of: <br><br> <blockquote>`baseNamePrefix` + `namePrefix` + `name` + `fetchPostfix`</blockquote><br> `namePrefix` is defined in the area option<br><br> `name` is defined when adding an action on an area with `add` or `addFetch` |
| *fetchNamePostfix*          | `fetchPostfix` is added to the action's `name` when using `addFetch`<br><br>Default values are:<br><br><blockquote> ["Request", "Success", "Failure"] </blockquote> |
| *baseState* |The `baseState` is a state definition that will be added to all area's that uses the base.<br><br><blockquote>The `baseState` is the only strongly typed part of an area that can be used in baseFailure and baseInterceptions</blockquote> |
| *baseFailureAction*<br>*baseFailureProducer* | The `baseFailureAction` and `baseFailureProducer` can be added for generalized error handling for fetches. <br><br> When both is defined each area action can use the `.baseFailure()` instead of creating a custom failureAction/produce. |
| *baseActionInterceptor* |The `baseActionInterceptor` does actionCreator interception. It take an `option` of type `ActionCreatorInterceptorOptions`. <br><br>It allows you to intercept all action. <br><br>You can do run time test of the `option.action`, to add/overwrite propperties on the action.<br><br><blockquote>Strongly typed action can't exist in (compile time) interceptors, but run time property test is allows an option.</blockquote><br>However, this interceptor is mostly used add redux-area internal properties to all actions.<br><br>In version 0.4.0 there are `actionName` and `actionTags`. <br><br>The `actionName` is the short version of the `type` (It matches the name added into `add` and `addFetch`, and the 3 fetch actions shares there `actionName`).<br><br> All `addFetch` triple action will have the `actionName` property, and will thereby enable generalization for action. <br><br><blockquote>The FetchAreaBase uses the `actionName`to generalize a loadingMap</blockquote> <br> The `actionTags` is the list of tags that an action in run time has (It can be added for debug purposes to see which interceptions is done) |
| *baseInterceptors* | The `baseInterceptors` are a map of `tag` interceptors. <br><br>See [Tags and interception](https://github.com/alfnielsen/redux-area/wiki/Tags-and-interception) for more details |

--- 

The full interface for AreaBase Options is defined as:

```ts

export interface IAreaBaseOptions<
   TBaseState,
   TBaseStandardFailure extends Func,
   TBaseActionsIntercept extends ActionCreatorInterceptor
   > {
   baseState: TBaseState
   baseNamePrefix?: string,
   fetchNamePostfix?: string[]
   addNameSlashes?: boolean,
   addShortNameSlashes?: boolean,
   baseFailureAction?: TBaseStandardFailure,
   baseFailureProducer?: (draft: Draft<TBaseState>, action: ReturnType<TBaseStandardFailure>) => void
   baseInterceptors?: { [tag: string]: TIntercept<TBaseState, ReturnType<TBaseActionsIntercept>>[] }
   baseActionsIntercept?: TBaseActionsIntercept,
}

// With :
export type ActionCreatorInterceptor = (options: ActionCreatorInterceptorOptions) => any
export type ActionCreatorInterceptorOptions = { action: { type: string }, actionName: string, actionTags: string[] }
export type Func = (...args: any) => any

```