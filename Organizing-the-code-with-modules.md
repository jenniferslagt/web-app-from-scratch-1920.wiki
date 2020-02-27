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
