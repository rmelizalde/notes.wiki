Use case was setting a Win10 virtualbox machine.

[https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/)


In order to have it working

# Disable Secure boot

Otherwise, the vboxdrv cannot be loaded (sudo modprobe vboxdrv fails because missing module signature)

# Enable Virtualization technology in BIOS configuration
