Each `produce` can be intercepted by `tag-interceptors`.

The `tag-interceptors` are defined in the [Area Base Options](https://github.com/alfnielsen/redux-area/wiki/Area-Base-Options) and/or the [Area Options](https://github.com/alfnielsen/redux-area/wiki/Area-Options).

As a second argument for all `add` and `addFetch` method, you can add tags. 

Each method will be intercepted by any matching `tag-interceptors`.


### Standard tags

There are a couple of build in tags that are added automatically:

|     Tag   |  Auto Added to..               | Intercepted in standard areas: |
|:----------|--------------------------------|-------------|
| 'All'     | ..all methods                  | No |
| 'Normal'  | ..all methods using `add`      | No |
| 'Fetch'   | ..all methods using `addFetch` | No |
| 'Request' | ..the `request` producer in `addFetch` | FetchAreaBase |
| 'Success' | ..the `success` producer in `addFetch` | FetchAreaBase |
| 'Clear'   | ..the `clear` producer in `addFetch` | No |
| 'Failure' | ..the `failure` producer in `addFetch` | FetchAreaBase |

### Case sensitive

Remember that all tags are case sensitive. 

> It's recommended to write all tags a Pascal Case (Each word starting with an upper case letter)

### Performance

All interceptions in redux-area is done at action create time, not at action dispatch/run time.

So it only add a negligible extra work at app startup.

If you have runtime issues it's more likely the [immer](https://immerjs.github.io/immer/docs/introduction) proxy implementation that slows things down.

For heavy computational logic ect. you should not use reducers, only for storing the results.

You can also add 'normal' (non-immer) reducers with `add` if you find the need for this.

(But its not recommended, due to the consistency of immutable state handling)

### Example

In this example we use the `FetchAreaBase`, but add tags on the area and the loadName fetch method.

```ts
import { FetchAreaBase } from './AreaBase'
 
let area = FetchAreaBase('MyApp').CreateArea({
   namePrefix: 'NameArea',
   tags: ['Important', 'User'],
   state: {
      name: ''
   }
})
// Actions
const loadName = area
   .addFetch('loadName', ['Loader'])
   .successAction((name: string) => ({ name }))
   .successProduce((draft, { name }) => {
      draft.name = name
   })
   .baseFailure()

const clearName = area
   .add('clearName', ['Clearing'])
   .produce((draft, { name }) => {
      draft.name = ''
   })

```

The `loadName` will have 3 action and the actionName property:

```ts
loadName = {
    request: (...), // <- tag: ['All', 'Fetch', 'Important', 'User', 'Loader', 'Request'] 
    success: (...), // <- tag: ['All', 'Fetch', 'Important', 'User', 'Loader', 'Success']
    failure: (...), // <- tag: ['All', 'Fetch', 'Important', 'User', 'Loader', 'Failure']
    actionName: 'loadName'
}

```

The `clearName` is one action and will have these tags and property:

```ts
clearName = () => // <- tag: ['All', 'Normal', 'Important', 'User', 'Clearing'] 
   { 
      type: '@@MyApp/NameArea/clearName/Normal', 
      actionName: 'clearName' // The FetchAreaBase add the actionNames in its baseActionIntector
   }

```
