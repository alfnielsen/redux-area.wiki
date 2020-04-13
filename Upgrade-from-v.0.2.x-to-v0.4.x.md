### AreaBase(s) replaces CreateReduxArea

area.option is remove. Options is set directly in either the AreaBase (Custom versions),
or in the CreateArea method. This includes standard failures.

See [Area-Options](https://github.com/alfnielsen/redux-area/wiki/Area-Options) and [Area-Base-Options](https://github.com/alfnielsen/redux-area/wiki/Area-Base-Options) 

```ts
// From 
const area = CreateReduxArea<IStateInterface>({
   ...stateInitData
})
.standFetchFailure(aciton, producer)
area.option({ 
   namePrefix: "myArea"
   ...options 
})

// To
const AppAreaBase = FetchAreaBase("MyApp")

const area = AppAreaBase.CreateArea({
   namePrefix: "myArea",
   state: { ...stateData } as IStateInterface,
   ...option,
   //standardFauilure: ect...
})
```
### standardFauilure has become baseFailure and/or areaFailure
Instead of having only an option for adding a standard failure on the area,
you can now add one in the AreaBAse (and still in the area, but the name has changed)


### rootReducer is now a function 

```ts
//From:
area.rootReducer
//To:
area.rootReducer()
```


### new options

* addNameSlashes
* addShortNameSlashes

These will add "/" between App name defined in AreaBase, Area's namePrefix and the actionName

If you use FatchAreaBase both will be **true** as default.
FatchAreaBase will also add "@@" before teh App Name,

You can always just create you own AreaBase (copy the code from the wiki page on Custom AreaBase's)
and change the settings so they fit you application.




### Tips and new features:
You can now omit any empty chain call on addFetch
```
// From
area.addFetch("getCurrentUser")
  .action(()=>({}))
  .produce((draft, { user })=>{
    draft.user = user
  })

// To
area.addFetch("getCurrentUser")
  .produce((draft, { user })=>{
    draft.user = user
  })

```


