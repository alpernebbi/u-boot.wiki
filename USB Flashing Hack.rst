==============================
Auto-flashing SPI ROM from USB
==============================

Although it's always possible to use an external programmer to rewrite
the firmware, I dislike opening up my chromebook every time I want to
test U-Boot and return to depthcharge.

It's possible to easily rewrite the SPI flash from Linux with a single
command, but it's not as simple to do from U-Boot. It's necessary to
carefully issue several commands to initialize devices, load files to
memory, and write the image from memory to SPI flash. This can be easily
done wrong, and might be impossible if display/keyboard stops working.

Instead, this can be automated by a script. `Tow-Boot`_ (a U-Boot
distribution) has implemented an `spi-installer`_, which I've isolated
and modified as the below script:

.. code:: bash

    echo
    echo ==================
    echo Firmware installer
    echo ==================
    echo

    new_firmware_addr_r=$kernel_addr_r
    old_firmware_addr_r=$ramdisk_addr_r
    firmware_size=0x800000
    firmware_path=/boot/flash.rom

    echo "devtype = $devtype"
    echo "devnum = $devnum"
    echo "distro_bootpart = $distro_bootpart"

    echo ""
    echo ":: Starting flash operation"

    echo ""
    echo "-> Initializing SPI Flash subsystem..."
    if sf probe; then

      echo ""
      echo "-> Reading Flash content..."
      if sf read $old_firmware_addr_r 0 $firmware_size; then

        echo ""
        echo "-> Printing first 0x100 bytes of old firmware..."
        md.b $old_firmware_addr_r 0x100

        echo ""
        echo "-> Reading new firmware from storage..."
        if load $devtype $devnum:$distro_bootpart $new_firmware_addr_r $firmware_path; then

          echo ""
          echo "-> Printing first 0x100 bytes of new firmware..."
          md.b $new_firmware_addr_r 0x100

          echo ""
          echo "-> Checking file sizes (0x$filesize vs $firmware_size)..."
          if test 0x$filesize -eq $firmware_size; then

            echo ""
            echo "-> Writing new firmware to SPI Flash..."
            if sf update $new_firmware_addr_r 0x0 $firmware_size; then

              echo ""
              echo "I: Flashing seems to have been successful!"
              echo "   Resetting in 30 seconds..."
              sleep 30
              reset

            # sf update
            else
              echo "E: Error flashing new firmware to SPI Flash."
              echo "   Rebooting now may fail."
            fi

          # filesize test
          else
              echo "E: File to flash not same size as hardcoded firmware size."
              echo "   Rebooting should be safe, nothing was done."
            fi

        # load flash.rom
        else
          echo "E: Error reading new firmware from storage."
          echo "   Rebooting should be safe, nothing was done."
        fi

      # sf read
      else
        echo "E: Error reading current firmware."
        echo "   Rebooting should be safe, nothing was done."
      fi

    # sf probe
    else
      echo "E: Running `sf probe` failed unexpectedly."
      echo "   Rebooting should be safe, nothing was done."
    fi

    echo ""
    echo "Pressing Ctrl-C now will try to boot with other devices,"
    echo "and maybe fall back to a prompt if nothing works."
    echo "Sleeping for a long time..."
    sleep 3600

After making a `flash.cmd` file with the above script, we can pack
it as a uImage:

.. code:: bash

    mkimage -C none -A arm64 -T script -d flash.cmd flash.scr

And put that as a `/boot/boot.scr` file along with the file we want to
flash as `/boot/flash.rom` in a partition that U-Boot can read. The
partition must be marked as "Legacy Bootable", but must not contain an
`extlinux.conf` as that is preferred over `boot.scr`.

Then, as U-Boot tries to boot using its `distro-boot`_ mechanism, it can
reach this disk/partition and execute the script above, automatically
flashing the file we want to the SPI flash.

.. _Tow-Boot: https://github.com/Tow-Boot/Tow-Boot/
.. _spi-installer: https://github.com/Tow-Boot/Tow-Boot/blob/dde9782f1fcb36d60c73f4078ee9c018c9ea9f36/support/builders/spi-installer/default.nix
.. _distro-boot: https://source.denx.de/u-boot/u-boot/-/blob/0a50b3c97b3408e52589d873d4c7b54ad365a76c/doc/README.distro
