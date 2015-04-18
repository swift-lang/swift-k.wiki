## Cross-cutting Issues
This section is for global decisions that affect multiple functions
* camelCase is the standard for library functions.  Non-camelcase functions may be retained for compatibility
* In Swift/T, library functions that do not have a return value typically return a void output that allows explicit dependence on it running.
* In Swift/T, we annotate some functions with properties like @pure that are used by the optimizer.  Do we need to include this info in the docs? :sweat_drops: I was going for all library functions being pure.
* Implemented functions are annotated with :tangerine: for Swift/T and :koala: for Swift/K once they exactly match the functionality described here.

## Issues still needing resolution

* Random numbers/sequences:
    * changed to non-lazy sequences (Tim, would this work?)
    * non-deterministic random still possible, but not being pushed as part of the standard library
* Shift/bitwise ops: no use case in sight, so we need to decide something
* ```isInt/isFloat```: 
    * no use case
    * also, Swift being statically-typed with no casting (so no way of doing much run-time manipulation), such a function would be completely static. But then it provides no run-time benefit and it's not hard for the programmer to figure out what these would do statically.
    * I initially thought these would be a way to check if a string was a valid integer/float? - Tim
* ```join/stringJoin```: see comment for ```string join(string[] sa, string delimiter)```
* ```boolean exists(V A[K] array, K key)```: nondeterminism
* ```getEnv```: empty string vs. variable not set

## Math

<!---
:question: **Question:** Do we support constants?
* Why not? - Tim
* Just asking - Mihael
* The Swift/K constant and global support is a little different from Swift/T, but we should be able to have a set of constants as part of the library in both, I think... - Tim 

This mostly reflects pre 1.5 java.lang.Math

***
-->

### Constants

```PI ``` :tangerine: :koala:

```E ``` :tangerine: :koala:

### Trig functions

```float sin(float x)``` :tangerine: :koala:

```float cos(float x)``` :tangerine: :koala:

```float tan(float x)``` :tangerine: :koala:

```float asin(float x)``` :tangerine: :koala:

```float acos(float x)``` :tangerine: :koala:

```float atan(float x)``` :tangerine: :koala:

```float atan2(float y, float x)``` :tangerine: :koala:

### Exponentials/Powers

```float exp(float x)``` :tangerine: :koala:

```float ln(float x)``` :tangerine: :koala:

```float log(float x, float base)``` :tangerine: :koala:

Note: in Swift/T we currently have log(float x) mean natural log.

```float log10(float x)``` :tangerine: :koala:

```float pow(float base, float exponent)``` :tangerine: :koala:

```float pow(int base, int exponent)``` :question: Should we support this overload?

```float sqrt(float x)``` :tangerine: :koala:

```float cbrt(float x)``` :tangerine: :koala:
    
### Rounding

```float ceil(float x)``` :tangerine: :koala:

```float floor(float x)``` :tangerine: :koala:

```float round(float x)``` :tangerine: :koala:

### Misc

```int min(int a, int b)``` :tangerine: :koala:

```float min(float a, float b)```  :tangerine: :koala:

```int max(int a, int b)```  :tangerine: :koala:

```float max(float a, float b)```  :tangerine: :koala:

```int abs(int z)``` :tangerine: :koala:

```float abs(float x)``` :tangerine: :koala:

```boolean isNaN(float x)``` :tangerine: :koala:

:question: Do we need to document details of floating point behavior such as invalid values, etc?
:sweat_drops: Yes, but we can postpone that. An initial iteration is probably going to have reasonably uniform behavior for both T and K

### Random numbers

This probably needs some discussion.

:exclamation: As primitives we should provide something simpler that doesn't depend on lazy arrays.  I have a number of implementation concerns for Swift/T.

:sweat_drops: Unfortunately I'm not sure how to keep it deterministic so that restart logs would work - Mihael

:santa: Maybe we should avoid having this be the canonical way for now?  I'm not confident on implementing it in T because it seems to depend on running arbitrary code lazily when an array is read.  How about if we had, as a lowest common denominator, a type random_state and functions random_state seed_random(int seed), (random_state, int) next_random(random_state state), etc.  You could use this to fill an array if needed.  It woudl be deterministic.  Maybe one downside is that programmers might accidentally bifurcate the RNG.

In /K this is currently based on SHA-1 hashes of seed:sequenceNum.

