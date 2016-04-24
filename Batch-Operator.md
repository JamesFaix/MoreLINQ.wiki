[Back to operators list](Operators)

### Summary
Batches the source sequence into sized buckets. Depending on overload, may apply a projection to each bucket.

### Remarks
* Uses deferred execution and streams results (both buckets and bucket content).
* Identical to `Partition<TSource>(IEnumerable<TSource>, int)`.

### Overloads
* `IEnumerable<IEnumerable<TSource>> Batch<TSource>(this IEnumerable<TSource> source, int size)`
* `IEnumerable<IEnumerable<TSource>> Batch<TSource>(this IEnumerable<TSource> source, int size, Func<IEnumerable<TSource>, TResult> resultSelector)`

### Examples