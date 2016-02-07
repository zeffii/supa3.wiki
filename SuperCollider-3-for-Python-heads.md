I return to this topic because i'm probably not going to get a chance again.

### Functions and variables

`f` and `g` below are named functions, and functions have an implicit return. For example the `f` function will produce a value from `;a + b`, because it's the last line in the function. The same goes for `|a + b`, because it's the only (and therefor last) produced value.

```supercollider
f = { arg a, b; a + b; };
g = { |a, b| a + b; };
```