[Back to operators list](Operators)

### Summary
Ensures that a source sequence of `IDisposable` objects are all acquired successfully.  If the acquisition of any one `IDisposable` fails then those successfully acquired up to that point are disposed.

### Remarks
* Uses immediate execution.

### Overloads
* `TSource[] Acquire<TSource>(this IEnumerable<TSource> source) where TSource : IDisposable`

### Examples