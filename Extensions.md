Extensions
==========

Listed here are both the supported extensions, as well as a wish-list of extensions to be added over time.


Completed Extensions
====================

Action Extensions
----------------------
* Action AsActionUsing&lt;T1&gt;(this Action&lt;T1&gt; action, T1 parameter1)
* Action AsActionUsing&lt;T1, T2&gt;(this Action&lt;T1, T2&gt; action, T1 parameter1, T2 parameter2)
* Action AsActionUsing&lt;T1, T2, T3&gt;(this Action&lt;T1, T2, T3&gt; action, T1 parameter1, T2 parameter2, T3 parameter3)


Array Extensions
----------------------
* void Clear&lt;T&gt;(this T[] items)
* T[] OrNullIfEmpty&lt;T&gt;(this T[] items)
* T[] OrEmptyIfNull&lt;T&gt;(this T[] items)
* string AsAString(this char[] chars)
* string AsAString(this byte[] chars)


Func Extensions
----------------------
* Action AsAction&lt;T&gt;(this Func&lt;T&gt; function)
* Action AsActionUsing&lt;TOutput, TParameter&gt;(this Func&lt;TParameter, TOutput&gt; function, TParameter parameter)
* Action AsActionUsing&lt;TOutput, TParameter1, TParameter2&gt;(this Func&lt;TParameter1, TParameter2, TOutput&gt; function, TParameter1 parameter1, TParameter2 parameter2)
* Action AsActionUsing&lt;TOutput, TParameter1, TParameter2, TParameter3&gt;(this Func&lt;T1, T2, T3, TOutput&gt; action, T1 parameter1, T2 parameter2, T3 parameter3)


Generic Extensions
-----------------
* T GetValueOrDefault&lt;T&gt;(this T item, T defaultValue) where T : class


IEnumerable Extensions
----------------------
* bool IsNotEmpty&lt;TItem&gt;(this IEnumerable&lt;TItem&gt; items)
* bool IsNullOrEmpty&lt;TItem&gt;(this IEnumerable&lt;TItem&gt; items)
* IEnumerable&lt;TItem&gt; OrEmptyIfNull&lt;TItem&gt;(this IEnumerable&lt;TItem&gt; items)
* IEnumerable&lt;TItem&gt; OrNullIfEmpty&lt;TItem&gt;(this IEnumerable&lt;TItem&gt; items)


IntExtensions
-------------
* void EnsureOrder(int first, int second)
* ExclusiveInteger Exclusive(this int value)
* InclusiveInteger Inclusive(this int value)
* bool IsBetween(this int value, ExclusiveInteger lowerLimit, ExclusiveInteger upperLimit)
* bool IsBetween(this int value, InclusiveInteger lowerLimit, ExclusiveInteger upperLimit)
* bool IsBetween(this int value, ExclusiveInteger lowerLimit, InclusiveInteger upperLimit)
* bool IsBetween(this int value, InclusiveInteger lowerLimit, InclusiveInteger upperLimit)
* bool IsBetween(this int value, int lowerLimit, int upperLimit)
* bool IsBetweenExclusive(this int value, int lowerLimit, int upperLimit)

Example : 5.IsBetween(2.Exclusive(), 5.Inclusive())


Object Extensions
-----------------
* void EnsureIsNotNull(this object instance)
* void EnsureIsNotNull(this object instance, string argumentName)
* bool IsNotNull(this object instance)
* bool IsNull(this object instance)


String Extensions
-----------------
* string FormatWith(this string format, params object[] parameters)
* bool IsNotNullOrWhitespace(this String s)
* bool IsNullOrWhitespace(this String s)
* string Left(this string value, int length)
* string Right(this string value, int length)
* string SafeLeft(this string value, int length)
* string SafeRight(this string value, int length)
* string SafeToString&lt;T&gt;(this T item)
* string SafeToString&lt;T&gt;(this T item, string nullString)
* string SafeTrim(this string value)
* string SafeTrimStart(this string value)
* string SafeTrimEnd(this string value)
* string Unquoted(this string value)
* string ValueOrEmptyIfNull(this string value)
* string ValueOrEmptyIfNullOrWhitespace(this string value)
* string ValueOrIfNull(this string value, String replacement)
* string ValueOrIfNullOrWhitespace(this string value, String replacement)
* string ValueOrNullIfWhitespace(this string value)


