# Overview
Currently, this repository can take several different rawgraphs charts and create a downloadable HTML/JS document that replicates the graph. However, this approach only works for the following graphs:
* Circular Dendrogram
* Cluster Dendrogram
* Delaunay Triangulation
* Scatter Plot
* Voronoi Tessellation

My approach is documented below.

# Basic Rawgraph Mechanics
Rawgraphs has individual javascript files for the creation of each chart (kept in the "charts" folder.) These chart files use the d3.js library to draw. When a user selects a graph on the rawgraphs page, these javascript files are called to create the charts.

The raw.js file creates much of the architecture that makes rawgraphs run. It creates a model that shapes the data users put in, and the individual javascript charts rely on this raw.model to create their own charts.

There are many other files that help make rawgraphs run, but the directives file in particular was important to this project.

# Downloading Anything
There are three existing download options in rawgraphs - SVG, PNG, and JSON. While these download options are useful, it's hard to add interactivity to an SVG or PNG version of the chart. This project aimed to overcome that by downloading the javascript code that generated each chart, allowing users to edit it.

The download option lives within directives.js (inside the "js" folder.) To download HTML/JS, I added a function called "downloadD3". To download the chart the user had selected, I first had to find the title of the chart and then create its filepath within the raw library. Then, I used a JQuery method to get the contents of the correct javascript file.

# Making the Javascript Run
Each javascript file relied on the raw library and d3 to run. The first step to getting a working downloaded chart was to ensure that javascript could rely on these dependencies, so I created an HTML file that would hold the generated chart javascript and linked to both raw and d3 in its headers.

After the charts had the correct dependencies installed, it was necessary to clean each chart. The original javascript chart code lives inside of an anonymous function, but I wanted my script to run without having to call this function (i.e. it would just run on load.) To do this, I created regexes that eliminated the function call. 
The second major hurdle was getting the chart.draw() directive to run. All of the charts call chart.draw(), which is a directive created by rawgraphs. This unfortunately meant that unlike functions, they couldn't be called directly in our script. To get around this, I simply deleted the call to chart.draw() and had the code run directly in our script, without the directive call. This required some additional regex work, as chart.draw() had previously called on selection and data to run. I was able to directly download the data model as "data", and replace "selection" by simply adding a d3 call to append the chart to the HTML body.

# Next Steps
Right now, this approach only works for a limited number of graphs. The next major hurdle is model.map(), a function that is called in all the nonworking charts to create a custom model of the data for that particular graph. As we are already passing in a hardcoded data model, these additional data models are not working properly - it was wrapping our model inside a model. Additionally, even when it's run with the original data and not the model, model.map() still does not run - I suspect it may be another problem like chart.draw(), but unlike chart.draw() we can't simply eliminate the call. Model.map() is needed to iterate over all the data and change each data node, so removing the call would prevent each node from being altered correctly.

Another issue is that custom colors, width, height, etc of the graph are not respected - it always creates a black and white "default" graph, regardless of user changes to the graph in rawgraphs. Changing this is likely a matter of finding where the custom options are stored within raw, and calling on those instead of the defaults in the downloaded chart.