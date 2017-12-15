# Downloading Data
There are several existing methods to download data living in the bottom of the directives.js file. I managed to add a new download fairly easily, and I could also manipulate the download to be a different executable file type - adding a .py or a .js extension was enough to create executable files. The challenge now will be to get these files to contain meaningful content.

# Finding the Chart
It's not too difficult to print the generated chart as an SVG, since that's what lives in the HTML. Printing out the whole chart or just one group is fairly easy, since you can just grab the HTML of the chart element. More difficult will be reconstructing the d3 code that is used to create the chart in the first place. Functions are printable using the toString() method, and it's possible to print the parent function in some places using scope.chart.functionName. 

We can now get the name of the chart as the user clicks on it - next step is to see if we can plug data (the model) into this chart. We also need to see if we can get the correct data to still print out at the download location.

### Updates from 10/17
It's possible to download the correct draw function from D3, so that you're getting the draw code for hexagonal binning or scatterplots or whatever chart you've created.
However, we're still running into the issue of customization. If the user has altered the chart significantly (with colors, labels, etc) I'm not sure how we're going to get that data.
It should be possible to download the data model as well and just feed the data model into the draw function of the selected chart. I can download all of the data, but it remains to be seen if the draw code will work when disconnected from the rest of the raw environment.

Loading the raw d3 code into my browser, an error is thrown because it doesn't know what "points" is. To fix this, we'll have to pass in both the raw model (models?) and the data.


Next steps:
Create a library to hold the raw.js file. Then we can reference this file in creating our html page - that way we won't need to call all the individual functions. 

Structure of the file we're downloading will be:
JSON of the data
JSON of the mapping from model -> data
Draw function for specific chart

Notes for week of 10/19:
* It's not enough to get the draw function for the chart - also have to get at the anonymous function before that
* To get raw to act like a library, we need to host it somewhere
* This doesn't work from github - it thinks we're working with text/html files and refuses to execute
* Hosting as a github gist causes the code itself to show up on the webpage (see 6.html for an example)

New - can get raw library to load when I reference it locally. Need to have a server running in order to get the JS up and running.

# End of Semester Notes:
Some of the charts work, but not the ones that call model.map
* it's likely that this is because they require both the model and the original data (right now we're only feeding them the model)

Custom colors/widths/charts also don't work right now - could probably be solved by figuring out where all those custom values are stored and manually find/replacing them in D3.
