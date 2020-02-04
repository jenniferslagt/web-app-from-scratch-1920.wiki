## How did I render the data on the overview page?
I rendered the data on the overview page by using the same YouTube tutorial (Build A Weather App With Vanilla Javascript Tutorial | Javascript For Beginners). So the data is "pushed" into the DOM elements. 
At last, I change the code to make it relatable to my concept.

To accomplish this goal, I followed the next steps:
1. Add the attribute `class` to my HTML elements. 
2. Select the DOM elements in the JavaScript file.
3. Load the data in the content of the HTML elements.

### 1. Add the attribute `class` to my HTML elements. 
This is the simplest part. I just added some classes:

`<body>` 
        `<h1>The moment of waves</h1>`
        `<div class = "location"></div>`
        `<h1 class = "location-timezone">Time-zone</h1>`
        `<p>icon</p>`

        `<div class = "temperature">`
            `<div class="degree-section"></div>`
        `<h2 class="temperature-degree">34</h2>`
        `<span>F</span>`
        `<div class="temperature-description">It's freaking hot</div>`
        `</div>`

        `<script src = "app.js"></script>`
`</body>`

### 2. Select the DOM elements in the JavaScript file.
I selected the DOM elements by making a variable in which select the element by using its class name: <br>
`let temperatureDescription = document.querySelector(".temperature-description");` <br>
`let temperatureDegree = document.querySelector(".temperature-degree");` <br>
`let locationTimezone = document.querySelector(".location-timezone");`

### 3. Load the data in the content of the HTML elements.
I selected the DOM element by using the name of the variables I made at step 2. Then I added a property called `textContent`. <i>This represents the text content of the node and its descendants</i>. The next step is to make this content similar to the right data. This is what I did: <br>

`// Set DOM Elements from the API` <br>
        `temperatureDegree.textContent = temperature; ` <br>
        `temperatureDescription.textContent = summary;` <br> 
        `locationTimezone.textContent = data.timezone;` <br>

## Making the code relatable to my concept
The code above is still the code from the tutorial. On the page "Concept" I explain which variables I would like to use. So I've changed code to load the right variables on my page:
- The name of the classes are different now.
- I added some DOM elements (and some variables).
- I selected more data (to get all the important variables of my concept).
- I linked more DOM elements to the right data, so the content will be up te date.


## Source
* [Build A Weather App With Vanilla Javascript Tutorial | Javascript For Beginners](https://www.youtube.com/watch?v=wPElVpR1rwA)
* [Node.textContent](https://developer.mozilla.org/en-US/docs/Web/API/Node/textContent)