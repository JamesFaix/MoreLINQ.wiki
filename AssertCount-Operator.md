[Back to operators list](Operators)

### Summary
Asserts that the source sequence contains the given count of elements.

### Remarks
* Uses deferred execution and streams results.

### Overloads
* `IEnumerable<TSource> AssertCount<TSource>(this IEnumerable<TSource> source, int count)`
* `IEnumerable<TSource> AssertCount<TSource>(this IEnumerable<TSource> source, int count, Func<int, int, Exception> errorSelector)`

### Examples

### See also
* [Assert](Assert-Operator)