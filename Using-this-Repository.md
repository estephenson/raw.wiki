This repository is a forked version of the raw data visualization repository (found here: https://github.com/densitydesign/raw/). The aim of this repository is to allow you to download the d3 code that builds raw graphs, so that you can manipulate it or add it to your own websites as needed.

NOTE: this repository is experimental and currently only functions for the following charts in raw:
* Circular Dendogram
* Cluster Dendogram
* Delaunay Triangulation
* Scatter Plot
* Voronoi Tesselation

Custom colors, sizes, etc will not be respected when you download your graph.

### To get a d3 version of your raw graph:

Download a copy of my repository. Launch raw.js by running a local server within the main directory. (python -m SimpleHTTPServer port works nicely for this.)

Create your desired graph by navigating to localhost:port. This will bring up a version of raw that you can use to create your graph. After you've created your graph, go to the "Download" section and select "HTML".

After you've downloaded your new HTML file, you'll need to run another server to view its results.

If you don't have an internet connection, the downloaded code will not run. To run the code without an internet connection, you will need to point the current HTML headers to local versions of raw.js (found under lib/raw.js in this repository) and a local version of d3.js (download d3 here: https://d3js.org/)



