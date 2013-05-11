# Release Notes

## 1.1.0 - May 11, 2013

The [`topojson` command-line](https://github.com/mbostock/topojson/wiki/Command-Line-Reference) now uses a hashtable rather than a sparse array to compute the topology. This eliminates most out-of-memory errors and offers dramatically better performance with large inputs, such as [zipcode tabulation areas](http://bl.ocks.org/mbostock/4965422) and [census blocks](http://bl.ocks.org/mbostock/4968288).

Use the `--allow-empty` command-line flag to retain null or empty features in the generated topology. As before, these features are removed by default.

Use the `--width`, `--height` and `--margin` command-line flags to scale and translate geometry to fit the specified viewport when using Cartesian (projected) coordinates. Best of all, this changes the meaning of the simplification threshold (`-s` or `--simplify`) to be in pixel coordinates; a value of 0.25 is a good choice for Retina displays. See the [projected TopoJSON example](http://bl.ocks.org/mbostock/5557726?1.1).

Use the `--bbox` command-line flag to include a bounding box in the generated topology. This follows the same [x0, y0, x1, y1] format as [GeoJSON’s bounding box](http://geojson.org/geojson-spec.html#bounding-boxes).

## 1.0.0 - April 10, 2013

1.0 release!
