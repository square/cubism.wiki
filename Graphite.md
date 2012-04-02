> [API Reference](API-Reference)

A source for [Graphite](http://graphite.wikidot.com/) metrics; see the [Graphite documentation](http://readthedocs.org/docs/graphite/en/latest/) for more details.

To create a Graphite source, you need a [context](Context). Then, use [context.graphite](Context#wiki-graphite) to specify the  URL of the Graphite server. For example:

```js
var context = cubism.context(), // a default context
    graphite = context.graphite("http://graphite.example.com");
```

Given a source, you can create [metrics](Metric) and visualize them!

<a name="metric" href="#wiki-metric">#</a> graphite.**metric**(*expression*)

Creates a new metric with the given Graphite expression. For example, if you were using Graphite with [Collectd](http://collectd.org/) to monitor [CPU utilization](http://collectd.org/wiki/index.php/Plugin:CPU) for the machine "foo", you might say:

```js
var foo = graphite.metric("sumSeries(nonNegativeDerivative(exclude(foo.cpu.*.*,'idle')))");
```

For more information on metric expressions, see Graphite's documentation on the [target parameter](http://readthedocs.org/docs/graphite/en/latest/url-api.html#target).

<a name="toString" href="#wiki-toString">#</a> graphite.**toString**()

Returns the URL of the graphite server; the first argument to the [constructor](#wiki-graphite).