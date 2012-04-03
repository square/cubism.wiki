> [Wiki](Home) ▸ [API Reference](API-Reference) ▸ [Cubism](Cubism)

The Cubism namespace.

<a name="context" href="#wiki-context">#</a> cubism.**context**()

Create a new [context](Context), which specifies the resolution and duration of metrics to visualize. For example, you might say:

```js
var context = cubism.context()
    .serverDelay(30 * 1000) // allow 30 seconds of collection lag
    .step(5 * 60 * 1000) // five minutes per value
    .size(1920); // fetch 1920 values (1080p)
```

Contexts are required to create sources (so as to talk to [Cube](Cube) or [Graphite](Graphite)), which are in turn required to create [metrics](Metric). Contexts are also required to create charts (such as [horizon charts](Horizon) and [comparison charts](Comparison)). Contexts keep everything in-sync.

<a name="version" href="#wiki-version">#</a> cubism.**version**

The [semantic version](http://semver.org/), which is a string of the form "X.Y.Z". *X* is the major version number, *Y* is the minor version number, and *Z* is the patch version number.