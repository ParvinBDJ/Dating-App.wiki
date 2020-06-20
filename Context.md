### Context

So context... THIS is, in my eyes, a very hard concept to explain. But I will try my very best to explain it as well as I can. Context is kind of like scope, only scope is function-based and context is object-based. This means that scope focuses on the object and scope focuses on the function. 

So context refers to the object where a function belongs to. When you use the keyword ``this`` you can find out in what context the function is currently in. There are 2 different contexts where ``this`` can be in. 
1. Inside the Object
2. Global (**Mac** = window, **Windows** = global)

**Inside the Object** means that ``this`` is inside of an Object. This looks like ``this``

```js
const objA = {
  firstName: "Parvin",
  function sayName(){
    console.log(this);
  }
};

objA.sayName();
// -> {name: "Parvin", sayName: f}
```
So in here ``this`` is connected to the objA which is why ``this`` console logs the whole object. But you might be thinking "mmmm I still don't understand". Well look, if you were to add another function inside of the object but write it outside of it. Like this:

```js
const objA = {
  firstName: "Parvin",
  function sayName(){
    console.log(this);
  }
};

objA.sayThis = function(){
  console.log(this);
};

objA.sayThis();
// -> {name: "Parvin", sayName: f, sayThis: f}
```

This is the same because it is referring to the same object!! This is very important to understand.

**Global (window)** means that ``this`` is inside the global window. Let me demonstrate:
```js
function sayName(){
  console.log(this)
  }
}
sayName();
// window {postMessage: f, blur: f, focus: f,  close: f, frames: Window, ...}
```
Now, this is referring to the window (which is global).