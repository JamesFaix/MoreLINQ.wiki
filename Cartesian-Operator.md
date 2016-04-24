[Back to operators list](Operators)

### Summary
Returns the Cartesian product of two sequences by combining each element of the first set with each in the second and applying the user-defined projection to each pair.

### Remarks
* Uses deferred execution and streams results.

### Overloads
* `IEnumerable<TResult> Cartesian<TFirst, TSecond, TResult>(this IEnumerable<TFirst> first, IEnumerable<TSecond> second, Func<TFirst, TSecond, TResult> resultSelector)`

### Examples