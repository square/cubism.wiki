> [Wiki](Home) ▸ [API Reference](API-Reference) ▸ **Comparison**

![Comparison Chart](comparison.png)

A **comparison chart**, showing a primary metric in the context of a secondary metric. To create a comparison chart, first create a [context](Context). For example:

```js
var context = cubism.context(), // a default context
    comparison = context.comparison(); // a default comparison chart
```

Next you'll need at least two metrics to visualize, which typically requires one or more source, such as [Graphite](Graphite) or [Cube](Cube):

```js
var cube = context.cube("http://cube.example.com"),
    primary = cube.metric("sum(request)"),
    secondary = primary.shift(-7 * 24 * 60 * 60 * 1000);
```

<a name="_comparison" href="#wiki-_comparison">#</a> **comparison**(*selection*)

Apply the comparison chart to a [D3 selection](/mbostock/d3/wiki/Selections). The default primary and secondary metrics accessor assume that each element's data is a two-element array of metrics. Thus, by binding a two-dimensional array of metrics to a selection, you can create one or more comparison charts:

```js
d3.select("body").selectAll(".comparison")
    .data([[primary, secondary]])
  .enter().append("div")
    .attr("class", "comparison")
    .call(comparison);
```

<a name="height" href="#wiki-height">#</a> comparison.**height**([*height*])

Get or set the chart height in pixels. If *height* is specified, sets the chart height to the specified value in *pixels* and returns the comparison chart. If *height* is not specified, returns the current height, which defaults to 120 pixels.

<a name="primary" href="#wiki-primary">#</a> comparison.**primary**([*metric*])

Get or set the primary chart metric. If *metric* is specified, sets the primary metric accessor and returns the chart. The *metric* may be specified either as a single [metric](Metric), or as a function that returns a metric. If *metric* is not specified, returns the current primary metric accessor, which defaults to `function(d) { return d[0]; }` (so that you can bind the selection to a two-dimensional array of metrics, as demonstrated above). When the metric is specified as an accessor function, it is invoked for each element in the selection, being passed the bound data (`d`) and index (`i`).

<a name="secondary" href="#wiki-secondary">#</a> comparison.**secondary**([*metric*])

Get or set the secondary chart metric. If *metric* is specified, sets the secondary metric accessor and returns the chart. The *metric* may be specified either as a single [metric](Metric), or as a function that returns a metric. If *metric* is not specified, returns the current secondary metric accessor, which defaults to `function(d) { return d[1]; }` (so that you can bind the selection to a two-dimensional array of metrics, as demonstrated above). When the metric is specified as an accessor function, it is invoked for each element in the selection, being passed the bound data (`d`) and index (`i`).

<a name="scale" href="#wiki-scale">#</a> comparison.**scale**([*scale*])

Get or set the chart *y*-scale. If *scale* is specified, sets the chart *y*-scale to the specified value and returns the chart. If *scale* is not specified, returns the current *y*-scale which defaults to a [linear scale](/mbostock/d3/wiki/Quantitative-Scales#wiki-linear) with [rounding](/mbostock/d3/wiki/Quantitative-Scales#wiki-linear_rangeRound). For example, this method can be used to apply a [square-root](/mbostock/d3/wiki/Quantitative-Scales#wiki-sqrt) transform.

<a name="extent" href="#wiki-extent">#</a> comparison.**extent**([*extent*])

Get or set the chart extent (if not automatic). If *extent* is specified, sets the chart extent accessor and returns the chart. The *extent* may be specified either as an array of two numbers, or as a function that returns such an array. If *extent* is not specified, returns the current extent accessor, which defaults to null. When the extent is specified as an accessor function, it is invoked for each element in the selection, being passed the bound data (`d`) and index (`i`). If the extent is null, it will be computed automatically via [metric.extent](Metric#wiki-extent) for the primary metric.

<a name="title" href="#wiki-title">#</a> comparison.**title**([*title*])

Get or set the chart title. If *title* is specified, sets the chart title accessor and returns the chart. The *title* may be specified either as a string, or as a function that returns a string. If *title* is not specified, returns the current title accessor, which defaults to the identity function. When the title is specified as an accessor function, it is invoked for each element in the selection, being passed the bound data (`d`) and index (`i`). If the title is null, no title will be displayed.

<a name="formatPrimary" href="#wiki-formatPrimary">#</a> comparison.**formatPrimary**([*format*])

Get or set the chart's primary value format function. If *format* is specified, sets the chart primary value formatter and returns the chart. If *format* is not specified, returns the current formatter, which defaults to `d3.format(".2s")`; see [d3.format](/mbostock/d3/wiki/Formatting#wiki-d3_format) for details.

<a name="formatChange" href="#wiki-formatChange">#</a> comparison.**formatChange**([*format*])

Get or set the chart's change format function. If *format* is specified, sets the chart change formatter and returns the chart. If *format* is not specified, returns the current change formatter, which defaults to `d3.format("+.0%")`; see [d3.format](/mbostock/d3/wiki/Formatting#wiki-d3_format) for details. The change formatter is passed (*primaryValue* - *secondaryValue*) / *secondaryValue* and is typically used to display percentage change.

<a name="colors" href="#wiki-colors">#</a> comparison.**colors**([*colors*])

Get or set the comparison colors. If *colors* is specified, sets the negative and positive colors to the specified two-element array of *colors* and returns the chart. If *colors* is not specified, returns the current two-element array of colors, which defaults to <font color="#3182bd">#3182bd</font> <font color="#31a354">#31a354</font>.

<a name="stroke" href="#wiki-stroke">#</a> comparison.**stroke**([*stroke*])

Get or set the primary metric stroke color. If *stroke* is specified, sets the stroke color and returns the chart. If *stroke* is not specified, returns the current stroke color, which defaults to #000000 (opaque black).

<a name="strokeWidth" href="#wiki-strokeWidth">#</a> comparison.**strokeWidth**([*width*])

Get or set the primary metric stroke width, in pixels. If *width* is specified, sets the stroke width in pixels and returns the chart. If *width* is not specified, returns the current stroke width, which defaults to two pixels. An even value should be used to avoid blurry antialiasing.

<a name="fill" href="#wiki-fill">#</a> comparison.**fill**([*fill*])

Get or set the primary metric fill color. If *fill* is specified, sets the fill color and returns the chart. If *fill* is not specified, returns the current fill color, which defaults to rgba(0,0,0,.2) (20% opacity black).

<a name="remove" href="#wiki-remove">#</a> comparison.**remove**(*selection*)

Removes the comparison chart from a [D3 selection](/mbostock/d3/wiki/Selections), and removes any of the chart's associated listeners. This method only removes the contents added by the chart itself; typically, you also want to call [remove](/mbostock/d3/wiki/Selections#wiki-remove) on the selection. For example:

```js
d3.select(".comparison")
    .call(comparison.remove)
    .remove();
```

Requires that the elements in the selection were previously bound to this chart. 