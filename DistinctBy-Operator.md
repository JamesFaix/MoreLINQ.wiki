[Back to operators list](Operators)

### Summary
Returns set of distinct elements from the given source, according to the given projection.
Depending on the overload, the equality comparer for projected values may be specified.

### Remarks
* Uses deferred execution and streams results.
* Collection of keys that have already been used is stored during execution.
* This is a set operation; if multiple source elements have the same key, only the first such element is returned.

### Overloads
* `IEnumerable<TSource> DistinctBy<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector)`
* `IEnumerable<TSource> DistinctBy<TSource, TKey>(this IEnumerable<TSource> source, Func<TSource, TKey> keySelector, IEqualityComparer<TKey> comparer)`

### Examples