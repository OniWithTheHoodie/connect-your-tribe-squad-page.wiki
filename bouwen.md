<details>
<summary>📅Eerste code 15-2-2024 </summary>

```html

<%- include('./partials/head') %>

<% data.forEach(person => { %>

    <% if(person.name) { %>
    <article>
        <div class="cards">
            <figure>
                <img src="<%= person.avatar %>" alt="">
            </figure>
            <a href="./person/<%= person.name %>"><%= person.name %></a>
            <h2>squad</h2>
            <h2>Github:</h2>

            <p>bio:</p>

        </div>

        <div class="point-a">
            <div class="pulse"></div>
                <div class="line">   
                </div>
        </div>

        
    </article>
    <% } %>


</article>
<% }) %>

<%- include('./partials/foot') %>

```

```css 

<%- include('./partials/head') %>

<% data.forEach(person => { %>

    <% if(person.name) { %>
    <article>
        <div class="cards">
            <figure>
                <img src="<%= person.avatar %>" alt="">
            </figure>
            <a href="./person/<%= person.name %>"><%= person.name %></a>
            <h2>squad</h2>
            <h2>Github:</h2>

            <p>bio:</p>

        </div>

        <div class="point-a">
            <div class="pulse"></div>
                <div class="line">   
                </div>
        </div>

        
    </article>
    <% } %>


</article>
<% }) %>

<%- include('./partials/foot') %>      
    
 
```css

/* google font link adres zorgt er voor dat ik daarmee connectie mee kan maken  */
@import url('https://fonts.googleapis.com/css2?family=Black+Ops+One&display=swap');

:root {
    
  }

/* weg halen van onnodige margin en padding */
*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

/* google font text  */

body{
    
}

/*******************************************************************
                                                                   * 
                            MOBILE                                 *
                                                                   *
********************************************************************/
article {
    display: flex;
    flex-direction: column;
    text-align: center;
    align-items: center;
}

.cards {
    display: flex;
    flex-direction: column;
    gap: 1em;
    width: 20em;
    height: 45em;
    border: 0.2em solid black;
    margin-top: 2em;
}



.point-a {
    border-radius: 50%;
    width: 1em;
    height: 1em;
    background-color: black;
    margin-top: 1.5em;
}

.pulse {
    border-radius: 50%;
    width: 1em;
    height: 1em;
    background-color: black;
    animation: pulseAnimate 4s ease-out infinite;
}

@keyframes pulseAnimate {
    100% {
        opacity: 0;
        transform: scale(2);
    }
}

.line {
    border-left: 0.2em solid black;
    width: 1em;
    height: 4.5em;
    margin-left: 0.4em;
    bottom: 2.5em;
    position: relative;
}

img {
    width: 15em;
    height: 12.5em;
    margin-top: 2em;
}

/*******************************************************************
                                                                   * 
                            TABLET                                 *
                                                                   *
********************************************************************/
@media (min-width: 45em) {
    article {
        display: flex;
        flex-direction: column;
        text-align: center;
        align-items: center;
    }

    .cards {
        display: flex;
        flex-direction: column;
        gap: 2em;
        width: 40em;
        height: 60em;
        border: 0.2em solid black;
        margin-top: 2em;
    }

    .cards-x {
        display: flex;
        flex-direction: column;
        gap: 2em;
        width: 40em;
        height: 60em;
        border: 0.2em solid black;
        margin-top: 2em;
    }


    .point-a {
        border-radius: 50%;
        width: 1em;
        height: 1em;
        background-color: black;
        margin-top: 1.5em;
    }
    
    .pulse {
        border-radius: 50%;
        width: 1em;
        height: 1em;
        background-color: black;
        animation: pulseAnimate 4s ease-out infinite;
    }
    
    @keyframes pulseAnimate {
        100% {
            opacity: 0;
            transform: scale(2);
        }
    }
    
    .line {
        border-left: 0.2em solid black;
        width: 1em;
        height: 4.5em;
        margin-left: 0.4em;
        bottom: 2.5em;
        position: relative;
    }
    
    img {
        width: 30em;
        height: 20em;
        margin-top: 2em;
    }
}

/*******************************************************************
                                                                   * 
                            DESKTOP                                *
                                                                   *
********************************************************************/
@media (min-width: 75em) {
    article {
        display: flex;
        flex-direction: row;
        gap: 1em;
        margin-left: 1em;
        justify-content: center;
    }

    .cards {
        display: flex;
        flex-direction: column;
        gap: 1em;
        width: 35em;
        height: 35em;
        border: 0.2em solid black;
        margin: 4em 30em 0em 0em;
    }

    .cards {
        
    }

    .cards-x {
        display: flex;
        flex-direction: column;
        gap: 1em;
        width: 35em;
        height: 35em;
        border: 0.2em solid black;
        margin: 10em 0em 10em 40em;
    }

    .cards-desk {
        margin-right: 20em;
    }

    .point-a {
        border-radius: 50%;
        width: 1em;
        height: 1em;
        background-color: black;
        margin-top: 3em;
        position: relative;
    }
    
    .pulse {
        border-radius: 50%;
        width: 1em;
        height: 1em;
        background-color: black;
        animation: pulseAnimate 4s ease-out infinite;
    }
    
    @keyframes pulseAnimate {
        100% {
            opacity: 0;
            transform: scale(2);
        }
    }
    
    .line {
        border-left: 0.2em solid black;
        width: 1em;
        height: 16em;
        margin-left: 0.4em;
        top: 14.8em;
        right: 35em;
        position: relative;
        transform: rotate(130deg);
    }

    .line-x {
        border-left: 0.2em solid black;
        width: 1em;
        height: 20em;
        margin-left: 0.4em;
        top: 12.8em;
        right: 35em;
        position: relative;
        transform: rotate(45deg);
    }
    
    img {
        width: 20em;
        height: 20em;
        margin-top: 2em;
    }
      
}

