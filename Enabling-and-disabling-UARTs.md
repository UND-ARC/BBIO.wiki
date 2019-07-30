By default, the UARTs on the BBE are not enabled.  The device has 4 UARTs that can be enabled with pinmux settings, found in `/boot/uEnv.txt`:

To enable all of them, first disable the HDMI ports & enable the UART ports:

```
cape_disable=bone_capemgr.disable_partno=BB-BONELT-HDMI,BB-BONELT-HDMIN
cape_enable=bone_capemgr.enable_partno=BB-UART1,BB-UART2,BB-UART4,BB-UART5
```

Then load the device tree overlays:

```
uboot_overlay_addr0=/lib/firmware/BB-UART1-00A0.dtbo
uboot_overlay_addr1=/lib/firmware/BB-UART2-00A0.dtbo
uboot_overlay_addr2=/lib/firmware/BB-UART4-00A0.dtbo
uboot_overlay_addr3=/lib/firmware/BB-UART5-00A0.dtbo
```

If you only need one UART enabled, then simply replace the enable setting with the one you want (e.g. `cape_enable=bone_capemgr.enable_partno=BB-UART4`) and only load the appropriate DTBO file.  Note that you do not have to bind UART1 to address 0 and same for the others.

This information was stolen from [this StackOverflow answer](https://stackoverflow.com/a/46467408/4612410) -- credit to Serg Stetsuk.

It should be noted that I was able to enable and use as a test the UART4 port with a GPS chip by only adding the DTBO file without enabling the `capemgr` setting.

Remember that you cannot simply **add** these lines if they are already present -- having multiple overlays at the same addresses will cause conflict and possibly undefined (bad) behavior.

# Disabling UART ports

To disable a UART port, simply remove all applicable settings from the `/boot/uEnv.txt` file, effectively reversing the steps to enable it.