Type Extensions
---------------
* bool IsOfType&lt;T&gt;(this object item)


Proposed Extensions
===================

Generic Extensions
-----------------
* T When&lt;T&gt;(this T item, Func&lt;bool&gt; predicate, Func&lt;T,T&gt; function)
* TResult Map&lt;TSource, TResult&gt;(this T item, Func&lt;TSource, TResult&gt; function)
* T Tee&lt;T&gt;(this T item, Action&lt;T&gt; action) //https://en.wikipedia.org/wiki/Tee_(command) alternate name Pipe?


String Extensions
-----------------
* string[] ToLines(this string value)
* string[] ToNonBlankLines(this string value)
* string JoinWith(this IEnumerable&lt;string&gt; value, string delimiter)
* string JoinAsLines(this IEnumerable&lt;string&gt; value)
* string Unquoted(this string value)
* long NumberOfLines(this string s);
* long NumberOfNonBlankLines(this string s);
* bool IsNumeric(this string value, bool trimWhitespace = true)
* string Reverse(this string value)
* string SafeReverse(this string value)
* string SafeReplace(this string value, char oldChar, char newChar)
* string SafeReplace(this string value, string old, string new)
* string SafeToLower(this string value)
* string SafeToLower(this string value, CultureInfo culture)
* string SafeToLowerInvariant(this string value)
* string SafeToUpper(this string value)
* string SafeToUpper(this string value, CultureInfo culture)
* string SafeToUpperInvariant(this string value)
* char[] SafeToCharArray(this string value)
* bool SafeEndsWith(this string input, string value)
* bool SafeEndsWith(this string input, string value, StringComparison comparisonType)
* bool SafeEndsWith(this string input, string value, CultureInfo culture)
* bool SafeStartsWith(this string input, string value)
* bool SafeStartsWith(this string input, string value, StringComparison comparisonType)
* bool SafeStartsWith(this string input, string value, CultureInfo culture)
* string SafeSubstring(int startIndex)
* string SafeSubstring(int startIndex, int length)
* string SafePadLeft(this string input, int totalWidth)
* string SafePadLeft(this string input, int totalWidth, char paddingChar)
* string SafePadRight(this string input, int totalWidth)
* string SafePadRight(this string input, int totalWidth, char paddingChar)
* byte[] SafeToByteArray(this string input)
* char[] SafeToCharArray(this string input)
* byte[] ToByteArray(this string input)
* char[] ToCharArray(this string input)

Timespan Extensions
-------------------
* TimeSpan Weeks(this int value)
* TimeSpan Days(this int value)
* TimeSpan Hours(this int value)
* TimeSpan Minutes(this int value)
* TimeSpan Seconds(this int value)
* TimeSpan Milliseconds(this int value)

YearSpan + Extensions
---------------------
* YearSpan Years(this int value)
* DateTime Ago(this YearSpan interval)
* DateTime FromNow(this YearSpan interval)
* DateTime Before(this YearSpan interval, DateTime origin)
* DateTime Since(this YearSpan interval, DateTime origin)
* (operators + - with DateTime) 

MonthSpan + Extensions
----------------------
* MonthSpan Months(this int value)
* DateTime Ago(this MonthSpan interval)
* DateTime FromNow(this MonthSpan interval)
* DateTime Before(this MonthSpan interval, DateTime origin)
* DateTime Since(this MonthSpan interval, DateTime origin)
* (operators + - with DateTime)

DateTime Extensions
-------------------
* DateTime Ago(this TimeSpan interval)
* DateTime FromNow(this TimeSpan interval)
* DateTime Before(this TimeSpan interval, DateTime origin)
* DateTime Since(this TimeSpan interval, DateTime origin)


