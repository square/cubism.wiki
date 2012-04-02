> [API Reference](API-Reference)

A [horizon chart](http://vis.berkeley.edu/papers/horizon/). To create a horizon chart, first create a [context](Context). For example:

```js
var context = cubism.context(); // a default context

var horizon = context.horizon()
    .metric(function(d) { return d.metric; })
    .title(function(d) { return d.title; });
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

