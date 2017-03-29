A summary of common problems that can occur when flashing devices and what to do

# Common problems by device

## Raspberry Pi

## Edison

### 

### Edison is not detected
- Some USB cables are only capable of charging. Make sure the USB cable you are using is capable of carrying data also.

### Cannot connect to edison
- You need to make sure you can interface with edison. Iotit will try to do this automatically if you choose `Default` when setting device configurations and selecting the correct interface (iotit will suggest what it thinks is the correct interface).

   ```
   [1] Default
   [2] Enter IP
   ```

   However, if you choose to enter the ip you may need to run this command first `sudo ifconfig {interface} 192.168.2.2`

   If this still does not work then you may need to reboot your computer.

## Beaglebone

## Nano Pi