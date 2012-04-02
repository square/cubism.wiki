> [API Reference](API-Reference)

A context keeps track of the metric resolution (the [step](#wiki-step), in milliseconds) and the number of metric values to fetch and display (the [size](#wiki-size)). Contexts are the root object of any Cubism dashboard, and are used to create charts and metrics, while keeping them in-sync.

To create a default context, say:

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

<a name="step" href="#wiki-step">#</a> context.**step**([*step*])

Get or set the context step in milliseconds.

<a name="size" href="#wiki-size">#</a> context.**size**([*size*])

Get or set the context size in number of values.

<a name="serverDelay" href="#wiki-serverDelay">#</a> context.**serverDelay**([*delay*])

Get or set the context server-side delay in milliseconds.

<a name="clientDelay" href="#wiki-clientDelay">#</a> context.**clientDelay**([*delay*])

Get or set the context client-side delay in milliseconds.

<a name="on" href="#wiki-on">#</a> context.**on**(*type*[, *listener*])

Add, get or remove a listener for "beforechange" or "change" events.

<a name="graphite" href="#wiki-graphite">#</a> context.**graphite**(*url*)

Create a source for [Graphite metrics](Graphite).

<a name="cube" href="#wiki-cube">#</a> context.**cube**(*url*)

Create a source for [Cube metrics](Cube).

<a name="constant" href="#wiki-constant">#</a> context.**constant**(*value*)

Create a constant-value [metric](Metric).

<a name="horizon" href="#wiki-horizon">#</a> context.**horizon**()

Create a [horizon chart](Horizon).

<a name="comparison" href="#wiki-comparison">#</a> context.**comparison**()

Create a [comparison chart](Comparison).
