### Prototypes in JavaScript, Hoisting & Closures

Here I am going to discuss the following concepts:
- Hoisting
- Closures

#### Hoisting 
Hoisting, which literally means something that gets lifted to the top, is a concept that was introduced to Javascript in [ECMAScript 2015](http://www.ecma-international.org/ecma-262/6.0/) and is a way Javascript code is executed. Literally it means that the variables & functions are physically moved to the top, but that is the simple explanation for the hoisting. 

It actually goes like this: before Javascript runs anything it reads through the code, this is called the _compile phase_. Then, when it reads a variable or function, it stores it in its memory. But it still stays on exactly the same place in your code. 

The example below show you how you should write your code. Here you see that first, the function is declared and after that, it is called.
```js
function hello(name){
console.log('Hello ' + name);
// This will run: Hello Parvin
}

hello('Parvin');
```  

In the example below I will first call the function and then declare it.
```js
hello('Parvin');

function hello(name){
console.log('Hello ' + name);
// This will run: Hello Parvin
}
```  


This will do the same as in the example, because of the compile phase. The code sees the function and puts it in memory. This is why the example above just works.

### Sources
- EMCA 2015 - Language Specification. (z.d.). Geraadpleegd op 20 juni 2020, van http://www.ecma-international.org/ecma-262/6.0/
- Hoisting. (2020, 27 maart). Geraadpleegd op 20 juni 2020, van https://developer.mozilla.org/en-US/docs/Glossary/Hoisting
