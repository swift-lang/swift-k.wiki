## Math

:question: **Question:** Do we support constants?
* Why not? - Tim

This mostly reflects pre 1.5 java.lang.Math

***

### Trig functions

```float sin(float x)```

```float cos(float x)```

```float tan(float x)```

```float asin(float x)```

```float acos(float x)```

```float atan(float x)```

```float atan2(float y, float x)```

### Exponentials/Powers

```float exp(float x)```

```float log(float x)```

```float pow(float base, float exponent)```

```float sqrt(float x)```

```float cbrt(float x)```
    
### Rounding

```float ceil(float x)```

```float floor(float x)```

```float round(float x)```

### Misc

```int min(int a, int b)```

```float min(float a, float b)```

```int max(int a, int b)```

```float max(float a, float b)```

```int abs(int z)```

```float abs(float x)```

```boolean isNaN(float x)```

:question: Do we need to document details of floating point behavior such as invalid values, etc?

### Random numbers

This probably needs some discussion.

:exclamation: As primitives we should provide something simpler that doesn't depend on lazy arrays.  I have a number of implementation concerns for Swift/T.

```int[] random(int seed, int min, int max)```
Returns a (lazy) deterministic uniform random sequence. :exclamation: The implementation will have to be inefficient unless the values are accessed in order. Well, maybe not. A crypto-hash of some function of the seed and the index could probably work as a democratically-slow random-access array.

```float[] random(int seed, float min, float max)```

Same, but with floats.

```float[] gaussian(int seed)```

Normally distributed random with mu = 0 and sigma = 1.

### Stats

:exclamation: Maybe. We should discuss.

```float sum(float[] a)```
:question: Guarantees about how the sum is computed, given that floating point addition is not associative/commutative?
* dont make guarantees. Only reasonable guarantee would be serial from 0; parallel addition of partitions would be useful for huge arrays.  So leave order of addition undefined. - Mike

```int sum(int[] a)```
* Do we want to add - perhaps elsewhere: ```string sum(string[] a)``` ?

```float avg(float[] a)```

```float avg(int[] a)```

```float moment(float[] a, int n, float center)```

Returns the n-th moment of an array about a value (center). For example, the mean would be moment(a, 1), while the standard deviation is moment(a, 2, avg(a)).

```float moment(int[] a, int n, float center)```

:question: Do we need shift and other bitwise operators? One could potentially use division/multiplication to emulate them, but there are subtleties with rounding and signs that might make it tricky.
* I think if there is a use case common enough that people will need them, we should support them.  Emulation seems impractical. -Tim

## Conversion functions

```int toInt(float x)```

```float toFloat(int z)```

```int parseInt(string s, int base = 10)```

```float parseFloat(string s)```

```string toString(int z)```

```string toString(float x)```

```string toString(boolean b)```

## String functions

:question: Should we have a separate concatenation function or should overloading "+" be enough?
* Just keep strcat() for compatibility? - Tim
* agreed - Mike

:exclamation: I like Python's use of negative indices to signify an index relative to the end of the string. However, that doesn't work well with exclusive end indices (like Java's). Perhaps, a compromise solution would be to only use -1 to signify length(str).
* Why not?  Python uses exclusive end indices. - Tim

```int length(string s)```

```string[] split(string s, string delimiter, int max = -1)```

```string[] splitRe(string s, string regexp, int max = -1)```

 like split(), except the delimiter is a regular expression

```string trim(string s)```

```string substring(string s, int start, int end = -1)```

:exclamation: I frequently make the mistake of writing subString in Java. Maybe that is a choice we should consider.
* I think substring is fine, personally - Tim

```string toUpper(string s)```

```string toLower(string s)```

```string join(string[] sa, string delimiter)```

```string replaceAll(string s, string find, string replacement, int start = 0, int end = -1)```

```string replaceAllRe(string s, string findRe, string replacementRe, int start = 0, int end = -1)```

:exclamation: This is meant to allow the use of capture groups to, for example, do replacements of the sort "key1=v1, key2=v2,..." &rarr; "rep1=v1, rep2=v2,...".

```int indexOf(string s, string find, int start = 0, int end = -1)```

```int lastIndexOf(string s, string find, int start = -1; int end = 0)```

```string format(string spec, any... args)```

```boolean matches(string s, string re)```

```string[] findAllRe(string s, string re)```

:question: Not sure about this one, but because we would not otherwise offer a comprehensive regexp library, this could be used to return an array with all capture groups in a regexp. I do not see how this would be possible with any of the other functions.

:question: do we need reverse?

## Array functions

```T[K] slice(T[K] a, int start, int end)```

```T[int][K] split(T[K], int n)```

Splits an array into chunks of size n. The last element of the returned array could have fewer than n elements

:question: if the array is sparse or not zero-based, are these indices the keys or the physical indices?

```T[int] join(T[K1][K2] a)```

:exclamation: Joins a number of arrays into a single array. If an ordering exists on K1 and/or K2, it should be preserved.

```T[int] join(T[K]... arrays)```

:exclamation: The overloading is ambiguous.  In the second one T could be an array type.

```T[int] compact(T[K] a)```

:exclamation: Returns an int-indexed array containing all elements of T[K]. The exact mapping between between the keys in the initial array and the integer keys is not specified, but it is guaranteed that the same input will always return the same output.

:question: Why not guarantee that the order is stable?

```T[K][int] zip(T[K] a, T[K] b)```



## I/O

```any read(file f, string format="None")```

:exclamation: Reads data from a file. A minimum of the following formats should be supported:
 * "None" - read the entire file as a string
 * "FieldAndValue" - field = value, one per line

Other possible/desired formats:
 * "CSV" - read a CSV file (for backwards compatibility with K's readData)
 * "JSON"
 * - specify readData() compatibility more clearly.  May want to leave readData() for a while to ease transition? - Mike

```file write(any data, string format="None")```

The inverse of read(), with relevant constraints on what "None" and "CSV" can do.