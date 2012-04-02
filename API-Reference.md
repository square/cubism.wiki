# API Reference

Everything in Cubism is scoped under the `cubism` namespace. Cubism uses [semantic versioning](http://semver.org/). You can find the current version as `cubism.version`, which is a string of the form "X.Y.Z", where *X* is the major version number, *Y* is the minor version number, and *Z* is the patch version number.

## cubism

* [cubism.version](Cubism#wiki-version)
* [cubism.context](Cubism#wiki-context)

## context

* [context.step](Context#wiki-step)
* [context.size](Context#wiki-size)
* [context.serverDelay](Context#wiki-serverDelay)
* [context.clientDelay](Context#wiki-clientDelay)
* [context.on](Context#wiki-on)
* [context.graphite](Context#wiki-graphite)
* [context.cube](Context#wiki-cube)
* [context.constant](Context#wiki-constant)
* [context.horizon](Context#wiki-horizon)
* [context.comparison](Context#wiki-comparison)

## graphite

* [graphite.metric](Graphite#wiki-metric)
* [graphite.toString](Graphite#wiki-toString)

## cube

* [cube.metric](Cube#wiki-metric)
* [cube.toString](Cube#wiki-toString)

## metric

* [metric.valueAt](Metric#wiki-valueAt)
* [metric.extent](Metric#wiki-extent)
* [metric.add](Metric#wiki-add)
* [metric.subtract](Metric#wiki-subtract)
* [metric.multiply](Metric#wiki-multiply)
* [metric.divide](Metric#wiki-divide)
* [metric.shift](Metric#wiki-shift)
* [metric.on](Metric#wiki-on)
* [metric.context](Metric#wiki-context)
* [metric.toString](Metric#wiki-toString)

## horizon

* [horizon](Horizon#wiki-_horizon)
* [horizon.mode](Horizon#wiki-mode)
* [horizon.height](Horizon#wiki-height)
* [horizon.metric](Horizon#wiki-metric)
* [horizon.extent](Horizon#wiki-extent)
* [horizon.title](Horizon#wiki-title)
* [horizon.format](Horizon#wiki-format)
* [horizon.colors](Horizon#wiki-colors)

## comparison

* [comparison](comparison#wiki-_comparison)
* [comparison.height](comparison#wiki-height)
* [comparison.primary](comparison#wiki-primary)
* [comparison.secondary](comparison#wiki-secondary)
* [comparison.extent](comparison#wiki-extent)
* [comparison.title](comparison#wiki-title)
* [comparison.formatPrimary](comparison#wiki-formatPrimary)
* [comparison.formatChange](comparison#wiki-formatChange)
* [comparison.colors](comparison#wiki-colors)
* [comparison.stroke](comparison#wiki-stroke)
* [comparison.strokeWidth](comparison#wiki-strokeWidth)
* [comparison.fill](comparison#wiki-fill)
