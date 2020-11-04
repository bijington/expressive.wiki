Returns a new string of a specified length in which the beginning of the current string is padded with spaces or with a specified Unicode character.

`PadLeft(value, length, character)`

## Parameters

### `value`

The value to pad.

|   |   |
| - | - |
| Type | `object` typically a `string` is expected but if the value is not a text then `ToString` is called. |
| Required | `Yes` |

### `length`

The number of characters to pad by.

|   |   |
| - | - |
| Type | `int` |
| Required | `Yes` |

### `character`

The character to pad by.

|   |   |
| - | - |
| Type | `char` or `string (with first char taken)` |
| Required | `Yes` |

## Examples

`PadLeft("2", 5, "0")`

Returns `00005` in this example.