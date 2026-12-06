# esp-idf-lib/hdc1000

[![Build examples](https://github.com/esp-idf-lib/hdc1000/actions/workflows/build.yml/badge.svg)](https://github.com/esp-idf-lib/hdc1000/actions/workflows/build.yml)
[![Build docs](https://github.com/esp-idf-lib/hdc1000/actions/workflows/build-docs.yml/badge.svg)](https://github.com/esp-idf-lib/hdc1000/actions/workflows/build-docs.yml)
[![Validation](https://github.com/esp-idf-lib/hdc1000/actions/workflows/validate-component.yml/badge.svg)](https://github.com/esp-idf-lib/hdc1000/actions/workflows/validate-component.yml)

Driver for the HDC1000 and HDC1080 temperature and humidity sensors.

* [Documentation](https://esp-idf-lib.github.io/hdc1000/)
* [Repository](https://github.com/esp-idf-lib/hdc1000)
* [Issues](https://github.com/esp-idf-lib/hdc1000/issues)
* [Discussions and questions](https://github.com/esp-idf-lib/core/discussions)
* [Component page at the ESP Component Registry](https://components.espressif.com/components/esp-idf-lib/hdc1000)

Temperature and humidity come out of one factory-calibrated chip over a plain
I²C link, so there is nothing to compensate in the application:

- **Both values from one part.** ±2 % RH and ±0.2 °C typical, 14-bit
  resolution, no external components except two pull-up resistors.
- **HDC1080 works with the same code.** The register map, the bit layout of the
  configuration register, the conversion formulas and the measurement sequence
  are identical; only the address (fixed `0x40`), the device ID and the supply
  range differ.
- **Very low power.** 100…200 nA in sleep mode and about 1 µA averaged at one
  measurement per second, which makes it usable on a battery.
- **Heater and battery monitor on board.** The heater drives condensation off
  the sensor, the battery bit reports a supply below 2.8 V.
- **40-bit factory serial number.** Useful when several identical sensors sit
  on one bus.

## Installation

```sh
idf.py add-dependency esp-idf-lib/hdc1000
```

## Wiring

| Signal | Notes |
|--------|-------|
| `SDA`, `SCL` | I²C, 400 kHz, pull-ups to `VDD` |
| `ADR0`, `ADR1` | HDC1000 only: `0x40`, `0x41`, `0x42`, `0x43` |
| `DRDYn` | HDC1000 only, not used by the driver |

HDC1080 has no address pins: its address is always `0x40`. Power-up takes up to
15 ms, during which only the ID and serial registers can be read; `hdc1000_init()`
takes care of the required reset and leaves the chip ready to measure.

## Usage

```c
#include <hdc1000.h>

static hdc1000_t dev;

ESP_ERROR_CHECK(hdc1000_init_desc(&dev, HDC1000_I2C_ADDRESS_0, 0,
        GPIO_NUM_22, GPIO_NUM_23));
ESP_ERROR_CHECK(hdc1000_init(&dev));

float t, rh;
while (1)
{
    ESP_ERROR_CHECK(hdc1000_measure(&dev, &t, &rh));
    printf("T=%.2f C, RH=%.2f %%\n", t, rh);
    vTaskDelay(pdMS_TO_TICKS(1000));
}
```

`hdc1000_init()` resets the chip, so the resolution goes back to 14 bits for
both channels and the measurement mode to "temperature, then humidity". After
that the descriptor's `mode` field matches the chip and the simple
`hdc1000_measure()` covers the usual case.

For asynchronous use there are the two halves of it: `hdc1000_trigger_measurement()`
starts the conversion and `hdc1000_get_data()` reads the result after the
conversion time has passed. `HDC1000_MEASURE_TEMPERATURE` and
`HDC1000_MEASURE_HUMIDITY` switch the chip to a single measurement, and each of
them takes 2 bytes; `HDC1000_MEASURE_BOTH` returns 4 bytes, temperature first.

### Resolution and timing

| Channel | `set_resolution()` value | Conversion time |
|---------|--------------------------|-----------------|
| Temperature | `HDC1000_T_RES_14` / `HDC1000_T_RES_11` | 6.35 / 3.65 ms |
| Humidity | `HDC1000_H_RES_14` / `HDC1000_H_RES_11` / `HDC1000_H_RES_8` | 6.35 / 3.65 / 2.5 ms |

`hdc1000_measure()` waits 10 ms for a single measurement and 20 ms for the pair,
which covers the worst case at 14 bits. The raw values scale as
`T = raw / 65536 * 165 - 40` and `RH = raw / 65536 * 100`; the two low bits of
each result are always zero, so 14 bits are the maximum.

### Heater and battery

`hdc1000_set_heater()` turns the integrated heater on, which draws about 7 mA
and only runs during a measurement — it is meant for burning off condensation
and for self-test, and it warms the sensor, so do not leave it on while reading
the temperature. `hdc1000_get_battery_status()` returns the `BTST` bit, which
reports a supply below 2.8 V; the chip updates it at power-up and on every
measurement request.

### HDC1080 compatibility

| | HDC1000 | HDC1080 |
|---|---|---|
| Address | `0x40`…`0x43` | `0x40` only |
| Device ID (`0xFF`) | `0x1000` | `0x1050` |
| Supply | 3.0…5 V | 2.7…5.5 V |
| RH accuracy | ±3 % typical | ±2 % typical |
| Sleep current | 200 nA | 100 nA |
| Package | DSBGA-8, `DRDYn` | WSON-6, no `DRDYn` |

Nothing in the driver depends on the device ID, so pass `HDC1000_I2C_ADDRESS_0`
and the HDC1080 works as is; `hdc1000_get_device_id()` tells the two apart.

## Limitations

The driver does not use `DRDYn`: it waits for the conversion time instead, which
is why it needs no GPIO and works the same on the HDC1080 that has no such pin.
The bus is shared through i2cdev's port lock, so several sensors on one port are
fine, and every transaction is serialised per descriptor with i2cdev's mutex.

## Example

`examples/default` reads the sensor once per second and prints the manufacturer
ID, the device ID (with the chip name for `0x1050`) and the serial number before
the values.

## Support

For questions and discussions about the component, please use
[Discussions](https://github.com/esp-idf-lib/core/discussions)
at [esp-idf-lib/core](https://github.com/esp-idf-lib/core).

## Contributing

Please read [CONTRIBUTING.md](https://github.com/esp-idf-lib/core/blob/main/CONTRIBUTING.md)
at [esp-idf-lib/core](https://github.com/esp-idf-lib/core).
