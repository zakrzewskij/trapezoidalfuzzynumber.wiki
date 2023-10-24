Four values representing the trapezoidal fuzzy number:
- `lower_left_bound`  (`float`) , 
- `upper_left_bound`  (`float`) , 
- `upper_right_bound` (`float`) , 
- `lower_right_bound` (`float`) ,

> [!Note]
> In the documentation to standardise conventions, all descriptions will be presented as `𝑇𝑟𝑎(a₁, a₂, a₃, a₄)`.

![](https://github.com/zakrzewskij/TrapezoidalFuzzyNumber/blob/master/wiki_images/trapezoidal_fuzzy_number.png)

***

### **`support`**

- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
  - (`tuple of float`): The support of the trapezoidal fuzzy number represented by the lower bounds (`a₁, a₄`).


> [!Note]
>  The support of a trapezoidal fuzzy number is defined as the set of elements for which the membership value is greater than zero, denoted as: 
```math
\Huge \mu_{a}(x) > 0
```

![](https://github.com/zakrzewskij/TrapezoidalFuzzyNumber/blob/master/wiki_images/support.png)

```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn.support)
# Output (1, 4)
```

### `core`

- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
   - (`tuple of float`): The core of the trapezoidal fuzzy number represented by the upper bounds (`a₂, a₃`).

> [!Note]
>  The core of a trapezoidal fuzzy number is called the set of elements for which the membership value is equal one, donoted as:
```math
\Huge \mu_{a}(x) = 1
```


![](https://github.com/zakrzewskij/TrapezoidalFuzzyNumber/blob/master/wiki_images/core.png)
```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn.core)
# Output:  (2, 3)
```

### **`alpha_interval`**

- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
  - (`tuple` of `float`): The alpha-cut interval of the trapezoidal fuzzy number.


> [!Note]
>  The alpha interval of the trapezoidal fuzzy number `𝐴 = 𝑇𝑟𝑎(a₁, a₂, a₃, a₄)` is defined as a tuple, whose values are calculated according to the formula:
```math
\begin{align*}
\large

(\frac{a_1 + 2a_2 }{6} , \frac{2a_3 + a_4 }{6})
\end{align*}
```


```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn.alpha_interval)
# Output:  (0.8333333333333334, 1.6666666666666667)
```

### **`ambiguity`**

 - **Parameters**
   - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
 - **Returns**
   - (`float`): The ambiguity of the trapezoidal fuzzy number.

In a general context, the `ambiguity` described is defined as a function, `𝑈𝑛𝑐: 𝐹(ℝ) → ℝ{0}`, where `𝑈𝑛𝑐(𝐴) = 0` means there is no ambiguity of the considered type in the fuzzy `set 𝐴`.

Trapezoidal fuzzy number `𝐴 = 𝑇𝑟𝑎(a₁, a₂, a₃, a₄)` can be represented as `𝐴〈𝑐; 𝑠; 𝑙; 𝑟〉,` where:
```math
\begin{align*}
\large

s &= \frac{a_3 - a_2}{2}, \\ c &= \frac{a_3 + a_2}{2}, \\ l &= a_2 - a_1, \\ r &= a_4 - a_3.
\end{align*}
```

> [!Note]
> Ambiguity, concerning trapezoidal fuzzy number, is defined as follows:
```math
\begin{align*}
\large

\text{Amb(𝐴)} &= s + \frac{r + l}{6} \\
\end{align*}
```



```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn.ambiguity)
# Output:  0.8333333333333335
```

### **`expected_interval`**

- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
   - (`tuple of float`): The expected interval of the trapezoidal fuzzy number. 


> [!Note]
> Expected interval, concerning the trapezoidal fuzzy number, is defined as the arithmetic mean of the values of the same side of the trapezoidal fuzzy number, according to the formula:
```math
\begin{align*}
\large

(\frac{a_1 + a_2}{2}, \frac{a_3 + a_4}{2})
\end{align*}
```


```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn.expected_interval)
# Output:  (1.5, 3.5)
```

### **`value`**

- **Parameters**
   - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
   - (`float`): The value of the trapezoidal fuzzy number.


> [!Note]
> The value of the trapezoidal fuzzy number is calculated by summing the values of the tuple of the resulting `alpha_interval` method, according to the formula:
```math
\begin{align*}
\large

\frac{a_1 + 2a_2 + 2a_3 + a_4}{6}
\end{align*}
```

```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn.value)
# Output:  2.5
```

### **`expected_value`**
- **Parameters**
   - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
   - (`float`): The expected value of the trapezoidal fuzzy number.


> [!Note]
> The expectation value of the trapezoidal fuzzy number is the arithmetic mean values of the tuple of the resulting `expected_interval` method, according to the formula:
```math
\begin{align*}
\large

\frac{a_1 + a_2 + a_3 + a_4}{4} 
\end{align*}
```

```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn.expected_value)
# Output:  2.5
```

### **`width`**
- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
  - (`float`): The width of the trapezoidal fuzzy number.


> [!Note]
> The width of the trapezoidal fuzzy number is defined as the largest value of the membership function `h(𝐴) = sup µₐ(x)`, which is the difference between the values of the tuple of the resulting `expected_interval` method , according to the formula:
```math
\begin{align*}
\large

\frac{- a_1 - a_2 + a_3 + a_4}{2} 
\end{align*}
```

```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn.width)
# Output:  2.0
```
### **`is_positive`**
- **Parameters**
   - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
  - (`bool`):  True if the trapezoidal fuzzy number is positive, False otherwise.

> [!Note]
>The trapezoidal fuzzy number is positive if and only if the `a₁` is greater than or equal to 0. 

```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(-2, -1, 0, 1)
print(tn1.is_positive)
# Output: False

tn2 = TrapezoidalFuzzyNumber(0, 0, 1, 2)
print(tn2.is_positive)
# Output: True

tn3 = TrapezoidalFuzzyNumber(0, 2, 5, 6)
print(tn3.is_positive)
# Output: True
```

### **`is_negative`**
- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
  - (`bool`):  True if the trapezoidal fuzzy number is negative, False otherwise.

> [!Note]
>The trapezoidal fuzzy number is negative if and only if the `a₁` atrubute of the trapezoidal fuzzy number is less than 0. 

```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(-3,-2,-1,0)
print(tn1.is_negative)
#Output: True

tn2 = TrapezoidalFuzzyNumber(0,1,2,3)
print(tn2.is_negative)
#Output: False
```

### **`is_arbitrary`**
- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
  - (`bool`):  True if the `a₁` attribute of the trapezoidal fuzzy number is less than 0 and the `a₄` attribute of the trapezoidal fuzzy number is greater than 0, otherwise False.

> [!Note]
>The trapezoidal fuzzy number is arbitrary if and only if the `a₁`and  `a₄` of the trapezoidal fuzzy number satisfies the condition `a₁ < 0 <  a₄`.

```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(-2, 1, 2, 3)
print(tn1.is_arbitrary)
#Output: True

tn2 = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn2.is_arbitrary)
#Output: False

tn3= TrapezoidalFuzzyNumber(0, 0, 3, 4)
print(tn3.is_arbitrary)
#Output: False
```

### **`is_near_zero`**
- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
  - (`bool`): True if the trapezoidal fuzzy number is a near-zero TrFN, False otherwise.

> [!Note]
> A trapezoidal fuzzy number is arbitrary whether the attributes `a₁, a₂, a₃, a₄` of a trapezoidal fuzzy number satisfy the condition `a₁ < a₂ ≤ a₃ < 0 < a₄` or `a₁ < a₂ < 0 < a₃ < a₄` or `a₁ < 0 ≤ a₂ < a₃ < a₄`, which are conditions for a near-zero trapezoidal fuzzy number.

```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(-1, 0, 0.5, 1)
print(tn1.is_near_zero)
#Output: True

tn2 = TrapezoidalFuzzyNumber(-2, 2, 3, 4)
print(tn2.is_near_zero)
#Output: True

tn3 = TrapezoidalFuzzyNumber(0, 0.5, 1, 2)
print(tn3.is_near_zero)
#Output: False

tn4 = TrapezoidalFuzzyNumber(-5, -2, -1, 0)
print(tn4.is_near_zero)
#Output: False
```
***

### **`Constructor`**
- **Parameters**
  - (`float`): The four values representing the trapezoidal fuzzy number (`a₁, a₂, a₃, a₄`).

> [!Note]
> The TrapezoidalFuzzyNumber  represents the trapezoidal fuzzy number defined by four values: `a₁, a₂, a₃, and a₄` and must satisfy the condition: `a₁ ≤ a₂ ≤ a₃ ≤ a₄.`, where `a₁ and a₄` are the lower bounds, `a₂ and a₃` are the upper bounds

> [!Warning]
> If any of the following cases occur, assert an error:
>   - The attributes `a₁, a₂, a₃, a₄` of the trapezoidal fuzzy number are not floating-point values.
>   - The trapezoidal fuzzy number does not have exactly four boundaries, or the boundaries are invalid, specifically, if they do not follow the order: `a₁ ≤ a₂ ≤ a₃ ≤ a₄`.

```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
tn = TrapezoidalFuzzyNumber(-1, 0, 2, 3)
```

### **`Addtition `**
In general, the addition operation has been implemented by using the `+` operator. The user to perform such an addition operation should only be familiar with the possibilities of using the various methods of the package, the full descriptions of which are presented below. However, in general, it is sufficient to use only the correct use of the `+` operator.

#### `__add__'`
- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The first trapezoidal fuzzy number.
  - `other` (`TrapezoidalFuzzyNumber`): The other trapezoidal fuzzy number to add.
- **Returns**
  - (`TrapezoidalFuzzyNumber`): The result of adding two trapezoidal fuzzy number.

> [!Note]
> The addition of two trapezoidal fuzzy numbers  `𝐴 = 𝑇𝑟𝑎(a₁, a₂, a₃, a₄)` and `𝐵 = 𝑇𝑟𝑎(b₁, b₂, b₃, b₄)` is performed by adding the corresponding values `𝑇𝑟𝑎(a₁ + b₁, a₂ + b₂, a₃ + b₃, a₄ + b₄)` of both trapezoidal fuzzy numbers.

```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(1, 2, 3, 4)
tn2 = TrapezoidalFuzzyNumber(2, 3, 4, 5)
tn3 = tn1 + tn2
print(tn3)
"""
Output:
TrapezoidalFuzzyNumber(a=3, b=5, c=7, d=9)
Support: (3, 9)
Core: (5, 7)
Ambiguity of the trapezoidal fuzzy number: 1.6667)
"""
```

### **`Subtraction `**
In general, the subtraction operation has been implemented by using the `-` operator. The user to perform such a subtraction operation should only be familiar with the possibilities of using the various methods of the package, the full descriptions of which are presented below. However, in general, it is sufficient only to use the `-` operator correctly.

#### `__sub__`
- **Parameters**
   - `self` (`TrapezoidalFuzzyNumber`): The first trapezoidal fuzzy number.
   - `other` (`TrapezoidalFuzzyNumber`): The other trapezoidal fuzzy number  to subtract.
- **Returns**
   - (`TrapezoidalFuzzyNumber`): The result of subtracting two trapezoidal fuzzy number.

> [!Note]
> The subtraction of two trapezoidal fuzzy numbers `𝐴 = 𝑇𝑟𝑎(a₁, a₂, a₃, a₄)` and `𝐵 = 𝑇𝑟𝑎(b₁, b₂, b₃, b₄)` is performed by subtracting the corresponding values `𝑇𝑟𝑎(a₁ - b₄, a₂ - b₃, a₃ - b₂, a₄ - b₁)` of both trapezoidal fuzzy numbers.

```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(3, 4, 5, 6)
tn2 = TrapezoidalFuzzyNumber(1, 2, 3, 4)
tn3 = TrapezoidalFuzzyNumber(-11, -4,-2, 0)
tn = tn1 - tn2
print(tn)
"""
Output:
TrapezoidalFuzzyNumber(a=-1, b=1, c=3, d=5)
Support: (-1, 5)
Core: (1, 3)
Ambiguity of the trapezoidal fuzzy number: 1.6667)
"""
tn = tn1 - tn2
print(tn)
"""
Output:
TrapezoidalFuzzyNumber(a=-5, b=-3, c=-1, d=1)
Support: (-5, 1)
Core: (-3, -1)
Ambiguity of the trapezoidal fuzzy number: 1.6667)
"""
tn = tn2 - tn3
print(tn)
"""
Output:
TrapezoidalFuzzyNumber(a=1, b=4, c=7, d=15)
Support: (1, 15)
Core: (4, 7)
Ambiguity of the trapezoidal fuzzy number: 3.3333)
"""
```
### **`Multiplication`**
In general, the multiplication operation is implemented by using the `*` operator. The user, in order to perform such a multiplication operation, should only be familiar with the possibilities of using the individual methods of the package, the full descriptions of which are presented below. However, in general, it is sufficient only to use the operator `*` correctly, where individual examples of this use are presented below:
```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(1, 2, 3, 4)
tn2 = TrapezoidalFuzzyNumber(-1, 0, 2, 3)
tn3 = TrapezoidalFuzzyNumber(-4, -3, -2, 0)
tn4 = TrapezoidalFuzzyNumber(-1, 0, 0, 4)

tn = tn1 * tn2
print(tn)
"""
Output tn1 * tn2:
TrapezoidalFuzzyNumber(a=-4, b=0, c=6, d=12)
Support: (-4, 12)
Core: (0, 6)
Ambiguity of the trapezoidal fuzzy number: 4.6667)
"""
tn = tn1 * tn3
print(tn)
"""
Output:
TrapezoidalFuzzyNumber(a=-16, b=-9, c=-4, d=0)
Support: (-16, 0)
Core: (-9, -4)
Ambiguity of the trapezoidal fuzzy number: 4.3333)
"""
tn = tn1 * tn4
print(tn)
"""
Output:
TrapezoidalFuzzyNumber(a=-4, b=0, c=0, d=16)
Support: (-4, 16)
Core: (0, 0)
Ambiguity of the trapezoidal fuzzy number: 3.3333)
"""
tn = tn2 * tn3
print(tn)
"""
Output:
TrapezoidalFuzzyNumber(a=-12, b=-6, c=0, d=4)
Support: (-12, 4)
Core: (-6, 0)
Ambiguity of the trapezoidal fuzzy number: 4.6667)
"""
tn = tn2 * -5.5
print(tn)
"""
Output:
TrapezoidalFuzzyNumber(a=-16.5, b=-11, c=-0, d=5.5)
Support: (-16.5, 5.5)
Core: (-11, -0)
Ambiguity of the trapezoidal fuzzy number: 7.3333)
"""
```


#### `__mul__`
- **Parameters**
   - `self` (`TrapezoidalFuzzyNumber`): The first trapezoidal fuzzy number.
   - `other` (`float`):  Number by which the trapezoidal fuzzy number is multiplied.
- **Returns**
  - (`TrapezoidalFuzzyNumber`):  The result of right-side multiplication of trapezoidal fuzzy number by number.

```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(-3, -1, 0, 4)
tn2 = 2.0
result = tn1 * tn2 
print(result)
"""
TrapezoidalFuzzyNumber(a=-6, b=-2, c=0, d=8)
Support: (-6, 8)
Core: (-2, 0)
Ambiguity of the trapezoidal fuzzy number: 3.0000)
"""
```

#### `__rmul__`
- **Parameters**
   - `self` (`TrapezoidalFuzzyNumber`): The first trapezoidal fuzzy number.
   - `other` (`TrapezoidalFuzzyNumber`): The other trapezoidal fuzzy number for multiplication.
- **Returns**
  - (`TrapezoidalFuzzyNumber`):  The result of right-side multiplication of trapezoidal fuzzy numbers.

> [!Note]
> Right-side multiplication (reflected multiplication) is a special type of multiplication in which the current trapezoidal fuzzy number is on the right-hand side of the multiplication operator `(*)`.
>The right-side multiplication can result in one of the following cases:
>   - `Arbitrary multiplication`: If both trapezoidal fuzzy numbers have arbitrary boundaries, the result is obtained by performing the arbitrary multiplication of the two trapezoidal fuzzy numbers.
>   - `Restricted multiplication`: If both trapezoidal fuzzy numbers have the same sign (both positive or both negative), the result is obtained by performing restricted multiplication, element-wise multiplication of the boundaries.
>   - `Semi-restricted multiplication`: If one trapezoidal fuzzy number has arbitrary boundaries, and the other has semi-restricted boundaries (`a₁ < a₂ ≤ 0 ≤ a₃ < a₄`), the result is obtained by performing semi-restricted multiplication.
>   - `Semi-restricted multiplication with near-zero`: If one trapezoidal fuzzy number has near-zero boundaries and the other has arbitrary boundaries, the result is obtained by performing semi-restricted multiplication with near-zero.


```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(1, 2, 3, 4)
tn2 = TrapezoidalFuzzyNumber(2, 3, 4, 5)
result = tn1 * tn2
print(result)
"""
Output:
TrapezoidalFuzzyNumber(a=2, b=6, c=12, d=20)
Support: (2, 20)
Core: (6, 12)
Ambiguity of the trapezoidal fuzzy number: 5.0000)
"""
```


#### `arbitrary_multiplication`
- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The first trapezoidal fuzzy number.
  - `other` (`TrapezoidalFuzzyNumber`): The other trapezoidal fuzzy number for multiplication.
- **Returns**
  - (`TrapezoidalFuzzyNumber`):  The result of the arbitrary multiplication.

> [!Note]
> The arbitrary multiplication of two trapezoidal fuzzy numbers `𝐴 = 𝑇𝑟𝑎(a₁, a₂, a₃, a₄)`, `𝐵 = 𝑇𝑟𝑎(b₁, b₂, b₃, b₄)`
is defined as follows:

```math
\large
\begin{align*}
E &= \min(a_1 \cdot b_1, a_1 \cdot b_4, a_4 \cdot b_1, a_4 \cdot b_4) \\
F &= \min(a_2 \cdot b_2, a_2 \cdot b_3, a_3 \cdot b_2, a_3 \cdot b_3) \\
G &= \max(a_2 \cdot b_2, a_2 \cdot b_3, a_3 \cdot b_2, a_3 \cdot b_3) \\
H &= \max(a_1 \cdot b_1, a_1 \cdot b_4, a_4 \cdot b_1, a_4 \cdot b_4)
\end{align*}
```
```math
\begin{align*}
\large

\text{The result trapezoidal fuzzy number}(E, F, G, H).
\end{align*}
```

```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(1, 2, 3, 4)
tn2 = TrapezoidalFuzzyNumber(2, 3, 4, 5)
result = tn1.arbitrary_multiplication(tn2)
print(result)  
# Output:  TrapezoidalFuzzyNumber(a=2, b=6, c=12, d=20, support=(2, 20), core=(6, 12), ambiguity=5.0000, width=12.0000)
```

#### `restricted_multiplication`
- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The first trapezoidal fuzzy number.
  - `other` (`TrapezoidalFuzzyNumber`): The other trapezoidal fuzzy number  for multiplication.
- **Returns**
  - (`TrapezoidalFuzzyNumber`):  The result of the restricted multiplication.

> [!Note]
> Restricted multiplication is performed based on the signs of the  trapezoidal fuzzy numbers `𝐴 = 𝑇𝑟𝑎(a₁, a₂, a₃, a₄)`, `𝐵 = 𝑇𝑟𝑎(b₁, b₂, b₃, b₄)`.
>   - If both trapezoidal fuzzy numbers are `positive`, the result is the element-wise multiplication of their boundaries.
>   - If both trapezoidal fuzzy numbers are `negative`, the result is the element-wise multiplication of their boundaries, but in reverse order.
>   - If one trapezoidal trapezoidal fuzzy number is `positive` and the other is `negative`, the result is the element-wise multiplication of the first trapezoidal fuzzy number's boundaries with the reverse order of the second trapezoidal fuzzy number's boundaries.

```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(1, 2, 3, 4)
tn2 = TrapezoidalFuzzyNumber(2, 3, 4, 5)
result = tn1.restricted_multiplication(tn2)
print(result)
# Output:  TrapezoidalFuzzyNumber(a=2, b=6, c=12, d=20, support=(2, 20), core=(6, 12), ambiguity=5.0000, width=12.0000)
```

#### `semi_restricted_multiplication`
- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The first trapezoidal fuzzy number.
  - `other` (`TrapezoidalFuzzyNumber`): The other trapezoidal fuzzy number  for multiplication.
- **Returns**
  - (`TrapezoidalFuzzyNumber`):  The result of the semi-restricted multiplication.

> [!Note]
> Semi-restricted multiplication is a special type of multiplication that involves one arbitrary trapezoidal fuzzy number and one semi-restricted trapezoidal fuzzy number `𝐵 = 𝑇𝑟𝑎(b₁, b₂, b₃, b₄)`.
> 
> An arbitrary trapezoidal fuzzy number can have any position of boundaries without any specific order. A semi-restricted trapezoidal fuzzy number should have the property: `b₁ < b₂ ≤ 0 ≤ b₃ < b₄`.
> 


```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(1, 2, 3, 4)
tn2 = TrapezoidalFuzzyNumber(-1, 0, 1, 2)
result = tn1.semi_restricted_multiplication(tn2)
print(result)
# Output:  TrapezoidalFuzzyNumber(a=-4, b=0, c=3, d=8, support=(-4, 8), core=(0, 3), ambiguity=3.0000, width=7.5000)
```

#### `semi_restricted_with_near_zero_multiplication`
- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The first trapezoidal fuzzy number.
  - `other` (`TrapezoidalFuzzyNumber`):  The other trapezoidal fuzzy number  for multiplication.
- **Returns**
  - (`TrapezoidalFuzzyNumber`):  The result of the semi-restricted multiplication with near-zero.

> [!Note]
> Semi-restricted multiplication with near-zero is a special type of multiplication where one of the trapezoidal fuzzy number `𝐴 = 𝑇𝑟𝑎(a₁, a₂, a₃, a₄)` has near-zero boundaries (`a₁ or a₄` is close to zero) and the other trapezoidal fuzzy number `𝐵 = 𝑇𝑟𝑎(b₁, b₂, b₃, b₄)` is `arbitrary`.


```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(0, 0.5, 1, 2)
tn2 = TrapezoidalFuzzyNumber(-1, -0.5, 0, 1)
result = tn1.semi_restricted_with_near_zero_multiplication(tn2)
print(result)
# Output:  TrapezoidalFuzzyNumber(a=-2, b=-0.5, c=0, d=2, support=(-2, 2), core=(-0.5, 0), ambiguity=0.8333, width=2.2500)
```

### **`Division`**
In general, the division operation is implemented by using the `/` operator. The user to perform such a division operation should only be familiar with the possibilities of using the various methods of the package, the full descriptions of which are presented below. However, in general, it is sufficient only to use the operator `/` correctly, where individual examples of this use are presented below:

#### `__truediv__`
- **Parameters**
  - `self` (` TrapezoidalFuzzyNumber`):  The first trapezoidal fuzzy number.
  - `other` (`TrapezoidalFuzzyNumber`): The other trapezoidal fuzzy number for divide.
- **Returns**
  - (`TrapezoidalFuzzyNumber`):  The result of dividing the by the trapezoidal fuzzy number.

> [!Note]
> The `__truediv__` method is internally linked to the `__rtruediv__` method to support division of a scalar float by the trapezoidal fuzzy number.



```python
from fuzzy_numbers import *
import numpy as np

tn1 = TrapezoidalFuzzyNumber(1, 2, 3, 4)
tn2 = TrapezoidalFuzzyNumber(2, 3, 4, 5)
tn3 = tn1 / tn2
print(tn3)
"""
Output:
TrapezoidalFuzzyNumber(a=0.2, b=0.5, c=1, d=2)
Support: (0.2, 2)
Core: (0.5, 1)
Ambiguity of the trapezoidal fuzzy number: 0.4667)
"""
```

#### `__rtruediv__`

- **Parameters**
   - `self` (` TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
   - `number` (`int` or `float`): The number to be divided by the trapezoidal fuzzy number.

- **Returns**
  - `result` (`TrapezoidalFuzzyNumber`):  The result of the division the number by trapezoidal fuzzy number.

> [!Important]
> Division of a scalar by the trapezoidal fuzzy number is not commutative, so the order matters. It calculates the result as `number / self` (scalar divided by trapezoidal fuzzy number).


```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
scalar_value = 2.0
result = scalar_value / tn
print(result)
"""
Output:
TrapezoidalFuzzyNumber(a=0.5, b=0.666667, c=1, d=2)
Support: (0.5, 2)
Core: (0.666667, 1)
Ambiguity of the trapezoidal fuzzy number: 0.3611)
"""
```
### **`Negation`**

In general, the negation operation is implemented by using the `-` operator. The user in order to perform such a negation operation should only be familiar with the possibilities of using the individual methods of the package, the full descriptions of which are presented below. However, in general, it is sufficient only to use the `-` operator correctly.

#### `__neg__`
- **Parameters**
  - `self` (`TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
  - (`TrapezoidalFuzzyNumber`):  Symmetric image of a trapezoidal fuzzy number.

> [!Note]
> The symmetric image of the trapezoidal fuzzy number is obtained by reflecting the trapezoid across the vertical axis passing through the centroid.


```python
from fuzzy_numbers import *
import numpy as np

num = TrapezoidalFuzzyNumber(1, 2, 3, 4)
symmetric_num = -num
print(symmetric_num)
"""
Output:  
TrapezoidalFuzzyNumber(a=-4, b=-3, c=-2, d=-1)
Support: (-4, -1)
Core: (-3, -2)
Ambiguity of the trapezoidal fuzzy number: 0.8333)
"""
```

### **`Display types`**
#### `__repr__`
- **Parameters**
   - `self` (` TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
 -  (`str`):  String representation of the trapezoidal fuzzy number.

> [!Note]
> The string representation is returned in the format `𝑇𝑟𝑎(a₁, a₂, a₃, a₄), support, core, ambiguity, width)`.


```python
from fuzzy_numbers import *
import numpy as np

>>tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
>>print(tn.__repr__())
# Output:  TrapezoidalFuzzyNumber(a=1, b=2, c=3, d=4, support=(1, 4), core=(2, 3), ambiguity=0.8333, width=2.0000)
```


#### `__str__`
- **Parameters**
  - `self` (` TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
  - (`str`):  String representation of the trapezoidal fuzzy number.

> [!Note]
> The string representation is returned in the format:
>   - `𝑇𝑟𝑎(a₁, a₂, a₃, a₄)`
>   - `Support:`
>   - `Core:`
>   - `Ambiguity of the trapezoidal fuzzy number:` 

```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn)
"""
Output:
TrapezoidalFuzzyNumber(a=1, b=2, c=3, d=4
Support: (1, 4)
Core: (2, 3)
Ambiguity of the trapezoidal fuzzy number: 0.8333
"""
```
### **`Membership function `**
#### `membership_function`
- **Parameters**
  - `self` (` TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
  - `position`(`float`): The position at which to compute the membership function value.
- **Returns**
  - (`float`):  The membership function value of the trapezoidal fuzzy number at the given position.

> [!Note]
> The membership function value of a trapezoidal fuzzy number is defined as follows:
>
```math
\large
\mu_A(x) = \begin{cases}
             0                           & \text{for } x < a_1, \\
             \frac{x - a_1}{a_2 - a_1}   & \text{for } a_1 \leq x < a_2, \\
             1                           & \text{for } a_2 \leq x < a_3, \\
             \frac{a_4 - x}{a_4 - a_3}   & \text{for } a_3 < x \leq a_4, \\
             0                           & \text{for } x > a_4.
         \end{cases}
```
```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(1, 2, 3, 4)
print(tn.membership_function(2.5))
# Output:  1
```
#### `membership_function_string`
- **Parameters**
  - `self` (` TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
  - `position`(`float` or `None`): : The value of `x` to be used in the membership function. If not provided, the string `x` will be used.
- **Returns**
  -  (`str`):  The formatted membership string.

> [!Note]
> The membership function value of a trapezoidal fuzzy number is defined as follows:
>
```math
\large
\mu_A(x) = \begin{cases}
             0                           & \text{for } x < a_1, \\
             \frac{x - a_1}{a_2 - a_1}   & \text{for } a_1 \leq x < a_2, \\
             1                           & \text{for } a_2 \leq x < a_3, \\
             \frac{a_4 - x}{a_4 - a_3}   & \text{for } a_3 < x \leq a_4, \\
             0                           & \text{for } x > a_4.
         \end{cases}

```

```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(-1, -0.25, 0.76, 4)
fuzzy_str = tn.membership_function_string()
print(fuzzy_str)
"""
Output
        0                 x ∈ (-∞, -1),
        (x + 1)/0.75      x ∈ [-1,  -0.25),
µ(x) =  1                 x ∈ [-0.25,  0.76],
        (4 - x)/3.24      x ∈ (0.76,  4],
        0                 x ∈ (4, ∞).
"""
```

#### `calculate_alpha_cut`
- **Parameters**
  - `self` (` TrapezoidalFuzzyNumber`): The trapezoidal fuzzy number.
- **Returns**
  - `alpha_cut` (`Tuple[Tuple[float, float], Tuple[float, float]]`): 
     - Tuple containing two sub 
         - Tuples representing the alpha-cut values.
             - Tuple represents the alpha-cut for the range ( `a₂, a₄`).
             - Tuple represents the alpha-cut for the range (`a₁, a₃`). 
  - `support`(`Tuple[float, float]`): Tuple containing the support values of the trapezoidal fuzzy number.

> [!Note]
> The alpha-cut of a trapezoidal fuzzy number is a crisp interval obtained by cutting off the tails of the trapezoid according to the membership function value.
```python
from fuzzy_numbers import *
import numpy as np

tn = TrapezoidalFuzzyNumber(0.2, 0.5, 1, 2)
tn_alpha_cut = tn.calculate_alpha_cut()
print(tn_alpha_cut)
# Output:  ((0.5, 1), (0.2, 2))
tn_alpha_cut, support = tn.calculate_alpha_cut()
print(support)
# Output:  (0.2, 2)
```
