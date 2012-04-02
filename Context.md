A context keeps track of the metric resolution (the [step](#wiki-step), in milliseconds) and the number of metric values to fetch and display (the [size](#wiki-size)). Contexts are the root object of any Cubism dashboard, and are used to create everything else.

To create the default context, say:

```js
var context = cubism.context();
```

To create a custom context, you might say:

```js
var context = cubism.context()
    .serverDelay(30 * 1000) // allow 30 seconds of collection lag
    .step(5 * 60 * 1000) // five minutes per value
    .size(1920); // fetch 1920 values (1080p)
```

Contexts are required to create sources (such as [Cube](#wiki-cube) and [Graphite](#wiki-graphite)), which are in turn required to create [metrics](Metric). Contexts are also required to create charts (such as [horizon charts](#wiki-horizon) and [comparison charts](#wiki-comparison)).
