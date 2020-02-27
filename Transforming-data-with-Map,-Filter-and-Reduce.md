## What are `.map()`, `.filter()` and `.reduce()`?
Map, reduce, and filter are all array methods in JavaScript. Each one will iterate over an array and perform a transformation by running a function. Each one loops over the array and will return a new array. 

### How to use `.map()`
`.map()` loops over the array and return a new element for each element in the array. It changes the "old" element to a new one. It can actually transform items.
Types don't have to be the same: you can return objects, string, numbers or other things!
(For example, you can double each number in a array).<br>
This is how I used `.map()`:
```
const selectSummary = selectToday[1];
                // console.log(selectSummary);
                const countLetters = selectSummary.map(function(element){
                    return element.length;
                })
                console.log("Total letters:",countLetters);                
```

### How to use `.filter()`
`.filter()` loops also over the array and returns a array that matches the a condition: when the item of the array is <b>true</b>  to this condition, the element will be in the new array. When it is false, it will not be in the new array. It this case we use an operator (and a specific value) to determine the condition.
(For example, you can <i>filter</i> out some numbers). <br>
This is how I used `.filter()`:
```
                const selectTemperatureMin = selectToday[31];
                const selectTemperatureMax = selectToday[33];
                const tempMinAndMax = selectTemperatureMin.concat(selectTemperatureMax); // .concat() method is used to join two or more arrays.
                // console.log("The min and max temperature:", tempMinAndMax);
                const selectTemperatureNumbers = tempMinAndMax.filter(function(element){
                    return element > 0; // returns a number that's greater than 0 
                })
                console.log("Numbers of the temperatures:", selectTemperatureNumbers)
```

### How to use `.reduce()`
`.reduce()` loops over an array and collects elements into something else. It can have any output that you want. The array can have a few or many elements. But it can also reduces values to one value by giving a argument in the function. There are four arguments (a syntax):
1. accumulator - the returned value of the previous iteration (I used this one for a sum)
2. currentValue - the current item in the array
3. index - the index of the current item
4. array - the original array on which reduce was called <br>
This is how I used `.reduce()`:
```
const total = selectTemperatureNumbers.reduce(function(accumulator, element){
                    return accumulator + element;
                }); 
                // console.log("The min and max temperature together:", total)
                const averageTemperature = total / 2;
                console.log("Average temperature:", averageTemperature)
```

## Sources
* [Map/Filter/Reduce Crash Course](https://dev.to/chrisachard/map-filter-reduce-crash-course-5gan) <br>
* [JavaScript Map, Reduce, and Filter - JS Array Functions Explained with Code Examples](https://www.freecodecamp.org/news/javascript-map-reduce-and-filter-explained-with-examples/)



