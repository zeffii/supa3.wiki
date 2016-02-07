I return to this topic because i'm probably not going to get a chance again.

### Functions and variables

`f` and `g` below are named functions, and functions have an implicit return. For example the `f` function will produce a value from `;a + b`, because it's the last line in the function. The same goes for `|a + b`, because it's the only (and therefor last) produced value.

```supercollider
f = { arg a, b; a + b; };
f = { arg a=20, b; a + b; }; // set a default
g = { |a, b| a + b; };
g = { |a, b=30| a + b; };  // set a default

// some arbitrary function.
longer_name = { 
    arg hz, amplitude;
    var m, n, p;
    m = hz / amplitude;
    n = amplitude / hz;
    p = m * n;
    m;
}
```

to get a value from these functions:

```supercollider
f.value(20, 30);
f.value(a:20, b:30);
f.value(b:30, a:20);
f.value(20, b:30);
```
If you mix keyword arguments with positional arguments, start with positionals.