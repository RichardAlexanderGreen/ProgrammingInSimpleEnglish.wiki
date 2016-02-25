Pure numbers only exist in the abstract world of mathematics.  
In the real world, there is no such thing as a pure number.  
Real-world numbers are metrics - they measure something. 

A measurement contains a quantity and a [[unit-of-measure]].
- Integers are typically used when the unit-of-measure is a count. For example, counts in an inventory.
- Decimals are typically used when the unit-of-measure is some continuous spectrum of possible values.
- The number of decimal places indicates the [[precision]] of the measurement.
- You can also indicate precision in other ways. You can even indicate the [[distribution]].

When measurements are involved in computations, a proper calculator (actor) must track the precision to avoid producing results with spurious precision. Curiously, existing programming frameworks do not track precision and results are often displayed with ludicrously inaccurate spurious precision.

The Hum programming language expects numbers (when given) to be followed by a [[unit-of-measure]].
The Hum run-time "[[Calculator]]" tracks precision and avoids presenting results with spurious precision.