(Mutable)Collection Extensions
-------------------
* IEnumerable&lt;T&gt; AsEnumerable(this ICollection&lt;T&gt; collection)
* void AddRange&lt;T&gt;(this ICollection&lt;T&gt; collection, IEnumerable&lt;T&gt; itemsToAppend)
* ICollection&lt;T&gt; RemoveEach&lt;T&gt;(this ICollection&lt;T&gt; collection)
* ICollection&lt;T&gt; RemoveEach&lt;T&gt;(this ICollection&lt;T&gt; collection, Func&lt;T, bool&gt; whereExpression)
* ICollection&lt;T&gt; RemoveEach&lt;T&gt;(this ICollection&lt;T&gt; collection, Func&lt;T, int, bool&gt; whereExpression)
* ICollection&lt;T&gt; RemoveEachInReverse&lt;T&gt;(this ICollection&lt;T&gt; collection)
* ICollection&lt;T&gt; RemoveEachInReverse&lt;T&gt;(this ICollection&lt;T&gt; collection, Func&lt;T, bool&gt; whereExpression)
* ICollection&lt;T&gt; RemoveEachInReverse&lt;T&gt;(this ICollection&lt;T&gt; collection, Func&lt;T, int, bool&gt; whereExpression)
* ICollection&lt;T&gt; OrNullIfEmpty(this ICollection&lt;T&gt; collection)
* ICollection&lt;T&gt; OrEmptyIfNull(this ICollection&lt;T&gt; collection)


IList Extensions
----------------------
* IEnumerable&lt;T&gt; AsEnumerable(this IList&lt;T&gt; collection)
* IList&lt;T&gt; RemoveEach&lt;T&gt;(this IList&lt;T&gt; items)
* IList&lt;T&gt; RemoveEach&lt;T&gt;(this IList&lt;T&gt; items, Func&lt;T, bool&gt; whereExpression)
* IList&lt;T&gt; RemoveEach&lt;T&gt;(this IList&lt;T&gt; items, Func&lt;T, int, bool&gt; whereExpression)
* IList&lt;T&gt; RemoveEachInReverse&lt;T&gt;(this IList&lt;T&gt; items)
* IList&lt;T&gt; RemoveEachInReverse&lt;T&gt;(this IList&lt;T&gt; items, Func&lt;T, bool&gt; whereExpression)
* IList&lt;T&gt; RemoveEachInReverse&lt;T&gt;(this IList&lt;T&gt; items, Func&lt;T, int, bool&gt; whereExpression)
* IList&lt;T&gt; RemoveEachByIndex&lt;T&gt;(this IList&lt;T&gt; items)
* IList&lt;T&gt; RemoveEachByIndex&lt;T&gt;(this IList&lt;T&gt; items, Func&lt;T, bool&gt; whereExpression)
* IList&lt;T&gt; RemoveEachByIndex&lt;T&gt;(this IList&lt;T&gt; items, Func&lt;T, int, bool&gt; whereExpression)
* IList&lt;T&gt; RemoveEachByIndexInReverse&lt;T&gt;(this IList&lt;T&gt; items)
* IList&lt;T&gt; RemoveEachByIndexInReverse&lt;T&gt;(this IList&lt;T&gt; items, Func&lt;T, bool&gt; whereExpression)
* IList&lt;T&gt; RemoveEachByIndexInReverse&lt;T&gt;(this IList&lt;T&gt; items, Func&lt;T, int, bool&gt; whereExpression)
* IList&lt;T&gt; OrNullIfEmpty(this IList&lt;T&gt; items)
* IList&lt;T&gt; OrEmptyIfNull(this IList&lt;T&gt; items)
* ReadOnlyCollection&lt;T&gt; ToReadOnlyCollection&lt;T&gt;(this IList&lt;T&gt; items)
* ReadOnlyCollection&lt;T&gt; SafeToReadOnlyCollection&lt;T&gt;(this IList&lt;T&gt; items)


