# Linksys MX55EC UART Console

Physical UART access to a thrifted Linksys MX55EC (MX5500 series) mesh node.

- **Date:** 2026-12-16
- **Device:** Linksys MX55EC, stock firmware 1.1.5.209977
- **Method:** UART header on the main board, Flipper Zero as USB-UART bridge
- **Result:** root shell at the boot console

## Hardware

The router board has a populated 5-pin UART header next to the `GND` label.

Pin order, starting at `GND`:

| Pin | Signal |
|---|---|
| 1 | GND |
| 2 | unconnected |
| 3 | RX |
| 4 | TX |
| 5 | unconnected |

Pins 2 and 5 were not probed; leave them unconnected.

UART settings: **3.3 V, 115200 8N1**.

Flipper Zero wiring:

| Router | Flipper |
|---|---|
| Pin 1 GND | Pin 8 GND |
| Pin 3 RX | Pin 13 TX |
| Pin 4 TX | Pin 14 RX |

The Flipper was connected to the PC over USB and set to **GPIO → USB-UART Bridge**, baud 115200, TX 13, RX 14. The router was powered from its own 12 V adapter. No WAN cable was connected.

![UART header and jumpers](images/01-uart-header.jpg)

![Flipper GPIO wiring](images/02-flipper-gpio.jpg)

![Flipper USB-UART bridge running](images/03-flipper-screen.jpg)

## Procedure

1. Removed the top grille, the single center screw, the bottom rubber grips, and the four bottom screws.
2. Slid the main board out of the shell.
3. Connected three Dupont jumpers between the router UART header and the Flipper GPIO pins.
4. Opened a serial terminal on the PC at 115200 on `/dev/ttyACM0`.
5. Powered the router and captured the boot log.
6. Logged in at the console as `root` with password `admin`.

Boot log excerpt:

```text
Booting dominica (firmware version 1.1.5.209977)
[utopia][init] System Initialization
```

The boot log also showed the automatic firmware check failing because no WAN connection was present:

```text
[fwupd] status details:"ERROR: Connecting server"
```

Automatic update retries were stopped for the session with:

```sh
sysevent set fwup_checked_after_boot 1
sysevent set fwup_periodic_check done
killall fwupd 2>/dev/null
```

## Console access

![Root login over UART](images/04-root-login.png)

`/etc/shadow` shows `root` and `admin` with the same password hash:

```text
root:$1$D34PsFyL$axoIwAVj4UMZIhnDRmnoK1:14073:0:99999:7:::
admin:$1$D34PsFyL$axoIwAVj4UMZIhnDRmnoK1:14278:0:99999:7:::
```

Other entries are service accounts:

- `nobody`: locked (`*`), `/bin/nologin`
- `sshd`: locked (`!`), `/bin/nologin`
- `quagga`: service account for Quagga routing daemon, password hash set, `/bin/nologin`
- `firewall`: service account for firewall helpers, password hash set, `/bin/nologin`

![Shadow file](images/05-shadow.png)

## Device and flash layout

![uname output](images/06-uname.png)

Kernel 4.4.60, ARMv7, build date 2022-03-02.

`cat /proc/mtd` ([raw screenshot](images/07-proc-mtd.png)):

| MTD | Size | Erase size | Name |
|---|---|---|---|
| mtd0 | 00080000 | 00020000 | `0:SBL1` |
| mtd1 | 00080000 | 00020000 | `0:MIBIB` |
| mtd2 | 00100000 | 00020000 | `0:QSEE` |
| mtd3 | 00040000 | 00020000 | `0:DEVCFG` |
| mtd4 | 00040000 | 00020000 | `0:CDT` |
| mtd5 | 00080000 | 00020000 | `0:APPSBLENV` |
| mtd6 | 00140000 | 00020000 | `0:APPSBL` |
| mtd7 | 00100000 | 00020000 | `0:ART` |
| mtd8 | 00080000 | 00020000 | `0:TRAINING` |
| mtd9 | 00080000 | 00020000 | `u_env` |
| mtd10 | 00040000 | 00020000 | `s_env` |
| mtd11 | 00040000 | 00020000 | `devinfo` |
| mtd12 | 05200000 | 00020000 | `kernel` |
| mtd13 | 04a00000 | 00020000 | `rootfs` |
| mtd14 | 05200000 | 00020000 | `alt_kernel` |
| mtd15 | 04a00000 | 00020000 | `alt_rootfs` |
| mtd16 | 00200000 | 00020000 | `sysdiag` |
| mtd17 | 04400000 | 00020000 | `syscfg` |
| mtd18 | 04316000 | 0001f000 | `squashfs` |
| mtd19 | 03c8c000 | 0001f000 | `syscfg` |

The partition names show a Qualcomm boot chain (`SBL1`, `QSEE`, `APPSBL`, `ART`) and dual A/B firmware slots (`kernel`/`rootfs` and `alt_kernel`/`alt_rootfs`). `mtd18` and `mtd19` use a `0x1f000` erase size, matching the UBI layout on those NAND partitions.

## Password hash check

The hash uses Unix md5crypt (`$1$`). Hashcat mode `500` was used with a one-entry wordlist containing `admin`:

```sh
echo '$1$D34PsFyL$axoIwAVj4UMZIhnDRmnoK1' > hash.txt
echo admin > word.txt
hashcat -m 500 -a 0 hash.txt word.txt
hashcat -m 500 hash.txt --show
```

Output:

```text
$1$D34PsFyL$axoIwAVj4UMZIhnDRmnoK1:admin
```

The hash was read from `/etc/shadow` after logging in over UART. Hashcat confirmed the stock default password.

![Hashcat command and output](images/08-hashcat.png)

## Notes

- Work performed on my own thrifted unit.
- The serial number is redacted from the login screenshot.
- No network services were attacked. Access was through the physical UART header and stock default credentials.