```int randomInt(int seed, int sequenceNum, int min, int max)``` :koala:
Returns a deterministic uniform random sequence indexed by sequenceNum. A rejection sampling algorithm is used to ensure that the numbers are uniformly distributed. The algorithm is as follows:

1. compute a mask by calculating the smallest number of the form (2^k - 1) (i.e. all least significant bits of 1) such that mask > (max - min)
2. pick hash, a random 64 bit number from a random source (SHA-1(seed << 32 + seq))
3. If hash & mask < (max - min), return hash & mask + min.
4. hash = hash ^ SHA-1(seed << 32 + (++seq))
5. go to 3.

The XOR in step 4 is used to ensure that a rejected sample does not lead to two consecutive numbers in the sequence being the same. If step 4 instead read hash = SHA-1(seed << 32 + (++seq)), then if randomInt(seed1, seq1) results in a rejected sample, but randomInt(seed1, seq1 + 1) does not, then randomInt(seed1, seq1) == randomInt(seed1, seq1 + 1).

<!--
:exclamation: The implementation will have to be inefficient unless the values are accessed in order. Well, maybe not. A crypto-hash of some function of the seed and the index could probably work as a democratically-slow random-access array.
-->

```float randomFloat(int seed, int sequenceNum, float min, float max)``` :koala:

Same, but with floats.
<!--
:santa: I'm not sure how I feel about the overloading here.  It seems surprising to me but I'm not sure why. - Tim
-->

```float randomGaussian(int seed, int sequenceNum)``` :koala:

Normally distributed random with mu = 0 and sigma = 1. Uses a Box-Muller transform.

### Stats

<!--
:exclamation: Maybe. We should discuss.
-->

```float sum(float[] a)``` :tangerine: :koala:
:question: Guarantees about how the sum is computed, given that floating point addition is not associative/commutative?
* dont make guarantees. Only reasonable guarantee would be serial from 0; parallel addition of partitions would be useful for huge arrays.  So leave order of addition undefined. - Mike

```int sum(int[] a)``` :tangerine: :koala:
* Do we want to add - perhaps elsewhere: ```string sum(string[] a)``` ?

:sweat_drops: That would be equivalent to ```join()``` - Mihael

```float avg(float[] a)```  :tangerine: :koala:

```float avg(int[] a)```  :tangerine: :koala:

```float moment(float[] a, int n, float center)``` :koala:

Returns the n-th moment of an array about a value (center). For example, the mean would be moment(a, 1, 0), while the standard deviation is sqrt(moment(a, 2, avg(a))).

```float moment(int[] a, int n, float center)``` :koala:

:question: Do we need shift and other bitwise operators? One could potentially use division/multiplication to emulate them, but there are subtleties with rounding and signs that might make it tricky.
* I think if there is a use case common enough that people will need them, we should support them.  Emulation seems impractical. -Tim
* Right, does anybody know of a use case? -Mihael

## Conversion functions

```int toInt(float x)``` :tangerine: :koala:

```float toFloat(int z)``` :tangerine: :koala:

```int parseInt(string s, int base = 10)``` :tangerine: :koala:

* Note: base should be >= 2.

```float parseFloat(string s)``` :tangerine: :koala:

```string toString(int z)``` :tangerine: :koala:

```string toString(float x)``` :tangerine: :koala:

```string toString(boolean b)``` :tangerine: :koala:

Output is "true" or "false

:exclamation: Swift/T includes a function ```repr``` that dumps any data type to a string in some implementation-specified form.  This may be useful too.  Also ```array_repr``` which is essentially map repr.

:exclamation: isInt/isFloat/etc functions can be very useful.
:sweat_drops: Use case?

## String functions

<!--
:question: Should we have a separate concatenation function or should overloading "+" be enough?
* Just keep strcat() for compatibility? - Tim
* agreed - Mike
-->

:exclamation: Swift/T's strcat takes string|float|int args.  This is tied into support for converting floats/ints to strings when concatenating to a string for the + operator. I can disentangle these two things - Tim.
:sweat_drops: we can have that as default behavior. I believe K does an automatic conversion to string also.

