[Back to operators list](Operators)

### Summary
Returns true when the number of elements in the given sequence is greater than or equal to the given integer.

### Remarks
* The number of items streamed will be less than or equal to the given integer.

### Overloads
* `bool AtLeast<TSource>(this IEnumerable<TSource> source, int count)`

### Examples
`var numbers = { 123, 456, 789 };`

`var result = numbers.AtLeast(2);`

The variable `result` will contain `true`.
