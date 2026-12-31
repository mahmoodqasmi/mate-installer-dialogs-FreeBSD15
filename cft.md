# Call for testing: Mate installation script

The purpose of this script is to install and configure a graphical environment
that starts automatically after reboot.
At the moment, development is focused on: GPU, Xorg, MATE Desktop, and LightDM.
Additional options may be added in the future.

**This script is still experimental, participate only if you are familiar with
configuring and using FreeBSD.**


### Testing after installation (Live CD)

1. Install FreeBSD. You may choose pkgbase (select `[X] base`) or distribution
   extraction.
2. On the final screen, select “LIVE CD”.
3. Run the following commands:
```
# fetch https://github.com/mahmoodqasmi/mate-installer-dialogs-FreeBSD15/raw/refs/heads/main/desktop
# chmod +x desktop
# ./desktop
```

### Testing on an installed system

Just run the following commands:
```
# fetch https://github.com/mahmoodqasmi/mate-installer-dialogs-FreeBSD15/raw/refs/heads/main/desktop
# chmod +x desktop
# ./desktop
```

### Testing warning

 - If the script is executed multiple times, it could duplicate configuration
   entries in `/etc/rc.conf` and `/boot/loader.conf`.
 - The script currently does not check whether options are already enabled.

After installation, please manually verify both configuration files.
This limitation will be addressed when the script is updated for integration
with bsdinstall.

## Reporting

I am particularly interested in:

 - NVIDIA Optimus with recent GPUs, as I do not own a recent laptop with this
   hardware.
   [My laptop](https://wiki.freebsd.org/Laptops/Acer_Aspire_5742G) with NVIDIA
   Optimus dates back to 2011.
 - Systems with non-amd64 architectures.

### Successful test

If your test is successful, please add an entry to the table below by submitting a
[Pull Request on GitHub](https://github.com/mahmood/mate-installer-dialogs/pulls)

 - FreeBSD Version: output of `uname -rK` and real hardware or virtual machine.
 - GPU: `pciconf -lv | grep -A 4 vga` and `fwget -nq | grep gpu`
 - Driver: selected GPU item in the radiolist dialog (AMD, Intel, nvidia-drm-kmod, nvidia-driver-XYZ, etc.)  
 - Notes: optional.

| FreeBSD Version | GPU | Driver | Notes |
| --------------- | --- | ------ | ----- |
|                 |     |        |       |
|                 |     |        |       |
|                 |     |        |       |

### Failed test

If the test fails, please report the issue with a detailed description.
You can submit a new issue on either
[GitHub](https://github.com/mahmoodqasmi/mate-installer-dialogs/issues).

## Thank you in advance for your report!

