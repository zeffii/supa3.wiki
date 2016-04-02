some taken from Eli Fieldsteel's youtube series.

1.00
```supercollider
x = {SinOsc.ar}.play;
x.free;
```
1.01
```supercollider
x = {SinOsc.ar};
y = x.play;
y.free;
```
