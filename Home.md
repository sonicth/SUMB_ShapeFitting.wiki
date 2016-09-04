# Shape Fitting plugin for SketchUp

Shape Fitting plugin fits a Quadrilateral (Quad) polygon within the given input polygon. The idea behind this plugin stems from the need to have 4-sides polygon - quad, for the input of another plugin - [Park Generator](https://extensions.sketchup.com/en/content/park-generator) - in the cases where the _Grid_ input rule is invoked. Shall be added that plugin is not named "Quad Fitting" since in the future it may not be limited to quads only :).

Currently the only method is employed for quad detection is that, which generates of Minimal Box/Rectangle, also known as OBB - Oriented Bounding Box. A couple of libraries have been tested, but only one works consistently - [GTE](http://www.geometrictools.com/).

The results of the SketchUp plugin:
![OBB for multipoint polygons](http://www.michaelvasiljevs.com/pictures/results/gte-min_rectangle-multipoints.png)
![OBB for Circle and Hexagon polygons](http://www.michaelvasiljevs.com/pictures/results/gte-min_rectangle-circles_n_hexes.png)