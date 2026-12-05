# FlyingMoonH743P Flight Controller

The FlyingMoonH743P is a flight controller designed by FlyingMoon.

![FlyingMoonH743P - main connector side](FlyingMoonH743P_side_connectors.jpg)

![FlyingMoonH743P - I/O side](FlyingMoonH743P_side_ports.jpg)

## Where to Buy

Contact FlyingMoon.

## Specifications

- Processor

  - STM32H743VIT6, 400 MHz, 2 MB flash, LQFP100
  - 8 MHz HSE
  - external FRAM and a microSD socket

- Sensors

  - IMUs on a separate sub-board, connected through the `IMU` FPC. Three IMUs are
    fitted; the inertial sensors are:

    - ADIS-16607 (tactical board) **or** ICM-45686 (cost board) — these two share
      a chip select and are mutually exclusive
    - ICM-42688-P
    - IIM-42653

  - BMP581 barometer (SPI)
  - DPS368 barometer (SPI, driven by the DPS310 driver)
  - RM3100 magnetometer (SPI, on the IMU sub-board)
  - MS4525DO airspeed sensor (I2C, onboard)
  - UM982 dual-antenna RTK GNSS (onboard)

- Interfaces

  - 16 PWM outputs
  - 2 x CAN
  - 2 x I2C (external compass / GPS)
  - microSD, USB-C, SWD debug port
  - buzzer, RGB status LED, `SD` and `Y` LEDs
  - RTC backup battery

- Power

  - 4.5 V to 60 V input on the `POWER` connector (XT60), stepped down by a TPS54560
  - low noise LDO for the IMU sub-board supply

- Dimensions

  - 88 x 88 mm, 1 mm corner radius

## Board layout

Top layer:

![FlyingMoonH743P top layer](FlyingMoonH743P_top.jpg)

Bottom layer:

![FlyingMoonH743P bottom layer](FlyingMoonH743P_bottom.jpg)

## IMU sub-board

The IMU board carries the inertial sensors and the magnetometer, and connects to
the main board with a 12-pin FPC.

Top layer:

![IMU sub-board, top layer](FlyingMoonH743P_imu_top.jpg)

Bottom layer:

![IMU sub-board, bottom layer](FlyingMoonH743P_imu_bottom.jpg)

Two variants are produced. The tactical variant fits the ADIS-16607 in place of
the ICM-45686; the other two IMU positions are the same on both boards.

Top layer:

![IMU sub-board with ADIS-16607, top layer](FlyingMoonH743P_imuh_top.jpg)

Bottom layer:

![IMU sub-board with ADIS-16607, bottom layer](FlyingMoonH743P_imuh_bottom.jpg)

The FPC pin order is reversed between the two boards, because the sub-board
connector is placed on the opposite side:

| Pin | Main board      | Sub-board       |
|-----|-----------------|-----------------|
| 1   | +5V             | RM3100CS        |
| 2   | GND             | SPI1SCK         |
| 3   | ADIS_SYNC       | SPI1MISO        |
| 4   | DPS368CS        | SPI1MOSI        |
| 5   | BMP581CS        | ICM42688CS      |
| 6   | IIM42653CS      | ADIS_ICM45686CS |
| 7   | ADIS_ICM45686CS | IIM42653CS      |
| 8   | ICM42688CS      | BMP581CS        |
| 9   | SPI1MOSI        | DPS368CS        |
| 10  | SPI1MISO        | ADIS_SYNC       |
| 11  | SPI1SCK         | GND             |
| 12  | RM3100CS        | +5V             |

## Compass

The FlyingMoonH743P has a built-in RM3100 compass on the IMU sub-board. Due to
potential interference, the autopilot is usually used with an external I2C compass
as part of a GPS/Compass combination.

## GNSS

The board carries a UM982 dual-antenna RTK GNSS receiver, so no external GPS
module is needed. The two antennas connect to SMA sockets and are fed with DC for
active antennas:

| Connector | Antenna | Use |
|-----------|---------|-----|
| `GPS0` | primary | rover / moving-base antenna |
| `GPS1` | secondary | second antenna, required for moving-baseline heading |

The receiver uses a single UART, on SERIAL3. The second antenna only carries RF,
so moving-baseline heading arrives on the same port as the position. SERIAL4 is
left free for an external GPS.

The hwdef sets `HAL_GPS1_TYPE_DEFAULT` to 25 (Unicore moving-baseline NMEA), so
SERIAL3 finds the receiver with no parameter change: `GPS1_TYPE`'s own default,
AUTO, does not probe the NMEA drivers.

For heading, the two antennas' positions have to be given, and the EKF told to
take yaw from the receiver:

| Parameter | Value |
|-----------|-------|
| `GPS1_TYPE` | 25 (Unicore moving-baseline NMEA, set by default) |
| `GPS1_MB_TYPE` | 1 (relative to a fixed baseline; there is no alternate GPS instance) |
| `GPS1_MB_OFS_X` | primary antenna's X offset from the secondary antenna, m, body frame |
| `GPS1_MB_OFS_Y` | primary antenna's Y offset from the secondary antenna, m |
| `GPS1_MB_OFS_Z` | primary antenna's Z offset from the secondary antenna, m |
| `EK3_SRC1_YAW` | 2 (GPS) |

## UART mapping

| SERIAL | Connector | TX DMA | RX DMA | Default protocol |
|--------|-----------|--------|--------|------------------|
| SERIAL0 | `TYPEC` (USB) | - | - | MAVLink2 |
| SERIAL1 | `TELEM` | yes | yes | MAVLink2 |
| SERIAL2 | `MAIN` | yes | yes | MAVLink2 |
| SERIAL3 | UM982 | no | yes | GPS |
| SERIAL4 | `MAIN` | no | yes | GPS |
| SERIAL5 | `MAIN` | no | no | none |

