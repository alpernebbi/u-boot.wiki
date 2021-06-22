==============================
Reading U-Boot logs from Linux
==============================

U-Boot messages do get printed to the screen, but it's still useful to
have them in text form after a boot. We can access them by making U-Boot
buffer them to a memory location, marking those memory addresses as
reserved so Linux doesn't discard them, and reading this memory range
from userspace.

Buffering U-Boot logs
=====================

Apply the following diff to U-Boot so all messages get buffered:

.. code:: diff

    diff --git a/common/console.c b/common/console.c
    index 3348436da6f7..2623d36633c0 100644
    --- a/common/console.c
    +++ b/common/console.c
    @@ -555,6 +555,7 @@ void putc(const char c)

            if (gd->flags & GD_FLG_DEVINIT) {
                    /* Send to the standard output */
    +               pre_console_putc(c);
                    fputc(stdout, c);
            } else {
                    /* Send directly to the handler */
    @@ -606,6 +607,7 @@ void puts(const char *s)

            if (gd->flags & GD_FLG_DEVINIT) {
                    /* Send to the standard output */
    +               pre_console_puts(s);
                    fputs(stdout, s);
            } else {
                    /* Send directly to the handler */

Then set the following configs in your board's defconfig::

    CONFIG_PRE_CON_BUF_ADDR=0xe0000000
    CONFIG_PRE_CON_BUF_SZ=1048576

This can store up to 1MiB of logs, though they get overwritten at higher
log levels. I tried higher buffer sizes (and chose memreserve with that
in mind), but my board resets immediately with
`CONFIG_PRE_CON_BUF_SZ=2097152`.


Protecting the buffer from Linux
================================

Add the following to your device's device-tree file, and boot with that.
Decompiling and recompiling a dtb file with dtc works fine.

.. code:: devicetree

    /memreserve/        0x00000000e0000000 0x0000000001000000;

I don't know how to do this on non-devicetree systems.


Reading memory from userspace
=============================

By default, most Linux distributions don't allow userspace processes
access raw memory. Compile a custom kernel with `CONFIG_STRICT_DEVMEM`
disabled, boot it, and run this python script as *root*:

.. code:: python3

    # /usr/bin/env python3

    # Need root access to open /dev/mem
    with open('/dev/mem', 'r') as mem:
        mem.seek(0xe0000000)
        log = mem.read(0x01000000).rstrip('\x00').splitlines()

    print(*log, sep='\n')

which gets U-Boot messages from memory, similar to::

    U-Boot 2020.10-00492-g84fd7afbac (Oct 06 2020 - 21:20:34 +0300)

    Model: Google Kevin
    DRAM:  3.9 GiB
    Cannot find regulator pwm init_voltage
    MMC:   mmc@fe320000: 1, sdhci@fe330000: 0
    In:    cros-ec-keyb
    Out:   vidconsole
    Err:   vidconsole
    Model: Google Kevin
    Net:   No ethernet found.
    Hit any key to stop autoboot:  0

    [...]

    Starting kernel ...

