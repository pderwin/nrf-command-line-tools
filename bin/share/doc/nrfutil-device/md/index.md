nrfutil-device documentation
============================

device
======

Use the `nrfutil device` command to perform a series of device
operations, such as listing connected devices or programming them. The
tool is meant for use with Nordic Semiconductor Development Kits (DKs),
prototyping platforms, and dongles.

See the
[device](https://docs.nordicsemi.com/bundle/nrfutil/page/nrfutil-device/nrfutil-device.html)
command section on the TechDocs platform for complete documentation.

**Note:** If you are working on Linux, you need [nrf-udev
installed](https://docs.nordicsemi.com/bundle/nrfutil/page/guides/installing.html)
to use the `device` command. You can also check the installation rules
by running `nrfutil device --help-install-udev-rules` after you have
[installed the device
command](https://docs.nordicsemi.com/bundle/nrfutil/page/guides/installing_commands.html).

Syntax
------

This list does not include experimental commands. To see the complete
list of subcommands and available options, run `nrfutil device --help`.

### Traits

A device trait is a general property or capability a device has. All
devices are annotated with traits, which are used to determine whether a
device supports a given device operation or programming method.

Examples:

-   `mcuboot` trait: The device has support for programming over
    MCUboot.
-   `jlink` trait: The device has a J-Link probe and supports operations
    like `erase`, `recover`, ...
-   `serialPorts` trait: The device has serial ports.

See the help for `--traits` (for example in
`nrfutil device list --help`) for the full list of available traits and
their descriptions.

### Detection options

Detection options are flags available for the `device` command and its
subcommands.`<br/>`{=html} You can use detection options to specify how
nRF Util commands should behave when interacting with a device, for
example to narrow down the results of a command.

The following table lists the detection options available for the
`device` command and its subcommands:

-   `--family`: Set the expected device family for the automatic device
    detection.`<br/>`{=html} For example, if you use `--family nrf52`
    with the `nrfutil device program` command, the command will return
    an error if the connected device does not belong to the nRF52 Series
    family.
-   `--x-sdfw-variant` (nRF54H20 only): Indicate to nRF Util the Secure
    Domain Firmware (SDFW) variant that is running on the nRF54H20
    device.`<br/>`{=html} By default, nRF Util assumes that the device
    is running the IronSide Secure Enclave. If the device is running a
    different variant, for example SUIT, you can use the command
    `nrfutil device recover --x-sdfw-variant suit` to inform nRF Util
    about this. You can also set the dedicated
    [`NRFUTIL_DEVICE_SDFW_VARIANT` environment
    variable](../guides/environment_variables.md#device-command) for a
    permanent override. This affects nRF Util's behavior when recovering
    the nRF54H20 device.
-   `--x-force-device`: Override automatic device identification with a
    device name from the internal database.`<br/>`{=html} The option is
    case-insensitive. It ignores hardware registers used for automatic
    detection. Use it only when automatic identification fails and you
    are certain the name matches the connected device. A mismatch can
    brick the device.`<br/>`{=html} For example
    `nrfutil device recover --x-force-device nRF54H20` selects the
    latest known hardware revision for nRF54H20, skips reading the
    hardware registers normally used to identify the device, and runs
    the recovery operation.

Basic usage examples
--------------------

Here are some basic usage examples of the `device` command:

-   Check the version information for your installed device command.
    This also shows your installed J-Link version:

        nrfutil device --version

    Output example: ``{=html} \`\`\` nrfutil-device 2.19.4 (ae7891d
    2026-06-30) commit-hash: ae7891dd1b346c405d104061a4f18a8f4f897635
    commit-date: 2026-06-30 host: x86\_64-pc-windows-msvc
    build-timestamp: 2026-06-30T13:57:36.795385810Z classification:
    nrf-external

    Detected SEGGER J-Link version: JLink\_V9.24a \`\`\`

-   List all devices connected to the computer:

        nrfutil device list

    Output example for a device with the `1050263579` serial number:
    \`\`\` 1050263579 Product J-Link Board version PCA10056 Ports COM3,
    vcom: 0 COM4, vcom: 1 Traits devkit, jlink, seggerUsb, serialPorts,
    usb

    Found 1 supported device \`\`\`

-   List all devices with a SEGGER J-Link on-board debugger:

        nrfutil device list --traits seggerUsb

-   Program the device with the serial number `1050263579`:

        nrfutil device program --serial-number 1050263579 --firmware path_to_some_firmware.hex

-   Program all devices with a Nordic DFU trigger interface:

        nrfutil device program --traits nordicDfu --firmware path_to_some_dfu_package.zip
