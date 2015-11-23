Welcome to the maptiles wiki!

The maptiles repository is a very basic set of php-mapscript (mapserver) tools to create map tiles from your own geospatial data.

Currently you have to modify both the createDir.php and tileCutterDir.php scripts for each different set of tiles you want to make. One of the first efforts will be to create a web-browser interface to point at a set of mapserver mapfiles, set the zoom levels, and run the script at the click of a button (all on a local web server). 

Prior to running either of these scripts you must create a set of mapserver mapfiles (a set of plain text files that point to the geospatial layers you want to use and the draw directives for each layer - see the [mapserver documentation](http://mapserver.org/)). Another early project will be to incorporate the tools to generate the mapserver mapfiles from cartocss (see https://github.com/omniscale/magnacarto).

