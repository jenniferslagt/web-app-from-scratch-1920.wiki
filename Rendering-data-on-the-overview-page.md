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
I selected the DOM elements by making a variable in which select the element by using it's class name:
`let temperatureDescription = document.querySelector(".temperature-description");` <br>
`let temperatureDegree = document.querySelector(".temperature-degree");` <br>
`let locationTimezone = document.querySelector(".location-timezone");`

### 3. Load the data in the content of the HTML elements.



## Making the code relatable to my concept


## Source
* [Build A Weather App With Vanilla Javascript Tutorial | Javascript For Beginners](https://www.youtube.com/watch?v=wPElVpR1rwA)