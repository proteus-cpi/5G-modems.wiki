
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

```
root@ubuntu1804:~/bin# ifconfig -a
docker0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 172.17.0.1  netmask 255.255.0.0  broadcast 172.17.255.255
        ether 02:42:94:d8:3d:66  txqueuelen 0  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

enp6s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.224  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 fe80::45ef:dbae:3c4:e025  prefixlen 64  scopeid 0x20<link>
        ether 1c:fd:08:70:09:2d  txqueuelen 1000  (Ethernet)
        RX packets 9279811  bytes 13480814184 (13.4 GB)
        RX errors 3  dropped 0  overruns 0  frame 2
        TX packets 3160488  bytes 256451335 (256.4 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device memory 0xfb300000-fb3fffff  

enp7s0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 0a:e0:af:d1:1d:93  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 5654  bytes 732445 (732.4 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 5654  bytes 732445 (732.4 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wlp8s0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 78:2b:46:4f:d8:37  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wwp0s20u5i1: flags=4226<BROADCAST,NOARP,MULTICAST>  mtu 1500
        ether ea:f0:f6:a3:3c:0c  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

```
root@ubuntu1804:~/bin# lsmod
Module                  Size  Used by
cdc_mbim               20480  0
cdc_wdm                24576  2 cdc_mbim
cdc_ncm                36864  1 cdc_mbim
option                 61440  0
usbnet                 45056  2 cdc_mbim,cdc_ncm
usb_wwan               24576  1 option
mii                    16384  1 usbnet
usbserial              49152  2 usb_wwan,option
uas                    28672  0
usb_storage            77824  1 uas
rfcomm                 81920  4
xt_conntrack           16384  1
xt_MASQUERADE          20480  1
nf_conntrack_netlink    45056  0
nfnetlink              16384  2 nf_conntrack_netlink
xfrm_user              36864  1
xfrm_algo              16384  1 xfrm_user
xt_addrtype            16384  2
iptable_filter         16384  1
iptable_nat            16384  1
nf_nat                 40960  2 iptable_nat,xt_MASQUERADE
nf_conntrack          139264  4 xt_conntrack,nf_nat,nf_conntrack_netlink,xt_MASQUERADE
nf_defrag_ipv6         24576  1 nf_conntrack
nf_defrag_ipv4         16384  1 nf_conntrack
libcrc32c              16384  2 nf_conntrack,nf_nat
bpfilter               24576  0
br_netfilter           28672  0
bridge                176128  1 br_netfilter
stp                    16384  1 bridge
llc                    16384  2 bridge,stp
aufs                  258048  0
overlay               114688  0
cmac                   16384  1
bnep                   24576  2
binfmt_misc            24576  1
nls_iso8859_1          16384  1
snd_hda_codec_realtek   126976  1
snd_hda_codec_generic    81920  1 snd_hda_codec_realtek
ledtrig_audio          16384  2 snd_hda_codec_generic,snd_hda_codec_realtek
snd_hda_codec_hdmi     61440  1
intel_rapl_msr         20480  0
intel_rapl_common      24576  1 intel_rapl_msr
sb_edac                28672  0
snd_usb_audio         266240  2
joydev                 28672  0
snd_usbmidi_lib        36864  1 snd_usb_audio
x86_pkg_temp_thermal    20480  0
snd_hda_intel          49152  10
mc                     53248  1 snd_usb_audio
intel_powerclamp       20480  0
input_leds             16384  0
snd_intel_dspcfg       24576  1 snd_hda_intel
snd_hda_codec         135168  4 snd_hda_codec_generic,snd_hda_codec_hdmi,snd_hda_intel,snd_hda_codec_realtek
snd_hda_core           90112  5 snd_hda_codec_generic,snd_hda_codec_hdmi,snd_hda_intel,snd_hda_codec,snd_hda_codec_realtek
snd_hwdep              20480  2 snd_usb_audio,snd_hda_codec
snd_pcm               102400  5 snd_hda_codec_hdmi,snd_hda_intel,snd_usb_audio,snd_hda_codec,snd_hda_core
snd_seq_midi           20480  0
snd_seq_midi_event     16384  1 snd_seq_midi
nouveau              1900544  32
iwlmvm                385024  0
coretemp               20480  0
snd_rawmidi            36864  2 snd_seq_midi,snd_usbmidi_lib
kvm_intel             253952  0
kvm                   659456  1 kvm_intel
mac80211              851968  1 iwlmvm
snd_seq                69632  2 snd_seq_midi,snd_seq_midi_event
video                  49152  1 nouveau
libarc4                16384  1 mac80211
snd_seq_device         16384  3 snd_seq,snd_seq_midi,snd_rawmidi
snd_timer              36864  2 snd_seq,snd_pcm
ttm                   102400  1 nouveau
crct10dif_pclmul       16384  1
drm_kms_helper        188416  1 nouveau
crc32_pclmul           16384  0
ghash_clmulni_intel    16384  0
aesni_intel           372736  1
drm                   491520  22 drm_kms_helper,ttm,nouveau
crypto_simd            16384  1 aesni_intel
snd                    86016  37 snd_hda_codec_generic,snd_seq,snd_seq_device,snd_hda_codec_hdmi,snd_hwdep,snd_hda_intel,snd_usb_audio,snd_usbmidi_lib,snd_hda_codec,snd_hda_codec_realtek,snd_timer,snd_pcm,snd_rawmidi
cryptd                 24576  2 crypto_simd,ghash_clmulni_intel
glue_helper            16384  1 aesni_intel
iwlwifi               339968  1 iwlmvm
btusb                  57344  0
fb_sys_fops            16384  1 drm_kms_helper
syscopyarea            16384  1 drm_kms_helper
btrtl                  24576  1 btusb
sysfillrect            16384  1 drm_kms_helper
sysimgblt              16384  1 drm_kms_helper
btbcm                  16384  1 btusb
btintel                24576  1 btusb
soundcore              16384  1 snd
mxm_wmi                16384  1 nouveau
bluetooth             544768  33 btrtl,btintel,btbcm,bnep,btusb,rfcomm
ecdh_generic           16384  2 bluetooth
mei_me                 40960  0
cfg80211              712704  3 iwlmvm,iwlwifi,mac80211
mei                   102400  1 mei_me
ecc                    32768  1 ecdh_generic
rapl                   20480  0
lpc_ich                24576  0
intel_cstate           20480  0
mac_hid                16384  0
nfsd                  393216  13
auth_rpcgss            94208  1 nfsd
nfs_acl                16384  1 nfsd
sch_fq_codel           20480  6
lockd                  98304  1 nfsd
grace                  16384  2 nfsd,lockd
sunrpc                385024  18 nfsd,auth_rpcgss,lockd,nfs_acl
parport_pc             40960  1
ppdev                  24576  0
lp                     20480  0
parport                53248  3 parport_pc,lp,ppdev
ip_tables              32768  2 iptable_filter,iptable_nat
x_tables               45056  5 xt_conntrack,iptable_filter,xt_addrtype,ip_tables,xt_MASQUERADE
autofs4                45056  2
hid_logitech_hidpp     45056  0
hid_logitech_dj        28672  0
hid_generic            16384  0
usbhid                 53248  1 hid_logitech_dj
hid                   126976  4 usbhid,hid_generic,hid_logitech_dj,hid_logitech_hidpp
igb                   221184  0
nvme                   45056  1
r8169                  90112  0
ahci                   40960  1
i2c_algo_bit           16384  2 igb,nouveau
realtek                24576  1
dca                    16384  1 igb
nvme_core             102400  3 nvme
libahci                32768  1 ahci
wmi                    32768  2 mxm_wmi,nouveau
```
```
root@ubuntu1804:~/bin# ls -l /dev/ttyUSB?
crw-rw---- 1 root dialout 188, 0 Apr 26 11:21 /dev/ttyUSB0
crw-rw---- 1 root dialout 188, 1 Apr 26 11:21 /dev/ttyUSB1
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
```
root@jetson-nano:~# ifconfig -a
dummy0: flags=130<BROADCAST,NOARP>  mtu 1500
        ether 82:2c:75:0e:3b:44  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.1.220  netmask 255.255.255.0  broadcast 192.168.1.255
        inet6 fe80::71e4:ef48:242f:fcdf  prefixlen 64  scopeid 0x20<link>
        ether 00:04:4b:eb:b5:5e  txqueuelen 1000  (Ethernet)
        RX packets 7420  bytes 7756310 (7.7 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 5943  bytes 683046 (683.0 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 151  base 0x8000  

l4tbr0: flags=4098<BROADCAST,MULTICAST>  mtu 1500
        ether 8a:41:19:e4:12:5d  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 275  bytes 21291 (21.2 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 275  bytes 21291 (21.2 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

rndis0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 8a:41:19:e4:12:5d  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

usb0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        ether 8a:41:19:e4:12:5f  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

wwan0: flags=4226<BROADCAST,NOARP,MULTICAST>  mtu 1500
        ether be:67:63:a5:aa:f0  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
