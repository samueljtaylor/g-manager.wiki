# Basic Usage

In it's most basic form, G Manager behaves like the copy command requiring a `SOURCE` and an optional `DESTINATION` argument.

G Manager provides a `device_accessor` key that will allow either the `SOURCE` or `DESTINATION` to be the desired device. By default this is `'DEVICE'` but that can be changed in the [configuration options](Config-Options.md).

> A note about accessing the device directly:
>
> When either reading or writing from the device, you'll need elevated permissions. You'll either need to run 
> the command with `sudo` or run your command prompt as Administrator on Windows.

## Before Starting

G Manager provides a config file `config.toml` in the root directory that points to the name and type of the device you'll be connecting to. By default it's a Logitech G600 mouse, you'll need to change these options to your device.

`config.toml`:

```toml
[device]
name = "G600"
type = "mouse"
```

Note that the name of the device must be the module and class name of the driver and the type is the submodule of `app.devices` 

If you take a look in the `app/devices` folder you'll see the available drivers. `mouse` is the subdirectory, `G600` is the file name and the class name in that file that provides the necessary information to connect and read from the device.

## Some Examples

The following examples are assuming you're running a Mac or Linux machine, if you're using Windows, simply remove the `sudo` from any command that has it and ensure you're running command prompt as Administrator.

> **Remember:**
> 
> If you're using `pipenv` you'll need to take any command here as `pipenv run [COMMAND]`
> 
> The only exception is if there's a `sudo` that will go first. `sudo pipenv run [COMMAND]`


**Print the device data to the screen**

Without a `DESTINATION` argument, G Manager will print the output to the screen.

```bash
sudo python3 g-manager.py DEVICE
```

**Save the device data to a file**

The data is saved as JSON so the file name should end with `.json`

```bash
sudo python3 g-manager.py DEVICE device-data.json
```

**Save the file data to the device**

This will take your changes from the file and save them to the device

```bash
sudo python3 g-manager.py device-data.json DEVICE
```

---

Next let's go over some other options.

[Command Line Arguments](Command-Line-Arguments.md)