```

```js 

// Importeer het npm pakket express uit de node_modules map
import express from 'express'
// Importeer de zelfgemaakte functie fetchJson uit de ./helpers map
import fetchJson from './helpers/fetch-json.js'

// Stel het basis endpoint in
const apiUrl = 'https://fdnd.directus.app/items'

// Haal alle squads uit de WHOIS API op
const squadData = await fetchJson(apiUrl + '/person/?filter={"squad_id"}:3')

// Maak een nieuwe express app aan
const app = express()

// Stel ejs in als template engine
app.set('view engine', 'ejs')
// Stel de map met ejs templates in
app.set('views', './views')

// Gebruik de map 'public' voor statische resources
app.use(express.static('public'))

// Maak een GET route voor de index
app.get('/', function (request, response) {
  // Haal alle personen uit de FDND API op
  fetchJson(apiUrl + '/person/?filter={"squad_id":3}').then((data) => {
    // Render index.ejs uit de views map en geef uit FDND API opgehaalde data mee
    response.render('index', data)
  })
})

// Maak een POST route voor de index
app.post('/', function (request, response) {
  // Er is nog geen afhandeling van POST, redirect naar GET op /
  response.redirect(303, '/')
})

// Maak een GET route voor person met een request parameter id
app.get('/person/:id', function (request, response) {
  // Gebruik de request parameter id en haal de juiste persoon uit de FDND API op
  fetchJson(apiUrl + '/Person/' + request.params.id).then((data) => {
    // Render index.ejs uit de views map en geef uit FDND API opgehaalde data mee
    response.render('person', data)
  })
})

// Stel het poortnummer in waar express op moet gaan luisteren
app.set('port', process.env.PORT || 8000)

// Start express op, haal daarbij het zojuist ingestelde poortnummer op
app.listen(app.get('port'), function () {
  // Toon een bericht in de console en geef het poortnummer door
  console.log(`Application started on http://localhost:${app.get('port')}`)
})


```

</details>


<details>
<summary>📅nieuwe code van het 2de ontwerp 29-2-2024 </summary>

**Index.ejs**

````html
<%- include('./partials/head') %>

<form action="/" method="GET">
    <label for="squad">Choose a squad:</label>
    <select name="squad" id="squad">
      <option value="squadD">D</option>
      <option value="squadE">E</option>
      <option value="squadF">F</option>
    </select>
  </form>

  
<div class="container">
    <div class="row">
        <!-- de data die gehaald wordt uit derictus word in een for each loop geplaats
        met een variable "person" en vervolgens zeg ik als en er een data is ingevoerd in de avatar van directus
        maak dan een nieuwe hexagon aan -->
        <% data.forEach(person => { %> 
            <% if (person.avatar) { %>
            <div class="hexagon">
                <img src="<%= person.avatar %>" alt="">
            </div>
            <% } %>
        <% }) %>
        <div class="hexagon">
            <p>link</p>
        </div> 
    </div>
</div>

<section lang="nl">
<h2>Laat een bericht achter</h2>
<form method="POST" action="/">
    <label>
        Plaats een bericht:
        <textarea required name="bericht"></textarea>
    </label>
    <button type="submit">Verstuur bericht</button>
</form>

<h2>Geplaatste berichten</h2>
<ol>
    <!-- het is hier de bedoeling dat messages in een for each loop geplaats wordt
    en het berichten blijf plaatsen de berichten is in server.js in lege array geplaats genaamd messages die data bericht
    word dat in een nieuwe variable gezet genaamd message en wordt dan getoond in list -->
    <% messages.forEach(message => { %>
        <li><%= message %></li>
      <% }) %>
</ol>
</section>


```

**styles.css**

```css

/* test */
    * {
        margin: 0;
        padding: 0;
      }
      
      body {
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        background-color: #000; 
        gap: 1.5em;
      }

      .container {
        display: flex;
        border: solid red 0.15em;
        width: 50%;
        height: 100%;
        padding: 1em;
      }

      .row {
        display: inline-flex;
        flex-wrap: wrap;
      }
      
      .row:nth-child(even){
        margin-left: 0.2em;
      }
      
      .hexagon {
        width: 8em;
        height: 8em;
        margin: 0.2em;
        background-color: #111;
        clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
        background: red;  
      }

      .hexagon img {
        width: 100%;
        height: 100%;
        object-fit: cover;
        object-position: center;
    }
      
      p{
        color: white;
      }

      .hexagon:empty {
        display: none;
      }

      h2 {
        color: white;
      }

      form {
        display: flex;
        flex-direction: column;
        gap: 1em;
      }

      textarea {
        width: 100%;
        height: 8em;
        padding: 0.5em;
      }
```

```js

// Maak een GET route voor de index
app.get('/', function (request, response) {
  // Haal alle personen uit de FDND API opm
  fetchJson('https://fdnd.directus.app/items/person').then((apiData) => {
    // test om te kijken of data werkelijk wordt opgehaald
    console.log(apiData)
    // Render index.ejs uit de views map en geef uit FDND API opgehaalde data mee
    response.render('index', apiData)


  })
})

```
</details>