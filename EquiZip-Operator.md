[Back to operators list](Operators)

### Summary
Returns a projection of tuples, where each tuple contains the N-th element from each of the argument sequences.

### Remarks
* Uses deferred execution and streams results.
* Input sequences must be of equal length, or `InvalidOperationException` is thrown.

### Overloads
* `IEnumerable<TResult> EquiZip<TFirst, TSecond, TResult>(this IEnumerable<TFirst> first,
             IEnumerable<TSecond> second,
             Func<TFirst, TSecond, TResult> resultSelector)`
* `IEnumerable<TResult> EquiZip<T1, T2, T3, TResult>(this IEnumerable<T1> first,
             IEnumerable<T2> second, IEnumerable<T3> third,
            Func<T1, T2, T3, TResult> resultSelector)`
* `IEnumerable<TResult> EquiZip<T1, T2, T3, T4, TResult>(this IEnumerable<T1> first,
             IEnumerable<T2> second, IEnumerable<T3> third, IEnumerable<T4> fourth, 
            Func<T1, T2, T3, T4, TResult> resultSelector)`

### Examples