Returns the supplied date/time with the specified number of hours added.

`AddHours(date, numberOfHours)`

## Parameters

### `date`

The date/time that will have the `numberOfHours` added.

|   |   |
| - | - |
| Type | `DateTime` |
| Required | `Yes` |

### `numberOfHours`

The number of hours to add to the `date`.

|   |   |
| - | - |
| Type | `Double` |
| Required | `Yes` |

## Examples

`AddHours(#now#, 2)`

Adds 2 hours to the current date/time.

`AddHours(#now#, -2)`

Subtracts 2 hours from the current date/time.
