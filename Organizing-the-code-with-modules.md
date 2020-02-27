## What are modules?
When your JavaScript file gets bigger, you actually want to split this up in multiple smaller files. In this way its easier to find your way in your code. Each file has its own task. This file is a module. You can export codes (like functions or variables) to the main JavaScript file (in my case app.js). 
Before you do this, you have to add / connect the modules in your index.html. Like this:
```
<script type="module" src="script/app.js"></script>
```

For example, I have a module file called "api.js". In this file there is a function called `getData`. You export it like this:

```
export function getData(location){
...
}
```

If you want to import this function in your main JavaScript file, you have to write this:
```
import {getData} from './modules/api.js'
```


### How did I used modules?
I splitted my code based on the actor diagram. So I have four modules:
1. `api.js`
2. `location.js`
3. `render.js`
4. `router.js`

Because I export functions (or variables), I can import these in my main file where the functions actually coming together:
```
import {allSections, myRouter, updateUI} from './modules/router.js'
import {location} from './modules/location.js'
import {getData} from './modules/api.js'
import {renderData} from './modules/render.js' 

async function app(){
    document.getElementById("loading").style.display = "block";
    const data = await getData(await location())
    renderData(data);
}
app()
```

The functions and variables from the `router.js` are running when a user clicks on the button. 


## Sources
* The great extra lesson from my teacher Joost
* [Modules, introduction](https://javascript.info/modules-intro)