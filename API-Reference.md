# API Reference

Everything in Cubism is scoped under the `cubism` namespace. Cubism uses [semantic versioning](http://semver.org/). You can find the current version as `cubism.version`, which is a string of the form "X.Y.Z", where *X* is the major version number, *Y* is the minor version number, and *Z* is the patch version number.

## cubism

* [cubism.context](Cubism#wiki-context) - create a new context.
* [cubism.version](Cubism#wiki-version) - determine the current semantic version number.

## context

* [context.step](Context#wiki-step) - get or set the context step in milliseconds.
* [context.size](Context#wiki-size) - get or set the context size in number of values.
* [context.serverDelay](Context#wiki-serverDelay) - get or set the context server-side delay in milliseconds.
* [context.clientDelay](Context#wiki-clientDelay) - get or set the context client-side delay in milliseconds.
* [context.on](Context#wiki-on) - add, get or remove a listener for "beforechange" or "change" events.
* [context.graphite](Context#wiki-graphite) - create a source for Graphite metrics.
* [context.cube](Context#wiki-cube) - create a source for Cube metrics.
* [context.constant](Context#wiki-constant) - create a constant-value metric.
* [context.horizon](Context#wiki-horizon) - create a horizon chart.
* [context.comparison](Context#wiki-comparison) - create a comparison chart.

## graphite

* [graphite.metric](Graphite#wiki-metric) - create a Graphite metric.
* [graphite.toString](Graphite#wiki-toString) - get the Graphite host URL.

## cube

* [cube.metric](Cube#wiki-metric) - create a Cube metric.
* [cube.toString](Cube#wiki-toString) - get the Cube host URL.

## metric

* [metric.valueAt](Metric#wiki-valueAt) - get the value of the metric at the given index.
* [metric.extent](Metric#wiki-extent) - get the minimum and maximum metric value.
* [metric.add](Metric#wiki-add) - add another metric or constant to this metric.
* [metric.subtract](Metric#wiki-subtract) - subtract another metric or constant from this metric.
* [metric.multiply](Metric#wiki-multiply) - multiply this metric by another metric or constant.
* [metric.divide](Metric#wiki-divide) - divide this metric by another metric or constant.
* [metric.shift](Metric#wiki-shift) - time-shift this metric.
* [metric.on](Metric#wiki-on) - add, get or remove a listener for "change" events.
* [metric.context](Metric#wiki-context) - get the metric's parent context.
* [metric.toString](Metric#wiki-toString) - get the metric's associated expression, if any.

## horizon

* [horizon](Horizon#wiki-_horizon) - apply the horizon chart to a D3 selection.
* [horizon.mode](Horizon#wiki-mode) - get or set the horizon mode ("offset" or "mirror").
* [horizon.height](Horizon#wiki-height) - get or set the chart height in pixels.
* [horizon.metric](Horizon#wiki-metric) - get or set the chart metric.
* [horizon.extent](Horizon#wiki-extent) - get or set the chart extent (if not automatic).
* [horizon.title](Horizon#wiki-title) - get or set the chart title.
* [horizon.format](Horizon#wiki-format) - get or set the chart's value format function.
* [horizon.colors](Horizon#wiki-colors) - get or set the horizon layer colors.

## comparison

* [comparison](comparison#wiki-_comparison) - apply the comparison chart to a D3 selection.
* [comparison.height](comparison#wiki-height) - get or set the chart height in pixels.
* [comparison.primary](comparison#wiki-primary) - get or set the primary metric.
* [comparison.secondary](comparison#wiki-secondary) - get or set the comparison metric.
* [comparison.extent](comparison#wiki-extent) - get or set the chart extent (if not automatic).
* [comparison.title](comparison#wiki-title) - get or set the chart title.
* [comparison.formatPrimary](comparison#wiki-formatPrimary) - get or set the primary value format function.
* [comparison.formatChange](comparison#wiki-formatChange) - get or set the percentage change format function.
* [comparison.colors](comparison#wiki-colors) - get or set the comparison colors (positive and negative).
* [comparison.stroke](comparison#wiki-stroke) - get or set the primary metric's stroke color.
* [comparison.strokeWidth](comparison#wiki-strokeWidth) - get or set the primary metric's stroke width.
* [comparison.fill](comparison#wiki-fill) - get or set the primary metric's fill color.