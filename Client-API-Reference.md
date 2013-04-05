To use TopoJSON, you’ll typically need to convert TopoJSON objects back into GeoJSON on the client; this functionality is provided by [topojson.js](https://github.com/mbostock/topojson/blob/master/topojson.js). The official release is hosted on [d3js.org](http://d3js.org):

```html
<script src="http://d3js.org/topojson.v1.min.js"></script>
```

This library exposes a single `topojson` object; the version is available as topojson.version per [semantic versioning](http://semver.org).

<a name="feature" href="#wiki-feature">#</a> topojson.<b>feature</b>(<i>topology</i>, <i>object</i>)

Returns the GeoJSON Feature or FeatureCollection for the specified *object* in the given *topology*. If the specified object is a GeometryCollection, a FeatureCollection is returned, and each geometry in the collection is mapped to a Feature. Otherwise, a Feature is returned.

Some examples:

* A point is mapped to a feature with a geometry object of type “Point”.
* Likewise for line strings, polygons, and other simple geometries.
* A null geometry object (of type null in TopoJSON) is mapped to a feature with a null geometry object.
* A geometry collection of points is mapped to a feature collection of features, each with a point geometry.
* A geometry collection of geometry collections is mapped to a feature collection of features, each with a geometry collection.

See [the tests](https://github.com/mbostock/topojson/blob/feature/test/feature-test.js) for more examples.

<a name="mesh" href="#wiki-mesh">#</a> topojson.<b>mesh</b>(<i>topology</i>, <i>object</i>, [<i>filter</i>])

Returns the GeoJSON MultiLineString geometry object representing the mesh for the specified *object* in the given *topology*. This is useful for rendering strokes in complicated objects efficiently, as edges that are shared by multiple features are only stroked once.

An optional *filter* function may be specified to prune arcs from the returned mesh using the topology. The filter function takes two arguments, *a* and *b*, representing the two geometry objects on either side of the current arc. If the arc is only used by a single geometry object, as is the case with exterior boundaries, then *a* and *b* are the same object. Thus, an easy way to produce a mesh of interior boundaries is:

```js
var interiors = topojson.mesh(topology, object, function(a, b) { return a !== b; });
```

See [this county choropleth](http://bl.ocks.org/mbostock/4060606) for example. Note: the *a* and *b* objects are TopoJSON objects (pulled directly from the topology), and not automatically converted to GeoJSON features as by [topojson.feature](#wiki-feature).

<a name="neighbors" href="#wiki-neighbors">#</a> topojson.<b>neighbors</b>(<i>objects</i>)

Returns an array representing the set of neighboring objects for each object in the specified *objects* array. The returned array has the same number of elements as the input array; each element *i* in the returned array is the array of indexes for neighbors of object *i* in the input array. For example, if the specified objects array contains the features *foo* and *bar*, and these features are neighbors, the returned array will be [​[1], [0]​], indicating that *foo* is a neighbor of *bar* and *vice versa*. Each array of neighbor indexes for each object is guaranteed to be sorted in ascending order.

For a practical example, see the [world map](http://bl.ocks.org/mbostock/4180634) with topological coloring.