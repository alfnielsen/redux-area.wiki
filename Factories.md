### Experimental Feature: 

`Support for BaseArea Factories`

In the redux-area@next version there a now added a couple of experimental features.

> npm install redux-area@next


### All types are now exported (There type definition!)

`Area` and `AreaBase` classes has been exported so that their type definition can be used.

This is not really easy because part of the type definition is generated on define time,
meaning that typescript knows the definition from the point in code where it's written.

(Typescript uses flow based analytics to calculate types on the fly, which is what redux-area hooks into)

### `areaType`
When creating a factory method that need to know about an `area`, typescript will complain if the Area type is not 100%
correct. If the area is defined with `any` all calculated definition would not work so thats simple not an option here.

An `Area` has a lot of generics defined (which is mostly calculated) and all of these need to be added correct to create Factories,
and helper methods.

> Internally in one area you can use the area definition after the code lines that defines it. You can also call other actions defined under that area with the `.use` method in producers.

The new features focus on how to generalise logic based on the BaseArea, so that they can be used by any area that was defined from that base.

The first move is `areaType` which is a now property on an BaseArea. 

It's a (dummy) bare-bone version of an area for that BaseArea. It's only used for getting the calculated type.

**Example of a load factory that uses areaType:**

```ts
// EntityAreaBase.ts

export interface IEntity {
   id: number
}
export interface IEntityAreaBaseState {
   current?: IEntity
   error?: Error
   errorMessage?: string
}

const EntityAreaBase = new AreaBase({
   baseNamePrefix: "@@App/Entity",
   addNameSlashes: true,
   addShortNameSlashes: true,
   baseState: {
      current: undefined
   } as IEntityAreaBaseState,
   baseActionsIntercept: () => ({}),
   baseFailureAction: (error: Error) => ({ error }),
   baseFailureProducer: ((draft, { error }) => {
      draft.error = error
      draft.errorMessage = error.message
   }),
})

// define standard load method:
export const StandardLoadEntity = <TEntity extends IEntity>(name: string, area: typeof EntityAreaBase.areaType) => {
   return area.addFetch(name)
      .action((id: number) => ({ id }))
      .successAction((elm: TEntity) => ({ elm }))
      .successProduce((draft, { elm }) => {
         draft.current = elm
      })
      .baseFailure()
}

export default EntityAreaBase;


```

```ts
// UserArea.ts
import EntityAreaBase, { IEntity, StandardLoadEntity }

export interface IUserEntity extends IEntity {
   id: number
   name: string,
   age: number
}
export interface IUserAreaState {
   current?: IUserEntity
   countLoads: number // some other part of the area state
}

const area = EntityAreaBase.CreateArea({
   state: {
      countLoads: 0   
   } as IUserAreaState
})

export const load = StandardLoadEntity("loadUser", area as typeof EntityAreaBase.areaType);

export const UserActions: {
   loadUser: load.request,
   loadUserSuccess: load.success,
   loadUserFailure: load.failure
}
export const UserReducers = area.rootReducers()

```



