# Zephyr Training Environment

Welcome to the Zephyr RTOS training! This repository uses Zephyr 4.2.0 and
Zephyr SDK 0.17.4. It includes a west manifest for fetching the required
Zephyr dependencies.

## Manifest Setup

Create a virtual environment.
Install west and initialize or update the workspace from the workspace root:

```sh
pip install west
west update
```

The manifest pins Zephyr to `v4.2.0` and places it, together with the selected
modules, under `deps/`.

## Zephyr SDK

Download and extract [Zephyr SDK 0.17.4](https://github.com/zephyrproject-rtos/sdk-ng/releases/tag/v0.17.4), then run:

```sh
cd zephyr-sdk-0.17.4
./setup.sh
```

Build the application with the native simulator:

```sh
west build -p always -b native_sim zephyr-course/app
```

then flash the application

```sh
west flash
```

After that, the following boot head should be shown:

![Successful boot header with OS version](assets/screenshots/boot_header_indicating_success.png)

---

## Custom boards

### Copy/Rename method

To complete the assignment 1 of the module 5, a custom board is created using the "Copy/Rename" method.
In my case, the custom board will be created based on the FRDM-RW612.
The custom board will be named as "MOD5-ASSGNMNT1".
To build the `app` for this method use

```sh
west build -b mod5_assgnmnt1 -p app
```

and to flash simply use

```sh
west flash
```

Remark: for other boards such as the the FRDM-MCXA159, the flash operation requires `LinkServer`. Therefore, first install it and then ensure that is in the PATH.
As an example, if the `LinkServer` executable is in `/usr/local/LinkServer`, then:

```sh
export PATH=$PATH:/usr/local/LinkServer
```

### From Scratch method

To complete the assignment 2 of the module 5, a custom board is created using the "From Scratch" method.
In my case, the custom board will be created based on the FRDM-RW612.
The custom board will be named as "MOD5-ASSGNMNT2".
To build the `app` for this method use

```sh
west build -b mod5_assgnmnt2 -p app
```

and to flash simply use

```sh
west flash
```

Remark: for other boards such as the the FRDM-MCXA156, the flash operation requires `LinkServer`. Therefore, first install it and then ensure that is in the PATH.
As an example, if the `LinkServer` executable is in `/usr/local/LinkServer`, then:

```sh
export PATH=$PATH:/usr/local/LinkServer
```

To see console messages printed from the board there are various ways.
One of the simplest is to ensure that the linux user account has the correct privileges and then:

- install the "Serial Monitor" extension `ms-vscode.vscode-serial-monitor`
- select the port. Example: `/dev/ttyACM0`
- select the baudrate. Example `1152000`

In this case, the "Board Initialized" message can be seen:

![Board setup](assets/screenshots/board_initialized_message.png)

Another way to communicate with the board is to use `minicom`. This utility can be installed natively only on Linux.
Then, simply open a terminal and then:

```bash
minicom -D /dev/tty<add here the device name> --color=on
```

## Custom shell commands

```bash
l7_custom_shell_cmds fetch l6task1_sensor
l7_custom_shell_cmds read l6task1_sensor
l7_custom_shell_cmds info l6task1_sensor
l7_custom_shell_cmds set l6task1_sensor <value in range [0-3]>
```

## Open questions

- Custom driver implementation
  - in the lecture: the `yaml` file inside the `dts/bindings` did **not** inlcude the `sensor-device.yaml`
  - in the live meeting on the same topic: the `yaml` file inside the `dts/bindings` **did** include the `sensor-device.yaml`, as shown in the screenshot below:
![dts_binding](assets/screenshots/dts_binding_aht10.png)

## My Question on testing language support in VS Code

- what is a good VS code config for also having language support in tests as well?
- in the `twister-out` there is also a `compile_commands.json` file that somehow should be taken into account, right?

## My Question on using Gtest with Ztest in parallel

- isolate different modules to be tested with different tests
- can they co-exist?

## My Question on using C++ with Zephyr

- how easy it is to do so?
- does it make sense to create an abstraction layer around Zephyr's API calls?
- does it make sense to create wrappers for services such as logging?
- any tips?

## My question on using different Zephyr config for debug and release config

- how to structure a project for production-grade firmware?
- in my notes I found:
  Instead of creating different Kconfig overlays for debug and release/production code, it is better to actually use the **snippets** feature. This allows to have extra overlay on the `prj.conf`
  Kconfig overlays can be used for simulation / testing, etc
- any example / reference?

## TODO

- transfer useful knowledge about scripts!

## Further resources

- [Getting Started Guide - Zephyr 4.2.0 documentation](https://docs.zephyrproject.org/4.2.0/develop/getting_started/index.html)
