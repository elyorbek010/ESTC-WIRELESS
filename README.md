# ESTC-WIRELESS

BLE practice from the DSR Embedded Systems Lab (2023), on the nRF52840 Dongle (PCA10059) with the nRF5 SDK 17 and the S140 SoftDevice.

`estc_gatt_server/` is a GATT server:

- advertises as `Elyorbek`, with the full name in the scan response
- a custom service on a random 128-bit base UUID (`16f5xxxx-4d4c-4ffe-91f6-c387f501c9f9`, service `0x2067`)
- three characteristics (`0x2068`, `0x2069`, `0x2070`) whose values the application can update

The final project of the course, which grew out of this, is [ESTC-project](https://github.com/elyorbek010/ESTC-project).

## Build

```sh
cd estc_gatt_server/pca10059/s140/armgcc
make SDK_ROOT=<path to nRF5 SDK 17>
```

Needs `arm-none-eabi-gcc` and `nrfutil` to flash the dongle over its DFU bootloader.
