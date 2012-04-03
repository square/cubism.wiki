> [Wiki](Home) ▸ [API Reference](API-Reference) ▸ **Graphite**

A source for [Graphite](http://graphite.wikidot.com/) metrics. To create a source, first create a [context](Context). Then, use [context.graphite](Context#wiki-graphite) to specify the URL of the Graphite server. For example:

```js
var context = cubism.context(), // a default context
    graphite = context.graphite("http://graphite.example.com");
```

<a name="metric" href="#wiki-metric">#</a> graphite.**metric**(*expression*)

Creates a new [metric](Metric) for the given Graphite *expression*. For example, if you were using Graphite in conjunction with [Collectd](http://collectd.org/)'s [CPU plugin](http://collectd.org/wiki/index.php/Plugin:CPU), you could monitor the CPU utilization of the machine "foo" by saying:

```js
var foo = graphite.metric("sumSeries(nonNegativeDerivative(exclude(hosts.foo.cpu.*.*,'idle')))");
```

For more information on metric expressions, see Graphite's documentation on the [target parameter](http://readthedocs.org/docs/graphite/en/latest/url-api.html#target).

<a name="find" href="#wiki-find">#</a> graphite.**find**(*pattern*, *callback*)

Queries the Graphite server to look for metrics that match the specified *pattern*, invoking the specified *callback* when the results are available. The *callback* is passed two arguments: an *error*, if any, and an array of string *results*. For example, to see which hosts have CPU metrics available, you might say:

```js
graphite.find("hosts.*.cpu.0.user", function(error, results) {
  console.log(results); // ["hosts.foo.cpu.0.user", "hosts.bar.cpu.0.user", etc.]
});
```

<a name="toString" href="#wiki-toString">#</a> graphite.**toString**()

Returns the URL of the Graphite server; the first argument to the [constructor](#wiki-graphite).