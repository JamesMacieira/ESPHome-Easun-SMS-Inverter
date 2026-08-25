# ESPHome Easun SMS Inverter

![Easun SMS inverter](images/Easun%20SMS%206.5KP.jpg)

Native [ESPHome](https://esphome.io/) packages for Easun SMS hybrid inverters
that use the CVTE Modbus RTU protocol. They expose the inverter directly to
Home Assistant, with no cloud service required.

The packages were developed from Easun's supplied register map and validated
on real hardware.

## Supported models

| Status | Model |
| --- | --- |
| Validated | Easun SMS-6.2KP-W |
| Under validation | Easun SMS-6.5KP-W-E |

Other CVTE-based Easun SMS models may work, but please treat them as
**untested** until confirmed by an owner.

## Choose a package

| Package | Intended use | Contents |
| --- | --- | --- |
| [`easun_sms_lite.yaml`](easun_sms_lite.yaml) | Normal Home Assistant use | Around 60 core entities and common settings |
| [`easun_sms.yaml`](easun_sms.yaml) | Advanced users and development | Full register map, diagnostics and all documented controls |

For a first installation, use **Lite**. The Full package includes factory and
engineering controls that can affect inverter operation.

## Requirements

- An ESP32 connected to the inverter's RS-232 interface (the supplied
  examples use the USB-A RS-232 port).
- ESPHome 2024.6.0 or later.
- Home Assistant with the ESPHome integration, if you want entities in Home
  Assistant.

> [!WARNING]
> Use the correct serial interface and voltage levels for your inverter and
> adapter. Do not connect a 5 V UART signal directly to an ESP32 GPIO.

## Installation

Start with [`examples/easun-65kp-lite.yaml`](examples/easun-65kp-lite.yaml).
It is a complete ESPHome configuration: set your Wi-Fi and API credentials,
confirm the pins and board, then install it as usual from ESPHome.

To add the package to an existing configuration, it needs `uart_0`,
`modbus_0`, and `sms_0` IDs. This is the minimum transport configuration:

```yaml
uart:
  id: uart_0
  tx_pin: GPIO16
  rx_pin: GPIO17
  baud_rate: 9600
  parity: NONE
  stop_bits: 1

modbus:
  id: modbus_0
  uart_id: uart_0
  send_wait_time: 250ms

modbus_controller:
  - id: sms_0
    address: 0x01
    modbus_id: modbus_0
    update_interval: 2s
    command_throttle: 150ms

packages:
  easun_sms:
    url: https://github.com/JamesMacieira/ESPHome-Easun-SMS-Inverter
    files:
      - easun_sms_lite.yaml
    ref: main
    refresh: 1d
```

For the complete package, replace `easun_sms_lite.yaml` with `easun_sms.yaml`.
The full examples are available at
[`examples/easun-65kp.yaml`](examples/easun-65kp.yaml) and
[`examples/easun-65kp-lite.yaml`](examples/easun-65kp-lite.yaml).

### First connection

1. Keep `logger.baud_rate: 0`, otherwise ESPHome logging uses the same serial
   port as Modbus.
2. Flash the device and check the ESPHome logs for Modbus responses.
3. Confirm that the read-only entities report sensible values before changing
   any setting.
4. Add the device to Home Assistant through the ESPHome integration.

## Safety and write controls

Both packages contain writable settings. Lite is deliberately limited to
everyday configuration; Full exposes every documented writable register,
including calibration, factory and engineering settings.

The inverter permits one settings write per transaction and requires at least
500 ms between writes. Do not change multiple controls at once in Home
Assistant automations. Only change a setting when you understand its effect
and have recorded the existing value.

## What's included

- PV, battery, grid, load, inverter and temperature telemetry
- Daily energy and operating counters
- Home Assistant diagnostic entities
- Alarm and fault decoding
- Modbus read and write support
- Manufacturer register-map documentation in [`docs/`](docs/)

## Troubleshooting

- **No values / timeouts:** check TX/RX wiring, ground, 9600 baud, Modbus
  address `0x01`, and that the inverter interface is awake.
- **ESP32 restarts or gibberish in logs:** ensure logging is disabled on the
  Modbus UART with `logger.baud_rate: 0`.
- **A setting does not take effect:** wait before retrying and avoid parallel
  writes; some settings are model- or firmware-specific.

When reporting an issue, include the inverter model, firmware version, ESPHome
version, the register or entity involved, and a redacted log excerpt.

## Contributing

Additional model validation, firmware differences and corrections are very
welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the information that makes
a report actionable.

## License

Released under the [MIT License](LICENSE).
