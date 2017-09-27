Welcome to the react-falcor-graph wiki!

Two shortcomings in how Falcor models handle emissions complicate the bindings:

* if query misses the cache entirely, won't emit an empty response required to turn on a loading flag
* no way to determine which emission from the queryStream is the last (except via Graphistry's imperfect `$__status` indicator)

Both can be solved naively by always prepending and appending emits w/ the a status of `next` and `complete`. However, for queries that fully resolve in the cache, a single synchronous emission becomes three  and should emit particularly in the case when a query is fully resolved in the cache. 

1. emit a single next emission if stream doesn't emit synchronously (though all subsequent emissions are throttled as well)
```javascript
return Observable.from(model.get(..._paths).progressively())
  .map((graphFragment) => {
    const graphFragmentStatus = graphFragment.json.$__status === 'pending' ? 'next' : 'complete';

    return Object.assign({}, props, { graphFragment, graphFragmentStatus });
  })
  .catch((err, caught) => errorHandler(err, props, caught))
  .merge(
    Observable.of(Object.assign({}, props, { graphFragment: {}, graphFragmentStatus: 'next' }))
  )
  .throttleTime(0) // TODO - should only throttle first emission
  .repeatWhen(() => graphChange$);
```

2. emit a single next emission if stream doesn't emit synchronously (subsequent emissions are not throttled, but the implementation is ~0.2ms slower

```javascript
  const graphQuery$ = Observable.from(model.get(..._paths).progressively());

  return Observable.merge(
    graphQuery$
      .skip(1)
      .map((graphFragment) => {
        const graphFragmentStatus = graphFragment.json && graphFragment.json.$__status === 'resolved' ? 'complete' : 'next';

        return Object.assign({}, props, { graphFragment, graphFragmentStatus });
      })
      .catch((err, caught) => errorHandler(err, props, caught)),
    graphQuery$
      .take(1)
      .merge(Observable.of({}))
      .map((graphFragment) => {
        const graphFragmentStatus = graphFragment.json && graphFragment.json.$__status === 'resolved' ? 'complete' : 'next';

        return Object.assign({}, props, { graphFragment, graphFragmentStatus });
      })
      .catch(() => Observable.empty())
      .throttleTime(0)
  )
    .repeatWhen(() => graphChange$);
```

3. Don't require Graphistry $__status (though `auditTime()` means emissions are delayed one tick, impairing performance and throwing off the cursor in react input fields)

```javascript
const graphQuery$ = Observable.from(model.get(..._paths).progressively());

return Observable.merge(
  graphQuery$
    .startWith({})
    .map(graphFragment => Object.assign({}, props, { graphFragment, graphFragmentStatus: 'next' }))
    .catch((err, caught) => errorHandler(err, props, caught)),
  graphQuery$
    .last()
    .catch(() => Observable.empty())
    .map(graphFragment => Object.assign({}, props, { graphFragment, graphFragmentStatus: 'complete' }))
)
  .repeatWhen(() => graphChange$)
  .auditTime(0); // audit time screws everything up: latency perf tests, input cursors jumping to end in input
```