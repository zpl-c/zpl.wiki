This module takes care of testing feature X which enhances the ability to do Y based on Z conditions.

# Switches
| Name | Desc |
| ---- | ---- |
| ZPL_FOO_SLOW | Enables slow-motion foo mode. |

# Methods

## zpl_foo
Handles X operations before triggering event Y.

**Takes**:

|  Type  |  Name  |  Extra  |
| :----- | :----- | :------ |
|i32 | a    |
|i32*  | b    | Temporary buffer for a method. |


**Returns**: `void`

## zpl_bar
Triggers event X

**Takes**:

|  Type  |  Name  |  Extra  |
| :----- | :----- | :------ |
|bool(*h)(char c)  | handler    | Takes handler method that deals with the Y rules. |
|size_t | strlen | The size of test
|char* | str | The test string

**Returns**: `float` magnitude of Z during X.

# Example
```c
b32 handle_rules(char c) {
    if (c == 'a') return 1;
    return 0;
}

main() {
    i32 a[] = {3, 4, 5};
    char test[] = "Hello world";
    zpl_foo(3, a);
    zpl_bar(handle_rules, zpl_strlen(test), test);
}
```