## What are routes?
Routes are used to navigate through links between pages within a application. But in my case, I used it to switch sections on a one page. 

## How did I use routes?
I used a routing library called "Routie". I cloned a JavaScript file (`routie.js`) from github to get this library. I called it "routers.js". 

To make this work, I added some buttons and sections to my index.html:
```
<ul>
  <li><a href="#waves">Check the waves</a></li>
  <li><a href="#sun">Check the chance on sunburning</a></li>
</ul>
```
Notice that there's an attribute `href` with a value `#waves` or `#sun`.

```
<section class="sectionWaves" data-route="choose-waves">
            <h3><u>Windspeed</u></h3>
            <div class = "windspeed"></div>
            <p>miles per hour</p>
            <h3><u>Direction of the wind</u></h3>
            <div class = "windbearing"></div>
</section>

<section class="sectionSun" data-route="choose-sunburning">
            <h3><u>Chance on sunburning</u></h3>
            <p>UV index:</p>
            <div class = "uv-index"> </div>
        
            <div class = "temperature">
            <div class="degree-section"></div>

            <h3 class="temperature-degree">34</h3>
            <p>F</p>

            <h3><u>The current weather</u></h3>
            <div class="temperature-description">Summary of the weather</div>
            </div>
</section>
```

Notice that there are two sections with the attribute `data-route`.

<b> But what does `href=#" or `data-route`? </b>
This is the part where the routes take place. 

I defined two routes, which are in a object. In this way you can call this routes:
```
export const myRouter = routie({
    waves: () => {
        updateUI('choose-waves');
    },
    sun: () => {
        updateUI('choose-sunburning');
    }
});
```
Notice that the value of the `href` attributes are used to indicate the button. Then there's a arrow function. Within this function is declared what happens when a user clicks on the button. The UI gets updated with a function called `updateUI`. In this function there is a the value of the `data-route` attribute which determine which section appears. 
This is the `updateUI` function: <br>
```
export const allSections = document.querySelectorAll('section');

export function updateUI(route) {
    allSections.forEach(section => {
      section.classList.remove('active');
    });
    const activeSection = document.querySelector(`[data-route=${route}]`);
    console.log(activeSection);
    activeSection.classList.add('active');
}
```

By the way, notice that this part is written in a module to keep my code organized.

## Sources
* The great extra lesson from my teacher Joost!
* The github I used: <br>
[jgallen23/routie: a tiny javascript hash router](https://github.com/jgallen23/routie)