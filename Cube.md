> [Wiki](Home) ▸ [API Reference](API-Reference) ▸ [Cube](Cube)

A source for [Cube](http://square.github.com/cube/) metrics. To create a source, first create a [context](Context). Then, use [context.cube](Context#wiki-cube) to specify the URL of the Cube evaluator. For example:

```js
var context = cubism.context(), // a default context
    cube = context.cube("http://cube.example.com");
```

<a name="metric" href="#wiki-metric">#</a> cube.**metric**(*expression*)

Creates a new [metric](Metric) for the given Cube *expression*. For example, if you were using Cube to collect "request" events, you could query the number of request events by saying:

```js
var requests = cube.metric("sum(request)");
```

For more information on metric expressions, see [Cube's documentation](/square/cube/wiki/Query-Syntax).

<a name="toString" href="#wiki-toString">#</a> cube.**toString**()

Returns the URL of the Cube server; the first argument to the [constructor](#wiki-cube).