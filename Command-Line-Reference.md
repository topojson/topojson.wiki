## Usage

Run `topojson --help` to print up-to-date usage, currently:

```
$ topojson --help
Usage: topojson [options] [file …]

Version: 0.0.16

Converts the specified input shapefile, GeoJSON or TopoJSON objects to
TopoJSON, outputting a single TopoJSON topology object. The `objects`
property of the output topology is a map from input file name to geometry
object.

Options:
  -o, --out              output TopoJSON file name                                                        [default: "/dev/stdout"]
  -q, --quantization     max. differentiable points in one dimension                                      [default: 10000]
  -s, --simplify         precision threshold for Visvalingam simplification, in steradians                [default: 0]
  --simplify-proportion  proportion of points to retain for Visvalingam simplification                    [default: 0]
  --id-property          name of feature property to promote to geometry id                               [default: null]
  --force-clockwise      force exterior rings to be clockwise, and interior rings to be counterclockwise  [boolean]  [default: true]
  -p, --properties       feature properties to preserve; no name preserves all properties                 [default: false]
  --help                 display this helpful message                                                     [boolean]  [default: false]
```

For example, to combine `states.json` and `land.json` GeoJSON objects into a `us.json` TopoJSON topology:

```
$ topojson -o topo/us.json -- geo/states.json geo/land.json
```

The resulting topology with have `states` and `land` objects, as shown in [this choropleth](http://bl.ocks.org/4060606).

### Feature Properties

By default all feature properties are stripped. You can preserve feature properties with the `-p` (or `--properties`) flag. By itself `-p` preserves all properties. To preserve specific named properties, just provide multiple `-p` arguments, like so:

```
$ topojson -o topo/us-states.json -p name -p region -- geo/us-states.json
```

## Installation

 * [install node.js and npm](http://nodejs.org)
 * run `npm install -g topojson` to install the `topojson` utility