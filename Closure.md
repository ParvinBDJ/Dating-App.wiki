## Closure

Today I will explain closures. It isn't as hard as you think when you first read it but just go through it a couple of times and you will understand.

So Closure basically means that a function (inner function) within a function (outer function) can use the same variables declared in the outer function. Even though you don't declare the variables within the inner scope. Still, you can use the same variables which are declared in the outer function.

Maybe this sentence is a little bit hard to understand so let me give an example with it. Let's say you have a function called 'makeVar()'. Within that function, you are going to declare a variable called 'var hello = "Hello Stranger!"'. Then, within that function you are going to create a function called 'sayHello()' which console log's the variable hello. See below.

```js
function makeVar(){
  var hello = "Hello Stranger!";
  function sayHello(){ // This is the inner function, so the closure. We just learned that the outer            
                       // function gives the inner function it's variables, let's check it.
    console.log(hello);
    // -> Hello Stranger!
  } 
  sayHello();
}
makeVar();
```

In this function you see that the inner function gets the variable from the outer function without doing anything. This concept is called: **Closure**

### Sources
- Closures. (2020, 31 mei). Geraadpleegd op 20 juni 2020, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures
