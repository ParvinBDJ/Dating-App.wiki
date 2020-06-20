### Context

So context... THIS is, in my eyes, a very hard concept to explain. But I will try my very best to explain it as well as I can. Context is kind of like scope, only scope is function-based and context is object-based. This means that scope focuses on the object and scope focuses on the function. 

So context refers to the object where a function belongs to. When you use the keyword ``this`` you can find out in what context the function is currently in. There are 2 different contexts where ``this`` can be in. 
1. Inside the Object
2. Global (window)

**Inside the Object** means that ``this`` is inside of an Object. This looks like ``this``

```js
objA = {
  firstName: "Parvin"
  function sayName(){
    console.log(this.firstName)
  }
}

objA.sayName();
// -> Parvin
```
So in here ``this`` is connected to the objA

**Global (window)** means that ``this`` is inside the global window. Let me demostrate
```js
objA = {
  firstName: "Parvin"
  function sayName(){
    console.log(this.firstName)
  }
}

objA.sayName();
// -> Parvin
```