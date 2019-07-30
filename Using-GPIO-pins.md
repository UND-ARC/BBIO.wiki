The BeagleBone Enhanced has 19 GPIO pins available for use at any time and more if pinmuxes are set correctly.  There are 4 "gpiochips", i.e. devices that control the pins.

Each pin can be in one of two modes: input or output.  In input mode, the pins act as digital inputs and accept a 0 (ground state) or 1 (powered @ ??V).  In output mode, the pins can be set to a 0 (ground state) or a 1 (powered @ ??V) state.

The interface can be found in `/sys/class/gpio/<gpio-pin-id>/` for each respective pin.  Example names could be `gpio66` or `gpio65` in place of `<gpio-pin-id>`.

In each device folder, there are several key files whose meaning & permissions change with respect to pin mode.

In input mode, they are:

| Filename | Permissions | Meaning | Allowed values | Example usage |
| --------- | ----------- | ------- | -------------| ------------- |
| `direction` | `-rw-rw-r--` | Pin mode | `in` or `out` | `# echo in > direction` sets pin to input mode |
| `value` | `-rw-rw-r--` | Input value | `0` or `1` | `# cat value` gets the pin value |

In output mode, they are:

| Filename | Permissions | Meaning | Allowed values | Example usage |
| --------- | ----------- | ------- | -------------| ------------- |
| `direction` | `-rw-rw-r--` | Pin mode | `in` or `out` | `# echo out > direction` sets pin to output mode |
| `value` | `-rw-rw-r--` | Output value | `0` or `1` | `# echo 1 > value` sets the pin high |

There are more files in each GPIO directory, however I don't understand them enough to document here.  The full listing for `gpio13` is given below:

```bash
root@beaglebone:/sys/class/gpio# ls -lahH gpio13
total 0
drwxrwxr-x 3 root gpio    0 Jul 30 02:23 .
drwxrwxr-x 4 root gpio    0 Jul 30 02:23 ..
-rw-rw-r-- 1 root gpio 4.0K Jul 30 02:23 active_low
lrwxrwxrwx 1 root gpio    0 Jul 30 02:24 device -> ../../../gpiochip0
-rw-rw-r-- 1 root gpio 4.0K Jul 30 02:23 direction
-rw-rw-r-- 1 root gpio 4.0K Jul 30 02:23 edge
-r--r--r-- 1 root gpio 4.0K Jul 30 02:23 label
drwxrwxr-x 2 root gpio    0 Jul 30 02:23 power
lrwxrwxrwx 1 root gpio    0 Jul 30 02:24 subsystem -> ../../../../../../../class/gpio
-rw-rw-r-- 1 root gpio 4.0K Jul 30 02:23 uevent
-rw-rw-r-- 1 root gpio 4.0K Jul 30 02:49 value
```