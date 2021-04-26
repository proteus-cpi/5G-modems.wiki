
Ubuntu  18.04 LTS x86_64 server

```
[36466.538329] usb 3-7: new high-speed USB device number 41 using xhci_hcd
[36466.688808] usb 3-7: New USB device found, idVendor=1e2d, idProduct=00b3, bcdDevice= 4.14
[36466.688811] usb 3-7: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[36466.688814] usb 3-7: Product: Cinterion PID 0x00B3 USB Mobile Broadband
[36466.688816] usb 3-7: Manufacturer: Cinterion
[36466.688818] usb 3-7: SerialNumber: 66a2a3a5
[36466.698616] option 3-7:1.0: GSM modem (1-port) converter detected
[36466.698778] usb 3-7: GSM modem (1-port) converter now attached to ttyUSB0
[36466.726813] cdc_mbim 3-7:1.1: setting rx_max = 16384
[36466.727267] cdc_mbim 3-7:1.1: cdc-wdm2: USB WDM device
[36466.727620] cdc_mbim 3-7:1.1 wwan0: register 'cdc_mbim' at usb-0000:00:14.0-7, CDC MBIM, 5e:bf:0c:a6:63:97
[36466.728477] option 3-7:1.4: GSM modem (1-port) converter detected
[36466.728622] usb 3-7: GSM modem (1-port) converter now attached to ttyUSB1
[36466.760943] cdc_mbim 3-7:1.1 wwp0s20u7i1: renamed from wwan0
```

## Jetson Nano

On 18.04 LTS Jetson

```
[ 1162.188614] tegra-xusb 70090000.xusb: exiting ELPG
[ 1162.194637] tegra-xusb 70090000.xusb: Firmware timestamp: 2019-10-17 15:58:59 UTC, Version: 50.25 release
[ 1162.195212] tegra-pmc: PMC tegra_pmc_utmi_phy_disable_sleepwalk : port 0
[ 1162.195393] tegra-pmc: PMC tegra_pmc_utmi_phy_disable_sleepwalk : port 1
[ 1162.195570] tegra-pmc: PMC tegra_pmc_utmi_phy_disable_sleepwalk : port 2
[ 1162.196589] tegra-xusb 70090000.xusb: exiting ELPG done
[ 1162.199222] usb usb1: usb_suspend_both: status 0
[ 1162.413176] usb 2-1.1: new SuperSpeed USB device number 4 using tegra-xusb
[ 1162.444161] usb 2-1.1: New USB device found, idVendor=1e2d, idProduct=00b3
[ 1162.444214] usb 2-1.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 1162.444252] usb 2-1.1: Product: Cinterion PID 0x00B3 USB Mobile Broadband
[ 1162.444288] usb 2-1.1: Manufacturer: Cinterion
[ 1162.444323] usb 2-1.1: SerialNumber: 66a2a3a5
[ 1162.484783] cdc_mbim 2-1.1:1.1: setting rx_max = 16384
[ 1162.487581] cdc_mbim 2-1.1:1.1: cdc-wdm0: USB WDM device
[ 1162.488447] cdc_mbim 2-1.1:1.1 wwan0: register 'cdc_mbim' at usb-70090000.xusb-1.1, CDC MBIM, be:67:63:a5:aa:f0
[ 1162.489782] option 2-1.1:1.4: GSM modem (1-port) converter detected
[ 1162.490229] usb 2-1.1: GSM modem (1-port) converter now attached to ttyUSB0

```

The ttyUSB1 port is not enabled!

```
root@jetson-nano:~# lsmod
Module                  Size  Used by
cdc_mbim                9413  0
option                 45220  0
cdc_wdm                18279  2 cdc_mbim
usb_wwan               14340  1 option
fuse                  121035  3
bnep                   19334  2
zram                   30073  4
overlay                55209  0
userspace_alert         6761  0
nvgpu                1737128  33
spidev                 14763  0
bluedroid_pm           16187  0
ip_tables              21421  0
x_tables               38144  1 ip_tables
```

```
root@jetson-nano:~# ls -l /dev/ttyUSB?
crw-rw---- 1 root dialout 188, 0 Apr 26 11:12 /dev/ttyUSB0
```

