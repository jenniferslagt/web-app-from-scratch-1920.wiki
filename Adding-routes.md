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
Notice that there's a attribute `href` with a value `#waves` or `#sun`.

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


## Sources
* The great extra lesson from my teacher Joost!
* The github I used: <br>
[jgallen23/routie: a tiny javascript hash router](https://github.com/jgallen23/routie)