[Back to operators list](Operators)

### Summary
Returns a sequence consisting of the given head element(s) and tail element(s).

### Remarks
* Uses deferred execution and streams results.

### Overloads
* `IEnumerable<T> Concat<T>(this T head, IEnumerable<T> tail)`
* `IEnumerable<T> Concat<T>(this IEnumerable<T> head, T tail)`

### Examples