```string strcat(string|float|int... s)``` :tangerine: :koala:
<!--
:exclamation: I like Python's use of negative indices to signify an index relative to the end of the string. However, that doesn't work well with exclusive end indices (like Java's). Perhaps, a compromise solution would be to only use -1 to signify length(str).
* Why not?  Python uses exclusive end indices. - Tim
* Because if s.charAt(-1) is the last character then in an end-exclusive convention, s.substring(0, 0) would represent the whole string. If -1 represents the length, then s == s.substring(0, -1), but the last character is s.charAt(-2). - Mihael
* in an end-exclusive convention, s.substring(0,0) should be an empty string though. s.substring(0, 1) is the first character only. I tested this in both Python and Java. There is an issue though, that Python's slice syntax treats a non-existent end index differently from -1.  s[0:] is all n digits of the string, s[0:0] is the empty string, s[0:-1] is first n - 1 digits of the string.  Maybe the crux of it is that we can't emulate Python's negative indices by mapping an absent end index to -1? - Tim
-->

```int length(string s)``` :tangerine: :koala:

```string[] split(string s, string delimiter)``` :tangerine: :koala:

```string[] split(string s, string delimiter, int maxSplit)``` :koala:

```string[] splitRe(string s, string regexp)``` :koala:

```string[] splitRe(string s, string regexp, int maxSplit)``` :koala:

 like split(), except the delimiter is a regular expression

```string trim(string s)```  :tangerine: :koala:

Removes spaces, tabs, newlines, and carriage returns

```string substring(string s, int start)``` :koala:

```string substring(string s, int start, int end)``` :koala:

Currently Swift/T has a function with the same signature as previous but length instead of end.  Not sure how to deal with the compatibly.

<!--
:exclamation: I frequently make the mistake of writing subString in Java. Maybe that is a choice we should consider.
* I think substring is fine, personally - Tim
-->

```string toUpper(string s)``` :tangerine: :koala:

```string toLower(string s)``` :tangerine: :koala:

```string join(string[] sa, string delimiter)``` :koala:
:exclamation: Overloading with the array join operation may be confusing.  stringJoin?

:sweat_drops: the delimiter argument is unique to ```string join()```

```string replaceAll(string s, string find, string replacement)``` :tangerine: :koala:

```string replaceAll(string s, string find, string replacement, int start, int end)``` :tangerine: :koala:

```string replaceAllRe(string s, string findRe, string replacementRe)``` :koala:

```string replaceAllRe(string s, string findRe, string replacementRe, int start, int end)``` :koala:

:exclamation: This is meant to allow the use of capture groups to, for example, do replacements of the sort "key1=v1, key2=v2,..." &rarr; "rep1=v1, rep2=v2,...".

```int indexOf(string s, string find, int start)``` :koala:

```int indexOf(string s, string find, int start, int end)``` :koala:

```int lastIndexOf(string s, string find, int start)``` :koala:

```int lastIndexOf(string s, string find, int start, int end)``` :koala:

```string format(string spec, any... args)```

```boolean matches(string s, string re)``` :koala:

```string[] findAllRe(string s, string re)``` :koala:

:question: Not sure about this one, but because we would not otherwise offer a comprehensive regexp library, this could be used to return an array with all capture groups in a regexp. I do not see how this would be possible with any of the other functions.

:question: do we need reverse?

:sweat_drops: It's not very common as far as I can tell. Is there at least one use case in the whole history of Swift? -Mihael

## Array functions

### Straightforward functions ###

```int length(T[K] a)``` :koala:

### Still open to discussion ###

```T[K] slice(T[K] a, int start, int end)```

```T[int][K] split(T[K], int n)```

Splits an array into chunks of size n. The last element of the returned array could have fewer than n elements

:question: if the array is sparse or not zero-based, are these indices the keys or the physical indices?

:sweat_drops: the [int] keys label the chunks. The [K] indices are the actual keys. In other words it splits a hashtable into multiple hastables without losing the mappings. -Mihael

```T[int] join(T[K1][K2] a)```

:exclamation: Joins a number of arrays into a single array. If an ordering exists on K1 and/or K2, it should be preserved.

<!--
```T[int] join(T[K]... arrays)```

:exclamation: The overloading is ambiguous.  In the second one T could be an array type.

:sweat_drops: True.
-->

```T[int] compact(T[K] a)```

:exclamation: Returns an int-indexed array containing all elements of T[K]. The exact mapping between between the keys in the initial array and the integer keys is not specified, but it is guaranteed that the same input will always return the same output. If a complete ordering exists on K, then the result is stable (i.e. the ordering is preserved). In particular, stability is guaranteed for K == int.

<!--
:question: Why not guarantee that the order is stable?

:sweat_drops: What would "stable" mean here? -Mihael

:santa: If (k1, v1) and (k2, v2) are key/value pairs in the input and (k1', v1), (k2', v2) are key/value pairs in the output, then k1 < k2 <=> k1' < k2' .  I.e. the order is preserved.  It might be more practical to give the implementation leeway, but I feel like some users might expect this behaviour.

:sweat_drops: Sure. I think the problem is when there is no clear ordering on the keys. At least in theory, one can have struct types as keys, but I agree that if there is an ordering on K, then it should be "preserved" -Mihael
-->

```T[K][int] zip(T[K] a, T[K] b)```

:question: This is based on pairing up keys right?  What is behaviour if matching keys not present?  Discard them or raise an error?

:sweat_drops: I would vote for error instead of subtle and hard to debug issues. I'm also not very insistent on having this function.

```boolean contains(V A[K] array, K key)``` :tangerine: 

Returns true if the array contains the key upon closing

:exclamation: Currently this doesn't return until the array is closed, even if the element is assigned.  This seems bad.

:sweat_drops: Yes, I believe that as soon as the assertion that A contains key K could be made, this should return.

```boolean exists(V A[K] array, K key)``` :tangerine: 

Returns true if the array contains the key whenever the function runs (maybe before the array is closed.

:exclamation: Non-deterministic.

:sweat_drops: I'm not sure I like that. Actually, I'm sure I don't like that.

* Maybe we should drop this one from the standard library?  There was a use case, but it's probably not relevant for K.

## I/O

```any read(file f, string format="None", any[string] options = {})``` :koala:

:exclamation: Reads data from a file. A minimum of the following formats should be supported:
 * "None" - read the entire file as a string
 * "FieldAndValue" - field = value, one per line

Other possible/desired formats:
 * "CSV" - read a CSV file (for backwards compatibility with K's readData)
 * "JSON"
 * - specify readData() compatibility more clearly.  May want to leave readData() for a while to ease transition? - Mike

:sweat_drops: We leave everything as is for a while. We will need to figure out a smooth transition scheme.

:exclamation: Should format be an enum or set of constants? - Tim

:sweat_drops: Random string. The implementation should produce an error for an unrecognized format.

```file write(any data, string format="None", any[string] options = {})``` :koala: 

The inverse of read(), with relevant constraints on what "None" and "CSV" can do.

```string getEnv(string name)``` :koala: 

:question: should we disambiguate between an undefined environment variable and an environment variable set to the empty string, e.g. with an extra output argument?  99% of the time the difference isn't important, but some applications may want to handle them differently.  May not be worth the hassle, or we could provide a separate function to check if it was defined.

:sweat_drops: Excellent point. Why don't we have ```null```?

In /K, this returns an empty string for a non-existent variable.

## Blobs
Swift/T supports a range of functions for working with binary blobs.  I've included the major functions here for reference.

:exclamation: This is a very low priority to port to Swift/K.  

:sweat_drops: I wonder if this can be merged with read/write, since it's essentially serialization to memory

```(int o) blobSize(blob b)```

Size in bytes

```(blob o)   blobNull()```

Zero-length blob

```blobFromString(string s)```

Conversion function.  Includes null terminator in blob.

```((string o) stringFromBlob(blob b)```

Conversion function.  Expects null terminator in blob.

```(blob o) blobFromFloats(float f[])```

```(blob o) blobFromInts(int i[])```

```(float f[]) floatsFromBlob(blob b)```

```(blob o) blobRead(file f)```

```(file f) blobWrite(blob b)```

```(blob o) blobZeroesFloat(int n)```

## Assertions
Assertions may not be to everyone's taste, but they can be very useful, especially in tests.

assertEqual requires equality comparison to be supported.  assertLT/assertLTE require the type to be one with a logical order.  For now, implemented a limited set of overloads for TEq in {string, int, float, bool} and TOrdered in {int, float}.

```(void o) assert(boolean condition, string msg="assertion failed")``` :tangerine: :koala: 

```(void o) assertEqual(TEq v1, TEq v2, string msg="assertion failed")``` :tangerine: :koala: 

```(void o) assertAlmostEqual(float v1, float v2, float tolerance = 0.0, string msg="assertion failed")``` :koala: 

```(void o) assertLT(TOrdered v1, TOrdered v2, string msg="assertion failed")``` :tangerine: :koala:

```(void o) assertLTE(TOrdered v1, TOrdered v2, string msg="assertion failed")``` :tangerine: :koala: