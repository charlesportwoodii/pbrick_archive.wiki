If you need to re-map any default functionality for a specific board, create a file called `pbrick_custom.h` with your definitions. This file will overwrite any default functionality defined in your board.

```c
#ifndef PBRICK_CUSTOM_H
#define PBRICK_CUSTOM_H

#ifdef __cplusplus
extern "C" {
#endif

#include <stdbool.h>
#include <stdlib.h>
#include <stdint.h>
#include "nrf.h"
#include "boards.h"
#include "nrf_gpio.h"

//-------------------------------//
// Add any custom definitions here
//-------------------------------//

#ifdef __cplusplus
}
#endif

#endif // PBRICK_CUSTOM_H
```