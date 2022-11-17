# Command Line Arguments

Below are the command line arguments that are available.

## [SOURCE]

The source item, device or file. This is the only required argument.

## [DESTINATION]

The destination, file or device. If left empty, G Manager will print to stdout.

## -b, --bytes

Return the data as bytes rather than readable. This is not a readable format, but it is portable between versions where the readable format may not be.

## -y, --overwrite

By default, G Manager will not overwrite a file if it already exists. This option will allow overwriting destination files.

## -m, --minified

By default, G Manager will return data readable with spaces and indents. This will return without any line breaks. Slightly smaller file.

## -n, --dry-run

This will skip actually writing to the device but will still do all validation checks. Good idea after you edit the file. This has no effect if the destination is a file.

## -f, --force

**NOT RECOMMENDED**

This will force write to the device, skipping all validation checks. 

## -l, --lenient

By default, readable file format is not portable between versions of G Manager. This will continue importing even in the case of a version mismatch. May not work correctly.

## -v, --verbose

Show more detailed output. Incompatible with `--quiet`

## -q, --quiet

Show no output. Incompatible with `--debug` and `--verbose`

## -d, --debug

Show debugging output (includes `--verbose` output so `--debug --verbose` is not necessary)

## --version

Print G Manager's current version and exit. This is the only time `SOURCE` is not required.

## --device [DEVICE]

Override the device settings from the `config.toml` file. Allows you to set the device to connect to here. Note that the device module must be relative to `app.devices` and you will need to provide it as `type.name` 

Example:

```bash
sudo python3 g-manager.py DEVICE data.json --device "mouse.G600"
```

Would look for a driver `G600` in directory `app/devices/mouse/G600.py`

## --config-file [FILE]

Use a different config file. This can be in either `TOML` or `JSON` format but should include all the options that are in the default `config.toml` file. If some are missing, reading and writing to the device may not work correctly.

---
