# Looping Research

Loops offer a quick and easy way to loop over certain elements. You can use this in a lot of situations. An example of a loop is found below:

```js
for (var totVijf = 1; totVijf < 6; totVijf++) {
  // Runs 5 times, with values of step 0 through 4.
  console.log(totVijf);
// outcome: 1
// outcome: 2
// outcome: 3
// outcome: 4
// outcome: 5
}

// but if you console.log totVijf outside of the for loop, you will only get the end result
console.log(totVijf);
```

But this example is only the most used way to loop in Javascript, which is called a _for loop_. There are many more ways to loop in javascript. The most important ones being:
- for statement (which we just covered)
- do....while loop
- while statement

## do...while loop
The do...while statement repeats until a specified condition evaluates to false. For example:

```js
let totVijf = 0;
// make a variable that has a value of 0
do { 
  totVijf += 1;
// goes over this everytime it is not five and than counts it which becomes:
  console.log(totVijf);
// outcome: 1
// outcome: 2
// outcome: 3
// outcome: 4
// outcome: 5
} while (totVijf < 5);
```
So here you can see it loops until a certain condition is false. Which, in this scenario, is if the value totVijf < 5 the functions stops. Which creates a counter until 5.

## While statement
A while statement executes its statements as long as a specified condition evaluates to true. A while statement looks as follows:

```js
let n = 0;
while (n < 5) { 
// goig to loop until the n is less than 5
  n++;
  console.log(n)
// outcome: 1
// outcome: 2
// outcome: 3
// outcome: 4
// outcome: 5
}
```
So the loop will go on going untill the n < 5 and is true so it stops.