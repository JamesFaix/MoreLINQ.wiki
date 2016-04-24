[Back to operators list](Operators)

### Summary
Asserts that all elements of a sequence meet a given condition, otherwise throws an exception.

### Remarks
* Uses deferred execution and streams results.
* Returns original sequence.

### Overloads
* `IEnumerable<TSource> Assert<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> predicate)`
* `IEnumerable<TSource> Assert<TSource>(this IEnumerable<TSource> source, Func<TSource, bool> predicate, Func<TSource, Exception> errorSelector)`

### Examples

### See also
* [AssertCount](AssertCount-Operator)