List Extensions
----------------------
* List&lt;T&gt; RemoveEach&lt;T&gt;(this List&lt;T&gt; items)
* List&lt;T&gt; RemoveEach&lt;T&gt;(this List&lt;T&gt; items, Func&lt;T, bool&gt; whereExpression)
* List&lt;T&gt; RemoveEach&lt;T&gt;(this List&lt;T&gt; items, Func&lt;T, int, bool&gt; whereExpression)
* List&lt;T&gt; RemoveEachInReverse&lt;T&gt;(this List&lt;T&gt; items)
* List&lt;T&gt; RemoveEachInReverse&lt;T&gt;(this List&lt;T&gt; items, Func&lt;T, bool&gt; whereExpression)
* List&lt;T&gt; RemoveEachInReverse&lt;T&gt;(this List&lt;T&gt; items, Func&lt;T, int, bool&gt; whereExpression)
* List&lt;T&gt; RemoveEachByIndex&lt;T&gt;(this List&lt;T&gt; items)
* List&lt;T&gt; RemoveEachByIndex&lt;T&gt;(this List&lt;T&gt; items, Func&lt;T, bool&gt; whereExpression)
* List&lt;T&gt; RemoveEachByIndex&lt;T&gt;(this List&lt;T&gt; items, Func&lt;T, int, bool&gt; whereExpression)
* List&lt;T&gt; RemoveEachByIndexInReverse&lt;T&gt;(this List&lt;T&gt; items)
* List&lt;T&gt; RemoveEachByIndexInReverse&lt;T&gt;(this List&lt;T&gt; items, Func&lt;T, bool&gt; whereExpression)
* List&lt;T&gt; RemoveEachByIndexInReverse&lt;T&gt;(this List&lt;T&gt; items, Func&lt;T, int, bool&gt; whereExpression)
* List&lt;T&gt; OrNullIfEmpty(this List&lt;T&gt; items)
* List&lt;T&gt; OrEmptyIfNull(this List&lt;T&gt; items)


