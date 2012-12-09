## Usage

Run `topojson` to print up-to-date usage, currently:

```
$ topojson 
Usage: topojson [options] [file …]

Converts the specified input GeoJSON or TopoJSON objects to TopoJSON,
outputting a single TopoJSON topology object. The `objects` property of
the output topology is a map from input file name to geometry object.

Options:
  -o, --out           output TopoJSON file name                                                        [default: "/dev/stdout"]
  -q, --quantization  max. differentiable points in one dimension                                      [default: 10000]
  -s, --simplify      precision threshold for Visvalingam simplification                               [default: 0]
  --id-property       name of feature property to promote to geometry id                               [default: null]
  --force-clockwise   force exterior rings to be clockwise, and interior rings to be counterclockwise  [boolean]  [default: true]
  -p, --properties    feature properties to preserve; no name preserves all properties                 [default: null]
  --help              display this helpful message                                                     [boolean]  [default: false]

```

## Installation

 * [install node.js and npm](http://nodejs.org)
 * run `npm install -g topojson` to install the `topojson` utility