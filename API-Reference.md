This page covers the server (Node.js) module for the TopoJSON reference implementation. For the client API, see the [client API reference](Client-API-Reference).

```js
var topojson = require("topojson");
```

<a name="topology" href="#wiki-topology">#</a> topojson.<b>topology</b>(<i>objects</i>[, <i>options</i>])

Returns the TopoJSON topology representing the merger of the specified map of GeoJSON *objects*. The returned topology’s `objects` will contain an object for each feature, feature collection or geometry in the specified map.

The following *options* may be specified:

* verbose - if truthy, informational messages will be output to stderr.
* coordinate-system - either "cartesian", "spherical" or null to infer the coordinate system automatically.
* stitch-poles - if truthy and using spherical coordinates, polar antimeridian cuts will be stitched.
* quantization - quantization precision; the maximum number of differentiable points per dimension.
* id - a function for computing the id of each input feature.
* property-transform - a function for remapping properties.

If the coordinate system is not specified explicitly, then spherical coordinates will be used if the bounding box of the input objects are approximately within [±180°, ±90°]; otherwise Cartesian coordinates are assumed. Choice of coordinate system has little effect on computing the topology, but note that polar stitching is only enabled in spherical coordinates. If *options* are specified, but the coordinate system is not specified, this method will set the `coordinate-system` option to the inferred coordinate system (either "cartesian" or "spherical").

The *id* function defaults to the following accessor:

```js
function id(d) {
  return d.id;
}
```

Thus, by default, the returned topology will preserve the id of the input features. Specifying a custom *id* function allows properties to be promoted to ids. For example, to promote the `iso_a2` property to the feature id, say:

```js
function id(d) {
  return d.properties.iso_a2;
}
```

The *property transform* function can likewise be used to remap properties on input features to the output topology. The property transform function has the following interface:

```js
function propertyTransform(properties, key, value) {
  return hasProperty;
}
```

For example, to copy all properties from the input features:

```js
function propertyTransform(properties, key, value) {
  properties[key] = value;
  return true;
}
```

If the property transform function returns true for any input property on a given feature, then any properties assigned by the property transform function will be present in the output feature. Otherwise, the output feature will have no defined properties. The default property transform function drops all properties.

<a href="#wiki-simplify" name="simplify">#</a> topojson.<b>simplify</b>(<i>topology</i>[, <i>options</i>])

…

<a href="#wiki-filter" name="filter">#</a> topojson.<b>filter</b>(<i>topology</i>[, <i>options</i>])

…

<a href="#wiki-bind" name="bind">#</a> topojson.<b>bind</b>(<i>topology</i>, <i>propertiesById</i>)

…