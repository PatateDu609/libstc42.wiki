Priority queues should be used to maintain a sorted collection of data.

## Usage

```c
// Defining macros to create the new Priority_queue_type
#include "priority_queue.h"
```

It will generate some functions and a structure specific to the stored type (cf [**Generated code**](https://github.com/PatateDu609/libstc42/wiki/Priority-Queue#generated-code)).

## Macro list

| Macro name             | Required                         | Definition                                                        |
| ---------------------- | -------------------------------- | ----------------------------------------------------------------- |
| `STC42_PQ_T`           | Yes                              | Defines the stored type of the priority queue.                    |
| `STC42_PQ_PRETTY_NAME` | Yes if `STC42_PQ_T` is a pointer | Set the pretty name of the type. It is mandatory for pointers.    |
| `STC42_PQ_LINKAGE`     | No                               | It sets the default linkage mode (It defaults to `static inline`) |

## Generated code

This table represents the code after the header include. In the following table, `**name**` refer to the value of `STC42_PQ_PRETTY_NAME`.

| Name               | Type      | Use                                                                                                         |
| ------------------ | --------- | ----------------------------------------------------------------------------------------------------------- |
| `pq_**name**_t`    | Structure | It contains everything used to define a priority queue, but it should **NEVER** be accessed directly.       |
| `pq_**name**_new`  | Function  | Generates a new priority queue, and returns a `pq_**name**_t *` which can be used with the other functions. |
| `pq_**name**_free` | Function  | Teardown the whole priority queue structure.                                                                |
| `pq_**name**_push` | Function  | Adds a new element to the queue.                                                                            |
| `pq_**name**_pop`  | Function  | Removes the head element from the queue.                                                                    |

## Internal functions

The functions that contains `internal` in their names should not be used outside of the library. They are there only to be used as internal functions.
