There are not reported any direct issues with redux-area,<br/>
but there are one problem related with babel transpilling.

> babel transpilling is typically used by React (and react-create-app) and many other (lazy loading) frameworks

### Dont make variable with methods from the Area class.

One issue is that is will transpile es6 classes, into its own "non" class structure. 
_(see _createClass for babel)_

Because of this you cannot do the following wiht your Area methods:
```ts
// NOT CORRECT:
const add = area.add // <- This will not work

add('my new method').action()... 
// internally the "this" in add (the instances of the Area class) will be undefined!

// CORRECT:
area.add('my new method').action()... 
// internally the "this" is now correctly pointing at the instances of the Area class.
```

