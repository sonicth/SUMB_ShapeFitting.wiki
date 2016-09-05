# Shape Fitting plugin for SketchUp

Shape Fitting plugin fits a Quadrilateral (Quad) polygon to the given input polygon. The idea for this plugin comes from the use of another - [Park Generator](https://extensions.sketchup.com/en/content/park-generator), which expects a quad as an input region when the Grid rule is invoked.

Currently a quad is generated using one method only that computes the Oriented Bounding Box (OBB) or Minimal Rectangle. The method is based on [GTE](http://www.geometrictools.com/) library.

The results of the SketchUp plugin:
![OBB for multipoint polygons](http://www.michaelvasiljevs.com/pictures/results/gte-min_rectangle-multipoints.png)
![OBB for Circle and Hexagon polygons](http://www.michaelvasiljevs.com/pictures/results/gte-min_rectangle-circles_n_hexes.png)