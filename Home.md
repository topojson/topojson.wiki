[ [日本語] ](/mbostock/topojson/wiki/JP-Home)

<a href="http://bl.ocks.org/4090870"><img src="/mbostock/topojson/wiki/example.png" width="960" alt="U.S. County mesh"></a>

**TopoJSON** is an extension of GeoJSON that encodes topology. Rather than representing geometries discretely, geometries in TopoJSON files are stitched together from shared line segments called *arcs*. This technique is similar to [Matt Bloch’s MapShaper](http://www.cartogis.org/docs/proceedings/2006/bloch_harrower.pdf
) and the [Arc/Info Export format, .e00](http://indiemaps.com/blog/2009/02/e00parser-an-actionscript-3-parser-for-the-arcinfo-export-topological-gis-format/). TopoJSON eliminates redundancy, allowing related geometries to be stored efficiently in the same file. For example, the shared boundary between California and Nevada is represented only once, rather than being duplicated for both states. A single TopoJSON file can contain multiple feature collections without duplication, such as states and counties. Or, a TopoJSON file can efficiently represent both polygons (for fill) and boundaries (for stroke) as two feature collections that share the same arc mesh.

As a result, TopoJSON is substantially more compact than GeoJSON. The above shapefile of U.S. counties is 2.2M as a GeoJSON file, but only [436K](http://bl.ocks.org/4090870) as a boundary mesh, a reduction of 80.4% even without simplification. TopoJSON can also be more efficient to render since shared control points need only be projected once. To further reduce file size, TopoJSON uses fixed-precision delta-encoding for integer coordinates rather than floats. This is similar to rounding coordinate values (e.g., [LilJSON](https://github.com/migurski/LilJSON)), but with greater precision. Like GeoJSON, TopoJSON files are easily modified in a text editor and amenable to gzip compression.

Lastly, encoding topology has numerous useful applications for maps and visualization. It facilitates geometry simplification that preserves the connectedness of adjacent features; this applies even across feature collections, such as simultaneous consistent simplification of state and county boundaries. Topology can also be used for [Dorling cartograms](http://www.ncgia.ucsb.edu/projects/Cartogram_Central/types.html) and other techniques that need shared boundary information.

## Resources

* [[Introduction]]
* [Specification](/topojson/topojson-specification/blob/master/README.md)
* [Examples Gallery](/mbostock/topojson/wiki/Gallery)
* [[Installation]]
* [[Command-Line Reference]]
* [[API Reference]]
* [Release Notes](https://github.com/mbostock/topojson/releases)
* [topojson on Stack Overflow](http://stackoverflow.com/questions/tagged/topojson)
* [Let's Make a Map](http://bost.ocks.org/mike/map/)
* [How To Infer Topology](http://bost.ocks.org/mike/topology/)
* [25 minute SotM conference talk](http://vimeopro.com/openstreetmapus/state-of-the-map-us-2013/video/68099164), [PDF slides](http://www.somebits.com/~nelson/SotM-2013-TopoJSON.pdf)
* [TopoJSON Map Generator](https://github.com/melalj/topojson-map-generator)
