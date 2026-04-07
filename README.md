# OpenWrt 25.12.0 for Sophos RED 50

This repository provides a **prebuilt OpenWrt 25.12.0 firmware image** for the **Sophos RED 50** (PowerPC P1020).

---

## Hardware Specifications
* **CPU:** Freescale NXP P1020 (Dual Core @ 533MHz)
* **Architecture:** PowerPC (e500v2)
* **Platform** P1020RDB
* **Reference:** [WikiDevi - Sophos RED 50](https://wikidevi.wi-cat.ru/index.php?title=Sophos_RED_50&oldid=388292)

---

## Current Status

| Component | Status | Notes |
| :--- | :--- | :--- |
| **USB** | ✅ Works | |
| **WAN 2** | ✅ Works | Works over port `eth1`. |
| **WAN 1** | ✅ Works | Works over port `wan1@eth0`. |
| **GPIO** | ⚠️ Partial | Only the error LCD can currently be controlled via GPIO. I haven't yet identified the GPIO pins for the link/activity LEDs or the reset button on the back of the router. |
| **LAN Ports** | ✅ Works | VLAN functionality has not been tested yet. If anyone notices issues, please open an issue. |
| **LCD Display** | ⚠️ Partial | I have created a screen control program with Copilot. See `README_LCD.md` for more information. |
| **PCIe Lanes** | ❌ Broken | Allocation issues with the PCIe bus. |

---

### DMESG LOG
```bash

U-Boot 2010.12 (Jun 13 2012 - 18:57:31)

CPU0:  P1020E, Version: 1.1, (0x80ec0011)
Core:  E500, Version: 5.1, (0x80212051)
Clock Configuration:
       CPU0:533.333 MHz, CPU1:533.333 MHz,
       CCB:266.667 MHz,
       DDR:333.333 MHz (666.667 MT/s data rate) (Asynchronous), LBC:16.667 MHz
L1:    D-cache 32 kB enabled
       I-cache 32 kB enabled
Board: P1020RDB Rev
MB-351Z Ver.T03 2012-06-13
I2C:   ready
DRAM:  Configuring DDR for 666.667 MT/s data rate
DDR: 512 MiB (DDR3, 32-bit, CL=6, ECC off)
FLASH: 2 MiB
L2:    256 KB enabled
NAND:  256 MiB
EEPROM: NXID v0
eTSEC2 is in sgmii mode.

PCIE2: connected to Slot 1 as Root Complex (base addr ffe09000)
PCIE2: Bus 00 - 00

PCIE1: connected to Slot 2 as Root Complex (base addr ffe0a000)
PCIE1: Bus 01 - 01

In:    serial
Out:   serial
Err:   serial
Net:   eTSEC1: No support for PHY id ffffffff; assuming generic
eTSEC3: No support for PHY id ffffffff; assuming generic
Init switch to forwarding mode... Done
eTSEC1, eTSEC2, eTSEC3
Hit any key to stop autoboot:  0

NAND read: device 0 offset 0x5200000, size 0x1000000
Bad block table found at page 131008, version 0x01
Bad block table found at page 130944, version 0x01
 16777216 bytes read: OK
## Booting kernel from FIT Image at 01000000 ...
   Using 'config-1' configuration
   Trying 'kernel-1' kernel subimage
     Description:  POWERPC OpenWrt Linux-6.12.79
     Type:         Kernel Image
     Compression:  uncompressed
     Data Start:   0x010000ec
     Data Size:    3813452 Bytes = 3.6 MiB
     Architecture: PowerPC
     OS:           Linux
     Load Address: 0x03000000
     Entry Point:  0x03000000
     Hash algo:    crc32
     Hash value:   0b44c4c9
     Hash algo:    sha1
     Hash value:   6335ed87759c9cef9c8066d4542a08553855177f
   Verifying Hash Integrity ... crc32+ sha1+ OK
## Flattened Device Tree from FIT Image at 01000000
   Using 'config-1' configuration
   Trying 'fdt-1' FDT blob subimage
     Description:  POWERPC OpenWrt sophos_red-50-rev1 device tree blob
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x013a327c
     Data Size:    12033 Bytes = 11.8 KiB
     Architecture: PowerPC
     Hash algo:    crc32
     Hash value:   179c09b6
     Hash algo:    sha1
     Hash value:   06e978f3a8a954ba0d0cc34f833bf562b849acac
   Verifying Hash Integrity ... crc32+ sha1+ OK
   Booting using the fdt blob at 0x13a327c
   Loading Kernel Image ... OK
OK
   Loading Device Tree to 00ffa000, end 00ffff00 ... OK
ft_fixup_l2cache: FDT_ERR_NOTFOUND
WARNING: Image loaded outside IMA! (_end=033a59d8, ima_size=0x1000000)

zImage starting: loaded at 0x03000000 (sp: 0x033a4fb0)
Allocating 0x11308ec bytes for kernel...
Decompressing (0x00000000 <- 0x03013000:0x033a304c)...
Done! Decompressed 0x10f232c bytes

Linux/PowerPC load: console=ttyS0,115200 ubi.mtd=ubi ubi.block=0,rootfs root=/dev/ubiblock0_0 rootfstype=squashfs,jffs2 ro
Finalizing device tree... flat tree at 0x33a5ce0
[    0.000000] Memory CAM mapping: 16/16/16/16/64/64/64/256 Mb, residual: 0Mb
[    0.000000] Activating Kernel Userspace Access Protection
[    0.000000] Activating Kernel Userspace Execution Prevention
[    0.000000] Linux version 6.12.79 (builder@buildhost) (powerpc-openwrt-linux-musl-gcc (OpenWrt GCC 14.3.0 r33750-741ac49396) 14.3.0, GNU ld (GNU Binutils) 2.44) #0 SMP Thu Apr  2 20:25:37 2026
[    0.000000] OF: reserved mem: Reserved memory: No reserved-memory node in the DT
[    0.000000] Hardware name: Sophos RED 50 Rev.1 e500v2 0x80212051 P1020 RDB
[    0.000000] printk: legacy bootconsole [udbg0] enabled
[    0.000000] CPU maps initialized for 1 thread per core
[    0.000000] -----------------------------------------------------
[    0.000000] phys_mem_size     = 0x20000000
[    0.000000] dcache_bsize      = 0x20
[    0.000000] icache_bsize      = 0x20
[    0.000000] cpu_features      = 0x0000000010010108
[    0.000000]   possible        = 0x0000000010010108
[    0.000000]   always          = 0x0000000010010108
[    0.000000] cpu_user_features = 0x84e08000 0x08000000
[    0.000000] mmu_features      = 0x00020210
[    0.000000] -----------------------------------------------------
red_50_rev1_setup_arch()
[    0.000000] ioremap() called early from 0xc10098d4. Use early_ioremap() instead
[    0.000000] RED 50 Rev.1 board from Sophos
[    0.000000] barrier-nospec: using isync; sync as speculation barrier
[    0.000000] Zone ranges:
[    0.000000]   Normal   [mem 0x0000000000000000-0x000000001fffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000000000000-0x000000001fffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000000000000-0x000000001fffffff]
[    0.000000] MMU: Allocated 1088 bytes of context maps for 255 contexts
[    0.000000] percpu: Embedded 12 pages/cpu s18700 r8192 d22260 u49152
[    0.000000] Kernel command line: console=ttyS0,115200 ubi.mtd=ubi ubi.block=0,rootfs root=/dev/ubiblock0_0 rootfstype=squashfs,jffs2 ro
[    0.000000] Dentry cache hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.000000] Inode-cache hash table entries: 32768 (order: 5, 131072 bytes, linear)
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 131072
[    0.000000] mem auto-init: stack:off, heap alloc:off, heap free:off
[    0.000000] Kernel virtual memory layout:
[    0.000000]   * 0xffbdf000..0xfffff000  : fixmap
[    0.000000]   * 0xffbdd000..0xffbdf000  : early ioremap
[    0.000000]   * 0xe1000000..0xffbdd000  : vmalloc & ioremap
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
[    0.000000] rcu: Hierarchical RCU implementation.
[    0.000000]  Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 10 jiffies.
[    0.000000] RCU Tasks Trace: Setting shift to 1 and lim to 1 rcu_task_cb_adjust=1 rcu_task_cpu_ids=2.
[    0.000000] NR_IRQS: 512, nr_irqs: 512, preallocated irqs: 16
[    0.000000] mpic: Setting up MPIC " OpenPIC  " version 1.2 at ffe40000, max 2 CPUs
[    0.000000] mpic: ISU size: 256, shift: 8, mask: ff
[    0.000000] mpic: Initializing for 256 sources
[    0.000000] rcu: srcu_init: Setting srcu_struct sizes based on contention.
[    0.000010] clocksource: timebase: mask: 0xffffffffffffffff max_cycles: 0x7b00c4bad, max_idle_ns: 440795202744 ns
[    0.010216] clocksource: timebase mult[1e000005] shift[24] registered
[    0.016794] pid_max: default: 32768 minimum: 301
[    0.032746] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    0.040025] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    0.057052] mpic: requesting IPIs...
[    0.063067] rcu: Hierarchical SRCU implementation.
[    0.067804] rcu:     Max phase no-delay instances is 1000.
[    0.074087] smp: Bringing up secondary CPUs ...
[    0.079562] Activating Kernel Userspace Access Protection
[    0.085341] smp: Brought up 1 node, 2 CPUs
[    0.089622] Memory: 500012K/524288K available (9120K kernel code, 700K rwdata, 7264K rodata, 272K init, 246K bss, 22836K reserved, 0K cma-reserved)
[    0.108834] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.118685] futex hash table entries: 512 (order: 2, 16384 bytes, linear)
[    0.142597] NET: Registered PF_NETLINK/PF_ROUTE protocol family

[    0.149996] thermal_sys: Registered thermal governor 'step_wise'
[    0.162961] PCI: Probing PCI hardware
[    0.172771] /soc@ffe00000/timer@41100: cannot get timer frequency.
[    0.179034] /soc@ffe00000/timer@42100: cannot get timer frequency.
[    0.229824] EDAC MC: Ver: 3.0.0
[    0.235842] clocksource: Switched to clocksource timebase
[    0.252786] NET: Registered PF_INET protocol family
[    0.258010] IP idents hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    0.267698] tcp_listen_portaddr_hash hash table entries: 512 (order: 0, 4096 bytes, linear)
[    0.276055] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    0.283763] TCP established hash table entries: 4096 (order: 2, 16384 bytes, linear)
[    0.291570] TCP bind hash table entries: 4096 (order: 4, 65536 bytes, linear)
[    0.298849] TCP: Hash tables configured (established 4096 bind 4096)
[    0.305884] MPTCP token hash table entries: 512 (order: 1, 8192 bytes, linear)
[    0.313458] UDP hash table entries: 256 (order: 1, 8192 bytes, linear)
[    0.319975] UDP-Lite hash table entries: 256 (order: 1, 8192 bytes, linear)
[    0.328046] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    0.333699] PCI: CLS 0 bytes, default 32
[    0.340344] workingset: timestamp_bits=14 max_order=17 bucket_order=3
[    0.349058] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    0.354838] jffs2: version 2.2 (NAND) (SUMMARY) (LZMA) (RTIME) (CMODE_PRIORITY) (c) 2001-2006 Red Hat, Inc.
[    0.370263] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 251)
[    0.378984] Serial: 8250/16550 driver, 16 ports, IRQ sharing enabled
[    0.390642] printk: legacy console [ttyS0] disabled
[    0.396053] serial8250.0: ttyS0 at MMIO 0xffe04500 (irq = 42, base_baud = 16666666) is a 16550A
[    0.404766] printk: legacy console [ttyS0] enabled
[    0.404766] printk: legacy console [ttyS0] enabled
[    0.414328] printk: legacy bootconsole [udbg0] disabled
[    0.414328] printk: legacy bootconsole [udbg0] disabled
[    0.425976] serial8250.0: ttyS1 at MMIO 0xffe04600 (irq = 42, base_baud = 16666666) is a 16550A
[    0.435673] printk: legacy console [ttyS0] disabled
[    0.441472] printk: legacy console [ttyS0] enabled
[    0.447753] ffe04600.serial: ttyS1 at MMIO 0xffe04600 (irq = 42, base_baud = 16666666) is a 16550
[    0.458579] physmap-flash efe00000.nor: physmap platform flash device: [mem 0xefe00000-0xefffffff]
[    0.468082] efe00000.nor: Found 1 x16 devices at 0x0 in 16-bit bank. Manufacturer ID 0x000001 Chip ID 0x002249
[    0.478225] Amd/Fujitsu Extended Query Table at 0x0040
[    0.483457]   Amd/Fujitsu Extended Query version 1.3.
[    0.488553] number of CFI chips: 1
[    0.492462] 5 fixed-partitions partitions found on MTD device efe00000.nor
[    0.499433] Creating 5 MTD partitions on "efe00000.nor":
[    0.504816] 0x000000000000-0x0000000e0000 : "NOR reserved"
[    0.511832] 0x0000000e0000-0x0000000f0000 : "NOR env flash2"
[    0.518286] 0x0000000f0000-0x000000100000 : "NOR env flash"
[    0.524645] 0x000000100000-0x000000180000 : "NOR Normal mode"
[    0.531247] 0x000000180000-0x000000200000 : "NOR  Backup mode"
[    0.542075] nand: device found, Manufacturer ID: 0x2c, Chip ID: 0xda
[    0.548541] nand: Micron MT29F2G08ABAEAWP
[    0.552568] nand: 256 MiB, SLC, erase size: 128 KiB, page size: 2048, OOB size: 64
[    0.562707] Bad block table found at page 131008, version 0x01
[    0.570547] Bad block table found at page 130944, version 0x01
[    0.578010] 6 fixed-partitions partitions found on MTD device ffa00000.flash
[    0.585101] Creating 6 MTD partitions on "ffa00000.flash":
[    0.590658] 0x000000000000-0x000000100000 : "fdt1"
[    0.596354] 0x000000100000-0x000001100000 : "uimage1"
[    0.602578] 0x000001100000-0x000005100000 : "rootfs1"
[    0.608936] 0x000005100000-0x000005200000 : "fdt2"
[    0.614599] 0x000005200000-0x000006200000 : "kernel"
[    0.620604] 0x000006200000-0x000010000000 : "ubi"
[    0.630741] eLBC NAND device at 0xffa00000, bank 1
[    0.647631] fsl-gianfar soc@ffe00000:ethernet@b0000: enabled errata workarounds, flags: 0x4
[    0.667075] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: mac: 00:1a:8c:35:35:72
[    0.674546] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: Running with NAPI enabled
[    0.682271] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: RX BD ring size for Q[0]: 256
[    0.690331] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: RX BD ring size for Q[1]: 256
[    0.698388] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: TX BD ring size for Q[0]: 256
[    0.706462] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: TX BD ring size for Q[1]: 256
[    0.715433] fsl-gianfar soc@ffe00000:ethernet@b1000: enabled errata workarounds, flags: 0x4
[    0.734817] fsl-gianfar soc@ffe00000:ethernet@b1000 eth1: mac: 00:1a:8c:35:35:73
[    0.742314] fsl-gianfar soc@ffe00000:ethernet@b1000 eth1: Running with NAPI enabled
[    0.750025] fsl-gianfar soc@ffe00000:ethernet@b1000 eth1: RX BD ring size for Q[0]: 256
[    0.758087] fsl-gianfar soc@ffe00000:ethernet@b1000 eth1: RX BD ring size for Q[1]: 256
[    0.766159] fsl-gianfar soc@ffe00000:ethernet@b1000 eth1: TX BD ring size for Q[0]: 256
[    0.774196] fsl-gianfar soc@ffe00000:ethernet@b1000 eth1: TX BD ring size for Q[1]: 256
[    0.784006] fsl-gianfar soc@ffe00000:ethernet@b2000: enabled errata workarounds, flags: 0x4
[    0.803449] fsl-gianfar soc@ffe00000:ethernet@b2000 eth2: mac: 00:1a:8c:35:35:74
[    0.810960] fsl-gianfar soc@ffe00000:ethernet@b2000 eth2: Running with NAPI enabled
[    0.818672] fsl-gianfar soc@ffe00000:ethernet@b2000 eth2: RX BD ring size for Q[0]: 256
[    0.826745] fsl-gianfar soc@ffe00000:ethernet@b2000 eth2: RX BD ring size for Q[1]: 256
[    0.834781] fsl-gianfar soc@ffe00000:ethernet@b2000 eth2: TX BD ring size for Q[0]: 256
[    0.842838] fsl-gianfar soc@ffe00000:ethernet@b2000 eth2: TX BD ring size for Q[1]: 256
[    0.851167] ucc_geth_driver: QE UCC Gigabit Ethernet Controller
[    0.857642] i2c_dev: i2c /dev entries driver
[    0.862413] mpc-i2c ffe03000.i2c: timeout 1000000 us
[    0.868159] mpc-i2c ffe03100.i2c: timeout 1000000 us
[    0.873771] booke_wdt: powerpc book-e watchdog driver loaded
[    0.879752] Freescale(R) MPC85xx EDAC driver, (C) 2006 Montavista Software
[    0.887019] fsl_mc_err_probe: No ECC DIMMs discovered
[    0.892946] EDAC DEVICE0: Giving out device to module MPC85xx_edac controller mpc85xx_l2_err: DEV mpc85xx_l2_err (INTERRUPT)
[    0.904325] MPC85xx_edac acquired irq 16 for L2 Err
[    0.909281] MPC85xx_edac L2 err registered
[    0.916238] NET: Registered PF_INET6 protocol family
[    0.924356] Segment Routing with IPv6
[    0.928224] In-situ OAM (IOAM) with IPv6
[    0.932274] NET: Registered PF_PACKET protocol family
[    0.937520] bridge: filtering via arp/ip/ip6tables is no longer available by default. Update your scripts to load br_netfilter if you need this.
[    0.951131] 8021q: 802.1Q VLAN Support v1.8
[    0.980945] ubi0: attaching mtd10
[    2.812799] ubi0: scanning is finished
[    2.876934] ubi0: attached mtd10 (name "ubi", size 158 MiB)
[    2.882567] ubi0: PEB size: 131072 bytes (128 KiB), LEB size: 129024 bytes
[    2.889512] ubi0: min./max. I/O unit sizes: 2048/2048, sub-page size 512
[    2.896264] ubi0: VID header offset: 512 (aligned 512), data offset: 2048
[    2.903078] ubi0: good PEBs: 1260, bad PEBs: 4, corrupted PEBs: 0
[    2.909221] ubi0: user volume: 2, internal volumes: 1, max. volumes count: 128
[    2.916494] ubi0: max/mean erase counter: 1/0, WL threshold: 4096, image sequence number: 401337354
[    2.925573] ubi0: available PEBs: 0, total reserved PEBs: 1260, PEBs reserved for bad PEB handling: 36
[    2.934969] ubi0: background thread "ubi_bgt0d" started, PID 436
[    2.935995] block ubiblock0_0: created from ubi0:0(rootfs)
[    2.946558] ubiblock: device ubiblock0_0 (rootfs) set to be root filesystem
[    2.966604] VFS: Mounted root (squashfs filesystem) readonly on device 254:0.
[    2.974498] Freeing unused kernel image (initmem) memory: 272K
[    2.980489] Run /sbin/init as init process
[    3.563093] init: Console is alive
[    3.566998] init: - watchdog -
[    5.609896] kmodloader: loading kernel modules from /etc/modules-boot.d/*
[    5.780674] pps_core: LinuxPPS API ver. 1 registered
[    5.785709] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    5.801342] PTP clock support registered
[    5.847760] usbcore: registered new interface driver usbfs
[    5.853401] usbcore: registered new interface driver hub
[    5.858929] usbcore: registered new device driver usb
[    5.874060] button_hotplug: loading out-of-tree module taints kernel.
[    5.881599] Button Hotplug driver version 0.4.1
[    5.955909] random: crng init done
[    6.054536] SCSI subsystem initialized
[    6.075592] fsl-ehci fsl-ehci.0: Freescale On-Chip EHCI Host Controller
[    6.082367] fsl-ehci fsl-ehci.0: new USB bus registered, assigned bus number 1
[    6.089774] fsl-ehci fsl-ehci.0: irq 28, io mem 0xffe22000
[    6.106039] fsl-ehci fsl-ehci.0: USB 2.0 started, EHCI 1.00
[    6.112613] hub 1-0:1.0: USB hub found
[    6.116547] hub 1-0:1.0: 1 port detected
[    6.146266] mv88e6085 mdio@ffe24000:10: switch 0x1710 detected: Marvell 88E6171, revision 2
[    6.405923] usb 1-1: new high-speed USB device number 2 using fsl-ehci
[    6.587317] hub 1-1:1.0: USB hub found
[    6.596043] hub 1-1:1.0: 2 ports detected
[    8.221978] mv88e6085 mdio@ffe24000:10: configuring for fixed/rgmii-id link mode
[    8.232698] mv88e6085 mdio@ffe24000:10: configuring for fixed/rgmii-id link mode
[    8.252643] mv88e6085 mdio@ffe24000:10 wan1 (uninitialized): PHY [mv88e6xxx-0:00] driver [Generic PHY] (irq=POLL)
[    8.277391] mv88e6085 mdio@ffe24000:10 lan4 (uninitialized): PHY [mv88e6xxx-0:01] driver [Generic PHY] (irq=POLL)
[    8.300633] mv88e6085 mdio@ffe24000:10 lan3 (uninitialized): PHY [mv88e6xxx-0:02] driver [Generic PHY] (irq=POLL)
[    8.324574] mv88e6085 mdio@ffe24000:10 lan2 (uninitialized): PHY [mv88e6xxx-0:03] driver [Generic PHY] (irq=POLL)
[    8.347788] mv88e6085 mdio@ffe24000:10 lan1 (uninitialized): PHY [mv88e6xxx-0:04] driver [Generic PHY] (irq=POLL)
[    8.360122] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: entered promiscuous mode
[    8.368164] fsl-gianfar soc@ffe00000:ethernet@b2000 eth2: entered promiscuous mode
[    8.375914] DSA: tree 0 setup
[    8.380989] mv88e6085 mdio@ffe24000:10: Link is Up - 1Gbps/Full - flow control off
[    8.390530] mv88e6085 mdio@ffe24000:10: Link is Up - 1Gbps/Full - flow control off
[    8.412029] usbcore: registered new interface driver usb-storage
[    8.418714] kmodloader: done loading kernel modules from /etc/modules-boot.d/*
[    8.430508] init: - preinit -
[    9.500247] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: Link is Up - 1Gbps/Full - flow control off
Press the [f] key and hit [enter] to enter failsafe mode
Press the [1], [2], [3] or [4] key and hit [enter] to select the debug level
[   13.844122] UBIFS (ubi0:1): Mounting in unauthenticated mode
[   13.850157] UBIFS (ubi0:1): background thread "ubifs_bgt0_1" started, PID 616
[   13.956232] UBIFS (ubi0:1): recovery needed
[   14.208245] UBIFS (ubi0:1): recovery completed
[   14.212869] UBIFS (ubi0:1): UBIFS: mounted UBI device 0, volume 1, name "rootfs_data"
[   14.220786] UBIFS (ubi0:1): LEB size: 129024 bytes (126 KiB), min./max. I/O unit sizes: 2048 bytes/2048 bytes
[   14.230760] UBIFS (ubi0:1): FS size: 150312960 bytes (143 MiB, 1165 LEBs), max 1176 LEBs, journal size 7483392 bytes (7 MiB, 58 LEBs)
[   14.242824] UBIFS (ubi0:1): reserved for root: 4952683 bytes (4836 KiB)
[   14.249503] UBIFS (ubi0:1): media format: w5/r0 (latest is w5/r0), UUID 67985D20-5B27-4CD1-A720-581A81F9C947, small LPT model
[   14.266934] mount_root: switching to ubifs overlay
[   14.298956] urandom-seed: Seeding with /etc/urandom.seed
[   14.417651] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: Link is Down
[   14.435979] procd: - early -
[   14.439146] procd: - watchdog -
[   15.069516] procd: - watchdog -
[   15.223767] procd: - ubus -
[   15.404205] procd: - init -
Please press Enter to activate this console.
[   16.470471] kmodloader: loading kernel modules from /etc/modules.d/*
[   16.649486] talitos ffe30000.crypto: hwrng
[   16.654136] talitos ffe30000.crypto: fsl,sec3.3 algorithms registered in /proc/crypto
[   17.292850] Bridge firewalling registered
[   17.298891] Loading modules backported from Linux version v6.18.7-0-g5dfbc5357
[   17.306236] Backport generated by backports.git c8a37ce
[   17.557595] usbcore: registered new interface driver ums-alauda
[   17.566306] usbcore: registered new interface driver ums-cypress
[   17.574886] usbcore: registered new interface driver ums-datafab
[   17.598830] usbcore: registered new interface driver ums-freecom
[   17.607715] usbcore: registered new interface driver ums-isd200
[   17.618244] usbcore: registered new interface driver ums-jumpshot
[   17.636117] usbcore: registered new interface driver ums-karma
[   17.645436] usbcore: registered new interface driver ums-sddr09
[   17.668364] usbcore: registered new interface driver ums-sddr55
[   17.677648] usbcore: registered new interface driver ums-usbat
[   17.741694] xt_time: kernel timezone is -0000
[   18.185977] urngd: v1.0.2 started.
[   18.220218] PPP generic driver version 2.4.2
[   18.227624] NET: Registered PF_PPPOX protocol family
[   18.323621] kmodloader: done loading kernel modules from /etc/modules.d/*
[   30.587394] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: Link is Up - 1Gbps/Full - flow control off
[   30.649887] mv88e6085 mdio@ffe24000:10 lan1: configuring for phy/gmii link mode
[   30.676501] br-lan: port 1(lan1) entered blocking state
[   30.681799] br-lan: port 1(lan1) entered disabled state
[   30.687212] mv88e6085 mdio@ffe24000:10 lan1: entered allmulticast mode
[   30.693796] fsl-gianfar soc@ffe00000:ethernet@b0000 eth0: entered allmulticast mode
[   30.840659] mv88e6085 mdio@ffe24000:10 lan1: entered promiscuous mode
[   30.977215] mv88e6085 mdio@ffe24000:10 lan2: configuring for phy/gmii link mode
[   31.021080] br-lan: port 2(lan2) entered blocking state
[   31.026460] br-lan: port 2(lan2) entered disabled state
[   31.031778] mv88e6085 mdio@ffe24000:10 lan2: entered allmulticast mode
[   31.157679] mv88e6085 mdio@ffe24000:10 lan2: entered promiscuous mode
[   31.227007] mv88e6085 mdio@ffe24000:10 lan3: configuring for phy/gmii link mode
[   31.256533] br-lan: port 3(lan3) entered blocking state
[   31.261817] br-lan: port 3(lan3) entered disabled state
[   31.267235] mv88e6085 mdio@ffe24000:10 lan3: entered allmulticast mode
[   31.403119] mv88e6085 mdio@ffe24000:10 lan3: entered promiscuous mode
[   31.513214] mv88e6085 mdio@ffe24000:10 lan4: configuring for phy/gmii link mode
[   31.556476] br-lan: port 4(lan4) entered blocking state
[   31.561799] br-lan: port 4(lan4) entered disabled state
[   31.567222] mv88e6085 mdio@ffe24000:10 lan4: entered allmulticast mode
[   31.656283] mv88e6085 mdio@ffe24000:10 lan4: entered promiscuous mode
[   31.766757] mv88e6085 mdio@ffe24000:10 wan1: configuring for phy/gmii link mode
[   34.936428] mv88e6085 mdio@ffe24000:10 wan1: Link is Up - 1Gbps/Full - flow control rx/tx



BusyBox v1.37.0 (2026-01-02 17:07:02 UTC) built-in shell (ash)

  _______                     ________        __
 |       |.-----.-----.-----.|  |  |  |.----.|  |_
 |   -   ||  _  |  -__|     ||  |  |  ||   _||   _|
 |_______||   __|_____|__|__||________||__|  |____|
          |__| W I R E L E S S   F R E E D O M
 -----------------------------------------------------
 OpenWrt SNAPSHOT, r33750-741ac49396
 -----------------------------------------------------

 === WARNING! =====================================
 There is no root password defined on this device!
 Use the "passwd" command to set up a new password
 in order to prevent unauthorized SSH logins.
 --------------------------------------------------
```

## Installation

### 0. Build or Download the Required Files

Build or download (from **Releases**) the following files:

-   `openwrt-snapshot-*-mpc85xx-p1020-sophos_red-50-rev1-initramfs-kernel.bin`
-   `openwrt-snapshot-*-mpc85xx-p1020-sophos_red-50-rev1-squashfs-sysupgrade.bin`
-   `red50-kernel.fit`

**Tip:**\
For an easier installation, place all files inside your **TFTP server
directory**.

You will also need:

-   A **TFTP server** for the initramfs image and the extracted
    `red50-kernel.fit`
-   An **HTTP server** for the sysupgrade image\
    (you can run `python -m http.server 8080` inside the TFTP directory)
-   **Serial console access** to U-Boot

------------------------------------------------------------------------

### 1. Configure U-Boot Networking

At the **U-Boot prompt**, configure network access to the host machine:

    setenv serverip "TFTP-SERVER-IP"
    setenv ipaddr "RED50-IP"
    setenv netmask "YOUR-NETMASK"
    setenv gatewayip "YOUR-GATEWAY-IP"

------------------------------------------------------------------------

### 2. Boot the OpenWrt Initramfs Image via TFTP

Boot the initramfs image first:

    setenv bootargs 'console=ttyS0,115200'
    tftpboot 0x1000000 openwrt-snapshot-*-mpc85xx-p1020-sophos_red-50-rev1-initramfs-kernel.bin
    bootm 0x1000000

------------------------------------------------------------------------

### 3. Prepare the UBI Partition

From the running initramfs system, clean and recreate the UBI partition:

    ubidetach -m 10 || true
    ubiformat -y /dev/mtd10
    ubiattach -m 10
    ubimkvol /dev/ubi0 -n 0 -N rootfs -s 1MiB
    ubimkvol /dev/ubi0 -n 1 -N rootfs_data -s 1MiB

**Note**

If you see errors like:

    [ xxx.xxxxxx] ECC unrecoverable error

during formatting, **do not panic**. This behavior is expected on this
device.

------------------------------------------------------------------------

### 4. Run Sysupgrade from RAM

Download the sysupgrade image to `/tmp` and install it.

After the upgrade finishes, **press any key to interrupt autoboot**.

    cd /tmp
    wget http://IP-ADDRESS:8080/openwrt-snapshot-*-mpc85xx-p1020-sophos_red-50-rev1-squashfs-sysupgrade.bin
    sysupgrade -n /tmp/openwrt-snapshot-*-mpc85xx-p1020-sophos_red-50-rev1-squashfs-sysupgrade.bin

------------------------------------------------------------------------

### 5. Extract the Raw FIT Kernel on the Host

The RED 50 boots the raw `kernel` partition directly from **U-Boot**.

Extract the `kernel` payload from the sysupgrade image and expose it via
**TFTP**.

Skip this step if you already downloaded `red50-kernel.fit`.

    tar xOf \
      openwrt-snapshot-*-mpc85xx-p1020-sophos_red-50-rev1-squashfs-sysupgrade.bin \
      sysupgrade-sophos_red-50-rev1/kernel \
      | sudo tee /srv/tftp/red50-kernel.fit >/dev/null

------------------------------------------------------------------------

### 6. Flash the Raw Kernel Partition from U-Boot

Interrupt the boot process and return to the **U-Boot prompt**.

Ensure the **TFTP server** is configured as described in Step 1.

    tftpboot 0x1000000 red50-kernel.fit
    nand erase 0x05200000 0x01000000
    nand write 0x1000000 0x05200000 ${filesize}

------------------------------------------------------------------------

### 7. Configure the Permanent OpenWrt Boot Command

Set the boot command and reboot:

    setenv owrt_boot 'setenv bootargs console=ttyS0,115200 ubi.mtd=ubi ubi.block=0,rootfs root=/dev/ubiblock0_0 rootfstype=squashfs ro; nand read 0x1000000 0x05200000 0x01000000; bootm 0x1000000'
    setenv bootcmd 'run owrt_boot'
    saveenv
    reset


### License
OpenWrt is licensed under GPL-2.0

* The OpenWrt source code: https://github.com/openwrt/openwrt

Many thanks to:
* [ddimension](https://github.com/ddimension) 
* André Valentin (<avalentin@marcant.net>)

for their inital support added (https://github.com/ddimension/openwrt/tree/sophos_red50_upstream) 

### Links used:
https://github.com/ddimension/openwrt/commit/5dba356d33c1e874e65db9cdfd957689413b671a
https://github.com/ddimension/openwrt/commit/19a87f6dad09f13a0f1e116dccda69b0958d70c2
https://git.openwrt.org/openwrt/openwrt/commit/?id=6150f9ceab7c34360cb877b6b258dc9f1d3e5473
https://github.com/openwrt/openwrt/pull/10160

