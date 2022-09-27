This container represents linked lists implemented as doubly linked lists.
Lists should be used only in a context where insertions in middle are more
important than fast random access.

## Usage

```c
// Defining useful macros to create the new vector type.
#include "STC42/vector.h"
```

## Macro list

| Macro name            | Required                          | Definition                                                                                      |
| --------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------- |
| STC42_LST_T           | Yes                               | It defines the stored type. If it is a pointer, `STC42_LST_PRETTY_NAME` is also mandatory.      |
| STC42_VEC_PRETTY_NAME | Yes if `STC42_LST_T` is a pointer | Sets the name of the container. And this is mandatory in the case of a pointer typed container. |
| STC42_VEC_LINKAGE     | No                                | Set the linkage type. It defaults to `static inline`.                                           |

## Generated Code

This table represents the code after the header include. In the following table, `**name**` refer to the value of `STC42_LST_PRETTY_NAME`.

| Name                       | Type                                                   | Use                                                                                                                            |
| -------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `lst_**name**_t`           | Structure                                              | It contains the actual definition of the container.                                                                            |
| `lst_node_**name**_t`      | Structure                                              | This is the structure used to define each node of the list.                                                                    |
| `lst_**name**_destroy_fun` | Function typedef                                       | The type of function that should be called every time a data should be destroyed, that is when the wrapping node is destroyed. |
| `lst->start`               | Field of `lst_**name**_t` (`lst_node_**name**_t`)      | Points out to the list's start.                                                                                                |
| `lst->end`                 | Field of `lst_**name**_t` (`lst_node_**name**_t`)      | Points out to the list's end.                                                                                                  |
| `lst->size`                | Field of `lst_**name**_t` (`size_t`)                   | The size of the list.                                                                                                          |
| `lst->destroy_data`        | Field of `lst_**name**_t` (`lst_**name**_destroy_fun`) | The actual function that will be called when the data needs to be destroyed.                                                   |
| `node->next`               | Field of `lst_node_**name**_t` (`lst_node_**name**_t`) | Points out to the next node.                                                                                                   |
| `node->prev`               | Field of `lst_node_**name**_t` (`lst_node_**name**_t`) | Points out to the previous node.                                                                                               |
| `node->data`               | Field of `lst_node_**name**_t`                         | The actual stored data.                                                                                                        |
| `lst_**name**_new`         | Function                                               | Allocate a new instance of the list.                                                                                           |
| `lst_**name**_free`        | Function                                               | Frees an instance of the list.                                                                                                 |
| `lst_**name**_push_back`   | Function                                               | Add a new element to the back of the list.                                                                                     |
| `lst_**name**_push_front`  | Function                                               | Add a new element to the front of the list.                                                                                    |
| `lst_**name**_pop_back`    | Function                                               | Removes the last element of the list.                                                                                          |
| `lst_**name**_pop_front`   | Function                                               | Removes the first element of the list.                                                                                         |
