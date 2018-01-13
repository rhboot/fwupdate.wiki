This page explains how to recover if your laptop is stuck booting into `fwupdate` with a `no updates to process` error message.

Specifically, the error is the following:

```
found update fwupdate-49w03513-7afe-49a-9d03-89e5ba1da865-0
fwupdate: No updates to process. Called in error?
start_image() returned Invalid Parameter
```

After a few seconds, it shows another screen:

```
No bootable devices found.
Press F1 key to retry boot.
Press F2 key to reboot into setup.
Press F5 key to run onboard diagnostics.
```

# Help, I've got this issue too and I can't boot!

There are two ways to fix this:

1. Go into the uefi/bios settings and remove all boot options. If no boot options are present, uefi will start the default option, which should be your OS (specifically grub, the bootloader of your os).

2. Go into the uefi/bios settings and manually add `grub64.efi` as a boot option. This might require disabling secure boot.

**Picture walkthrough:**

This is a picture walkthrough for option 2, manually adding grub as boot option, tested in Ubuntu 17.10.

When you see this message, press <kbd>F2</kbd> to enter the UEFI/BIOS setup.

<img src="https://user-images.githubusercontent.com/1492981/32445401-e149975e-c305-11e7-9b1c-0e0d800bb022.jpg" width="400">


Once in the setup, go to `general > Boot Sequence`.

<img src="https://user-images.githubusercontent.com/1492981/32445409-e5f482fa-c305-11e7-82b0-3dc19146eb08.jpg" width="400">

Click `Add boot option`.

<img src="https://user-images.githubusercontent.com/1492981/32445424-ef94c982-c305-11e7-8513-8b7ff2fda81e.jpg" width="400">

Call the boot option "Ubuntu" and click the three dots behind "filename".

<img src="https://user-images.githubusercontent.com/1492981/32445113-19ee5348-c305-11e7-8282-89992ca54441.jpg" width="400">

Choose the "grubx64.efi" file, click OK and add the boot option.

<img src="https://user-images.githubusercontent.com/1492981/32445124-2389ba32-c305-11e7-973c-3f92bbc41b09.jpg" width="400">

Now use the arrows to put the "Ubuntu" boot option to the top.

<img src="https://user-images.githubusercontent.com/1492981/32445261-7641438a-c305-11e7-9a9e-330824733938.jpg" width="400">

Save and exit, reboot and Ubuntu boots as normal!