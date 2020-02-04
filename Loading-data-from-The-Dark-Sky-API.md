## Following a YouTube tutorial to request data
I found a YouTube tutorial in which you build a weather app with Vanilla JavaScript. This "teacher" uses the Dark Sky API to pull the information he needs. <b> I only used this tutorial to request the data and load it on my view page </b>. So I skipped the CSS (and other unimportant things). I mentioned the source of the tutorial in my code. 

## Requesting data with an API
This is the code I have written with the help of the tutorial:

`window.addEventListener("load", ()=> {`
    `let latitude;`
    `let longitude;`
    `let temperatureDescription = document.querySelector(".temperature-description");`
    `let temperatureDegree = document.querySelector(".temperature-degree");`
    `let locationTimezone = document.querySelector(".location-timezone");`

    `if (navigator.geolocation){`
        `navigator.geolocation.getCurrentPosition(position => {`
        `longitude = position.coords.longitude;`
        `latitude = position.coords.latitude;`

        `const proxy = "https://cors-anywhere.herokuapp.com/";`
        `const api = `${proxy}https://api.darksky.net/forecast/21282b7046eefae6d54cf3fa0cf9d8bc/37.8267,-122.4233`; // first number is latitude and the second is longitude`
       
        `fetch(api)`
        `.then(data => {`
             `return data.json();`
        `})`
        
        `.then(data => {`
            `console.log(data);`
            `const {temperature, summary} = data.currently; // shortcut voor data.currently.temperature`
        
        `// Set DOM Elements from the API`
        `temperatureDegree.textContent = temperature; `
        `temperatureDescription.textContent = summary;`
        `locationTimezone.textContent = data.timezone;`
        `});`
    `})`

    `} else h1.textContent= "This is not working."`

### What didn't I use from this tutorial?

### What did I change to the code?


## Sources
* [https://www.youtube.com/watch?v=wPElVpR1rwA](Build A Weather App With Vanilla Javascript Tutorial | Javascript For Beginners)