IEnumerable Extensions
----------------------
* void Foreach&lt;T&gt;(this IEnumerable items, Action&lt;T&gt; action)
* IEnumerable&lt;T&gt; TakeWhile&lt;T&gt;(this IEnumerable&lt;T&gt; source, Func&lt;T, bool&gt; predicate)
* IEnumerable&lt;T&gt; TakeWhile&lt;T&gt;(this IEnumerable&lt;T&gt; source, Func&lt;T, int, bool&gt; predicate)
* IEnumerable&lt;T&gt; SkipUntil&lt;T&gt;(this IEnumerable&lt;T&gt; source, Func&lt;T, bool&gt; predicate)
* IEnumerable&lt;T&gt; SkipUntil&lt;T&gt;(this IEnumerable&lt;T&gt; source, Func&lt;T, int, bool&gt; predicate)
* IEnumerable&lt;T&gt; TakeUntil&lt;T&gt;(this IEnumerable&lt;T&gt; source, Func&lt;T, bool&gt; predicate)
* IEnumerable&lt;T&gt; TakeUntil&lt;T&gt;(this IEnumerable&lt;T&gt; source, Func&lt;T, int, bool&gt; predicate)
* IEnumerable&lt;T&gt; Pipe&lt;T&gt;(this IEnumerable items, Action<T> action)
* IEnumerable&lt;T&gt; FullOuterJoin&lt;TLeft, TRight, TKey, TResult&gt;(this IEnumerable&lt;TLeft&gt; left, IEnumerable&lt;TRight&gt;, Func&lt;TLeft, TKey&gt; leftKeySelector, Func&lt;TRight, TKey&gt; rightKeySelector, Func&lt;TLeft, TRight&gt; resultSelector)
* List&lt;T&gt; ToListOf&lt;T&gt;(this IEnumerable items)
* List&lt;T&gt; SafeToListOf&lt;T&gt;(this IEnumerable items)
* List&lt;T&gt; SafeToList&lt;T&gt;(this IEnumerable&lt;T&gt; items)
* T[] SafeToArray&lt;T&gt;(this IEnumerable&lt;T&gt; items)
* Dictionary&lt;TKey, TItem&gt; SafeToDictionary&lt;TItem, TKey&gt;(this IEnumerable&lt;T&gt; items, Func&lt;TItem, TKey&gt; keySelector)
* HashSet&lt;T&gt; SafeToHashSet&lt;T&gt;(this IEnumerable&lt;T&gt; items)
* HashSet&lt;T&gt; SafeToHashSet&lt;T&gt;(this IEnumerable&lt;T&gt; items, IEqualityComparer&lt;T&gt; equalityComparer)
* IEnumerable&lt;T&gt; Slice&lt;T&gt;(this IEnumerable&lt;T&gt; items, int start, int end)(like python's list[x:y] slice functionality)
* ReadOnlyCollection&lt;T&gt; ToReadOnlyCollection&lt;T&gt;(this IEnumerable&lt;T&gt; items)
* ReadOnlyCollection&lt;T&gt; SafeToReadOnlyCollection&lt;T&gt;(this IEnumerable&lt;T&gt; items)
* ObservableCollection&lt;T&gt; ToObservableCollection&lt;T&gt;(this IEnumerable&lt;T&gt; items) (is ObservableCollection in the PCL scope?)
* ObservableCollection&lt;T&gt; SafeToObservableCollection&lt;T&gt;(this IEnumerable&lt;T&gt; items) (is ObservableCollection in the PCL scope?)

Dictionary Extensions
---------------------
* Dictionary&lt;TKey, TValue&gt; OrNullIfEmpty(this Dictionary&lt;TKey, TValue&gt; dictionary)
* Dictionary&lt;TKey, TValue&gt; OrEmptyIfNull(this Dictionary&lt;TKey, TValue&gt; dictionary)
* T GetValueOrDefault&lt;TKey, TValue&gt;(this Dictionary&lt;TKey, TValue&gt; dictionary, TKey key) where TValue : struct
* T GetValueOrDefault&lt;TKey, TValue&gt;(this Dictionary&lt;TKey, TValue&gt; dictionary, TKey key, TValue defaultValue)


Type Extensions
---------------
* bool DerivesFrom&lt;Type&gt;(this object item) where T : class
* bool IsNullable(this Type itemType)

Assembly Extensions
-------------------
* IEnumerable&lt;Type&gt; SafeGetTypes(this Assembly assembly)
* T GetAttribute&lt;Type&gt;(this Assembly assembly) where T: Attribute
* T SafeGetAttribute&lt;Type&gt;(this Assembly assembly) where T: Attribute


EnumExtensions
--------------
* void EnsureIsEnum&lt;T&gt;() where T : struct, IComparable, IConvertible, IFormattable
* bool IsEnum&lt;T&gt;() where T : struct, IComparable, IConvertible, IFormattable
* void EnsureIsEnum(this object enumerationValue)
* bool IsEnum(this object enumerationValue)
* string GetEnumDescription&lt;T&gt;(T value) where T : struct, IComparable, IConvertible, IFormattable


LongExtensions
-------------
* bool IsBetween(this long value, long lowerLimit, long upperLimit)
* bool IsBetweenExclusive(this long value, long lowerLimit, long upperLimit)
* bool IsBetween(this long value, ExclusiveLongInteger lowerLimit, ExclusiveLongInteger upperLimit)
* bool IsBetween(this long value, InclusiveLongInteger lowerLimit, ExclusiveLongInteger upperLimit)
* bool IsBetween(this long value, ExclusiveLongInteger lowerLimit, InclusiveLongInteger upperLimit)
* bool IsBetween(this long value, InclusiveLongInteger lowerLimit, InclusiveLongInteger upperLimit)
* InclusiveLongInteger Inclusive(this long value)
* ExclusiveLongInteger Exclusive(this long value)

Example: 5.IsBetween(2.Exclusive(), 5.Inclusive())


DecimalExtensions
-------------
* bool IsBetween(this decimal value, decimal lowerLimit, decimal upperLimit)
* bool IsBetweenExclusive(this decimal value, decimal lowerLimit, decimal upperLimit)
* bool IsBetween(this decimal value, ExclusiveDecimal lowerLimit, ExclusiveDecimal upperLimit)
* bool IsBetween(this decimal value, InclusiveDecimal lowerLimit, ExclusiveDecimal upperLimit)
* bool IsBetween(this decimal value, ExclusiveDecimal lowerLimit, InclusiveDecimal upperLimit)
* bool IsBetween(this decimal value, InclusiveDecimal lowerLimit, InclusiveDecimal upperLimit)
* InclusiveDecimal Inclusive(this decimal value)
* ExclusiveDecimal Exclusive(this decimal value)

Example: (5m).IsBetween((2m).Exclusive(), (5m).Inclusive())


Func Extensions
----------------------
* Action AsActionUsing&lt;T1, T2, T3, T4, TResult&gt;(this Func&lt;T1, T2, T3, T4, TResult&gt; action, T1 parameter1, T2 parameter2, T3 parameter3, T4 parameter4)
* Action AsActionUsing&lt;T1, T2, T3, T4, T5, TResult&gt;(this Func&lt;T1, T2, T3, T4, T5, TResult&gt; action, T1 parameter1, T2 parameter2, T3 parameter3, T4 parameter4, T5 parameter5)
* Action AsActionUsing&lt;T1, T2, T3, T4, T5, T6, TResult&gt;(this Func&lt;T1, T2, T3, T4, T5, T6, TResult&gt; action, T1 parameter1, T2 parameter2, T3 parameter3, T4 parameter4, T5 parameter5, T6 parameter6)
* Action AsActionUsing&lt;T1, T2, T3, T4, T5, T6, T7, TResult&gt;(this Func&lt;T1, T2, T3, T4, T5, T6, T7, TResult&gt; action, T1 parameter1, T2 parameter2, T3 parameter3, T4 parameter4, T5 parameter5, T6 parameter6, T7 parameter7)
* Action AsActionUsing&lt;T1, T2, T3, T4, T5, T6, T7, T8, TResult&gt;(this Func&lt;T1, T2, T3, T4, T5, T6, T7, T8, TResult&gt; action, T1 parameter1, T2 parameter2, T3 parameter3, T4 parameter4, T5 parameter5, T6 parameter6, T7 parameter7, T8 parameter8)


Action Extensions
----------------------
* Action AsActionUsing&lt;T1, T2, T3, T4&gt;(this Action&lt;T1, T2, T3, T4&gt; action, T1 parameter1, T2 parameter2, T3 parameter3, T4 parameter4)
* Action AsActionUsing&lt;T1, T2, T3, T4, T5&gt;(this Action&lt;T1, T2, T3, T4, T5&gt; action, T1 parameter1, T2 parameter2, T3 parameter3, T4 parameter4, T5 parameter5)
* Action AsActionUsing&lt;T1, T2, T3, T4, T5, T6&gt;(this Action&lt;T1, T2, T3, T4, T5, T6&gt; action, T1 parameter1, T2 parameter2, T3 parameter3, T4 parameter4, T5 parameter5, T6 parameter6)
* Action AsActionUsing&lt;T1, T2, T3, T4, T5, T6, T7&gt;(this Action&lt;T1, T2, T3, T4, T5, T6, T7&gt; action, T1 parameter1, T2 parameter2, T3 parameter3, T4 parameter4, T5 parameter5, T6 parameter6, T7 parameter7)
* Action AsActionUsing&lt;T1, T2, T3, T4, T5, T6, T7, T8&gt;(this Action&lt;T1, T2, T3, T4, T5, T6, T7, T8&gt; action, T1 parameter1, T2 parameter2, T3 parameter3, T4 parameter4, T5 parameter5, T6 parameter6, T7 parameter7, T8 parameter8)


ExpressionExtensions
--------------------
* string GetMemberName&lt;TExpressionBody&gt;(this Expression&lt;TExpressionBody&gt; expression)


Example: ExpressionExtensions.GetMemberName(() =&gt; MyProperty)


Other
-----
* ~~Build implementation of ContractAnnotation~~
* Build *.ExternalAnnotations.xml for ReSharper support
* Build Roslyn checker for extensions - with auto reformatting