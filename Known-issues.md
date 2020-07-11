## `add` and `addFetch` cant be stored as a variable

There are not reported any direct issues with redux-area,<br/>
but there are one problem related with babel transpilling.

> babel transpilling is typically used by React (and react-create-app) and many other (lazy loading) frameworks

### Dont make variable with methods from the Area class.

One issue is that is will transpile es6 classes, into its own "non" class structure. 
_(see _createClass for babel)_

Because of this you cannot do the following with your Area methods:
```ts
// NOT CORRECT:
const add = area.add // <- This will not work

add('my new method').action()... 
// internally the "this" in add (the instances of the Area class) will be undefined!

// CORRECT:
area.add('my new method').action()... 
// internally the "this" is now correctly pointing at the instances of the Area class.
```




## `state` is not strongly validated in `CreateArea`

Typescripts `as` allows incorrect state. Its because it only checks if the interface is fullfilled,
not if its precise.

`Create` has been added to `AreaBase` to partial solve this problem.

This is a simple version of `CreteArea` that take only take a `name` (prefixName) and the state object.

```ts
const areaState: IAreaState = {}
const area = AppAreaBase.Create<IAreaState>("myarea", {
  // state props
})
```

It is recommended to use this because it provide a better interface test for the state than typescript `as IState`.

It will though not allow custom area options like area failure ect.

If this is needed consider creating the state before the `CreteArea` without `as`:

```ts
const areaState: IAreaState = {}
const area = AppAreaBase.CreateArea({
   state: areaState,
   ...
})

```