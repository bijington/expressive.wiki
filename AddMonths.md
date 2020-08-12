Returns the supplied date with the specified number of months added.

`AddMonths(date, numberOfMonths)`

## Parameters

### `date`

The date that will have the `numberOfMonths` added.

|   |   |
| - | - |
| Type | `DateTime` |
| Required | `Yes` |

### `numberOfMonths`

The number of months to add to the `date`.

|   |   |
| - | - |
| Type | `Double` |
| Required | `Yes` |

## Examples

`AddMonths(#today#, 2)`

Adds 2 months to the current date.

`AddMonths(#today#, -2)`

Subtracts 2 months from the current date.
