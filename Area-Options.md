When creating an area there are a lot of options to define. 

For examples see [Custom Area Base](https://github.com/alfnielsen/redux-area/wiki/Custom-Area-Base), and [Predefined Area Bases](https://github.com/alfnielsen/redux-area/wiki/Predefined-Area-Bases)

All options area listed here:

| Option                  | *Description* |
|:--------------------------|---------------|
| *namePrefix*        | Action names (`type` and `actionName`) are created as a combination of: <br><br> <blockquote>`baseNamePrefix` + `namePrefix` + `name` + `namePostfix`</blockquote><br> `namePrefix` is defined in the area option<br><br> `name` is defined when adding an action on an area with `add` or `addFetch` |
| *baseState* |The `baseState` is a state definition that will be added to all area's that uses the base.<br><br><blockquote>The `baseState` is the only strongly typed part of an area that can be used in baseFailure and baseInterceptions</blockquote> |
| *tags* | A list of tags added to all methods in this area |
| *areaFailureAction*<br>*areaFailureProducer* | The `areaFailureAction` and `areaFailureProducer` can be added for generalized error handling for fetches. <br><br> When both is defined each area action can use the `.areaFailure()` instead of creating a custom failureAction/produce. |

| *areaInterceptors* | The `areaInterceptors` are a map of `tag` interceptors. <br><br>See [Tags and interception](https://github.com/alfnielsen/redux-area/wiki/Tags-and-interception) for more details |
| *actionInterceptor* |The `baseActionInterceptor` is an experimental feature and is not finally supported.<br><br>It will give the possibility to intercept all action creators, adding props to all action. |

 ??? UNDER CONSTRCUTION ??
--- 

The full interface for Area Options is defined as:

```ts

export interface IAreaOptions<
   TBaseState,
   TAreaState,
   TAreaFailureAction extends Func,
   TBaseActionsIntercept extends ActionCreatorInterceptor,
   TAreaActionsIntercept extends ActionCreatorInterceptor,
   TBaseActionType = ReturnType<TBaseActionsIntercept>,
   TAreaActionType = ReturnType<TAreaActionsIntercept>
   > {
   state: TAreaState,
   namePrefix?: string,
   tags?: string[],
   areaFailureAction?: TAreaFailureAction,
   areaFailureProducer?: (draft: Draft<TBaseState & TAreaState>, action: ReturnType<TAreaFailureAction>) => void,
   areaInterceptors?: { [tag: string]: TIntercept<TBaseState & TAreaState, TBaseActionType & TAreaActionType>[] }
   actionIntercept?: TAreaActionsIntercept,
}

// With :
export type ActionCreatorInterceptor = (options: ActionCreatorInterceptorOptions) => any
export type ActionCreatorInterceptorOptions = { action: { type: string }, actionName: string, actionTags: string[] }
export type Func = (...args: any) => any

```