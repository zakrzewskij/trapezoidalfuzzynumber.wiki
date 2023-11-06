**Extends the functionality of `TrapezoidalAmbiguityMeasurer` by implementing a permutation algorithm for testing the equality of ambiguity in `two dependent fuzzy samples`.**
***


### **`dependent_measure_data_ambiguity`**

**Parameters**
  - (`Iterable[ndarray]`): Input arguments consisting of two NumPy arrays.

**Returns**
  - (`float`): Result of the algorithmic calculations, which is the value of the test probability. (P-VALUE)

>[!Note]
>  Permutation algorithm for testing equality of ambiguity in two dependent fuzzy samples that tests the hypothesis 
> `H₀ : AMB(X) = AMB(Y)` against the alternative hypothesis `H₁ : AMB(X) ≠ AMB(Y)` of equal ambiguity in two fuzzy samples.
>

>[!WARNING]
> - If the number of input arguments is not equal to two or they are not of type ndarray an assert error will be returned.

```python
from ambiguity import *
import numpy as np

table_X = np.array([
    (65, 75, 85, 85),
    (35, 37, 44, 50),
    (66, 70, 75, 80),
    (70, 74, 80, 84),
    (65, 70, 75, 80),
    (45, 50, 57, 65),
    (60, 66, 70, 75),
    (65, 65, 70, 76),
    (60, 65, 75, 80),
    (55, 60, 66, 70),
    (60, 65, 70, 74),
    (30, 44, 46, 54),
    (60, 65, 75, 75),
    (70, 75, 85, 85),
    (44, 45, 50, 56),
    (51, 56, 64, 70),
    (40, 46, 54, 60),
    (55, 60, 65, 70),
    (80, 85, 90, 94),
    (80, 84, 90, 90),
])

table_Y = np.array([
    (50, 50, 63, 75),
    (39, 47, 52, 60),
    (60, 70, 85, 90),
    (50, 56, 64, 74),
    (39, 45, 53, 57),
    (55, 60, 70, 76),
    (50, 50, 57, 67),
    (65, 67, 80, 87),
    (50, 50, 65, 75),
    (50, 55, 64, 70),
    (39, 46, 53, 56),
    (19, 29, 41, 50),
    (40, 47, 52, 56),
    (54, 55, 65, 76),
    (59, 65, 75, 85),
    (50, 52, 57, 60),
    (60, 60, 70, 80),
    (50, 54, 61, 67),
    (40, 46, 50, 50),
    (44, 50, 56, 66),
])

p_value= DependentTrapezoidalAmbiguityMeasurer.dependent_measure_data_ambiguity(*TrapezoidalAmbiguityMeasurer.measure_ambiguity([table_X, table_Y]))
print(p_value)
#0.001 <= p_value <= 0.003
#Output: outputs an unambiguous value of type float for example, the aforementioned is in the range 0.001 <= p_value <= 0.003
```