# TMAG5170 library for Raspberry Pi Pico
A TMAG5170 Hall-effect sensor library for Raspberry Pi Pico SDK.

## Intro
TMAG5170 is a high-precision 3D Hall-effect sensor IC designed by Texas Instruments. It measures the magnetic field in all 3 axes, with a sampling rate of up to 10 kSPS. Communication with TMAG5170 is based on SPI, with maximum frequency of 10 MHz and cyclic redundancy check. There are two versions, A1 and A2, of TMAG5170 with different measuring ranges.

If you are using Arduino, there is an [Arduino version of this library](https://github.com/light655/arduino-tmag5170/).

## Quick start

```cpp
#include <stdio.h>
#include "pico/stdlib.h"
#include "TMAG5170.hpp"

#define TMAG_ALERT 20

TMAG5170 myTMAG;

void alertCallback(uint gpio, uint32_t events) {
    float Bx = myTMAG.readX();
    float By = myTMAG.readY();
    float Bz = myTMAG.readZ();
    printf("%.1f, %.1f, %.1f\n", Bx, By, Bz);           // magnetic field in mT
}

int main(void) {
    stdio_init_all();

    myTMAG.attachSPI(spi0, 18, 19, 16, 17, 2000000);    // SCK, MOSI, MISO, CS, 2 MHz
    if(myTMAG.init() == ERROR) {
        printf("TMAG5170 initialisation failed.\n");
        return 1;
    }
    myTMAG.setConversionAverage(CONV_AVG_32x);
    myTMAG.setOperatingMode(OPERATING_MODE_ActiveMeasureMode);
    myTMAG.enableMagneticChannel(true, true, true);
    myTMAG.setMagneticRange(X_RANGE_300mT, Y_RANGE_300mT, Z_RANGE_300mT);   // A2 names
    myTMAG.enableAlertOutput(true);                     // pulse ALERT when a result is ready

    gpio_init(TMAG_ALERT);
    gpio_pull_up(TMAG_ALERT);
    gpio_set_irq_enabled_with_callback(TMAG_ALERT, GPIO_IRQ_EDGE_FALL, true, &alertCallback);

    while(true) tight_loop_contents();
}
```

This example continuously measures the magnetic field on all 3 axes and prints the results in mT. First, `attachSPI()` sets up the SPI pins and `init()` detects the version of the TMAG5170. The next lines configure the device to average 32 conversions, measure continuously on all 3 axes and use the largest range. With `enableAlertOutput(true)`, the TMAG5170 sends a pulse on its ALERT pin every time a result is ready. This triggers an interrupt on the Pico, which runs `alertCallback()` to read and print the magnetic field.

### Wiring

| TMAG5170 | Function | Pico | In the code |
| -- | -- | -- | -- |
| SCK (1) | Serial clock | GP18 | `spi_sck_pin` |
| SDI (2) | Serial data in | GP19 | `spi_mosi_pin` |
| SDO (3) | Serial data out | GP16 | `spi_miso_pin` |
| CS (4) | Chip select | GP17 | `spi_cs_pin` |
| VCC (5) | Power supply | 3V3 | |
| GND (6) | Ground | GND | |
| TEST (7) | TI test pin | GND | |
| ALERT (8) | Conversion ready signal | GP20 | `TMAG_ALERT` |

Power the TMAG5170 from 3.3 V, because its logic levels depend on VCC.

## A1 and A2 versions

| Range setting | A1 | A2 |
| -- | -- | -- |
| Smallest | ±25 mT (`X_RANGE_25mT`) | ±75 mT (`X_RANGE_75mT`) |
| Default | ±50 mT (`X_RANGE_50mT`) | ±150 mT (`X_RANGE_150mT`) |
| Largest | ±100 mT (`X_RANGE_100mT`) | ±300 mT (`X_RANGE_300mT`) |

The range names for A1 and A2 use the same register values. If you use a name from the other version, the sensor uses the matching range of its own version: `X_RANGE_300mT` on an A1 gives ±100 mT. `readX()`, `readY()` and `readZ()` still return the correct value in mT, as long as `init()` succeeded before `setMagneticRange()` was called.

## Usage
- Copy the two files in src (TMAG5170.cpp, TMAG5170.hpp) into your pico project.
- Add the TMAG5170 library to your CMakeLists.txt
```cmake
add_library(TMAG5170 TMAG5170.cpp)

target_link_libraries(TMAG5170
    pico_stdlib
    hardware_spi
)
```
- Link it to your project in your CMakeLists.txt
```cmake
target_link_libraries(your_project_name
    TMAG5170
    # the following two libraries will be needed too.
    pico_stdlib
    hardware_spi
)
```
- Remember to include the header file in your code.
```C
#include "TMAG5170.hpp"
```
- For more information, see the function [documentation](https://light655.github.io/docs/pico-tmag5170/classTMAG5170.html).

## Notes

- This library uses version 2.0.0+ Pico-SDK
- The SPI functions in this library is written in a blocking fashion in order to implement CRC with every transaction with the TMAG5170.
- To operate the TMAG5170 at maximum speed, a SPI clock frequency of 2 MHz or more is required.

## Examples

- [continuous_measuring](https://github.com/light655/pico-tmag5170/tree/main/example/continuous_measuring)
- [measure_and_python](https://github.com/light655/pico-tmag5170/tree/main/example/measure_and_python)
- [angle_measurement](https://github.com/light655/pico-tmag5170/tree/main/example/angle_measurement)

### Continuous conversion

In this example, the device is configured to measure the magnetic field on all 3 axes. The output of the device will be the average of 32 conversion results, giving a sampling rate of about 400 SPS. The nALERT output of the device is configured to assert a negative pulse when the conversion result is ready. This signal is used to generate an interrupt on the Pico. The Pico will read the conversion result and print it over UART.

Note that the data in the example is printed to UART. To print it over USB, swap the 0 and 1 in lines 36 and 37 in [example/continuous_measuring/CMakeLists.txt](https://github.com/light655/pico-tmag5170/blob/main/example/continuous_measuring/CMakeLists.txt)

### Measure and send to Python client

In this example, the device is configured to measure the magnetic field on all 3 axes at maximum speed. The measured data is sent as bytes through USB to a Python script. The device will perform a number of conversions(set in the Python program's input) at 10000 SPS.

Note that stdio has to be over USB for this example to work as intended. The pyserial module is required for the Python script.

## References
- [GitHub repository](https://github.com/light655/pico-tmag5170)
- [TMAG5170 datasheet](https://www.ti.com/lit/ds/symlink/tmag5170.pdf?ts=1724587283732&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FTMAG5170)
- [My blog on more details about the TMAG5170](https://light655.github.io/Blog/TMAG5170.html)