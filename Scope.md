### Scope 

Today I am going to explain the concept: Scope. You have 2 kind of scopes.
1. Local Scope
2. Global Scope


#### Local scope
Local scope is the scope within of function that won't give his variables to the global scope. Let's say you create a variable within a function (which automatically is local). This variable created within the function can not be used outside of the function (so in the global scope). Let me show you an example:

```js
function localScope(){
  var hello = "Hello Stranger!"; // creating a variable within the local scope
}
console.log(hello);
// -> undefined
// This is because it is defined in the local scope and the local scope doesn't give his functions
// to the global scope
```

#### Global scope
This is the scope where you write all your code (if it isn't within a function). If you write anything in the global scope every local scope within your project can use that. Let's say you create a variable within the global scope and you try to console log that. That should work.

```js
var hello = "Hello Stranger!"; // creating a variable within the global scope

function localScope(){
  console.log(hello);
  // -> Hello Stranger!
  // This works because the local scope can use everything within the global scope
}
```