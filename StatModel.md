## StatModel

### Description
The `StatModel` class represents a generic model for managing numerical statistics within the game. It encapsulates a value, minimum, and maximum values, ensuring that the value remains within the specified range. Additionally, it provides methods for setting the range, implicit conversion to double, and basic arithmetic operations.

### Properties
- `_value`: The current value of the statistic.
- `_minValue`: The minimum allowed value for the statistic.
- `_maxValue`: The maximum allowed value for the statistic.

### Methods
- `StatModel(double minValue, double maxValue)`: Constructor to initialize the `StatModel` with specified minimum and maximum values.
- `SetRange(double minValue, double maxValue)`: Sets the range of the statistic.
- Implicit conversion to double: Allows the `StatModel` to be used directly in mathematical operations.
- Basic arithmetic operators (`+` and `-`): Perform addition and subtraction operations on the statistic.