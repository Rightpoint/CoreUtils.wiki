CoreUtils contains several classes that provide static utility methods

### ViewUtils

`ViewUtils` provides you with several methods that make some `View` operations easier.  Some of these methods include:

1. `dipsToPixels(float dips, View view)`- helps calculate the number of pixels from a given number of dips
2. `setVisibleOrGone(View view, boolean visible)` - Sets the given view to visible or gone depending on the boolean value
3. `getActionBarHeight(Context context)` - uses the provided context to obtain the ActionBar height from an attribute

### StringUtils

`StringUtils` provides methods that operate on `String` objects.

1. `join(String delimiter, Iterable<String> items)` - Joins the given set of strings, placing the given delimiter between each.
2. `isNullOrEmpty(String... strs)` - Returns true if any of the given strings are null, the empty string or the string "null"

### ThreadingUtils

`ThreadingUtils` provides methods that help with thread handling

1. `getUiHandler()` - returns a `Handler` that is bound to the UI thread

2. `runOnUIThread(Runnable action)` - Runs the given `Runnable` on the UI thread

3. `runOnHandler(Runnable action, Handler handler)` - Runs the given `Runnable` on the thread the given `Handler` is bound to.

### Other Utility Classes

1. `ConcurrencyUtils` - Contains some helper methods related to concurrency.
2. `IOUtils` - Utility methods for working with input and output streams.
3. `JSONHelper` - Class with common utilities for JSON parsing
4. `MathUtils` - Class of math utility functions that are not provided in the standard `java.lang.Math` class
5. `CompatibilityUtils` - Contains methods that help compare android versions