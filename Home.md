Welcome to the NASA-Hackathon wiki!

# Basics

* Our project: [Do YOU Know When the Next Rocket Launch Is?](https://2018.spaceappschallenge.org/challenges/can-you-build/when-next-rocket-launch/details)
* Goal: creating a webapp powered by python to find out info on oncoming rocket launches. Besides basic info about the rocket launch, we will also show weather forecast, air quality info, and even an prediction of whether the rocket launch will be successful or not. 

# APIs
## Launch Info
* https://launchlibrary.net/docs/1.4/api.html

* https://en.wikipedia.org/wiki/List_of_orbital_launch_systems

A Wiki page for all of the rockets that have been launched. Parsing this could be a little tricky since some rockets have very detailed wiki pages while other do not. 

## Weather Info
* https://ccmc.gsfc.nasa.gov/donki/

a comprehensive on-line tool for space weather forecasters, scientists, and the general space science community. DONKI provides chronicles the daily interpretations of space weather observations, analysis, models, forecasts, and notifications provided by the Space Weather Research Center (SWRC), comprehensive knowledge-base search functionality to support anomaly resolution and space science research, intelligent linkages, relationships, cause-and-effects between space weather activities and comprehensive webservice API access to information stored in DONKI.


## Pollution

* https://aqicn.org/api/

PM2.5 data

* https://pm25.lass-net.org/ 

PM2.5 OPEN DATA PORTAL

* https://breezometer.com/air-quality-api/ 

BreezoMeter API - Real-time, history and forecast air quality data alongside our heat maps, widget and pollen data. Register for an API key and start exploring our data.

## Other
* https://www.data.gov/ 

The home of the U.S. Government’s open data

* https://api.nasa.gov/index.html

* https://nasa.github.io/nasawds-site/components/

# Frameworks / Language

## Python

* [Official tutorial](https://docs.python.org/3/tutorial/)
* [Tutorial - Learn Python in 10 minutes](https://www.stavros.io/tutorials/python/)
* [Python Basics](https://www.astro.ufl.edu/~warner/prog/python.html): a brutally straightforward list of python basic syntaxes
* [Python cheat sheet](https://perso.limsi.fr/pointal/_media/python:cours:mementopython3-english.pdf): very informational, actually too informational
  - [Another version](https://github.com/ehmatthes/pcc/releases/download/v1.0.0/beginners_python_cheat_sheet_pcc.pdf) | [More](https://ehmatthes.github.io/pcc/cheatsheets/README.html)


## Python Powered Backend
### [Flask](http://flask.pocoo.org/docs/1.0/)
Flask is a lightweight, modular, extensible, popular microframework for python. 
[Official tutorial](http://flask.pocoo.org/docs/1.0/tutorial/)  | [Lynda tutorial](https://www.lynda.com/Flask-tutorials/Learning-Flask/521231-2.html?org=lacountylibrary.org) | [Example](https://github.com/pallets/flask/tree/1.0.2/examples/tutorial) 

### [Django](https://www.djangoproject.com/)
(warning: this framework might be too complicated for beginners.)
Django is a free open-source full-stack Python framework. It tries to include all of the necessary features by default as opposed to offering them as separate libraries. 
[Docs](https://docs.djangoproject.com/en/2.1/) | [offical tutorial](https://docs.djangoproject.com/en/2.1/intro/tutorial01/) 

## Frontend

### [Bootstrap](https://getbootstrap.com/)
Build responsive, mobile-first projects on the web with the world's most popular front-end component library.

### *VSCode*
* Official guides for [HTML](https://code.visualstudio.com/docs/languages/html), [CSS](https://code.visualstudio.com/docs/languages/css), and [JS](https://code.visualstudio.com/docs/languages/javascript)
* Use [Emmet](https://docs.emmet.io/abbreviations/syntax/) for faster coding. [Cheat sheet](https://docs.emmet.io/cheat-sheet/)
* [VS Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare): tool for collabs
* [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer): for live previews
* [Bracket Pair Colorizer](https://marketplace.visualstudio.com/items?itemName=CoenraadS.bracket-pair-colorizer)

### JavaScript

* [JavaScript Basics](http://jqfundamentals.com/chapter/javascript-basics)
* Handling API: [How to Connect to an API with JavaScript](https://www.taniarascia.com/how-to-connect-to-an-api-with-javascript/); [Introduction to web APIs by MDN](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction)
* [Working with JSON](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)
  
### jQuery
* [jQuery Basics](http://jqfundamentals.com/chapter/jquery-basics)