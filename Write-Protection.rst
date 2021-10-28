=========================
Firmware write-protection
=========================

Chrome OS devices have the SPI flash chip partially `write-protected`_
by default, but thankfully the write-protection can be disabled by the
device owners. How to do so depends on the board.

Read `MrChromebox's wiki`_ for the general idea. This page tries to list
things specific to boards and skips general details.

.. _write-protected: https://chromium.googlesource.com/chromiumos/docs/+/HEAD/write_protection.md
.. _MrChromebox's wiki: https://wiki.mrchromebox.tech/Firmware_Write_Protect


Gru-kevin write-protect screw
=============================

On gru-kevin, hardware write-protect is asserted by one of the screws
that hold the motherboard and the heatpipe together. It's the one
closest to the `servo debug header`_ pins (see picture at link), but
it's only removable from the other side of the motherboard, so you would
first need to take the board out completely.

You might want to watch a `chromebook kevin disassembly`_ video to see
how to remove the motherboard, but you don't need to remove the display
panel despite what that video says.

Once the WP screw is removed you should see the distinct pads that it
shorts together, I covered them up with electrical tape so write-protect
doesn't get accidentally enabled and make me do all that work again.

.. _servo debug header: https://chromium.googlesource.com/chromiumos/third_party/hdctools/+/HEAD/docs/servo_micro.md#use
.. _chromebook kevin disassembly: https://youtube.com/watch?v=AW_6ZPhacgM


Gru-kevin SPI flash chip
========================

The SOIC8 chip between the heatpipe and the battery is the one for
system firmware. On my board it's a `Gigadevice GD25LQ64CSIG`_, which
runs at **1.8V**. If you intend to use an external programmer make sure
it's compatible with this voltage level.

Also double check that the WP pin is pulled high if you are unable to
disable write-protect, e.g. one cheap 1.8V adapter I used doesn't
connect the WP pin to anything.

.. _Gigadevice GD25LQ64CSIG: https://www.gigadevice.com/flash-memory/gd25lq64c/
