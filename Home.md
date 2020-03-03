## Welcome to the redux-area wiki!

In the section to the right you can read about all parts of redux-area.

```ts
import { FetchAreaBase } from './AreaBase'
 
let area = FetchAreaBase("MyApp").CreateArea({
   namePrefix: 'MyArea',
   state: {
      name: ''
   }
})
//
const loadName = area
   .addFetch('loadName')
   .successAction((name: string) => ({ name }))
   .successProduce((draft, { name }) => {
      draft.name = name
   })
   .baseFailure()
```