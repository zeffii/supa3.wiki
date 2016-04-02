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

1.02  
```supercollider
x = {SinOsc.ar(700) * 0.125}.play;
x.free;
```

1.03  
```supercollider
// evaluate first
(
z = {
    arg freq=440, amp=1;
    var sig;
    sig = SinOsc.ar(freq) * amp;
}.play;
)

// evaluate individually.
z.set(\freq, 330);
z.set(\amp, 0.125);
z.set(\freq, 660,, \amp. 1);
z.free;
```

1.04

```supercollider
(
x = {
	arg spread=2, begin, amp, duration;
	var sig, freqs;
        // fill an array with this function
	freqs = Array.fill(6, { arg i; i * spread + 20});
	freqs = freqs*20;
	sig = Saw.ar(freq:freqs, mul:0.1);
}.play;
)

x.set(\spread, 6.6);

x.free;
```