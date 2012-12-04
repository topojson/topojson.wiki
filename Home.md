**TopoJSON** is an extension of [GeoJSON](http://www.geojson.org/) that encodes topology. Rather than representing geometries discretely, geometries in TopoJSON files are stitched together from shared line segments called *arcs*. This makes TopoJSON much more compact than GeoJSON (typically about 80% smaller), and enables application that use topology, such as topology-preserving map simplification, automatic map coloring, and cartograms.

## Resources

* [[Specification]]
* [Examples Gallery](Gallery)
* [[Command-Line Reference]]
* [[Client API Reference]]
* [[topojson on Stack Overflow]]
