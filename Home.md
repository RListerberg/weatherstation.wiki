Välkommen till SMHI väderstations program WIKI.

URL till Trellon: https://trello.com/b/Ro7sDoae/newtonweatherstation

Applikationen förutsätter en databas på localhost:3306 som heter weatherstation, användare weather, password weather

Instruktion till StatisticsController
url: http://localhost:8080/statistics

Controllern tar in en Page och returnerar per default 50 poster per sida.
- För att ange hur många poster du vill ha anger du ?size= (http://localhost:8080/statistics?size=500 returnerar 500 poster per sida)
- För att ange en särskild sida anger du ?page= (http://localhost:8080/statistics?size=3&page=3 returnerar 3 poster per sida och du får sida 4)
- För att sortera på en kolumn anger du ?sort= (http://localhost:8080/statistics?size=1&sort=temp,desc returnerar 1 post med högst temperatur
- http://localhost:8080/avg/{fieldName} returnerar en double som representerar medelvärdet av fieldName.
Exempelvis http://localhost:8080/avg/temp returnerar medelvärdet av alla temperaturer


***

### React
**Installation (första gången)**
* Installera sass - http://sass-lang.com/install
* Kör kommandot "npm install" i src/main/js
* Kör kommandot "npm run build" i src/main/js

**Kommandon**
* För developer mode: Kör kommandot "npm run" i src/main/js.
* För att bygga: Kör kommandot "npm run build" i src/main/js.

***

### Info/Guider
**SCSS/SASS:**
* http://sass-lang.com/guide

**FLEXBOX:**
* https://css-tricks.com/snippets/css/a-guide-to-flexbox/
* http://the-echoplex.net/flexyboxes/

**SUPERAGENT**
* https://visionmedia.github.io/superagent/