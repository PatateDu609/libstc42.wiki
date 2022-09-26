Vectors are dynamic arrays. It maintains arrays to dynamically grow on push.
And helps to manage memory to limit allocations.

## Usage

```c
// Defining useful macros to create the new vector type.
#include "STC42/vector.h"
```

## Macro list

| Macro name            | Required                          | Definition                                                                                      |
| --------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------- |
| STC42_VEC_T           | Yes                               | It defines the stored type. If it is a pointer, `STC42_VEC_PRETTY_NAME` is also mandatory.      |
| STC42_VEC_PRETTY_NAME | Yes if `STC42_VEC_T` is a pointer | Sets the name of the container. And this is mandatory in the case of a pointer typed container. |
| STC42_VEC_LINKAGE     | No                                | Set the linkage type. It defaults to `static inline`.                                           |

## Generated Code

This table represents the code after the header include. In the following table, `**name**` refer to the value of `STC42_VEC_PRETTY_NAME`.

| Name                       | Type             | Use                                                                                                  |
| -------------------------- | ---------------- | ---------------------------------------------------------------------------------------------------- |
| `vec_**name**_t`           | Structure        | It contains everything we need to define a vector.                                                   |
| `vec_**name**_destroy_fun` | Function typedef | Type to define the data destructor.                                                                  |
| `vec->destroy_data`        | Structure field  | The actual destructor stored in the `vec_**name**_t` instance.                                       |
| `vec->data`                | Structure field  | Array where are stored the data.                                                                     |
| `vec->size`                | Structure field  | Number of elements in the array.                                                                     |
| `vec->capacity`            | Structure field  | Number of elements that can fit in the array (it should only be modified by library calls).          |
| `vec_**name**_new`         | Function         | Constructs the new vector type. It returns a pointer to the new instance or NULL in case of failure. |
| `vec_**name**_free`        | Function         | Destroys a vector instance and everything it allocated.                                              |
| `vec_**name**_reserve`     | Function         | Reserves some space to store new elements. It updates the vector's capacity.                         |
| `vec_**name**_push_back`   | Function         | Add a new element to the end of the vector and reserves some space if needed.                        |
| `vec_**name**_pop_back`    | Function         | Removes the last element of the vector and destroys it if a destroy function is needed.              |
