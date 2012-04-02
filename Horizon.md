> [API Reference](API-Reference)

A [horizon chart](http://vis.berkeley.edu/papers/horizon/). To create a horizon chart, first create a [context](Context). For example:

```js
var context = cubism.context(), // a default context
    horizon = context.horizon(); // a default horizon chart
```

Next you'll need an array of metrics to visualize, which typically requires a source, such as [Graphite](Graphite):

```js
var graphite = context.graphite("http://graphite.example.com");

var metrics = [
  graphite.metric("sumSeries(nonNegativeDerivative(exclude(foo.cpu.*.*,'idle')))"),  
  graphite.metric("sumSeries(nonNegativeDerivative(exclude(bar.cpu.*.*,'idle')))"),  
  graphite.metric("sumSeries(nonNegativeDerivative(exclude(baz.cpu.*.*,'idle')))")
];
```

Lastly, by binding the metrics to a selection, you can create a horizon chart per metric:

```js
d3.select("body").selectAll(".horizon")
    .data(metrics)
  .enter().append("div")
    .attr("class", "horizon")
    .call(horizon);
```

Equivalently, you could use `graphite.metric` as the metric accessor function, and simplify the definition of the metrics as an array of strings:

```js
var horizon = context.horizon()
    .metric(graphite.metric); // convert string to metric

var metrics = [
 "sumSeries(nonNegativeDerivative(exclude(foo.cpu.*.*,'idle')))",  
 "sumSeries(nonNegativeDerivative(exclude(bar.cpu.*.*,'idle')))",  
 "sumSeries(nonNegativeDerivative(exclude(baz.cpu.*.*,'idle')))"
];
```

You could also go one step further and use an array of hosts:

```js
var horizon = context.horizon()
    .metric(function(d) { return graphite.metric("sumSeries(nonNegativeDerivative(exclude(" + d + ".cpu.*.*,'idle')))"); }); // convert host name to metric

var metrics = [
 "foo",  
 "bar",
 "baz"
];
```

<a name="_horizon" href="#wiki-_horizon">#</a> **horizon**(*selection*)

Apply the horizon chart to a [D3 selection](/mbostock/d3/wiki/Selections).

<a name="mode" href="#wiki-mode">#</a> horizon.**mode**([*mode*])

Get or set the horizon mode ("offset" or "mirror").

<a name="height" href="#wiki-height">#</a> horizon.**height**([*height*])

Get or set the chart height in pixels.

<a name="metric" href="#wiki-metric">#</a> horizon.**metric**([*metric*])

Get or set the chart metric.

<a name="extent" href="#wiki-extent">#</a> horizon.**extent**([*extent*])

Get or set the chart extent (if not automatic).

<a name="title" href="#wiki-title">#</a> horizon.**title**([*title*])

Get or set the chart title.

<a name="format" href="#wiki-format">#</a> horizon.**format**([*format*])

Get or set the chart's value format function.

<a name="colors" href="#wiki-colors">#</a> horizon.**colors**([*colors*])

Get or set the horizon layer colors.
