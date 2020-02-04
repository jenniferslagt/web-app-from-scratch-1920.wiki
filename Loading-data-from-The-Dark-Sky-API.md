## Following a YouTube tutorial to request data
I found a YouTube tutorial in which you build a weather app with Vanilla JavaScript. This "teacher" uses the Dark Sky API to pull the information he needs. <b> I only used this tutorial to request the data and load it on my view page </b>. So I skipped the CSS (and other unimportant things). I mentioned the source of the tutorial in my code. 

## Requesting data with an API
This is the code I have written with the help of the tutorial:

`window.addEventListener("load", ()=> {`
    `let latitude;`
    `let longitude;`
<br>
    `if (navigator.geolocation){`
        `navigator.geolocation.getCurrentPosition(position => {`
        `longitude = position.coords.longitude;`
        `latitude = position.coords.latitude;`
<br>
        `const proxy = "https://cors-anywhere.herokuapp.com/";`
        `const api = `${proxy}https://api.darksky.net/forecast/21282b7046eefae6d54cf3fa0cf9d8bc/37.8267,-122.4233`; // first number is latitude and the second is longitude`
<br>       
        `fetch(api)`
        `.then(data => {`
             `return data.json();`
        `})`
<br>        
        `.then(data => {`
            `console.log(data);`
            `const {temperature, summary} = data.currently; // shortcut for data.currently.temperature`
        `});`
    `})`
<br>
    `} else h1.textContent= "This is not working."`

### What didn't I use from this tutorial?

### What did I change to the code?


## Sources
* [https://www.youtube.com/watch?v=wPElVpR1rwA](Build A Weather App With Vanilla Javascript Tutorial | Javascript For Beginners)