## RC input

RC input is on the `RCIN` pad, in timer pulse-capture mode:

- `RCIN` — TIM8_CH1, `RCININT`, pull-down

This handles the pulse-width protocols: SBUS, DSM/DSM2/DSMX and PPM on the `RCIN`
pad.

CRSF and ELRS are serial protocols and cannot be decoded from a pulse-capture
pin. Use one of the UARTs above with `SERIALn_PROTOCOL` set to 23 (RCIN).

## PWM output groups

The 16 outputs are split across four timers, so changing the rate of one group
does not affect the others:

| Outputs | Timer | DShot |
|---------|-------|-------|
| PWM 1 - 4 | TIM5 | bi-directional |
| PWM 5 - 8 | TIM1 | bi-directional |
| PWM 9 - 12 | TIM4 | bi-directional |
| PWM 13 - 16 | TIM3 | one-way |

`BIDIR` is set on one channel of each timer pair, which is what bi-directional
DShot needs in order to read telemetry back. TIM3 has no `BIDIR` channel, so
outputs 13 - 16 run one-way DShot.

PWM 1 - 16 are GPIO 50 - 65, which they use when `SERVOn_FUNCTION` is -1.
Note that `SERVOn_FUNCTION` 51 - 66 are the RCIN1 - 16 pass-through functions,
not these outputs.

## CAN

Both CAN buses are brought out to the `CAN1` and `CAN2` connectors. The protocol
drivers default to 0, so they have to be enabled before use:

| Parameter | Value |
|-----------|-------|
| `CAN_P1_DRIVER` | 1 |
| `CAN_P2_DRIVER` | 1 |

## Airspeed

The airspeed sensor is an MS4525DO on the I2C bus, fitted on the board. It is
detected automatically, so it only needs to be enabled:

| Parameter | Value |
|-----------|-------|
| `ARSPD_TYPE` | 1 (I2C MS4525) |

## Analog inputs

| Function | ADC pin | Parameter | Type |
|----------|---------|-----------|------|
| Analog airspeed (spare) | 10 | `ARSPD_PIN` 10 | `ARSPD_TYPE` 2 |
| Analog RSSI | 11 | `RSSI_ANA_PIN` 11 | `RSSI_TYPE` 1 |
| Battery current | 12 | `BATT_CURR_PIN` 12 | - |
| Battery voltage | 13 | `BATT_VOLT_PIN` 13 | - |
| 5V rail | 4 | - | - |
| Servo rail | 8 | - | - |

The RSSI pin and the two battery pins are set in the hwdef, so only `RSSI_TYPE`
and `BATT_MONITOR` need setting. ADC pin 10 is left free for an external analog
airspeed sensor if one is used instead of the onboard I2C sensor.

## Relays and GPIO

`EXTERN_GPIO1` - `EXTERN_GPIO5` are GPIO 1 - 5, and default to `RELAY1` -
`RELAY5`:

| GPIO | Default |
|------|---------|
| GPIO 1 - 5 | `RELAY1` - `RELAY5` |

## Other connectors

| Connector | Function |
|-----------|----------|
| `POWER` | battery input (XT60), 4.5 V to 60 V, and the voltage / current sense |
| `TELEM` | 4-pin telemetry UART |
| `I2C` | 6-pin external I2C (compass / GPS) |
| `TF` | microSD socket |
| `TYPEC` | USB-C |
| `IMU` | 12-pin FPC to the IMU sub-board |
| `BT` | RTC backup battery (MS621T, kept charged through `VBT`) |
| `BUZZ` | buzzer, driven as a PWM alarm |
| `RGB` | RGB status LED |
| `SD`, `Y` | status LEDs |

## Battery monitor

The board has a built in voltage and current sense on the `POWER` connector, and
`BATT_MONITOR` defaults to 4 (analog voltage and current):

| Parameter | Value |
|-----------|-------|
| `BATT_MONITOR` | 4 (default) |
| `BATT_VOLT_PIN` | 13 |
| `BATT_CURR_PIN` | 12 |
| `BATT_VOLT_MULT` | 22 |
| `BATT_AMP_PERVLT` | 55.55 |

Check these against the actual power module before flight; the current scale in
particular depends on the shunt resistor fitted.

## Loading firmware

Firmware for the FlyingMoonH743P is available from
[ArduPilot Firmware Server](https://firmware.ardupilot.org) under the
`FlyingMoonH743P` target.

The board comes pre-installed with an ArduPilot compatible bootloader, allowing
the loading of `*.apj` firmware files with any ArduPilot compatible ground
station. The bootloader is at the start of flash (first 128 kB); no separate
driver or DFU tool is needed.

## Note on IMU probe order

Both BOM variants share a single firmware. The IMU declaration order in the hwdef
is:

```text
adis16607 -> icm42688 -> icm45686 -> iim42653
```

The ADIS-16607 and the ICM-45686 sit behind the same chip select, so only one of
them is ever fitted. A failed probe does not take an instance number, which
means:

- tactical board (ADIS-16607 fitted): INS1 = ADIS-16607
- cost board (ICM-45686 fitted): INS1 = ICM-42688-P, INS2 = ICM-45686

As a consequence `INS_ENABLE_MASK` bit order follows the declaration order above,
not the resulting instance number.

## Note on ADIS-16607 synchronisation

The ADIS-16607 requires an external data-ready clock. On this board it is
generated on the **main board** by a 4.096 MHz oscillator feeding a 74HC4060
divider, giving 4 kHz on Q10, which reaches the sensor through the FPC as
`ADIS_SYNC`. The MCU does not drive this signal; it is declared as a sync input
in the hwdef.
