> [API Reference](API-Reference)

A [horizon chart](http://vis.berkeley.edu/papers/horizon/). To create a horizon chart, first create a [context](Context). For example:

```js
var context = cubism.context(), // a default context
    horizon = context.horizon(); // a default horizon chart
```

Next you'll need an array of metrics to visualize, which typically requires one or more source, such as [Graphite](Graphite) or [Cube](Cube):

```js
var cube = context.cube("http://cube.example.com");

var metrics = [
  cube.metric("sum(request.eq(language,'en'))"),
  cube.metric("sum(request.eq(language,'es'))"),
  cube.metric("sum(request.eq(language,'de'))"),
  cube.metric("sum(request.eq(language,'fr'))")
];
```

Equivalently, you could use `cube.metric` as the [metric accessor](#wiki-metric), and simplify the definition of the metrics as an array of strings:

```js
var horizon = context.horizon()
    .metric(cube.metric);

var metrics = [
 "sum(request.eq(language,'en'))",
 "sum(request.eq(language,'es'))",
 "sum(request.eq(language,'de'))",
 "sum(request.eq(language,'fr'))"
];
```

Or you could go one step further and use an array of languages:

```js
var horizon = context.horizon()
    .metric(function(d) { return cube.metric("sum(request.eq(language,'" + d + "'))"); });

var metrics = [
 "en",
 "es",
 "de",  
 "fr"
];
```

<a name="_horizon" href="#wiki-_horizon">#</a> **horizon**(*selection*)

Apply the horizon chart to a [D3 selection](/mbostock/d3/wiki/Selections). By binding the metrics to a selection, you can create a horizon chart per metric:

```js
d3.select("body").selectAll(".horizon")
    .data(metrics)
  .enter().append("div")
    .attr("class", "horizon")
    .call(horizon);
```

<a name="mode" href="#wiki-mode">#</a> horizon.**mode**([*mode*])

Get or set the horizon mode, which controls how negative values are displayed. If *mode* is specified, sets the mode and returns the horizon chart. If *mode* is not specified, returns the current mode. Defaults to "offset". The following modes are supported, as illustrated in this diagram:

![horizon modes](http://vis.berkeley.edu/papers/horizon/construction.png)

* **offset** mode translates negative values up, so they descend from the top edge of the chart.

* **mirror** mode inverts negative values, equivalent to taking the absolute value.

<a name="height" href="#wiki-height">#</a> horizon.**height**([*pixels*])

Get or set the chart height in pixels. If *height* is specified, sets the chart height to the specified value in *pixels*. If *height* is not specified, returns the current height, which defaults to 40 pixels.

<a name="metric" href="#wiki-metric">#</a> horizon.**metric**([*metric*])

Get or set the chart metric accessor. If *metric* is specified, sets the chart metric accessor. The *metric* may be specified either as a single [metric](Metric), or as a function that returns a metric. If *metric* is not specified, returns the current metric accessor, which defaults to the identity function. When the metric is specified as an accessor function, it is invoked for each element in the selection, being passed the bound data (`d`) and index (`i`).

<a name="extent" href="#wiki-extent">#</a> horizon.**extent**([*extent*])

Get or set the chart extent (if not automatic). If *extent* is specified, sets the chart extent accessor. The *extent* may be specified either as an array of two numbers, or as a function that returns such an array. If *extent* is not specified, returns the current extent accessor, which defaults to null. When the extent is specified as an accessor function, it is invoked for each element in the selection, being passed the bound data (`d`) and index (`i`). If the extent is null, it will be computed automatically via [metric.extent](Metric#wiki-extent).

<a name="title" href="#wiki-title">#</a> horizon.**title**([*title*])

Get or set the chart title.

<a name="format" href="#wiki-format">#</a> horizon.**format**([*format*])

Get or set the chart's value format function.

<a name="colors" href="#wiki-colors">#</a> horizon.**colors**([*colors*])

Get or set the horizon layer colors.