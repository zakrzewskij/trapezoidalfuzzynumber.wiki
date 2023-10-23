**Abstract base class for ambiguity measures of fuzzy numbers. Concrete classes should implement the `measure_ambiguity` method to calculate the ambiguity value for a list of fuzzy numbers.**

***

### **`measure_ambiguity`**
- **Parameters**
  - `self` (`list` of `np.ndarray`): List of source NumPy arrays.
- **Returns**
  - `NotImplemented` : Return the ambiguity value of the fuzzy number.

```python
import numpy as np

# Example implementation of AmbiguityMeasureBase
class MyAmbiguityMeasure(AmbiguityMeasureBase):
    def measure_ambiguity(self, values: list[np.ndarray]) -> float:
        # Your implementation here
        pass

# Create an instance of the concrete class
my_measure = MyAmbiguityMeasure()

# Calculate ambiguity for a list of fuzzy numbers
ambiguity_value = my_measure.measure_ambiguity([np.array([0.1, 0.5, 0.8, 1.0]), np.array([0.3, 0.6, 0.9, 1.0])])
print(f"Ambiguity Value: {ambiguity_value}")
```