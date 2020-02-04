## Following a YouTube tutorial to request data
I found a YouTube tutorial in which you build a weather app with Vanilla JavaScript. This "teacher" uses the Dark Sky API to pull the information he needs. <b> I only used this tutorial to request the data and load it on my view page </b>. So I skipped the CSS (and other unimportant things). I mentioned the source of the tutorial in my code. 

## Requesting data with an API
This is the code I have written with the help of the tutorial:

`window.addEventListener("load", ()=> {` <br>
    `let latitude;` <br>
    `let longitude;` <br> 

    `if (navigator.geolocation){` <br>
        `navigator.geolocation.getCurrentPosition(position => {` <br>
        `longitude = position.coords.longitude;` <br>
        `latitude = position.coords.latitude;` <br>

        `const proxy = "https://cors-anywhere.herokuapp.com/";` <br>
        `const api = `${proxy}https://api.darksky.net/forecast/21282b7046eefae6d54cf3fa0cf9d8bc/37.8267,-122.4233`; // first number is latitude and the second is longitude` <br>
       
 `fetch(api)` <br>
        `.then(data => {` <br>
             `return data.json();` <br>
        `})` <br>

        `.then(data => {` <br>
            `console.log(data);` <br>
            `const {temperature, summary} = data.currently; // shortcut for data.currently.temperature` <br>
        `});` <br>
    `})` <br>

    `} else h1.textContent= "This is not working."` <br>

### What didn't I use from this tutorial?

### What did I change to the code?


## Sources
* [https://www.youtube.com/watch?v=wPElVpR1rwA](Build A Weather App With Vanilla Javascript Tutorial | Javascript For Beginners)