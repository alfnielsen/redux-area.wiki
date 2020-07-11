## Welcome to the redux-area wiki!

In the section to the right you can read about all parts of redux-area.

If this is your first visit, start be reading the [README](https://github.com/alfnielsen/redux-area#README.md) in the github code


Its recommend to create a custom AreaBase for your app, 
but two standard AreaBases are provided for simple use: `SimpleAreaBase` and `FetchAreaBase`

Ex: Defined AreaBase
```ts
// AppAreaBase.ts
import { FetchAreaBase } from 'redux-area'
const AppAreaBase = FetchAreaBase("MyApp");
export default AppAreaBase
```
Ex: Create an area (It's recommended to have many areas (for all logic part), ex: one for each fetch )
```ts
// MyFirstArea.ts
import { AppAreaBase } from './AppAreaBase'
 
let area = AppAreaBase.Create('MyArea', {
   name: ''
})

const loadName = area
   .addFetch('loadName')
   .successAction((name: string) => ({ name }))
   .successProduce((draft, { name }) => {
      draft.name = name
   })
   .baseFailure()

const export MyFirstAreaRootReducer = area.rootReducer()
```

