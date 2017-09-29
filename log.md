### 1


U-Boot SPL 2016.09-dirty (Apr 14 2017 - 15:34:55)
DRAM: 1024 MiB
CPU: 912000000Hz, AXI/AHB/APB: 3/2/2
Trying to boot from MMC1


U-Boot 2016.09-dirty (Apr 14 2017 - 15:34:55 +0300) Allwinner Technology

CPU:   Allwinner A20 (SUN7I)
Model: Olimex A20-OLinuXino-LIME2
I2C:   ready
DRAM:  1 GiB
MMC:   SUNXI SD/MMC: 0, SUNXI SD/MMC: 1
*** Warning - bad CRC, using default environment

In:    serial
Out:   serial
Err:   serial
SCSI:  AHCI PHY power up failed.
Net:   eth0: ethernet@01c50000
starting USB...
USB0:   USB EHCI 1.00
USB1:   USB OHCI 1.0
USB2:   USB EHCI 1.00
USB3:   USB OHCI 1.0
scanning bus 0 for devices... 1 USB Device(s) found
scanning bus 2 for devices... 1 USB Device(s) found
Hit any key to stop autoboot:  0
switch to partitions #0, OK
mmc0 is current device
Scanning mmc 0:1...
Found U-Boot script /boot.scr
reading /boot.scr
358 bytes read in 15 ms (22.5 KiB/s)
## Executing script at 43100000
reading script.bin
53924 bytes read in 52 ms (1012.7 KiB/s)
reading uImage
4492128 bytes read in 339 ms (12.6 MiB/s)
## Booting kernel from Legacy Image at 42000000 ...
   Image Name:   Linux-3.4.103-00033-g9a1cd034181
   Image Type:   ARM Linux Kernel Image (uncompressed)
   Data Size:    4492064 Bytes = 4.3 MiB
   Load Address: 40008000
   Entry Point:  40008000
   Verifying Checksum ... OK
   Loading Kernel Image ... OK
Using machid 0x10bb from environment

Starting kernel ...







<6>Booting Linux on physical CPU 0
<6>Initializing cgroup subsys cpuset
<6>Initializing cgroup subsys cpu
<5>Linux version 3.4.103-00033-g9a1cd034181a-dirty (root@debian) (gcc version 4.9.2 20140904 (prerelease) (crosstool-NG linaro-1.13.1-4.9-2014.09 - Linaro GCC 4.9-2014.09) ) #44 SMP PREEMPT Fri Mar 10 08:50:33 EET 2017
CPU: ARMv7 Processor [410fc074] revision 4 (ARMv7), cr=10c5387d
CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
Machine: sun7i
<6>Memory Reserved:
<6>     SYS  : 0x43000000 - 0x4300ffff  (  64 kB)
<6>     VE   : 0x44000000 - 0x48ffffff  (  80 MB)
<6>     G2D  : 0x49000000 - 0x49ffffff  (  16 MB)
<6>     LCD  : 0x4a000000 - 0x4bffffff  (  32 MB)
Memory policy: ECC disabled, Data cache writealloc
<6>sunxi: Allwinner A20 (AW1651/sun7i) detected.
<7>On node 0 totalpages: 262144
<7>free_area_init_node: node 0, pgdat c0868a00, node_mem_map d0000000
<7>  DMA zone: 512 pages used for memmap
<7>  DMA zone: 0 pages reserved
<7>  DMA zone: 65024 pages, LIFO batch:15
<7>  Normal zone: 1008 pages used for memmap
<7>  Normal zone: 128016 pages, LIFO batch:31
<7>  HighMem zone: 528 pages used for memmap
<7>  HighMem zone: 67056 pages, LIFO batch:15
<6>PERCPU: Embedded 7 pages/cpu @d0808000 s7680 r8192 d12800 u32768
<7>pcpu-alloc: s7680 r8192 d12800 u32768 alloc=8*4096<c>
<7>pcpu-alloc: <c>[0] <c>0 <c>[0] <c>1 <c>
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 260096
<5>Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait panic=10
<6>PID hash table entries: 4096 (order: 2, 16384 bytes)
<6>Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
<6>Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
<6>allocated 2097152 bytes of page_cgroup
<6>please try 'cgroup_disable=memory' option if you don't want memory cgroups
<6>Memory: 1024MB = 1024MB total
<5>Memory: 896844k/896844k available, 151732k reserved, 270336K highmem
<5>Virtual kernel memory layout:
    vector  : 0xffff0000 - 0xffff1000   (   4 kB)
    fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
    vmalloc : 0xf0000000 - 0xff000000   ( 240 MB)
    lowmem  : 0xc0000000 - 0xef800000   ( 760 MB)
    pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
    modules : 0xbf000000 - 0xbfe00000   (  14 MB)
      .text : 0xc0008000 - 0xc07d2aa8   (7979 kB)
      .init : 0xc07d3000 - 0xc0815e00   ( 268 kB)
      .data : 0xc0816000 - 0xc086fbf8   ( 359 kB)
       .bss : 0xc086fc1c - 0xc093d790   ( 823 kB)
<6>SLUB: Genslabs=11, HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
<6>Preemptible hierarchical RCU implementation.
<6>     RCU dyntick-idle grace-period acceleration is enabled.
<6>     Additional per-CPU info printed with stalls.
<6>NR_IRQS:192
<6>Architected local timer running at 24.00MHz.
<6>sched_clock: 32 bits at 24MHz, resolution 41ns, wraps every 178956ms
<2>start_kernel(): bug: interrupts were enabled early
<6>Console: colour dummy device 80x30
<6>Calibrating delay loop... <c>1816.98 BogoMIPS (lpj=9084928)
<6>pid_max: default: 32768 minimum: 301
<6>Security Framework initialized
<6>AppArmor: AppArmor initialized
<6>Mount-cache hash table entries: 512
<6>Initializing cgroup subsys cpuacct
<6>Initializing cgroup subsys memory
<6>Initializing cgroup subsys devices
<6>Initializing cgroup subsys freezer
<6>Initializing cgroup subsys blkio
<6>Initializing cgroup subsys perf_event
<6>CPU: Testing write buffer coherency: ok
<6>CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
<6>hw perfevents: enabled with ARMv7 Cortex-A7 PMU driver, 5 counters available
<6>Setting up static identity map for 0x40574b78 - 0x40574bd0
CPU1: Booted secondary processor
<6>CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
<6>Brought up 2 CPUs
<6>SMP: Total of 2 processors activated (3640.52 BogoMIPS).
<6>devtmpfs: initialized
<6>dummy:
<6>NET: Registered protocol family 16
<6>DMA: preallocated 256 KiB pool for atomic coherent allocations
<6>hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
<6>hw-breakpoint: maximum watchpoint size is 8 bytes.
<6>[ccu-inf] aw clock manager init
<6>[ccu-inf] aw_ccu_init
<6>[ccu-inf] script config pll3 to 297MHz
<6>[ccu-inf] script config pll4 to 300MHz
<6>[ccu-inf] script config pll6 to 600MHz
<6>[ccu-inf] script config pll7 to 297MHz
<6>[ccu-inf] script config pll8 to 336MHz
<6>Init eGon pin module V2.0
<6>bio: create slab <bio-0> at 0
<5>SCSI subsystem initialized
<7>libata version 3.00 loaded.
<6>usbcore: registered new interface driver usbfs
<6>usbcore: registered new interface driver hub
<6>usbcore: registered new device driver usb
<6>Linux media interface: v0.10
<6>Linux video capture interface: v2.00
<6>Advanced Linux Sound Architecture Driver Version 1.0.25.
<6>cfg80211: Calling CRDA to update world regulatory domain
<6>Switching to clocksource arch_sys_counter
<5>FS-Cache: Loaded
<6>CacheFiles: Loaded
<6>AppArmor: AppArmor Filesystem Enabled
[usb_manager]: CONFIG_USB_SW_SUNXI_USB0_OTG
[sw_hcd0]: usb host driver initialize........
[sw_hcd0]: open_usb_clock
[sw_hcd0]: host_init_state = 1
[sw_hcd0]: platform is usb host
[sw_hcd0]: sw_hcd_host0: ConfigData=0xde (UTMI-8, dyn FIFOs, bulk combine, bulk split, HB-ISO Rx (X), HB-ISO Tx (X), SoftConn)
[sw_hcd0]: sw_hcd_init_controller: sw_hcd_host0: USB Host mode controller at f1c13000 using PIO, IRQ 70
<6>sw_hcd_host0 sw_hcd_host0: sw_hcd host driver
<6>sw_hcd_host0 sw_hcd_host0: new USB bus registered, assigned bus number 1
<6>hub 1-0:1.0: USB hub found
<6>hub 1-0:1.0: 1 port detected
wrn: hcd is not enable, need not start hcd
[sw_hcd0]: sw_usb_host0_disable start
-------sw_hcd0_soft_disconnect---------
is_on = 0, hcd0_set_vbus_cnt = 0
[sw_hcd_host0]: Set USB Power Off
wrn: hcd is not enable, need not stop hcd
[sw_hcd0]: close_usb_clock
[sw_hcd0]: sw_usb_host0_disable end
[sw_udc]: udc_init: version 20080411
<6>NET: Registered protocol family 2
<6>IP route cache hash table entries: 32768 (order: 5, 131072 bytes)
<6>TCP established hash table entries: 131072 (order: 8, 1048576 bytes)
<6>TCP bind hash table entries: 65536 (order: 7, 786432 bytes)
<6>TCP: Hash tables configured (established 131072 bind 65536)
<6>TCP: reno registered
<6>UDP hash table entries: 512 (order: 2, 16384 bytes)
<6>UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
<6>NET: Registered protocol family 1
<6>RPC: Registered named UNIX socket transport module.
<6>RPC: Registered udp transport module.
<6>RPC: Registered tcp transport module.
<6>RPC: Registered tcp NFSv4.1 backchannel transport module.
<6>audit: initializing netlink socket (disabled)
<5>type=2000 audit(0.600:1): initialized
highmem bounce pool size: 64 pages
<5>VFS: Disk quotas dquot_6.5.2
Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
<5>NFS: Registering the id_resolver key type
<6>NTFS driver 2.1.30 [Flags: R/W].
<6>fuse init (API version 7.18)
<6>msgmni has been set to 1223
<6>alg: No test for stdrng (krng)
<6>Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
<6>io scheduler noop registered
<6>io scheduler deadline registered
<6>io scheduler cfq registered (default)
<6>hdmi_cec: bus registered
<6>Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
<6>[uart]: used uart info.: 0x11
<6>[uart]: serial probe 0 irq 33 mapbase 0x01c28000
<6>sunxi-uart.0: ttyS0 at MMIO 0x1c28000 (irq = 33) is a U6_16550A
[    0.000000] Booting Linux on physical CPU 0
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
[    0.000000] Linux version 3.4.103-00033-g9a1cd034181a-dirty (root@debian) (gcc version 4.9.2 20140904 (prerelease) (crosstool-NG linaro-1.13.1-4.9-2014.09 - Linaro GCC 4.9-2014.09) ) #44 SMP PREEMPT Fri Mar 10 08:50:33 EET 2017
[    0.000000] Memory Reserved:
[    0.000000]  SYS  : 0x43000000 - 0x4300ffff  (  64 kB)
[    0.000000]  VE   : 0x44000000 - 0x48ffffff  (  80 MB)
[    0.000000]  G2D  : 0x49000000 - 0x49ffffff  (  16 MB)
[    0.000000]  LCD  : 0x4a000000 - 0x4bffffff  (  32 MB)
[    0.000000] sunxi: Allwinner A20 (AW1651/sun7i) detected.
[    0.000000] PERCPU: Embedded 7 pages/cpu @d0808000 s7680 r8192 d12800 u32768
[    0.000000] Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait panic=10
[    0.000000] PID hash table entries: 4096 (order: 2, 16384 bytes)
[    0.000000] Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
[    0.000000] Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
[    0.000000] allocated 2097152 bytes of page_cgroup
[    0.000000] please try 'cgroup_disable=memory' option if you don't want memory cgroups
[    0.000000] Memory: 1024MB = 1024MB total
[    0.000000] Memory: 896844k/896844k available, 151732k reserved, 270336K highmem
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
[    0.000000]     fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
[    0.000000]     vmalloc : 0xf0000000 - 0xff000000   ( 240 MB)
[    0.000000]     lowmem  : 0xc0000000 - 0xef800000   ( 760 MB)
[    0.000000]     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
[    0.000000]     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
[    0.000000]       .text : 0xc0008000 - 0xc07d2aa8   (7979 kB)
[    0.000000]       .init : 0xc07d3000 - 0xc0815e00   ( 268 kB)
[    0.000000]       .data : 0xc0816000 - 0xc086fbf8   ( 359 kB)
[    0.000000]        .bss : 0xc086fc1c - 0xc093d790   ( 823 kB)
[    0.000000] SLUB: Genslabs=11, HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
[    0.000000] Preemptible hierarchical RCU implementation.
[    0.000000]  RCU dyntick-idle grace-period acceleration is enabled.
[    0.000000]  Additional per-CPU info printed with stalls.
[    0.000000] NR_IRQS:192
[    0.000000] Architected local timer running at 24.00MHz.
[    0.000000] sched_clock: 32 bits at 24MHz, resolution 41ns, wraps every 178956ms
[    0.000000] start_kernel(): bug: interrupts were enabled early
[    0.000000] Console: colour dummy device 80x30
[    0.010891] Calibrating delay loop... 1816.98 BogoMIPS (lpj=9084928)
[    0.076002] pid_max: default: 32768 minimum: 301
[    0.079182] Security Framework initialized
[    0.082351] AppArmor: AppArmor initialized
[    0.085914] Mount-cache hash table entries: 512
[    0.090149] Initializing cgroup subsys cpuacct
[    0.093510] Initializing cgroup subsys memory
[    0.096937] Initializing cgroup subsys devices
[    0.100336] Initializing cgroup subsys freezer
[    0.103575] Initializing cgroup subsys blkio
[    0.107252] Initializing cgroup subsys perf_event
[    0.110825] CPU: Testing write buffer coherency: ok
[    0.116044] CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
[    0.123123] hw perfevents: enabled with ARMv7 Cortex-A7 PMU driver, 5 counters available
[    0.128660] Setting up static identity map for 0x40574b78 - 0x40574bd0
[    0.303591] CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
[    0.305606] Brought up 2 CPUs
[    0.310915] SMP: Total of 2 processors activated (3640.52 BogoMIPS).
[    0.314100] devtmpfs: initialized
[    0.319612] dummy:
[    0.323301] NET: Registered protocol family 16
[    0.329491] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.337080] hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
[    0.341904] hw-breakpoint: maximum watchpoint size is 8 bytes.
[    0.345059] [ccu-inf] aw clock manager init
[    0.347329] [ccu-inf] aw_ccu_init
[    0.351309] [ccu-inf] script config pll3 to 297MHz
[    0.355059] [ccu-inf] script config pll4 to 300MHz
[    0.358808] [ccu-inf] script config pll6 to 600MHz
[    0.362574] [ccu-inf] script config pll7 to 297MHz
[    0.366321] [ccu-inf] script config pll8 to 336MHz
[    0.369070] Init eGon pin module V2.0
[    0.377175] bio: create slab <bio-0> at 0
[    0.380626] SCSI subsystem initialized
[    0.388174] usbcore: registered new interface driver usbfs
[    0.392520] usbcore: registered new interface driver hub
[    0.396690] usbcore: registered new device driver usb
[    0.399772] Linux media interface: v0.10
[    0.403377] Linux video capture interface: v2.00
[    0.408973] Advanced Linux Sound Architecture Driver Version 1.0.25.
[    0.415154] cfg80211: Calling CRDA to update world regulatory domain
[    0.419643] Switching to clocksource arch_sys_counter
[    0.421750] FS-Cache: Loaded
[    0.423929] CacheFiles: Loaded
[    0.427761] AppArmor: AppArmor Filesystem Enabled
[    0.498221] sw_hcd_host0 sw_hcd_host0: sw_hcd host driver
[    0.504923] sw_hcd_host0 sw_hcd_host0: new USB bus registered, assigned bus number 1
[    0.508377] hub 1-0:1.0: USB hub found
[    0.511272] hub 1-0:1.0: 1 port detected
[    0.545537] NET: Registered protocol family 2
[    0.562552] IP route cache hash table entries: 32768 (order: 5, 131072 bytes)
[    0.569491] TCP established hash table entries: 131072 (order: 8, 1048576 bytes)
[    0.577178] TCP bind hash table entries: 65536 (order: 7, 786432 bytes)
[    0.583828] TCP: Hash tables configured (established 131072 bind 65536)
[    0.586030] TCP: reno registered
[    0.590909] UDP hash table entries: 512 (order: 2, 16384 bytes)
[    0.596259] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
[    0.599858] NET: Registered protocol family 1
[    0.605203] RPC: Registered named UNIX socket transport module.
[    0.608865] RPC: Registered udp transport module.
[    0.612522] RPC: Registered tcp transport module.
[    0.618003] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.623474] audit: initializing netlink socket (disabled)
[    0.627241] type=2000 audit(0.600:1): initialized
[    0.643542] VFS: Disk quotas dquot_6.5.2
[    0.655865] NFS: Registering the id_resolver key type
[    0.660506] NTFS driver 2.1.30 [Flags: R/W].
[    0.663875] fuse init (API version 7.18)
[    0.667347] msgmni has been set to 1223
[    0.675128] alg: No test for stdrng (krng)
[    0.681840] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
[    0.684753] io scheduler noop registered
[    0.687980] io scheduler deadline registered
[    0.691672] io scheduler cfq registered (default)
[    0.694488] hdmi_cec: bus registered
[    0.700052] Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
[    0.704686] [uart]: used uart info.: 0x11
[    0.709379] [uart]: serial probe 0 irq 33 mapbase 0x01c28000
[    0.735719] sunxi-uart.0: ttyS0 at MMIO 0x1c28000 (irq = 33) is a U6_16550A
<6>console [ttyS0] enabled
[    1.362498] console [ttyS0] enabled
<6>[uart]: serial probe 4 irq 49 mapbase 0x01c29000
[    1.370901] [uart]: serial probe 4 irq 49 mapbase 0x01c29000
<6>sunxi-uart.4: ttyS1 at MMIO 0x1c29000 (irq = 49) is a U6_16550A
[    1.402816] sunxi-uart.4: ttyS1 at MMIO 0x1c29000 (irq = 49) is a U6_16550A
<7>G2D: drv_g2d_init
<6>G2D: g2dmem: g2d_start=49000000, g2d_size=1000000
[    1.417073] G2D: g2dmem: g2d_start=49000000, g2d_size=1000000
<6>G2D: head:c9000000,tail:ca000000
[    1.426057] G2D: head:c9000000,tail:ca000000
<6>G2D: Module initialized.major:250
[    1.433678] G2D: Module initialized.major:250
<6>brd: module loaded
[    1.441117] brd: module loaded
<6>loop: module loaded
[    1.450017] loop: module loaded
nand driver is disabled
SATA AHCI Phy Power Failed!!
SATA AHCI Phy Calibration Failed!!
<6>sw_ahci sw_ahci.0: controller can't do PMP, turning off CAP_PMP
[    1.660905] sw_ahci sw_ahci.0: controller can't do PMP, turning off CAP_PMP
<4>sw_ahci sw_ahci.0: forcing PORTS_IMPL to 0x1
[    1.672134] sw_ahci sw_ahci.0: forcing PORTS_IMPL to 0x1
<6>sw_ahci sw_ahci.0: AHCI 0001.0100 32 slots 1 ports 3 Gbps 0x1 impl platform mode
[    1.684887] sw_ahci sw_ahci.0: AHCI 0001.0100 32 slots 1 ports 3 Gbps 0x1 impl platform mode
<6>sw_ahci sw_ahci.0: flags: ncq sntf pm led clo only pio slum part ccc
[    1.699764] sw_ahci sw_ahci.0: flags: ncq sntf pm led clo only pio slum part ccc
<6>scsi0 : sw_ahci_platform
[    1.710614] scsi0 : sw_ahci_platform
<6>ata1: SATA max UDMA/133 mmio [mem 0x01c18000-0x01c18fff] port 0x100 irq 88
[    1.721397] ata1: SATA max UDMA/133 mmio [mem 0x01c18000-0x01c18fff] port 0x100 irq 88
<4>emac_init fetch emac using configuration failed
[    1.734146] emac_init fetch emac using configuration failed
<6>emac driver is disabled
[    1.742169] emac driver is disabled
<6>PPP generic driver version 2.4.2
[    1.748871] PPP generic driver version 2.4.2
<6>PPP BSD Compression module registered
[    1.757052] PPP BSD Compression module registered
<6>PPP Deflate Compression module registered
[    1.765778] PPP Deflate Compression module registered
<6>PPP MPPE Compression module registered
[    1.775807] PPP MPPE Compression module registered
<6>NET: Registered protocol family 24
[    1.784033] NET: Registered protocol family 24
<6>ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    1.794499] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
<6>ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    1.806240] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[sw-ehci1]: open clock
[sw-ehci1]: Set USB Power ON
<6>sw-ehci sw-ehci.1: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
[    1.843959] sw-ehci sw-ehci.1: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
<6>sw-ehci sw-ehci.1: new USB bus registered, assigned bus number 2
[    1.857741] sw-ehci sw-ehci.1: new USB bus registered, assigned bus number 2
<6>sw-ehci sw-ehci.1: irq 71, io mem 0x01c14000
[    1.869185] sw-ehci sw-ehci.1: irq 71, io mem 0x01c14000
<6>sw-ehci sw-ehci.1: USB 2.0 started, EHCI 1.00
[    1.894071] sw-ehci sw-ehci.1: USB 2.0 started, EHCI 1.00
<6>hub 2-0:1.0: USB hub found
[    1.902853] hub 2-0:1.0: USB hub found
<6>hub 2-0:1.0: 1 port detected
[    1.909499] hub 2-0:1.0: 1 port detected
[sw-ohci1]: open clock
<6>sw-ohci sw-ohci.1: SW USB2.0 'Open' Host Controller (OHCI) Driver
[    1.942171] sw-ohci sw-ohci.1: SW USB2.0 'Open' Host Controller (OHCI) Driver
<6>sw-ohci sw-ohci.1: new USB bus registered, assigned bus number 3
[    1.955522] sw-ohci sw-ohci.1: new USB bus registered, assigned bus number 3
<6>sw-ohci sw-ohci.1: irq 96, io mem 0x01c14400
[    1.966877] sw-ohci sw-ohci.1: irq 96, io mem 0x01c14400
<6>hub 3-0:1.0: USB hub found
[    2.037150] hub 3-0:1.0: USB hub found
<6>hub 3-0:1.0: 1 port detected
[    2.043825] hub 3-0:1.0: 1 port detected
[sw-ehci2]: open clock
<6>ata1: SATA link down (SStatus 0 SControl 300)
[    2.064089] ata1: SATA link down (SStatus 0 SControl 300)
[sw-ehci2]: Set USB Power ON
<6>sw-ehci sw-ehci.2: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
[    2.079531] sw-ehci sw-ehci.2: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
<6>sw-ehci sw-ehci.2: new USB bus registered, assigned bus number 4
[    2.093254] sw-ehci sw-ehci.2: new USB bus registered, assigned bus number 4
<6>sw-ehci sw-ehci.2: irq 72, io mem 0x01c1c000
[    2.104707] sw-ehci sw-ehci.2: irq 72, io mem 0x01c1c000
<6>sw-ehci sw-ehci.2: USB 2.0 started, EHCI 1.00
[    2.134073] sw-ehci sw-ehci.2: USB 2.0 started, EHCI 1.00
<6>hub 4-0:1.0: USB hub found
[    2.142863] hub 4-0:1.0: USB hub found
<6>hub 4-0:1.0: 1 port detected
[    2.149496] hub 4-0:1.0: 1 port detected
[sw-ohci2]: open clock
<6>sw-ohci sw-ohci.2: SW USB2.0 'Open' Host Controller (OHCI) Driver
[    2.182170] sw-ohci sw-ohci.2: SW USB2.0 'Open' Host Controller (OHCI) Driver
<6>sw-ohci sw-ohci.2: new USB bus registered, assigned bus number 5
[    2.195543] sw-ohci sw-ohci.2: new USB bus registered, assigned bus number 5
<6>sw-ohci sw-ohci.2: irq 97, io mem 0x01c1c400
[    2.206909] sw-ohci sw-ohci.2: irq 97, io mem 0x01c1c400
<6>hub 5-0:1.0: USB hub found
[    2.277013] hub 5-0:1.0: USB hub found
<6>hub 5-0:1.0: 1 port detected
[    2.283684] hub 5-0:1.0: 1 port detected
<6>mousedev: PS/2 mouse device common for all mice
[    2.292690] mousedev: PS/2 mouse device common for all mice
===========================hv_keypad_init=====================
========HV Inital ===================
<3>tkey_fetch_sysconfig_para: tkey_unused.
[    2.311191] tkey_fetch_sysconfig_para: tkey_unused.
hv_keypad_init: after fetch_sysconfig_para:  normal_i2c: 0x0. normal_i2c[1]: 0x0
<3>sunxi-rtc sunxi-rtc: Warning: RTC time is wrong!
[    2.328389] sunxi-rtc sunxi-rtc: Warning: RTC time is wrong!
<6>sunxi-rtc sunxi-rtc: rtc core: registered rtc as rtc0
[    2.339344] sunxi-rtc sunxi-rtc: rtc core: registered rtc as rtc0
<6>i2c /dev entries driver
[    2.347946] i2c /dev entries driver
config i2c gpio with gpio_config api
<6>axp_mfd 0-0034: AXP (CHIP ID: 0x41) detected
[    2.360825] axp_mfd 0-0034: AXP (CHIP ID: 0x41) detected
<6>axp_mfd 0-0034: AXP internal temperature monitoring enabled
[    2.371962] axp_mfd 0-0034: AXP internal temperature monitoring enabled
<4>i2c i2c-0: Invalid probe address 0x00
[    2.383193] i2c i2c-0: Invalid probe address 0x00
<6>I2C: i2c-0: AW16XX I2C adapter
[    2.391051] I2C: i2c-0: AW16XX I2C adapter
config i2c gpio with gpio_config api
<4>i2c i2c-1: Invalid probe address 0x00
[    2.402564] i2c i2c-1: Invalid probe address 0x00
<6>I2C: i2c-1: AW16XX I2C adapter
[    2.410342] I2C: i2c-1: AW16XX I2C adapter
config i2c gpio with gpio_config api
<4>i2c i2c-2: Invalid probe address 0x00
[    2.421749] i2c i2c-2: Invalid probe address 0x00
<6>I2C: i2c-2: AW16XX I2C adapter
[    2.429521] I2C: i2c-2: AW16XX I2C adapter
[ace_drv] start!!!
[ace_drv] init end!!!
[pa_drv] start!!!
[pa_drv] init end!!!
<6>axp20_ldo1: 1300 mV
[    2.443964] axp20_ldo1: 1300 mV
<6>axp20_ldo2: 1800 <--> 3300 mV at 3000 mV
[    2.452439] axp20_ldo2: 1800 <--> 3300 mV at 3000 mV
<6>axp20_ldo3: 700 <--> 3500 mV at 2800 mV
[    2.462560] axp20_ldo3: 700 <--> 3500 mV at 2800 mV
<6>axp20_ldo4: 1250 <--> 3300 mV at 2800 mV
[    2.472680] axp20_ldo4: 1250 <--> 3300 mV at 2800 mV
<6>axp20_buck2: 700 <--> 2275 mV at 1450 mV
[    2.483079] axp20_buck2: 700 <--> 2275 mV at 1450 mV
<3>somebody is trying to set dcdc3 range to (1300000, 1300000) uV
[    2.494628] somebody is trying to set dcdc3 range to (1300000, 1300000) uV
<3>but we keep dcdc3 = 1250000 uV from the bootloader
[    2.506531] but we keep dcdc3 = 1250000 uV from the bootloader
<6>axp20_buck3: 700 <--> 3500 mV at 1250 mV
[    2.516613] axp20_buck3: 700 <--> 3500 mV at 1250 mV
<6>axp20_ldoio0: 1800 <--> 3300 mV at 2800 mV
[    2.526506] axp20_ldoio0: 1800 <--> 3300 mV at 2800 mV
<6>input: axp20-supplyer as /devices/platform/sunxi-i2c.0/i2c-0/0-0034/axp20-supplyer.28/input/input0
[    2.541278] input: axp20-supplyer as /devices/platform/sunxi-i2c.0/i2c-0/0-0034/axp20-supplyer.28/input/input0
<4>axp20_ldo2: Failed to create debugfs directory
[    2.570060] axp20_ldo2: Failed to create debugfs directory
<6>cpuidle: using governor ladder
[    2.579601] cpuidle: using governor ladder
<6>cpuidle: using governor menu
[    2.586602] cpuidle: using governor menu
<6>[mmc-msg] sw_mci_init
[    2.592847] [mmc-msg] sw_mci_init
<6>[mmc-msg] MMC host used card: 0x5, boot card: 0x5, io_card 0
[    2.601910] [mmc-msg] MMC host used card: 0x5, boot card: 0x5, io_card 0
<6>[mmc-msg] sdc0 set round clock 400000, src 24000000
[    2.613895] [mmc-msg] sdc0 set round clock 400000, src 24000000
<6>[mmc-msg] sdc0 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.628089] [mmc-msg] sdc0 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set ios: clk 0Hz bm PP pm UP vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.646116] [mmc-msg] sdc0 set ios: clk 0Hz bm PP pm UP vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 Probe: base:0xf0146000 irq:64 sg_cpu:f0148000(4fc00000) ret 0.
[    2.662216] [mmc-msg] sdc0 Probe: base:0xf0146000 irq:64 sg_cpu:f0148000(4fc00000) ret 0.
<6>[mmc-msg] sdc0 power on
[    2.672850] [mmc-msg] sdc0 power on
<6>[mmc-msg] sdc2 set round clock 400000, src 24000000
[    2.682370] [mmc-msg] sdc2 set round clock 400000, src 24000000
<6>[mmc-msg] sdc2 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.696541] [mmc-msg] sdc2 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.713958] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set round clock 400000, src 24000000
[    2.744578] [mmc-msg] sdc0 set round clock 400000, src 24000000
<3>[mmc-err] smc 0 err, cmd 52,  RTO
[    2.835336] [mmc-err] smc 0 err, cmd 52,  RTO
<3>[mmc-err] smc 0 err, cmd 52,  RTO
[    2.843830] [mmc-err] smc 0 err, cmd 52,  RTO
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.856527] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.899034] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<3>[mmc-err] smc 0 err, cmd 5,  RTO
[    2.933729] [mmc-err] smc 0 err, cmd 5,  RTO
<3>[mmc-err] smc 0 err, cmd 5,  RTO
[    2.942028] [mmc-err] smc 0 err, cmd 5,  RTO
<3>[mmc-err] smc 0 err, cmd 5,  RTO
[    2.950339] [mmc-err] smc 0 err, cmd 5,  RTO
<3>[mmc-err] smc 0 err, cmd 5,  RTO
[    2.958651] [mmc-err] smc 0 err, cmd 5,  RTO
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.971898] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.008034] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.049034] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing SD-HS(SDR25) dt B
[    3.121212] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing SD-HS(SDR25) dt B
<6>[mmc-msg] sdc0 set ios: clk 50000000Hz bm PP pm ON vdd 3.3V width 1 timing SD-HS(SDR25) dt B
[    3.158119] [mmc-msg] sdc0 set ios: clk 50000000Hz bm PP pm ON vdd 3.3V width 1 timing SD-HS(SDR25) dt B
<6>[mmc-msg] sdc0 set round clock 42857143, src 600000000
[    3.184839] [mmc-msg] sdc0 set round clock 42857143, src 600000000
<6>[mmc-msg] sdc0 set ios: clk 50000000Hz bm PP pm ON vdd 3.3V width 4 timing SD-HS(SDR25) dt B
[    3.273171] [mmc-msg] sdc0 set ios: clk 50000000Hz bm PP pm ON vdd 3.3V width 4 timing SD-HS(SDR25) dt B
<6>mmc0: new high speed SDHC card at address 59b4
[    3.304137] mmc0: new high speed SDHC card at address 59b4
<6>mmcblk0: mmc0:59b4 SMI   3.75 GiB
[    3.323508] mmcblk0: mmc0:59b4 SMI   3.75 GiB
<1>Unable to handle kernel NULL pointer dereference at virtual address 00000000
<6> mmcblk0: p1 p2
[    3.347722] Unable to handle kernel NULL pointer dereference at virtual address 00000000
[    3.349474]  mmcblk0: p1 p2
<1>pgd = c0004000
[    3.362001] pgd = c0004000
<1>[00000000] *pgd=00000000[    3.367054] [00000000] *pgd=00000000

<0>Internal error: Oops: 5 [#1] PREEMPT SMP ARM
[    3.375080] Internal error: Oops: 5 [#1] PREEMPT SMP ARM
<d>Modules linked in:[    3.382216] Modules linked in:

CPU: 1    Not tainted  (3.4.103-00033-g9a1cd034181a-dirty #44)
[    3.391019] CPU: 1    Not tainted  (3.4.103-00033-g9a1cd034181a-dirty #44)
PC is at __list_add+0x20/0x9c
[    3.400594] PC is at __list_add+0x20/0x9c
LR is at insert_work+0x30/0x98
[    3.407388] LR is at insert_work+0x30/0x98
pc : [<c02f3660>]    lr : [<c004bcbc>]    psr: 60000093
sp : ee8ffea0  ip : 00000301  fp : 00000000
[    3.420330] pc : [<c02f3660>]    lr : [<c004bcbc>]    psr: 60000093
[    3.420336] sp : ee8ffea0  ip : 00000301  fp : 00000000
r10: 00000000  r9 : ee8dc800  r8 : ee8dc93c
[    3.435714] r10: 00000000  r9 : ee8dc800  r8 : ee8dc93c
r7 : 80000093  r6 : ef1cc34c  r5 : d0815154  r4 : 00000000
[    3.446143] r7 : 80000093  r6 : ef1cc34c  r5 : d0815154  r4 : 00000000
r3 : 00000000  r2 : d0815154  r1 : 00000000  r0 : ef1cc34c
[    3.457871] r3 : 00000000  r2 : d0815154  r1 : 00000000  r0 : ef1cc34c
Flags: nZCv  IRQs off  FIQs on  Mode SVC_32  ISA ARM  Segment kernel
[    3.470468] Flags: nZCv  IRQs off  FIQs on  Mode SVC_32  ISA ARM  Segment kernel
Control: 10c5387d  Table: 4000406a  DAC: 00000015
[    3.482286] Control: 10c5387d  Table: 4000406a  DAC: 00000015

PC: 0xc02f35e0:
[    3.489680]
[    3.489682] PC: 0xc02f35e0:
35e0 [    3.494398] 35e0  e30d0094 e30d0094 e34c0060 e34c0060 ebf51063 ebf51063 e3500000 e3500000 1a000004 1a000004 e3c6603f e3c6603f e5963004 e5963004 e2433001 e2433001

3600 [    3.509603] 3600  e5863004 e5863004 eaffffda eaffffda e594200c e594200c e3010570 e3010570 e5941004 e5941004 e34c0074 e34c0074 e5923218 e5923218 e2822fbd e2822fbd

3620 [    3.524808] 3620  e2411001 e2411001 eb09e908 eb09e908 e30105b4 e30105b4 e1a01007 e1a01007 e34c0074 e34c0074 ebf647dc ebf647dc eb09e7bb eb09e7bb eaffffec eaffffec

3640 [    3.540013] 3640  e92d4070 e92d4070 e1a05002 e1a05002 e5923004 e5923004 e24dd008 e24dd008 e1a04001 e1a04001 e1a06000 e1a06000 e1530001 e1530001 1a000008 1a000008

3660 [    3.555218] 3660  e5943000 e5943000 e1550003 e1550003 1a000011 1a000011 e5856004 e5856004 e5865000 e5865000 e5864004 e5864004 e5846000 e5846000 e28dd008 e28dd008

3680 [    3.570423] 3680  e8bd8070 e8bd8070 e30125c4 e30125c4 e3010614 e3010614 e58d3000 e58d3000 e34c2074 e34c2074 e1a03001 e1a03001 e58d5004 e58d5004 e34c0074 e34c0074

36a0 [    3.585628] 36a0  e3a0101c e3a0101c ebf50f72 ebf50f72 e5943000 e5943000 e1550003 e1550003 0affffed 0affffed e3012628 e3012628 e3010614 e3010614 e58d3000 e58d3000

36c0 [    3.600834] 36c0  e34c2074 e34c2074 e58d4004 e58d4004 e34c0074 e34c0074 e1a03005 e1a03005 e3a01020 e3a01020 ebf50f66 ebf50f66 eaffffe3 eaffffe3 e52de004 e52de004


LR: 0xc004bc3c:
[    3.617253]
[    3.617256] LR: 0xc004bc3c:
bc3c [    3.621971] bc3c  e1820f91 e1820f91 e3300000 e3300000 1afffffa 1afffffa f57ff05f f57ff05f e3510000 e3510000 0a000007 0a000007 e1a00004 e1a00004 eb025af4 eb025af4

bc5c [    3.637175] bc5c  e1a00005 e1a00005 eb14a2ff eb14a2ff e1a01006 e1a01006 e2850e19 e2850e19 e8bd4070 e8bd4070 ea0a608c ea0a608c e1a00003 e1a00003 ebffa3e3 ebffa3e3

bc7c [    3.652379] bc7c  eafffff4 eafffff4 e7f001f2 e7f001f2 e7f001f2 e7f001f2 e7f001f2 e7f001f2 e92d4010 e92d4010 e3833005 e3833005 e591c000 e591c000 e5904000 e5904000

bc9c [    3.667583] bc9c  e31c0001 e31c0001 0a00001e 0a00001e e1833000 e1833000 e1a00001 e1a00001 e4803004 e4803004 f57ff05f f57ff05f e5921004 e5921004 eb0a9e60 eb0a9e60

bcbc [    3.682788] bcbc  f57ff05f f57ff05f e5941010 e5941010 e3510002 e3510002 0a000011 0a000011 e3082658 e3082658 e30536c0 e30536c0 e34c2082 e34c2082 e34c3081 e34c3081

bcdc [    3.697993] bcdc  e7922101 e7922101 e0833002 e0833002 e5933000 e5933000 e3530000 e3530000 1a000002 1a000002 e1a00004 e1a00004 e8bd4010 e8bd4010 eafffe12 eafffe12

bcfc [    3.713197] bcfc  e5943014 e5943014 e3130010 e3130010 08bd8010 08bd8010 e1a00004<3>[mmc-err] update clock timeout, fatal error
 e1a00004
[ <   3.724649] [mmc-err] update clock timeout, fatal error
6>[mmc-msg] sdc2 Probe: base:0xf014a000 irq:66 sg_cpu:f014c000(4fc01000) ret 0.
[ [   3.737937] [mmc-msg] sdc2 Probe: base:0xf014a000 irq:66 sg_cpu:f014c000(4fc01000) ret 0.
mmc_pm]: failed to fetch sdio card configuration!
[ <   3.750609] [mmc_pm]: failed to fetch sdio card configuration!
6>sunxi_leds driver init
[    <3.758772] sunxi_leds driver init
7>Registered led device: green:ph02:led1
[  <  3.765904] Registered led device: green:ph02:led1
6>ledtrig-cpu: registered to indicate activity on CPUs
[    3.77<5636] ledtrig-cpu: registered to indicate activity on CPUs
6>usbcore: registered new interface driver usbhid
[ <   3.786141] usbcore: registered new interface driver usbhid
6>usbhid: USB HID core driver
[    3.794478] usbhid: USB HID core driver
 e8bd4010[    3.799099]  e8bd4010 eafffe0c eafffe0c e3003040 e3003040 e34c3090 e34c3090

bd1c [    3.806750] bd1c  eafffff0 eafffff0 ebffffd8 ebffffd8 e30bc5bc e30bc5bc e92d47f0 e92d47f0 e34cc004 e34cc004 e1a04001 e1a04001 e281e004 e281e004 e3a08000 e3a08000


SP: 0xee8ffe20:
[    3.823173]
[    3.823176] SP: 0xee8ffe20:
fe20 [    3.827891] fe20  d05d1c00<6>IPv4 over IPv4 tunneling driver
 d05d1c00<
6>TCP: cubic regist[    3.833564] IPv4 over IPv4 tunneling driver
ered
[ <   3.840951] TCP: cubic registered
6>Initializing XFRM netlink socket
[    3.84<7469] Initializing XFRM netlink socket
6>NET: Registered protocol family 10
[    3.855113<] NET: Registered protocol family 10
6>IPv6 over IPv4 tunneling driver
[    3.86<2672] IPv6 over IPv4 tunneling driver
6>NET: Registered protocol family 17
[ <   3.870234] NET: Registered protocol family 17
6>NET: Registered protocol family 15
[ [   3.878051] NET: Registered protocol family 15
mmc_pm]: No sdio card, please check your config !!
[ <   3.887080] [mmc_pm]: No sdio card, please check your config !!
5>Registering the dns_resolver key type
[    3.896630] Registering the dns_resolver key type
 c00e2508[    3.902118]  c00e2508 ee8fe000 ee8fe000 ee8e0c00 ee8e0c00 8020001f 8020001f 00000000 00000000 00000000 00000000 8020001f 8020001f

fe40 [    3.914509] fe40  c02f3660 c02f3660 60000093 60000093 ffffffff ffffffff ee8ffe8c ee8ffe8c ee8dc93c ee8dc93c c000e898 c000e898 ef1cc34c ef1cc34c 00000000 00000000

fe60 [    3.929716] fe60  d0815154 d0815154 00000000 00000000 00000000 00000000 d0815154 d0815154 ef1cc34c ef1cc34c 80000093 80000093 ee8dc93c ee8dc93c ee8dc800 ee8dc800

fe80 [    3.944923] fe80  00000000 00000000 00000000 00000000 00000301 00000301 ee8ffea0 ee8ffea0 c004bcbc c004bcbc c02f3660 c02f3660 60000093 60000093 ffffffff ffffffff

fea0 [    3.960130] fea0  d0810640 d0810640 ee8fe000 ee8fe000 00000000 00000000 d0810640 d0810640 ef0ca700 ef0ca700 c004bcbc c004bcbc ef1cc348 ef1cc348 c004d040 c004d040

fec0 [    3.975337] fec0  00000000 00000000 0000000a 0000000a 0000001e 0000001e ef1cc348 ef1cc348 00000001 00000001 ef0ca700 ef0ca700 ee8dc80c ee8dc80c ee8dc93c ee8dc93c

fee0 [    3.990543] fee0  ee8dc800 ee8dc800 00000000 00000000 00000000 00000000 c004d368 c004d368 ef0ca700 ef0ca700 ef1cc348 ef1cc348 00000000 00000000 c004d394 c004d394

ff00 [    4.005751] ff00  ee8e33c0 ee8e33c0 ee86f020 ee86f020 00000000 00000000 c02c8f58 c02c8f58 00000000 00000000 ee8e33c0 ee8e33c0 00000000 00000000 c02ca2cc c02ca2cc


R0: 0xef1cc2cc:
[    4.022172]
[    4.022175] R0: 0xef1cc2cc:
c2cc [    4.026891] c2cc  ef1cc030 ef1cc030 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c2ec [    4.042098] c2ec  00000000 00000000 00000001 00000001 00000001 00000001 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 ffffffff ffffffff

c30c [    4.057304] c30c  00000001 00000001 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 c08fef80 c08fef80 c02ddbc0 c02ddbc0 ef1cc000 ef1cc000

c32c [    4.072511] c32c  ffffffff ffffffff ffffffff ffffffff 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 d0815107 d0815107

c34c [    4.087717] c34c  ef1cc34c ef1cc34c ef1cc34c ef1cc34c c02dbe10 c02dbe10 ee8c4980 ee8c4980 ee8e7000 ee8e7000 00000000 00000000 00000000 00000000 00000000 00000000

c36c [    4.102925] c36c  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c38c [    4.118131] c38c  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000008 00000008

c3ac [    4.133338] c3ac  00000000 00000000 00000008 00000008 00000019 00000019 0000000c 0000000c 00000002 00000002 00004000 00004000 00000004 00000004 0000000a 0000000a


R2: 0xd08150d4:
[    4.149759]
[    4.149762] R2: 0xd08150d4:
50d4 [    4.154478] 50d4  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

50f4 [    4.169685] 50f4  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000001 00000001

5114 [    4.184891] 5114  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

5134 [    4.200098] 5134  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

5154 [    4.215305] 5154  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

5174 [    4.230511] 5174  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

5194 [    4.245718] 5194  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

51b4 [    4.260924] 51b4  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000


R5: 0xd08150d4:
[    4.277346]
[    4.277349] R5: 0xd08150d4:
50d4 [    4.282065] 50d4  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

50f4 [    4.297271] 50f4  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000001 00000001

5114 [    4.312478] 5114  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

5134 [    4.327684] 5134  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

5154 [    4.342891] 5154  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

5174 [    4.358098] 5174  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

5194 [    4.373305] 5194  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

51b4 [    4.388511] 51b4  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000


R6: 0xef1cc2cc:
[    4.404933]
[    4.404935] R6: 0xef1cc2cc:
c2cc [    4.409651] c2cc  ef1cc030 ef1cc030 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c2ec [    4.424857] c2ec  00000000 00000000 00000001 00000001 00000001 00000001 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 ffffffff ffffffff

c30c [    4.440064] c30c  00000001 00000001 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 c08fef80 c08fef80 c02ddbc0 c02ddbc0 ef1cc000 ef1cc000

c32c [    4.455271] c32c  ffffffff ffffffff ffffffff ffffffff 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 d0815107 d0815107

c34c [    4.470477] c34c  ef1cc34c ef1cc34c ef1cc34c ef1cc34c c02dbe10 c02dbe10 ee8c4980 ee8c4980 ee8e7000 ee8e7000 00000000 00000000 00000000 00000000 00000000 00000000

c36c [    4.485684] c36c  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c38c [    4.500891] c38c  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000008 00000008

c3ac [    4.516098] c3ac  00000000 00000000 00000008 00000008 00000019 00000019 0000000c 0000000c 00000002 00000002 00004000 00004000 00000004 00000004 0000000a 0000000a


R8: 0xee8dc8bc:
[    4.532519]
[    4.532521] R8: 0xee8dc8bc:
c8bc [    4.537236] c8bc  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c8dc [    4.552443] c8dc  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c8fc [    4.567650] c8fc  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c91c [    4.582856] c91c  00000000 00000000 00000000 00000000 ef1cc800 ef1cc800 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c93c [    4.598063] c93c  ee8e33c0 ee8e33c0 00000000 00000000 ee8dc998 ee8dc998 ee8dc9f8 ee8dc9f8 ee8dc9c8 ee8dc9c8 00000000 00000000 00000000 00000000 00000000 00000000

c95c [    4.613270] c95c  ee8dc95c ee8dc95c ee8dc95c ee8dc95c c0408d04 c0408d04 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c97c [    4.628477] c97c  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000012 00000012

c99c [    4.643683] c99c  00000000 00000000 00000900 00000900 00000000 00000000 00000000 00000000 00000000 00000000 000000b5 000000b5 00000000 00000000 00000000 00000000


R9: 0xee8dc780:
[    4.660104]
[    4.660106] R9: 0xee8dc780:
c780 [    4.664822] c780  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c7a0 [    4.680028] c7a0  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c7c0 [    4.695235] c7c0  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c7e0 [    4.710442] c7e0  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c800 [    4.725649] c800  00000001 00000001 00000000 00000000 ee8dcc00 ee8dcc00 ee8dc400 ee8dc400 ee848fc0 ee848fc0 00000000 00000000 00000000 00000000 00000000 00000000

c820 [    4.740856] c820  ee8dc820 ee8dc820 ee8dc820 ee8dc820 00000000 00000000 c04163fc c04163fc ee8dc800 ee8dc800 ee86f020 ee86f020 00000000 00000000 00000000 00000000

c840 [    4.756063] c840  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

c860 [    4.771270] c860  00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000

<0>Process mmcqd/0 (pid: 56, stack limit = 0xee8fe2f0)
[    4.790900] Process mmcqd/0 (pid: 56, stack limit = 0xee8fe2f0)
<0>Stack: (0xee8ffea0 to 0xee900000)
[    4.800116] Stack: (0xee8ffea0 to 0xee900000)
<0>fea0: d0810640 ee8fe000 00000000 d0810640 ef0ca700 c004bcbc ef1cc348 c004d040
[    4.811589] fea0: d0810640 ee8fe000 00000000 d0810640 ef0ca700 c004bcbc ef1cc348 c004d040
<0>fec0: 00000000 0000000a 0000001e ef1cc348 00000001 ef0ca700 ee8dc80c ee8dc93c
[    4.826877] fec0: 00000000 0000000a 0000001e ef1cc348 00000001 ef0ca700 ee8dc80c ee8dc93c
<0>fee0: ee8dc800 00000000 00000000 c004d368 ef0ca700 ef1cc348 00000000 c004d394
[    4.842157] fee0: ee8dc800 00000000 00000000 c004d368 ef0ca700 ef1cc348 00000000 c004d394
<0>ff00: ee8e33c0 ee86f020 00000000 c02c8f58 00000000 ee8e33c0 00000000 c02ca2cc
[    4.857445] ff00: ee8e33c0 ee86f020 00000000 c02c8f58 00000000 ee8e33c0 00000000 c02ca2cc
<0>ff20: ee8e33c0 ee8dca38 ee8dc400 c04162b8 ee8fff44 ee8fe000 00000000 00000000
[    4.872733] ff20: ee8e33c0 ee8dca38 ee8dc400 c04162b8 ee8fff44 ee8fe000 00000000 00000000
<0>ff40: ee8dc80c 00000000 ee8dc400 ee8dc800 ee8dc400 ee8dc800 00000000 ee8fe000
[    4.888022] ff40: ee8dc80c 00000000 ee8dc400 ee8dc800 ee8dc400 ee8dc800 00000000 ee8fe000
<0>ff60: ee8dc80c ee8dc814 ee8e33c0 c0416514 00000000 ee8fe000 ee8fe008 ee8dc80c
[    4.903310] ff60: ee8dc80c ee8dc814 ee8e33c0 c0416514 00000000 ee8fe000 ee8fe008 ee8dc80c
<0>ff80: 00000000 ee86f020 00000000 ee8fe000 00000001 ee8dc814 ee8e33c0 c04179c0
[    4.918598] ff80: 00000000 ee86f020 00000000 ee8fe000 00000001 ee8dc814 ee8e33c0 c04179c0
<0>ffa0: 00000000 ef05bd5c ee8dc80c c0417964 00000013 00000000 00000000 00000000
[    4.933886] ffa0: 00000000 ef05bd5c ee8dc80c c0417964 00000013 00000000 00000000 00000000
<0>ffc0: 00000000 c0052718 c000f82c 00000000 ee8dc80c 00000000 00000000 00000000
[    4.949174] ffc0: 00000000 c0052718 c000f82c 00000000 ee8dc80c 00000000 00000000 00000000
<0>ffe0: ee8fffe0 ee8fffe0 ef05bd5c c0052688 c000f82c c000f82c ffffffff ffffffff
[    4.964462] ffe0: ee8fffe0 ee8fffe0 ef05bd5c c0052688 c000f82c c000f82c ffffffff ffffffff
[<c02f3660>] (__list_add+0x20/0x9c) from [<c004bcbc>] (insert_work+0x30/0x98)
[    4.979518] [<c02f3660>] (__list_add+0x20/0x9c) from [<c004bcbc>] (insert_work+0x30/0x98)
[<c004bcbc>] (insert_work+0x30/0x98) from [<c004d040>] (__queue_work+0xc4/0x3b0)
[    4.994815] [<c004bcbc>] (insert_work+0x30/0x98) from [<c004d040>] (__queue_work+0xc4/0x3b0)
[<c004d040>] (__queue_work+0xc4/0x3b0) from [<c004d368>] (queue_work_on+0x3c/0x44)
[    5.010541] [<c004d040>] (__queue_work+0xc4/0x3b0) from [<c004d368>] (queue_work_on+0x3c/0x44)
[<c004d368>] (queue_work_on+0x3c/0x44) from [<c004d394>] (queue_work+0x24/0x5c)
[    5.026179] [<c004d368>] (queue_work_on+0x3c/0x44) from [<c004d394>] (queue_work+0x24/0x5c)
[<c004d394>] (queue_work+0x24/0x5c) from [<c02c8f58>] (__blk_put_request+0x2c/0xc0)
[    5.041906] [<c004d394>] (queue_work+0x24/0x5c) from [<c02c8f58>] (__blk_put_request+0x2c/0xc0)
[<c02c8f58>] (__blk_put_request+0x2c/0xc0) from [<c02ca2cc>] (__blk_end_bidi_request+0x24/0x2c)
[    5.059018] [<c02c8f58>] (__blk_put_request+0x2c/0xc0) from [<c02ca2cc>] (__blk_end_bidi_request+0x24/0x2c)
[<c02ca2cc>] (__blk_end_bidi_request+0x24/0x2c) from [<c04162b8>] (mmc_blk_issue_rw_rq+0x248/0x38c)
[    5.077521] [<c02ca2cc>] (__blk_end_bidi_request+0x24/0x2c) from [<c04162b8>] (mmc_blk_issue_rw_rq+0x248/0x38c)
[<c04162b8>] (mmc_blk_issue_rw_rq+0x248/0x38c) from [<c0416514>] (mmc_blk_issue_rq+0x118/0x4e0)
[    5.096022] [<c04162b8>] (mmc_blk_issue_rw_rq+0x248/0x38c) from [<c0416514>] (mmc_blk_issue_rq+0x118/0x4e0)
[<c0416514>] (mmc_blk_issue_rq+0x118/0x4e0) from [<c04179c0>] (mmc_queue_thread+0x5c/0x104)
[    5.113826] [<c0416514>] (mmc_blk_issue_rq+0x118/0x4e0) from [<c04179c0>] (mmc_queue_thread+0x5c/0x104)
[<c04179c0>] (mmc_queue_thread+0x5c/0x104) from [<c0052718>] (kthread+0x90/0x94)
[    5.130334] [<c04179c0>] (mmc_queue_thread+0x5c/0x104) from [<c0052718>] (kthread+0x90/0x94)
[<c0052718>] (kthread+0x90/0x94) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
[    5.145802] [<c0052718>] (kthread+0x90/0x94) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<0>Code: e1a04001 e1a06000 e1530001 1a000008 (e5943000)
[    5.159184] Code: e1a04001 e1a06000 e1530001 1a000008 (e5943000)
<6>VFP support v0.3: [    5.167170] VFP support v0.3: implementor 41 architecture 2 part 30 variant 7 rev 4
implementor 41 architecture 2 part 30 variant 7 rev 4
<5>Registering SWP/SWPB emulation handler
[    5.183405] Registering SWP/SWPB emulation handler
<4>axp20_buck2: Failed to create debugfs directory
[    5.192818] axp20_buck2: Failed to create debugfs directory
<6>[cpu_freq] INF:-------------------V-F Table-------------------
[    5.204597] [cpu_freq] INF:-------------------V-F Table-------------------
<6>[cpu_freq] INF:      voltage = 1450mv        frequency = 1008MHz
[    5.216520] [cpu_freq] INF:  voltage = 1450mv        frequency = 1008MHz
<6>[cpu_freq] INF:      voltage = 1425mv        frequency =  912MHz
[    5.227652] [cpu_freq] INF:  voltage = 1425mv        frequency =  912MHz
<6>[cpu_freq] INF:      voltage = 1350mv        frequency =  864MHz
[    5.238786] [cpu_freq] INF:  voltage = 1350mv        frequency =  864MHz
<6>[cpu_freq] INF:      voltage = 1250mv        frequency =  720MHz
[    5.249916] [cpu_freq] INF:  voltage = 1250mv        frequency =  720MHz
<6>[cpu_freq] INF:      voltage = 1150mv        frequency =  528MHz
[    5.261046] [cpu_freq] INF:  voltage = 1150mv        frequency =  528MHz
<6>[cpu_freq] INF:      voltage = 1100mv        frequency =  312MHz
[    5.272176] [cpu_freq] INF:  voltage = 1100mv        frequency =  312MHz
<6>[cpu_freq] INF:      voltage = 1050mv        frequency =  144MHz
[    5.283308] [cpu_freq] INF:  voltage = 1050mv        frequency =  144MHz
<6>[cpu_freq] INF:      voltage = 1000mv        frequency =    0MHz
[    5.294438] [cpu_freq] INF:  voltage = 1000mv        frequency =    0MHz
<6>[cpu_freq] INF:-----------------------------------------------
[    5.306348] [cpu_freq] INF:-----------------------------------------------
<6>[cpu_freq] INF:sunxi_cpufreq_initcall, get cpu frequency from sysconfig, max freq: 1008MHz, min freq: 720MHz
[    5.323038] [cpu_freq] INF:sunxi_cpufreq_initcall, get cpu frequency from sysconfig, max freq: 1008MHz, min freq: 720MHz
<6>registered taskstats version 1
[    5.337712] registered taskstats version 1
<4>axp20_buck3: incomplete constraints, leaving on
[    5.346917] axp20_buck3: incomplete constraints, leaving on
<4>axp20_buck2: incomplete constraints, leaving on
[    5.357259] axp20_buck2: incomplete constraints, leaving on
<4>axp20_ldo4: incomplete constraints, leaving on
[    5.367504] axp20_ldo4: incomplete constraints, leaving on
<4>axp20_ldo3: incomplete constraints, leaving on
[    5.377668] axp20_ldo3: incomplete constraints, leaving on
<4>axp20_ldo2: incomplete constraints, leaving on
[    5.387827] axp20_ldo2: incomplete constraints, leaving on
<4>axp20_ldo1: incomplete constraints, leaving on
[    5.397983] axp20_ldo1: incomplete constraints, leaving on
<6>console [netcon0] enabled
[    6.082650] console [netcon0] enabled
<6>netconsole: network logging started
[    6.089788] netconsole: network logging started
<6>sunxi-rtc sunxi-rtc: setting system clock to 2010-01-01 00:00:00 UTC (1262304000)
[    6.101871] sunxi-rtc sunxi-rtc: setting system clock to 2010-01-01 00:00:00 UTC (1262304000)
<6>ALSA device list:
[    6.112408] ALSA device list:
<6>  #0: sunxi-CODEC  Audio Codec
[    6.118417]   #0: sunxi-CODEC  Audio Codec






### 3 log micro 
U-Boot SPL 2016.09-dirty (Apr 18 2017 - 13:07:52)
DRAM: 1024 MiB
CPU: 912000000Hz, AXI/AHB/APB: 3/2/2
Trying to boot from MMC1


U-Boot 2016.09-dirty (Apr 18 2017 - 13:07:52 +0300) Allwinner Technology

CPU:   Allwinner A20 (SUN7I)
Model: Olimex A20-Olinuxino Micro
I2C:   ready
DRAM:  1 GiB
MMC:   SUNXI SD/MMC: 0, SUNXI SD/MMC: 1
*** Warning - bad CRC, using default environment

Setting up a 1024x768 vga console (overscan 0x0)
In:    serial
Out:   vga
Err:   vga
SCSI:  AHCI PHY power up failed.
Net:   eth0: ethernet@01c50000
starting USB...
USB0:   USB EHCI 1.00
USB1:   USB OHCI 1.0
USB2:   USB EHCI 1.00
USB3:   USB OHCI 1.0
scanning bus 0 for devices... 1 USB Device(s) found
scanning bus 2 for devices... 1 USB Device(s) found
Hit any key to stop autoboot:  0
switch to partitions #0, OK
mmc0 is current device
Scanning mmc 0:1...
Found U-Boot script /boot.scr
reading /boot.scr
358 bytes read in 15 ms (22.5 KiB/s)
## Executing script at 43100000
reading script.bin
53924 bytes read in 55 ms (957 KiB/s)
reading uImage
4492128 bytes read in 345 ms (12.4 MiB/s)
## Booting kernel from Legacy Image at 42000000 ...
   Image Name:   Linux-3.4.103-00033-g9a1cd034181
   Image Type:   ARM Linux Kernel Image (uncompressed)
   Data Size:    4492064 Bytes = 4.3 MiB
   Load Address: 40008000
   Entry Point:  40008000
   Verifying Checksum ... OK
   Loading Kernel Image ... OK
Using machid 0x10bb from environment

Starting kernel ...

<6>Booting Linux on physical CPU 0
<6>Initializing cgroup subsys cpuset
<6>Initializing cgroup subsys cpu
<5>Linux version 3.4.103-00033-g9a1cd034181a-dirty (root@debian) (gcc version 4.9.2 20140904 (prerelease) (crosstool-NG linaro-1.13.1-4.9-2014.09 - Linaro GCC 4.9-2014.09) ) #44 SMP PREEMPT Fri Mar 10 08:50:33 EET 2017
CPU: ARMv7 Processor [410fc074] revision 4 (ARMv7), cr=10c5387d
CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
Machine: sun7i
<6>Memory Reserved:
<6>     SYS  : 0x43000000 - 0x4300ffff  (  64 kB)
<6>     VE   : 0x44000000 - 0x48ffffff  (  80 MB)
<6>     G2D  : 0x49000000 - 0x49ffffff  (  16 MB)
<6>     LCD  : 0x4a000000 - 0x4bffffff  (  32 MB)
Memory policy: ECC disabled, Data cache writealloc
<6>sunxi: Allwinner A20 (AW1651/sun7i) detected.
<7>On node 0 totalpages: 262144
<7>free_area_init_node: node 0, pgdat c0868a00, node_mem_map d0000000
<7>  DMA zone: 512 pages used for memmap
<7>  DMA zone: 0 pages reserved
<7>  DMA zone: 65024 pages, LIFO batch:15
<7>  Normal zone: 1008 pages used for memmap
<7>  Normal zone: 128016 pages, LIFO batch:31
<7>  HighMem zone: 528 pages used for memmap
<7>  HighMem zone: 67056 pages, LIFO batch:15
<6>PERCPU: Embedded 7 pages/cpu @d0808000 s7680 r8192 d12800 u32768
<7>pcpu-alloc: s7680 r8192 d12800 u32768 alloc=8*4096<c>
<7>pcpu-alloc: <c>[0] <c>0 <c>[0] <c>1 <c>
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 260096
<5>Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait panic=10
<6>PID hash table entries: 4096 (order: 2, 16384 bytes)
<6>Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
<6>Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
<6>allocated 2097152 bytes of page_cgroup
<6>please try 'cgroup_disable=memory' option if you don't want memory cgroups
<6>Memory: 1024MB = 1024MB total
<5>Memory: 896844k/896844k available, 151732k reserved, 270336K highmem
<5>Virtual kernel memory layout:
    vector  : 0xffff0000 - 0xffff1000   (   4 kB)
    fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
    vmalloc : 0xf0000000 - 0xff000000   ( 240 MB)
    lowmem  : 0xc0000000 - 0xef800000   ( 760 MB)
    pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
    modules : 0xbf000000 - 0xbfe00000   (  14 MB)
      .text : 0xc0008000 - 0xc07d2aa8   (7979 kB)
      .init : 0xc07d3000 - 0xc0815e00   ( 268 kB)
      .data : 0xc0816000 - 0xc086fbf8   ( 359 kB)
       .bss : 0xc086fc1c - 0xc093d790   ( 823 kB)
<6>SLUB: Genslabs=11, HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
<6>Preemptible hierarchical RCU implementation.
<6>     RCU dyntick-idle grace-period acceleration is enabled.
<6>     Additional per-CPU info printed with stalls.
<6>NR_IRQS:192
<6>Architected local timer running at 24.00MHz.
<6>sched_clock: 32 bits at 24MHz, resolution 41ns, wraps every 178956ms
<2>start_kernel(): bug: interrupts were enabled early
<6>Console: colour dummy device 80x30
<6>Calibrating delay loop... <c>1816.98 BogoMIPS (lpj=9084928)
<6>pid_max: default: 32768 minimum: 301
<6>Security Framework initialized
<6>AppArmor: AppArmor initialized
<6>Mount-cache hash table entries: 512
<6>Initializing cgroup subsys cpuacct
<6>Initializing cgroup subsys memory
<6>Initializing cgroup subsys devices
<6>Initializing cgroup subsys freezer
<6>Initializing cgroup subsys blkio
<6>Initializing cgroup subsys perf_event
<6>CPU: Testing write buffer coherency: ok
<6>CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
<6>hw perfevents: enabled with ARMv7 Cortex-A7 PMU driver, 5 counters available
<6>Setting up static identity map for 0x40574b78 - 0x40574bd0
CPU1: Booted secondary processor
<6>CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
<6>Brought up 2 CPUs
<6>SMP: Total of 2 processors activated (3640.52 BogoMIPS).
<6>devtmpfs: initialized
<6>dummy:
<6>NET: Registered protocol family 16
<6>DMA: preallocated 256 KiB pool for atomic coherent allocations
<6>hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
<6>hw-breakpoint: maximum watchpoint size is 8 bytes.
<6>[ccu-inf] aw clock manager init
<6>[ccu-inf] aw_ccu_init
<6>[ccu-inf] script config pll3 to 297MHz
<6>[ccu-inf] script config pll4 to 300MHz
<6>[ccu-inf] script config pll6 to 600MHz
<6>[ccu-inf] script config pll7 to 297MHz
<6>[ccu-inf] script config pll8 to 336MHz
<6>Init eGon pin module V2.0
<6>bio: create slab <bio-0> at 0
<5>SCSI subsystem initialized
<7>libata version 3.00 loaded.
<6>usbcore: registered new interface driver usbfs
<6>usbcore: registered new interface driver hub
<6>usbcore: registered new device driver usb
<6>Linux media interface: v0.10
<6>Linux video capture interface: v2.00
<6>Advanced Linux Sound Architecture Driver Version 1.0.25.
<6>cfg80211: Calling CRDA to update world regulatory domain
<6>Switching to clocksource arch_sys_counter
<5>FS-Cache: Loaded
<6>CacheFiles: Loaded
<6>AppArmor: AppArmor Filesystem Enabled
[usb_manager]: CONFIG_USB_SW_SUNXI_USB0_OTG
[sw_hcd0]: usb host driver initialize........
[sw_hcd0]: open_usb_clock
[sw_hcd0]: host_init_state = 1
[sw_hcd0]: platform is usb host
[sw_hcd0]: sw_hcd_host0: ConfigData=0xde (UTMI-8, dyn FIFOs, bulk combine, bulk split, HB-ISO Rx (X), HB-ISO Tx (X), SoftConn)
[sw_hcd0]: sw_hcd_init_controller: sw_hcd_host0: USB Host mode controller at f1c13000 using PIO, IRQ 70
<6>sw_hcd_host0 sw_hcd_host0: sw_hcd host driver
<6>sw_hcd_host0 sw_hcd_host0: new USB bus registered, assigned bus number 1
<6>hub 1-0:1.0: USB hub found
<6>hub 1-0:1.0: 1 port detected
wrn: hcd is not enable, need not start hcd
[sw_hcd0]: sw_usb_host0_disable start
-------sw_hcd0_soft_disconnect---------
is_on = 0, hcd0_set_vbus_cnt = 0
[sw_hcd_host0]: Set USB Power Off
wrn: hcd is not enable, need not stop hcd
[sw_hcd0]: close_usb_clock
[sw_hcd0]: sw_usb_host0_disable end
[sw_udc]: udc_init: version 20080411
<6>NET: Registered protocol family 2
<6>IP route cache hash table entries: 32768 (order: 5, 131072 bytes)
<6>TCP established hash table entries: 131072 (order: 8, 1048576 bytes)
<6>TCP bind hash table entries: 65536 (order: 7, 786432 bytes)
<6>TCP: Hash tables configured (established 131072 bind 65536)
<6>TCP: reno registered
<6>UDP hash table entries: 512 (order: 2, 16384 bytes)
<6>UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
<6>NET: Registered protocol family 1
<6>RPC: Registered named UNIX socket transport module.
<6>RPC: Registered udp transport module.
<6>RPC: Registered tcp transport module.
<6>RPC: Registered tcp NFSv4.1 backchannel transport module.
<6>audit: initializing netlink socket (disabled)
<5>type=2000 audit(0.600:1): initialized
highmem bounce pool size: 64 pages
<5>VFS: Disk quotas dquot_6.5.2
Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
<5>NFS: Registering the id_resolver key type
<6>NTFS driver 2.1.30 [Flags: R/W].
<6>fuse init (API version 7.18)
<6>msgmni has been set to 1223
<6>alg: No test for stdrng (krng)
<6>Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
<6>io scheduler noop registered
<6>io scheduler deadline registered
<6>io scheduler cfq registered (default)
<6>hdmi_cec: bus registered
<6>Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
<6>[uart]: used uart info.: 0x11
<6>[uart]: serial probe 0 irq 33 mapbase 0x01c28000
<6>sunxi-uart.0: ttyS0 at MMIO 0x1c28000 (irq = 33) is a U6_16550A
[    0.000000] Booting Linux on physical CPU 0
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
[    0.000000] Linux version 3.4.103-00033-g9a1cd034181a-dirty (root@debian) (gcc version 4.9.2 20140904 (prerelease) (crosstool-NG linaro-1.13.1-4.9-2014.09 - Linaro GCC 4.9-2014.09) ) #44 SMP PREEMPT Fri Mar 10 08:50:33 EET 2017
[    0.000000] Memory Reserved:
[    0.000000]  SYS  : 0x43000000 - 0x4300ffff  (  64 kB)
[    0.000000]  VE   : 0x44000000 - 0x48ffffff  (  80 MB)
[    0.000000]  G2D  : 0x49000000 - 0x49ffffff  (  16 MB)
[    0.000000]  LCD  : 0x4a000000 - 0x4bffffff  (  32 MB)
[    0.000000] sunxi: Allwinner A20 (AW1651/sun7i) detected.
[    0.000000] PERCPU: Embedded 7 pages/cpu @d0808000 s7680 r8192 d12800 u32768
[    0.000000] Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait panic=10
[    0.000000] PID hash table entries: 4096 (order: 2, 16384 bytes)
[    0.000000] Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
[    0.000000] Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
[    0.000000] allocated 2097152 bytes of page_cgroup
[    0.000000] please try 'cgroup_disable=memory' option if you don't want memory cgroups
[    0.000000] Memory: 1024MB = 1024MB total
[    0.000000] Memory: 896844k/896844k available, 151732k reserved, 270336K highmem
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
[    0.000000]     fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
[    0.000000]     vmalloc : 0xf0000000 - 0xff000000   ( 240 MB)
[    0.000000]     lowmem  : 0xc0000000 - 0xef800000   ( 760 MB)
[    0.000000]     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
[    0.000000]     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
[    0.000000]       .text : 0xc0008000 - 0xc07d2aa8   (7979 kB)
[    0.000000]       .init : 0xc07d3000 - 0xc0815e00   ( 268 kB)
[    0.000000]       .data : 0xc0816000 - 0xc086fbf8   ( 359 kB)
[    0.000000]        .bss : 0xc086fc1c - 0xc093d790   ( 823 kB)
[    0.000000] SLUB: Genslabs=11, HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
[    0.000000] Preemptible hierarchical RCU implementation.
[    0.000000]  RCU dyntick-idle grace-period acceleration is enabled.
[    0.000000]  Additional per-CPU info printed with stalls.
[    0.000000] NR_IRQS:192
[    0.000000] Architected local timer running at 24.00MHz.
[    0.000000] sched_clock: 32 bits at 24MHz, resolution 41ns, wraps every 178956ms
[    0.000000] start_kernel(): bug: interrupts were enabled early
[    0.000000] Console: colour dummy device 80x30
[    0.010900] Calibrating delay loop... 1816.98 BogoMIPS (lpj=9084928)
[    0.076004] pid_max: default: 32768 minimum: 301
[    0.079184] Security Framework initialized
[    0.082344] AppArmor: AppArmor initialized
[    0.085907] Mount-cache hash table entries: 512
[    0.090157] Initializing cgroup subsys cpuacct
[    0.093519] Initializing cgroup subsys memory
[    0.096946] Initializing cgroup subsys devices
[    0.100345] Initializing cgroup subsys freezer
[    0.103588] Initializing cgroup subsys blkio
[    0.107265] Initializing cgroup subsys perf_event
[    0.110830] CPU: Testing write buffer coherency: ok
[    0.116062] CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
[    0.123141] hw perfevents: enabled with ARMv7 Cortex-A7 PMU driver, 5 counters available
[    0.128680] Setting up static identity map for 0x40574b78 - 0x40574bd0
[    0.303609] CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
[    0.305628] Brought up 2 CPUs
[    0.310939] SMP: Total of 2 processors activated (3640.52 BogoMIPS).
[    0.314158] devtmpfs: initialized
[    0.319657] dummy:
[    0.323356] NET: Registered protocol family 16
[    0.329563] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.337167] hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
[    0.341989] hw-breakpoint: maximum watchpoint size is 8 bytes.
[    0.345144] [ccu-inf] aw clock manager init
[    0.347415] [ccu-inf] aw_ccu_init
[    0.351403] [ccu-inf] script config pll3 to 297MHz
[    0.355155] [ccu-inf] script config pll4 to 300MHz
[    0.358903] [ccu-inf] script config pll6 to 600MHz
[    0.362668] [ccu-inf] script config pll7 to 297MHz
[    0.366415] [ccu-inf] script config pll8 to 336MHz
[    0.369180] Init eGon pin module V2.0
[    0.377336] bio: create slab <bio-0> at 0
[    0.380814] SCSI subsystem initialized
[    0.388378] usbcore: registered new interface driver usbfs
[    0.392725] usbcore: registered new interface driver hub
[    0.396911] usbcore: registered new device driver usb
[    0.400035] Linux media interface: v0.10
[    0.403643] Linux video capture interface: v2.00
[    0.409245] Advanced Linux Sound Architecture Driver Version 1.0.25.
[    0.415435] cfg80211: Calling CRDA to update world regulatory domain
[    0.419949] Switching to clocksource arch_sys_counter
[    0.422059] FS-Cache: Loaded
[    0.424239] CacheFiles: Loaded
[    0.428087] AppArmor: AppArmor Filesystem Enabled
[    0.498685] sw_hcd_host0 sw_hcd_host0: sw_hcd host driver
[    0.505388] sw_hcd_host0 sw_hcd_host0: new USB bus registered, assigned bus number 1
[    0.508850] hub 1-0:1.0: USB hub found
[    0.511747] hub 1-0:1.0: 1 port detected
[    0.546013] NET: Registered protocol family 2
[    0.563058] IP route cache hash table entries: 32768 (order: 5, 131072 bytes)
[    0.570019] TCP established hash table entries: 131072 (order: 8, 1048576 bytes)
[    0.577703] TCP bind hash table entries: 65536 (order: 7, 786432 bytes)
[    0.584366] TCP: Hash tables configured (established 131072 bind 65536)
[    0.586571] TCP: reno registered
[    0.591451] UDP hash table entries: 512 (order: 2, 16384 bytes)
[    0.596799] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
[    0.600413] NET: Registered protocol family 1
[    0.605774] RPC: Registered named UNIX socket transport module.
[    0.609438] RPC: Registered udp transport module.
[    0.613095] RPC: Registered tcp transport module.
[    0.618581] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.624078] audit: initializing netlink socket (disabled)
[    0.627848] type=2000 audit(0.600:1): initialized
[    0.644237] VFS: Disk quotas dquot_6.5.2
[    0.656596] NFS: Registering the id_resolver key type
[    0.661278] NTFS driver 2.1.30 [Flags: R/W].
[    0.664649] fuse init (API version 7.18)
[    0.668138] msgmni has been set to 1223
[    0.676058] alg: No test for stdrng (krng)
[    0.682795] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
[    0.685716] io scheduler noop registered
[    0.688944] io scheduler deadline registered
[    0.692640] io scheduler cfq registered (default)
[    0.695465] hdmi_cec: bus registered
[    0.701035] Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
[    0.705649] [uart]: used uart info.: 0x11
[    0.710341] [uart]: serial probe 0 irq 33 mapbase 0x01c28000
[    0.736766] sunxi-uart.0: ttyS0 at MMIO 0x1c28000 (irq = 33) is a U6_16550A
<6>console [ttyS0] enabled
[    1.363540] console [ttyS0] enabled
<6>[uart]: serial probe 4 irq 49 mapbase 0x01c29000
[    1.371906] [uart]: serial probe 4 irq 49 mapbase 0x01c29000
<6>sunxi-uart.4: ttyS1 at MMIO 0x1c29000 (irq = 49) is a U6_16550A
[    1.403787] sunxi-uart.4: ttyS1 at MMIO 0x1c29000 (irq = 49) is a U6_16550A
<7>G2D: drv_g2d_init
<6>G2D: g2dmem: g2d_start=49000000, g2d_size=1000000
[    1.418024] G2D: g2dmem: g2d_start=49000000, g2d_size=1000000
<6>G2D: head:c9000000,tail:ca000000
[    1.427014] G2D: head:c9000000,tail:ca000000
<6>G2D: Module initialized.major:250
[    1.434626] G2D: Module initialized.major:250
<6>brd: module loaded
[    1.442041] brd: module loaded
<6>loop: module loaded
[    1.450810] loop: module loaded
nand driver is disabled
SATA AHCI Phy Power Failed!!
SATA AHCI Phy Calibration Failed!!
<6>sw_ahci sw_ahci.0: controller can't do PMP, turning off CAP_PMP
[    1.661753] sw_ahci sw_ahci.0: controller can't do PMP, turning off CAP_PMP
<4>sw_ahci sw_ahci.0: forcing PORTS_IMPL to 0x1
[    1.672983] sw_ahci sw_ahci.0: forcing PORTS_IMPL to 0x1
<6>sw_ahci sw_ahci.0: AHCI 0001.0100 32 slots 1 ports 3 Gbps 0x1 impl platform mode
[    1.685739] sw_ahci sw_ahci.0: AHCI 0001.0100 32 slots 1 ports 3 Gbps 0x1 impl platform mode
<6>sw_ahci sw_ahci.0: flags: ncq sntf pm led clo only pio slum part ccc
[    1.700617] sw_ahci sw_ahci.0: flags: ncq sntf pm led clo only pio slum part ccc
<6>scsi0 : sw_ahci_platform
[    1.711491] scsi0 : sw_ahci_platform
<6>ata1: SATA max UDMA/133 mmio [mem 0x01c18000-0x01c18fff] port 0x100 irq 88
[    1.722272] ata1: SATA max UDMA/133 mmio [mem 0x01c18000-0x01c18fff] port 0x100 irq 88
<4>emac_init fetch emac using configuration failed
[    1.735034] emac_init fetch emac using configuration failed
<6>emac driver is disabled
[    1.743069] emac driver is disabled
<6>PPP generic driver version 2.4.2
[    1.749771] PPP generic driver version 2.4.2
<6>PPP BSD Compression module registered
[    1.757952] PPP BSD Compression module registered
<6>PPP Deflate Compression module registered
[    1.766680] PPP Deflate Compression module registered
<6>PPP MPPE Compression module registered
[    1.776715] PPP MPPE Compression module registered
<6>NET: Registered protocol family 24
[    1.784940] NET: Registered protocol family 24
<6>ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    1.795353] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
<6>ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    1.807129] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[sw-ehci1]: open clock
[sw-ehci1]: Set USB Power ON
<6>sw-ehci sw-ehci.1: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
[    1.844873] sw-ehci sw-ehci.1: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
<6>sw-ehci sw-ehci.1: new USB bus registered, assigned bus number 2
[    1.858614] sw-ehci sw-ehci.1: new USB bus registered, assigned bus number 2
<6>sw-ehci sw-ehci.1: irq 71, io mem 0x01c14000
[    1.870072] sw-ehci sw-ehci.1: irq 71, io mem 0x01c14000
<6>sw-ehci sw-ehci.1: USB 2.0 started, EHCI 1.00
[    1.894378] sw-ehci sw-ehci.1: USB 2.0 started, EHCI 1.00
<6>hub 2-0:1.0: USB hub found
[    1.903139] hub 2-0:1.0: USB hub found
<6>hub 2-0:1.0: 1 port detected
[    1.909773] hub 2-0:1.0: 1 port detected
[sw-ohci1]: open clock
<6>sw-ohci sw-ohci.1: SW USB2.0 'Open' Host Controller (OHCI) Driver
[    1.942467] sw-ohci sw-ohci.1: SW USB2.0 'Open' Host Controller (OHCI) Driver
<6>sw-ohci sw-ohci.1: new USB bus registered, assigned bus number 3
[    1.955830] sw-ohci sw-ohci.1: new USB bus registered, assigned bus number 3
<6>sw-ohci sw-ohci.1: irq 96, io mem 0x01c14400
[    1.967192] sw-ohci sw-ohci.1: irq 96, io mem 0x01c14400
<6>hub 3-0:1.0: USB hub found
[    2.037337] hub 3-0:1.0: USB hub found
<6>hub 3-0:1.0: 1 port detected
[    2.044107] hub 3-0:1.0: 1 port detected
[sw-ehci2]: open clock
[sw-ehci2]: Set USB Power ON
<6>sw-ehci sw-ehci.2: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
[   < 2.079804] sw-ehci sw-ehci.2: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
6>ata1: SATA link down (SStatus 0 SControl 300)
[    2.091619] ata1: SATA link down (SStatus 0 SControl 300)
<6>sw-ehci sw-ehci.2: new USB bus registered, assigned bus number 4
[    2.103306] sw-ehci sw-ehci.2: new USB bus registered, assigned bus number 4
<6>sw-ehci sw-ehci.2: irq 72, io mem 0x01c1c000
[    2.114779] sw-ehci sw-ehci.2: irq 72, io mem 0x01c1c000
<6>sw-ehci sw-ehci.2: USB 2.0 started, EHCI 1.00
[    2.144431] sw-ehci sw-ehci.2: USB 2.0 started, EHCI 1.00
<6>hub 4-0:1.0: USB hub found
[    2.153187] hub 4-0:1.0: USB hub found
<6>hub 4-0:1.0: 1 port detected
[    2.159819] hub 4-0:1.0: 1 port detected
[sw-ohci2]: open clock
<6>sw-ohci sw-ohci.2: SW USB2.0 'Open' Host Controller (OHCI) Driver
[    2.192513] sw-ohci sw-ohci.2: SW USB2.0 'Open' Host Controller (OHCI) Driver
<6>sw-ohci sw-ohci.2: new USB bus registered, assigned bus number 5
[    2.205879] sw-ohci sw-ohci.2: new USB bus registered, assigned bus number 5
<6>sw-ohci sw-ohci.2: irq 97, io mem 0x01c1c400
[    2.217253] sw-ohci sw-ohci.2: irq 97, io mem 0x01c1c400
<6>hub 5-0:1.0: USB hub found
[    2.287325] hub 5-0:1.0: USB hub found
<6>hub 5-0:1.0: 1 port detected
[    2.294005] hub 5-0:1.0: 1 port detected
<6>mousedev: PS/2 mouse device common for all mice
[    2.303043] mousedev: PS/2 mouse device common for all mice
===========================hv_keypad_init=====================
========HV Inital ===================
<3>tkey_fetch_sysconfig_para: tkey_unused.
[    2.321542] tkey_fetch_sysconfig_para: tkey_unused.
hv_keypad_init: after fetch_sysconfig_para:  normal_i2c: 0x0. normal_i2c[1]: 0x0
<3>sunxi-rtc sunxi-rtc: Warning: RTC time is wrong!
[    2.338751] sunxi-rtc sunxi-rtc: Warning: RTC time is wrong!
<6>sunxi-rtc sunxi-rtc: rtc core: registered rtc as rtc0
[    2.349720] sunxi-rtc sunxi-rtc: rtc core: registered rtc as rtc0
<6>i2c /dev entries driver
[    2.358332] i2c /dev entries driver
config i2c gpio with gpio_config api
<6>axp_mfd 0-0034: AXP (CHIP ID: 0x41) detected
[    2.371216] axp_mfd 0-0034: AXP (CHIP ID: 0x41) detected
<6>axp_mfd 0-0034: AXP internal temperature monitoring enabled
[    2.382354] axp_mfd 0-0034: AXP internal temperature monitoring enabled
<4>i2c i2c-0: Invalid probe address 0x00
[    2.393582] i2c i2c-0: Invalid probe address 0x00
<6>I2C: i2c-0: AW16XX I2C adapter
[    2.401440] I2C: i2c-0: AW16XX I2C adapter
config i2c gpio with gpio_config api
<4>i2c i2c-1: Invalid probe address 0x00
[    2.412921] i2c i2c-1: Invalid probe address 0x00
<6>I2C: i2c-1: AW16XX I2C adapter
[    2.420696] I2C: i2c-1: AW16XX I2C adapter
config i2c gpio with gpio_config api
<4>i2c i2c-2: Invalid probe address 0x00
[    2.432094] i2c i2c-2: Invalid probe address 0x00
<6>I2C: i2c-2: AW16XX I2C adapter
[    2.439862] I2C: i2c-2: AW16XX I2C adapter
[ace_drv] start!!!
[ace_drv] init end!!!
[pa_drv] start!!!
[pa_drv] init end!!!
<6>axp20_ldo1: 1300 mV
[    2.454316] axp20_ldo1: 1300 mV
<6>axp20_ldo2: 1800 <--> 3300 mV at 3000 mV
[    2.462799] axp20_ldo2: 1800 <--> 3300 mV at 3000 mV
<6>axp20_ldo3: 700 <--> 3500 mV at 2800 mV
[    2.472926] axp20_ldo3: 700 <--> 3500 mV at 2800 mV
<6>axp20_ldo4: 1250 <--> 3300 mV at 2800 mV
[    2.483053] axp20_ldo4: 1250 <--> 3300 mV at 2800 mV
<6>axp20_buck2: 700 <--> 2275 mV at 1450 mV
[    2.493439] axp20_buck2: 700 <--> 2275 mV at 1450 mV
<3>somebody is trying to set dcdc3 range to (1300000, 1300000) uV
[    2.504989] somebody is trying to set dcdc3 range to (1300000, 1300000) uV
<3>but we keep dcdc3 = 1250000 uV from the bootloader
[    2.516893] but we keep dcdc3 = 1250000 uV from the bootloader
<6>axp20_buck3: 700 <--> 3500 mV at 1250 mV
[    2.526974] axp20_buck3: 700 <--> 3500 mV at 1250 mV
<6>axp20_ldoio0: 1800 <--> 3300 mV at 2800 mV
[    2.536872] axp20_ldoio0: 1800 <--> 3300 mV at 2800 mV
<6>input: axp20-supplyer as /devices/platform/sunxi-i2c.0/i2c-0/0-0034/axp20-supplyer.28/input/input0
[    2.551636] input: axp20-supplyer as /devices/platform/sunxi-i2c.0/i2c-0/0-0034/axp20-supplyer.28/input/input0
<4>axp20_ldo2: Failed to create debugfs directory
[    2.579777] axp20_ldo2: Failed to create debugfs directory
<6>cpuidle: using governor ladder
[    2.589360] cpuidle: using governor ladder
<6>cpuidle: using governor menu
[    2.596361] cpuidle: using governor menu
<6>[mmc-msg] sw_mci_init
[    2.602609] [mmc-msg] sw_mci_init
<6>[mmc-msg] MMC host used card: 0x5, boot card: 0x5, io_card 0
[    2.611685] [mmc-msg] MMC host used card: 0x5, boot card: 0x5, io_card 0
<6>[mmc-msg] sdc0 set round clock 400000, src 24000000
[    2.623653] [mmc-msg] sdc0 set round clock 400000, src 24000000
<6>[mmc-msg] sdc0 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.637860] [mmc-msg] sdc0 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set ios: clk 0Hz bm PP pm UP vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.655892] [mmc-msg] sdc0 set ios: clk 0Hz bm PP pm UP vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 Probe: base:0xf0146000 irq:64 sg_cpu:f0148000(4fc00000) ret 0.
[    2.671991] [mmc-msg] sdc0 Probe: base:0xf0146000 irq:64 sg_cpu:f0148000(4fc00000) ret 0.
<6>[mmc-msg] sdc0 power on
[    2.682612] [mmc-msg] sdc0 power on
<6>[mmc-msg] sdc2 set round clock 400000, src 24000000
[    2.692124] [mmc-msg] sdc2 set round clock 400000, src 24000000
<6>[mmc-msg] sdc2 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.706287] [mmc-msg] sdc2 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.723705] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc2 Probe: base:0xf014a000 irq:66 sg_cpu:f014c000(4fc01000) ret 0.
[    2.741255] [mmc-msg] sdc2 Probe: base:0xf014a000 irq:66 sg_cpu:f014c000(4fc01000) ret 0.
<6>[mmc-msg] sdc0 set round clock 400000, src 24000000
[    2.754326] [mmc-msg] sdc0 set round clock 400000, src 24000000
[mmc_pm]: failed to fetch sdio card configuration!
<6>sunxi_leds driver init
[    2.767209] sunxi_leds driver init
<7>Registered led device: green:ph02:led1
<6>ledtrig-cpu: registered to indicate activity on CPUs
[    2.779735] ledtrig-cpu: registered to indicate activity on CPUs
<6>usbcore: registered new interface driver usbhid
[    2.790908] usbcore: registered new interface driver usbhid
<6>usbhid: USB HID core driver
[    2.799285] usbhid: USB HID core driver
<6>IPv4 over IPv4 tunneling driver
[    2.808831] IPv4 over IPv4 tunneling driver
<6>TCP: cubic registered
[    2.816063] TCP: cubic registered
<6>Initializing XFRM netlink socket
[    2.822596] Initializing XFRM netlink socket
<6>NET: Registered protocol family 10
[    2.831057] NET: Registered protocol family 10
<6>IPv6 over IPv4 tunneling driver
[    2.839598] IPv6 over IPv4 tunneling driver
<6>NET: Registered protocol family 17
[    2.847932] NET: Registered protocol family 17
<6>NET: Registered protocol family 15
[    2.855895] NET: Registered protocol family 15
<3>[mmc-err] smc 0 err, cmd 52,  RTO
[    2.863680] [mmc-err] smc 0 err, cmd 52,  RTO
[mmc_pm]: No sdio card, please check your config !!
<3>[mmc-err] smc 0 err, cmd 52,  RTO
[    2.876058] [mmc-err] smc 0 err, cmd 52,  RTO
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.888778] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<5>Registering the dns_resolver key type
[    2.901839] Registering the dns_resolver key type
<6>VFP support v0.3: [    2.908539] VFP support v0.3: implementor 41 architecture 2 part 30 variant 7 rev 4
implementor 41 architecture 2 part 30 variant 7 rev 4
<5>Registering SWP/SWPB emulation handler
[    2.925801] Registering SWP/SWPB emulation handler
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    2.939963] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<4>axp20_buck2: Failed to create debugfs directory
[    2.953979] axp20_buck2: Failed to create debugfs directory
<6>[cpu_freq] INF:-------------------V-F Table-------------------
[    2.965694] [cpu_freq] INF:-------------------V-F Table-------------------
<6>[cpu_freq] INF:      voltage = 1450mv        frequency = 1008MHz
[    2.978583] [cpu_freq] INF:  voltage = 1450mv        frequency = 1008MHz
<6>[cpu_freq] INF:      voltage = 1425mv        frequency =  912MHz
[    2.989748] [cpu_freq] INF:  voltage = 1425mv        frequency =  912MHz
<3>[mmc-err] smc 0 err, cmd 5,  RTO
[    2.999070] [mmc-err] smc 0 err, cmd 5,  RTO
<6>[cpu_freq] INF:      voltage = 1350mv        frequency =  864MHz
[    3.008399] [cpu_freq] INF:  voltage = 1350mv        frequency =  864MHz
<3>[mmc-err] smc 0 err, cmd 5,  RTO
[    3.017725] [mmc-err] smc 0 err, cmd 5,  RTO
<6>[cpu_freq] INF:      voltage = 1250mv        frequency =  720MHz
[    3.027052] [cpu_freq] INF:  voltage = 1250mv        frequency =  720MHz
<3>[mmc-err] smc 0 err, cmd 5,  RTO
[    3.036374] [mmc-err] smc 0 err, cmd 5,  RTO
<6>[cpu_freq] INF:      voltage = 1150mv        frequency =  528MHz
[    3.045701] [cpu_freq] INF:  voltage = 1150mv        frequency =  528MHz
<3>[mmc-err] smc 0 err, cmd 5,  RTO
[    3.055022] [mmc-err] smc 0 err, cmd 5,  RTO
<6>[cpu_freq] INF:      voltage = 1100mv        frequency =  312MHz
[    3.064343] [cpu_freq] INF:  voltage = 1100mv        frequency =  312MHz
<6>[cpu_freq] INF:      voltage = 1050mv        frequency =  144MHz
[    3.075543] [cpu_freq] INF:  voltage = 1050mv        frequency =  144MHz
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.089997] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[cpu_freq] INF:      voltage = 1000mv        frequency =    0MHz
[    3.104433] [cpu_freq] INF:  voltage = 1000mv        frequency =    0MHz
<6>[cpu_freq] INF:-----------------------------------------------
[    3.116349] [cpu_freq] INF:-----------------------------------------------
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.131568] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[cpu_freq] INF:sunxi_cpufreq_initcall, get cpu frequency from sysconfig, max freq: 1008MHz, min freq: 720MHz
[    3.150781] [cpu_freq] INF:sunxi_cpufreq_initcall, get cpu frequency from sysconfig, max freq: 1008MHz, min freq: 720MHz
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.172379] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>registered taskstats version 1
[    3.185238] registered taskstats version 1
<4>axp20_buck3: incomplete constraints, leaving on
[    3.194385] axp20_buck3: incomplete constraints, leaving on
<4>axp20_buck2: incomplete constraints, leaving on
[    3.205650] axp20_buck2: incomplete constraints, leaving on
<4>axp20_ldo4: incomplete constraints, leaving on
[    3.215932] axp20_ldo4: incomplete constraints, leaving on
<4>axp20_ldo3: incomplete constraints, leaving on
[    3.226121] axp20_ldo3: incomplete constraints, leaving on
<4>axp20_ldo2: incomplete constraints, leaving on
[    3.236306] axp20_ldo2: incomplete constraints, leaving on
<4>axp20_ldo1: incomplete constraints, leaving on
[    3.246466] axp20_ldo1: incomplete constraints, leaving on
<6>console [netcon0] enabled
[    3.254972] console [netcon0] enabled
<6>netconsole: network logging started
[    3.262139] netconsole: network logging started
<6>sunxi-rtc sunxi-rtc: setting system clock to 2010-01-01 00:00:00 UTC (1262304000)
[    3.274245] sunxi-rtc sunxi-rtc: setting system clock to 2010-01-01 00:00:00 UTC (1262304000)
<6>ALSA device list:
[    3.284817] ALSA device list:
<6>  #0: sunxi-CODEC  Audio Codec
[    3.290859]   #0: sunxi-CODEC  Audio Codec
<6>Waiting for root device /dev/mmcblk0p2...
[    3.299593] Waiting for root device /dev/mmcblk0p2...
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing SD-HS(SDR25) dt B
[    3.322976] [mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing SD-HS(SDR25) dt B
<6>[mmc-msg] sdc0 set ios: clk 50000000Hz bm PP pm ON vdd 3.3V width 1 timing SD-HS(SDR25) dt B
[    3.340718] [mmc-msg] sdc0 set ios: clk 50000000Hz bm PP pm ON vdd 3.3V width 1 timing SD-HS(SDR25) dt B
<6>[mmc-msg] sdc0 set round clock 42857143, src 600000000
[    3.355357] [mmc-msg] sdc0 set round clock 42857143, src 600000000
<6>[mmc-msg] sdc0 set ios: clk 50000000Hz bm PP pm ON vdd 3.3V width 4 timing SD-HS(SDR25) dt B
[    3.425037] [mmc-msg] sdc0 set ios: clk 50000000Hz bm PP pm ON vdd 3.3V width 4 timing SD-HS(SDR25) dt B
<6>mmc0: new high speed SDHC card at address 59b4
[    3.438965] mmc0: new high speed SDHC card at address 59b4
<6>mmcblk0: mmc0:59b4 SMI   3.75 GiB
[    3.448416] mmcblk0: mmc0:59b4 SMI   3.75 GiB
<6> mmcblk0: p1 p2
[    3.455982]  mmcblk0: p1 p2
<6>[mmc-msg] sdc2 set ios: clk 0Hz bm PP pm UP vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.467578] [mmc-msg] sdc2 set ios: clk 0Hz bm PP pm UP vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc2 power on
[    3.479029] [mmc-msg] sdc2 power on
<6>[mmc-msg] sdc2 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.508364] [mmc-msg] sdc2 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc2 set round clock 400000, src 24000000
[    3.522661] [mmc-msg] sdc2 set round clock 400000, src 24000000
<3>EXT3-fs (mmcblk0p2): error: couldn't mount because of unsupported optional features (240)
[    3.537925] EXT3-fs (mmcblk0p2): error: couldn't mount because of unsupported optional features (240)
<3>EXT2-fs (mmcblk0p2): error: couldn't mount because of unsupported optional features (244)
[    3.592998] EXT2-fs (mmcblk0p2): error: couldn't mount because of unsupported optional features (244)
<3>[mmc-err] smc 2 err, cmd 52,  RTO
[    3.607895] [mmc-err] smc 2 err, cmd 52,  RTO
<3>[mmc-err] smc 2 err, cmd 52,  RTO
[    3.616409] [mmc-err] smc 2 err, cmd 52,  RTO
<6>[mmc-msg] sdc2 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.629137] [mmc-msg] sdc2 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc2 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.650363] [mmc-msg] sdc2 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<3>[mmc-err] smc 2 err, cmd 8,  RTO
[    3.666251] [mmc-err] smc 2 err, cmd 8,  RTO
<3>[mmc-err] smc 2 err, cmd 5,  RTO
[    3.674589] [mmc-err] smc 2 err, cmd 5,  RTO
<3>[mmc-err] smc 2 err, cmd 5,  RTO
[    3.682896] [mmc-err] smc 2 err, cmd 5,  RTO
<6>EXT4-fs (mmcblk0p2): recovery complete
[    3.692574] EXT4-fs (mmcblk0p2): recovery complete
<6>EXT4-fs (mmcblk0p2): mounted filesystem with ordered data mode. Opts: (null)
[    3.704497] EXT4-fs (mmcblk0p2): mounted filesystem with ordered data mode. Opts: (null)
<3>[mmc-err] smc 2 err, cmd 5,  RTO
[    3.715825] [mmc-err] smc 2 err, cmd 5,  RTO
<6>VFS: Mounted root (ext4 filesystem) on device 179:2.
[    3.725136] VFS: Mounted root (ext4 filesystem) on device 179:2.
<3>[mmc-err] smc 2 err, cmd 5,  RTO
[    3.734380] [mmc-err] smc 2 err, cmd 5,  RTO
<3>[mmc-err] smc 2 err, cmd 55,  RTO
[    3.742784] [mmc-err] smc 2 err, cmd 55,  RTO
<3>[mmc-err] smc 2 err, cmd 55,  RTO
[    3.751298] [mmc-err] smc 2 err, cmd 55,  RTO
<6>devtmpfs: mounted
[    3.758317] devtmpfs: mounted
<3>[mmc-err] smc 2 err, cmd 55,  RTO
[    3.764636] [mmc-err] smc 2 err, cmd 55,  RTO
<3>[mmc-err] smc 2 err, cmd 55,  RTO
[    3.773171] [mmc-err] smc 2 err, cmd 55,  RTO
<6>[mmc-msg] sdc2 set ios: clk 400000Hz bm OD pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.785957] [mmc-msg] sdc2 set ios: clk 400000Hz bm OD pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>Freeing init memory: 264K
[    3.797994] Freeing init memory: 264K
<3>[mmc-err] smc 2 err, cmd 1,  RTO
[    3.806011] [mmc-err] smc 2 err, cmd 1,  RTO
<6>[mmc-msg] sdc2 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
[    3.818910] [mmc-msg] sdc2 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc2 power off
[    3.830565] [mmc-msg] sdc2 power off
<30>systemd[1]: systemd 215 running in system mode. (+PAM +AUDIT +SELINUX +IMA +SYSVINIT +LIBCRYPTSETUP +GCRYPT +ACL +XZ -SECCOMP -APPARMOR)
[    4.132784] systemd[1]: systemd 215 running in system mode. (+PAM +AUDIT +SELINUX +IMA +SYSVINIT +LIBCRYPTSETUP +GCRYPT +ACL +XZ -SECCOMP -APPARMOR)
<30>systemd[1]: Detected architecture 'arm'.
[    4.150573] systemd[1]: Detected architecture 'arm'.

Welcome to Debian GNU/Linux 8 (jessie)!

<30>systemd[1]: Set hostname to <A20-OLinuXino>.
[    4.206411] systemd[1]: Set hostname to <A20-OLinuXino>.
<27>systemd-gpt-auto-generator[70]: Failed to determine partition table type of /dev/mmcblk0: Input/output error
[    4.538317] systemd-gpt-auto-generator[70]: Failed to determine partition table type of /dev/mmcblk0: Input/output error
<28>systemd[61]: /lib/systemd/system-generators/systemd-gpt-auto-generator failed with error code 1.
[    4.559322] systemd[61]: /lib/systemd/system-generators/systemd-gpt-auto-generator failed with error code 1.
<30>systemd[1]: Expecting device dev-ttyS0.device...
[    4.747550] systemd[1]: Expecting device dev-ttyS0.device...
         Expecting device dev-ttyS0.device...
<30>systemd[1]: Starting Forward Password Requests to Wall Directory Watch.
[    4.776963] systemd[1]: Starting Forward Password Requests to Wall Directory Watch.
<30>systemd[1]: Started Forward Password Requests to Wall Directory Watch.
[    4.791639] systemd[1]: Started Forward Password Requests to Wall Directory Watch.
<30>systemd[1]: Starting Remote File Systems (Pre).
[    4.803953] systemd[1]: Starting Remote File Systems (Pre).
[  OK  ] Reached target Remote File Systems (Pre).
<30>systemd[1]: Reached target Remote File Systems (Pre).
[    4.835300] systemd[1]: Reached target Remote File Systems (Pre).
<30>systemd[1]: Starting Arbitrary Executable File Formats File System Automount Point.
[    4.849397] systemd[1]: Starting Arbitrary Executable File Formats File System Automount Point.
[  OK  ] Set up automount Arbitrary Executable File Formats F...utomount Point.
<30>systemd[1]: Set up automount Arbitrary Executable File Formats File System Automount Point.
[    4.888619] systemd[1]: Set up automount Arbitrary Executable File Formats File System Automount Point.
<30>systemd[1]: Starting Dispatch Password Requests to Console Directory Watch.
[    4.905265] systemd[1]: Starting Dispatch Password Requests to Console Directory Watch.
<30>systemd[1]: Started Dispatch Password Requests to Console Directory Watch.
[    4.920577] systemd[1]: Started Dispatch Password Requests to Console Directory Watch.
<30>systemd[1]: Starting Paths.
[    4.931487] systemd[1]: Starting Paths.
[  OK  ] Reached target Paths.
<30>systemd[1]: Reached target Paths.
[    4.953565] systemd[1]: Reached target Paths.
<30>systemd[1]: Starting Encrypted Volumes.
[    4.961920] systemd[1]: Starting Encrypted Volumes.
[  OK  ] Reached target Encrypted Volumes.
<30>systemd[1]: Reached target Encrypted Volumes.
[    4.994583] systemd[1]: Reached target Encrypted Volumes.
<30>systemd[1]: Starting Swap.
[    5.002884] systemd[1]: Starting Swap.
[  OK  ] Reached target Swap.
<30>systemd[1]: Reached target Swap.
[    5.023451] systemd[1]: Reached target Swap.
<30>systemd[1]: Starting Root Slice.
[    5.031107] systemd[1]: Starting Root Slice.
[  OK  ] Created slice Root Slice.
<30>systemd[1]: Created slice Root Slice.
[    5.053905] systemd[1]: Created slice Root Slice.
<30>systemd[1]: Starting Delayed Shutdown Socket.
[    5.063128] systemd[1]: Starting Delayed Shutdown Socket.
[  OK  ] Listening on Delayed Shutdown Socket.
<30>systemd[1]: Listening on Delayed Shutdown Socket.
[    5.094946] systemd[1]: Listening on Delayed Shutdown Socket.
<30>systemd[1]: Starting /dev/initctl Compatibility Named Pipe.
[    5.106460] systemd[1]: Starting /dev/initctl Compatibility Named Pipe.
[  OK  ] Listening on /dev/initctl Compatibility Named Pipe.
<30>systemd[1]: Listening on /dev/initctl Compatibility Named Pipe.
[    5.136170] systemd[1]: Listening on /dev/initctl Compatibility Named Pipe.
<30>systemd[1]: Starting Journal Socket (/dev/log).
[    5.147860] systemd[1]: Starting Journal Socket (/dev/log).
[  OK  ] Listening on Journal Socket (/dev/log).
<30>systemd[1]: Listening on Journal Socket (/dev/log).
[    5.175652] systemd[1]: Listening on Journal Socket (/dev/log).
<30>systemd[1]: Starting User and Session Slice.
[    5.186044] systemd[1]: Starting User and Session Slice.
[  OK  ] Created slice User and Session Slice.
<30>systemd[1]: Created slice User and Session Slice.
[    5.214939] systemd[1]: Created slice User and Session Slice.
<30>systemd[1]: Starting udev Control Socket.
[    5.224927] systemd[1]: Starting udev Control Socket.
[  OK  ] Listening on udev Control Socket.
<30>systemd[1]: Listening on udev Control Socket.
[    5.254589] systemd[1]: Listening on udev Control Socket.
<30>systemd[1]: Starting udev Kernel Socket.
[    5.264132] systemd[1]: Starting udev Kernel Socket.
[  OK  ] Listening on udev Kernel Socket.
<30>systemd[1]: Listening on udev Kernel Socket.
[    5.294500] systemd[1]: Listening on udev Kernel Socket.
<30>systemd[1]: Starting Journal Socket.
[    5.303581] systemd[1]: Starting Journal Socket.
[  OK  ] Listening on Journal Socket.
<30>systemd[1]: Listening on Journal Socket.
[    5.334159] systemd[1]: Listening on Journal Socket.
<30>systemd[1]: Starting System Slice.
[    5.342783] systemd[1]: Starting System Slice.
[  OK  ] Created slice System Slice.
<30>systemd[1]: Created slice System Slice.
[    5.364100] systemd[1]: Created slice System Slice.
<30>systemd[1]: Starting Increase datagram queue length...
[    5.374425] systemd[1]: Starting Increase datagram queue length...
         Starting Increase datagram queue length...
<30>systemd[1]: Mounting Debug File System...
[    5.605305] systemd[1]: Mounting Debug File System...
         Mounting Debug File System...
<30>systemd[1]: Started Set Up Additional Binary Formats.
[    5.678311] systemd[1]: Started Set Up Additional Binary Formats.
<30>systemd[1]: Starting Create list of required static device nodes for the current kernel...
[    5.696321] systemd[1]: Starting Create list of required static device nodes for the current kernel...
         Starting Create list of required static device nodes...rrent kernel...
<30>systemd[1]: Starting Load Kernel Modules...
[    6.095836] systemd[1]: Starting Load Kernel Modules...
         Starting Load Kernel Modules...
<30>systemd[1]: Starting udev Coldplug all Devices...
[    6.485731] systemd[1]: Starting udev Coldplug all Devices...
         Starting udev Coldplug all Devices...
<30>systemd[1]: Mounted Huge Pages File System.
[    6.525305] systemd[1]: Mounted Huge Pages File System.
<30>systemd[1]: Mounted POSIX Message Queue File System.
[    6.536533] systemd[1]: Mounted POSIX Message Queue File System.
<30>systemd[1]: Starting system-getty.slice.
[    6.547021] systemd[1]: Starting system-getty.slice.
[  OK  ] Created slice system-getty.slice.
<30>systemd[1]: Created slice system-getty.slice.
[    6.575051] systemd[1]: Created slice system-getty.slice.
<30>systemd[1]: Starting system-serial\x2dgetty.slice.
[    6.585741] systemd[1]: Starting system-serial\x2dgetty.slice.
[  OK  ] Created slice system-serial\x2dgetty.slice.
<30>systemd[1]: Created slice system-serial\x2dgetty.slice.
[    6.615655] systemd[1]: Created slice system-serial\x2dgetty.slice.
<30>systemd[1]: Starting Slices.
[    6.625868] systemd[1]: Starting Slices.
[  OK  ] Reached target Slices.
<30>systemd[1]: Reached target Slices.
[    6.653816] systemd[1]: Reached target Slices.
<30>systemd[1]: Expecting device dev-mmcblk0p1.device...
[    6.664268] systemd[1]: Expecting device dev-mmcblk0p1.device...
         Expecting device dev-mmcblk0p1.device...
[  OK  ] Mounted Debug File System.
<30>systemd[1]: Mounted Debug File System.
[    6.714181] systemd[1]: Mounted Debug File System.
[  OK  ] Started Increase datagram queue length.
<30>systemd[1]: Started Increase datagram queue length.
[    6.745298] systemd[1]: Started Increase datagram queue length.
[  OK  ] Started Create list of required static device nodes ...current kernel.
<30>systemd[1]: Started Create list of required static device nodes for the current kernel.
[    6.788455] systemd[1]: Started Create list of required static device nodes for the current kernel.
<30>systemd[1]: Starting Create Static Device Nodes in /dev...
[    6.821339] systemd[1]: Starting Create Static Device Nodes in /dev...
         Starting Create Static Device Nodes in /dev...
<30>systemd[1]: Starting Syslog Socket.
[<   6.885563] systemd[1]: Starting Syslog Socket.
6>sunxi disp driver loaded (/dev/disp api 1.0)
[    6.894263] sunxi disp driver loaded (/dev/disp api 1.0)
[  OK  ] Listening on Syslog Socket.
<30>systemd[1]: Listening on Syslog Socket.
[    6.924240] systemd[1]: Listening on Syslog Socket.
<30>systemd[1]: Starting Journal Service...
[    6.934423] systemd[1]: Starting Journal Service...
         Starting Journal Service...
[  OK  ] Started Journal Service.
<6>I2C: i2c-3: HDMI I2C adapter
[    6.984109] I2C: i2c-3: HDMI I2C adapter
<30>systemd[1]: Started Journal Service.
[    6.993951] systemd[1]: Started Journal Service.
[  OK  ] Started udev Coldplug all Devices.
UMP<2>: Inserting UMP device driver. Compiled: Feb 28 2017, time: 14:08:19
UMP<2>: Using OS memory backend, allocation limit: 134217728
UMP: UMP device driver  loaded
<6>gmac driver is disabled
[    7.174931] gmac driver is disabled
[  OK  ] Started Create Static Device Nodes in /dev.
         Starting udev Kernel Device Manager...
[  OK  <30>systemd-udevd[82]: starting version 215
[    7.281152] systemd-udevd[82]: starting version 215
] Started udev Kernel Device Manager.
         Starting Copy rules generated while the root was ro...
         Starting LSB: Set preliminary keymap...
Mali: permit MALI_IOC_MEM_MAP_EXT ioctl for framebuffer (paddr=0x4A000000, size=33554432)
<6>mali: use config clk_div 1
[    7.411844] mali: use config clk_div 1
<6>mali: clk_div 1
[    7.417589] mali: clk_div 1
Mali: mali clock set completed, clock is  312000000 Hz
<6>mali: use config clk_div 1
[    7.429076] mali: use config clk_div 1
<6>mali: clk_div 1
[    7.434671] mali: clk_div 1
Mali: mali clock set completed, clock is  312000000 Hz
[  OK  ] Started Copy rules generated wMali: hile the root was ro.
Mali device driver loaded
rtp_used == 0.
[  OK  ] Started LSB: Set preliminary keymap.
         Starting Remount Root and Kernel[cedar dev]: install start!!!
 File Systems...
[cedar dev]: install end!!!
<6>sunxi_gpio driver init ver 1.3
[    7.518404] sunxi_gpio driver init ver 1.3
<6>gpiochip_add: registered GPIOs 1 to 64 on device: A1X_GPIO
[    7.532206] gpiochip_add: registered GPIOs 1 to 64 on device: A1X_GPIO
<6>input: sun4i-keyboard as /devices/virtual/input/input1
[    7.555000] input: sun4i-keyboard as /devices/virtual/input/input1
[  OK  ] Started Remount Root and Kernel File Systems.
[sw_udc]: [sw_usb_udc]: binding gadget driver 'g_ether'
[sw_udc]: alloc request: ep(0xc0858058, ep0, 64), req(0xee403ec0)
         Starting Load/Save Random Seed..W.
RN:L2728(drivers/usb/sunxi_usb/udc/sw_udc.c):ERR: usb device is not active
<4>g_ether gadget: using random self ethernet address
[    7.634104] g_ether gadget: using random self ethernet address
<4>g_ether gadget: using random host ethernet address
[    7.645387] g_ether gadget: using random host ethernet address
[  OK  ] Reached target Local File Syst<ems (Pre).
6>usb0: MAC f2:7c:ad:a6:fa:4a
[    7.661085] usb0: MAC f2:7c:ad:a6:fa:4a
<6>usb0: HOST MAC a6:1f:cc:7f:7b:a7
[    7.672185] usb0: HOST MAC a6:1f:cc:7f:7b:a7
ep_matches, wrn: endpoint already claimed, ep(0xc08580a4, 0xee432a80, ep1-bulk)
ep_matches, wrn: endpoint already claimed, ep(0xc08580a4, 0xee432a80, ep1-bulk)
ep_matches, wrn: endpoint already claimed, ep(0xc08580f0, 0xee432a80, ep2-bulk)
[sw_udc]: alloc request: ep(0xc085813c, ep3-bulk, 512), req(0xeebce780)
ep_matches, wrn: endpoint already claimed, ep(0xc08580a4, 0xee432a80, ep1-bulk)
<6>g_ether gadget: Ethernet Gadget, version: Memorial Day 2008
[    7.718274] g_ether gadget: Ethernet Gadget, version: Memorial Day 2008
<6>g_ether gadget: g_ether ready
[    7.727992] g_ether gadget: g_ether ready
WRN:L2762(drivers/usb/sunxi_usb/udc/sw_udc.c):ERR: usb device is not active
pwm-sunxi: pwm0 configured - period: 1000, duty_percent: 98, duty: 980
[  OK  p] Started Load/Save Random Seed.
wm-sunxi: pwm1 configured - period: 10000, duty_percent: 50, duty: 5000
<6>[CSI]Welcome to CSI driver
[    7.844358] [CSI]Welcome to CSI driver
<6>[CSI]csi_init
[    7.849695] [CSI]csi_init
<6>[CSI_ERR]csi_used=0,csi driver is not enabled!
[    7.857196] [CSI_ERR]csi_used=0,csi driver is not enabled!
<6>===========================ft5x_ts_init=====================
[    7.887647] ===========================ft5x_ts_init=====================
<6>ctp_fetch_sysconfig_para.
[    7.899806] ctp_fetch_sysconfig_para.
<3>ctp_fetch_sysconfig_para: ctp_unused.
[    7.910845] ctp_fetch_sysconfig_para: ctp_unused.
<6>ft5x_ts_init: err.
[    7.917777] ft5x_ts_init: err.
<6>[spi-inf] Found 2 spi devices in config files
[    7.971005] [spi-inf] Found 2 spi devices in config files
[  OK  ] <Reached target Sound Card.
6>[spi-inf] boards num modalias         max_spd_hz       bus_num  cs   mode
[    7.990911] [spi-inf] boards num modalias         max_spd_hz       bus_num  cs   mode
<6>[spi-inf] spi_board0 irq gpio not used
[    8.008402] [spi-inf] spi_board0 irq gpio not used
<6>[spi-inf] 0          spidev           1000000          2        0    0x3
[    8.022429] [spi-inf] 0          spidev           1000000          2        0    0x3
<6>[spi-inf] spi_board1 irq gpio not used
[    8.036568] [spi-inf] spi_board1 irq gpio not used
<6>[spi-inf] 1          spidev           1000000          1        0    0x3
[    8.048710] [spi-inf] 1          spidev           1000000          1        0    0x3
[  OK  ] Found device /dev/ttyS0.
<6>[spi-inf] sun7i_spi_probe: spi1 dma type: normal
[    8.067020] [spi-inf] sun7i_spi_probe: spi1 dma type: normal
<6>[spi-inf] bus num = 1, spi used = 1
[    8.083945] [spi-inf] bus num = 1, spi used = 1
<6>[spi-inf] sun7i_spi_probe: spi1 cs bitmap: 0x1
[    8.094017] [spi-inf] sun7i_spi_probe: spi1 cs bitmap: 0x1
<6>[spi-inf] sun7i_spi_set_mclk: spi1 source = sdram_pll_p, src_clk = 384000000, mclk 96000000
[    8.108264] [spi-inf] sun7i_spi_set_mclk: spi1 source = sdram_pll_p, src_clk = 384000000, mclk 96000000
<6>sun7i-spi sun7i-spi.1: master is unqueued, this is deprecated
[    8.124261] sun7i-spi sun7i-spi.1: master is unqueued, this is deprecated
<6>[spi-inf] sun7i_spi_probe: reuuimlla's SoC SPI Driver loaded for Bus SPI1 with 2 Slaves at most
[    8.140442] [spi-inf] sun7i_spi_probe: reuuimlla's SoC SPI Driver loaded for Bus SPI1 with 2 Slaves at most
<6>[spi-inf] sun7i_spi_probe: spi1 driver probe succeed, base f0b90000, irq 43, dma_id_rx 25, dma_id_tx 25
[    8.166787] [spi-inf] sun7i_spi_probe: spi1 driver probe succeed, base f0b90000, irq 43, dma_id_rx 25, dma_id_tx 25
<6>[spi-inf] sun7i_spi_probe: spi2 dma type: normal
[    8.183380] [spi-inf] sun7i_spi_probe: spi2 dma type: normal
<6>[spi-inf] bus num = 2, spi used = 1
[    8.221316] [spi-inf] bus num = 2, spi used = 1
<6>[spi-inf] sun7i_spi_probe: spi2 cs bitmap: 0x1
[    8.230470] [spi-inf] sun7i_spi_probe: spi2 cs bitmap: 0x1
<6>[spi-inf] sun7i_spi_set_mclk: spi2 source = sdram_pll_p, src_clk = 384000000, mclk 96000000
[    8.247384] [spi-inf] sun7i_spi_set_mclk: spi2 source = sdram_pll_p, src_clk = 384000000, mclk 96000000
<6>sun7i-spi sun7i-spi.2: master is unqueued, this is deprecated
[    8.295687] sun7i-spi sun7i-spi.2: master is unqueued, this is deprecated
<6>[spi-inf] sun7i_spi_probe: reuuimlla's SoC SPI Driver loaded for Bus SPI2 with 2 Slaves at most
[    8.316836] [spi-inf] sun7i_spi_probe: reuuimlla's SoC SPI Driver loaded for Bus SPI2 with 2 Slaves at most
<6>[spi-inf] sun7i_spi_probe: spi2 driver probe succeed, base f0b92000, irq 44, dma_id_rx 26, dma_id_tx 26
[    8.339098] [spi-inf] sun7i_spi_probe: spi2 driver probe succeed, base f0b92000, irq 44, dma_id_rx 26, dma_id_tx 26
<6>CAN device driver interface
[    8.400257] CAN device driver interface
<6>[sunxi-can] Cannot setup CANBus driver, maybe not configured in script.bin?[    8.466112] [sunxi-can] Cannot setup CANBus driver, maybe not configured in script.bin?[FAILED] Failed to start Load Kernel Modules.
See 'systemctl status systemd-modules-load.service' for details.
[  OK  ] Found device /dev/mmcblk0p1.
         Mounting /boot...
         Mounting Configuration File System...
         Starting Apply Kernel Variables...
[  OK  ] Mounted /boot.
[  OK  ] Mounted Configuration File System.
[  OK  ] Started Apply Kernel Variables.
[  OK  ] Reached target Local File Systems.
         Starting Create Volatile Files and Directories...
         Starting LSB: Raise network interfaces....
[  OK  ] Reached target Remote File Systems.
         Starting Trigger Flushing of Journal to Persistent Storage...
         Starting LSB: Set console font and keymap...
[  OK  ] Started Create Volatile Files and Directories.
[  OK  ] Started LSB: Set console font and keymap.
<46>systemd-journald[80]: Received request to flush runtime journal from PID 1

[    9.137941] systemd-journald[80]: Received request to flush runtime journal from PID 1
         Starting Update UTMP about System Boot/Shutdown...
[  OK  ] Started Trigger Flushing of Journal to Persistent Storage.
[  OK  ] Started Update UTMP about System Boot/Shutdown.
<6>ADDRCONF(NETDEV_UP): usb0: link is not ready
[   10.181313] ADDRCONF(NETDEV_UP): usb0: link is not ready
[  OK  ] Started LSB: Raise network interfaces..
[  OK  ] Reached target Network.
[  OK  ] Reached target Network is Online.
[  OK  ] Reached target System Initialization.
[  OK  ] Listening on D-Bus System Message Bus Socket.
[  OK  ] Reached target Sockets.
[  OK  ] Reached target Timers.
         Starting Restore Sound Card State...
         Starting Console System Startup Logging...
[  OK  ] Reached target Basic System.
         Starting OpenBSD Secure Shell server...
[  OK  ] Started OpenBSD Secure Shell server.
         Starting Restore /etc/resolv.conf if the system cras...s shut down....
         Starting Regular background program processing daemon...
[  OK  ] Started Regular background program processing daemon.
         Starting Network Manager...
         Starting System Logging Service...
         Starting /etc/rc.local Compatibility...
         Starting Permit User Sessions...
         Starting Login Service...
         Starting D-Bus System Message Bus...
[  OK  ] Started D-Bus System Message Bus.
         Starting LSB: Start NTP daemon...
[  OK  ] Started System Logging Service.
[  OK  ] Started Restore Sound Card State.
[  OK  ] Started Console System Startup Logging.
[  OK  ] Started Restore /etc/resolv.conf if the system crash...was shut down..
[  OK  ] Started /etc/rc.local Compatibility.
[  OK  ] Started Permit User Sessions.
[  OK  ] Started LSB: Start NTP daemon.
[  OK  ] Started Login Service.
         Starting Authenticate and Authorize Users to Run Privileged Tasks...
         Starting Light Display Manager...
         Starting Getty on tty1...
[  OK  ] Started Getty on tty1.
         Starting Serial Getty on ttyS0...
[  OK  ] Started Serial Getty on ttyS0.
[  OK  ] Reached target Login Prompts.
[  OK  ] Started Authenticate and Authorize Users to Run Privileged Tasks.
[  OK  ] Started Network Manager.
[  OK  ] Reached target Multi-User System.
[  OK  ] Started Light Display Manager.
[  OK  ] Reached target Graphical Interface.
         Starting Update UTMP about System Runlevel Changes...
[  OK  ] Started Update UTMP about System Runlevel Changes.


### 4 

U-Boot SPL 2016.09-dirty (Jul 03 2017 - 11:28:52)
DRAM: 1024 MiB
CPU: 912000000Hz, AXI/AHB/APB: 3/2/2
Trying to boot from MMC1


U-Boot 2016.09-dirty (Jul 03 2017 - 11:28:52 +0000) Allwinner Technology

CPU:   Allwinner A20 (SUN7I)
Model: Olimex A20-OLinuXino-LIME2
I2C:   ready
DRAM:  1 GiB
MMC:   SUNXI SD/MMC: 0
*** Warning - bad CRC, using default environment

In:    serial
Out:   serial
Err:   serial
SCSI:  AHCI PHY power up failed.
Net:   eth0: ethernet@01c50000
starting USB...
USB0:   USB EHCI 1.00
USB1:   USB OHCI 1.0
USB2:   USB EHCI 1.00
USB3:   USB OHCI 1.0
scanning bus 0 for devices... 1 USB Device(s) found
scanning bus 2 for devices... 1 USB Device(s) found
Hit any key to stop autoboot:  0
switch to partitions #0, OK
mmc0 is current device
Scanning mmc 0:1...
Found U-Boot script /boot.scr
reading /boot.scr
358 bytes read in 15 ms (22.5 KiB/s)
## Executing script at 43100000
reading script.bin
53420 bytes read in 26 ms (2 MiB/s)
reading uImage
4493424 bytes read in 305 ms (14 MiB/s)
## Booting kernel from Legacy Image at 42000000 ...
   Image Name:   Linux-3.4.104-00136-gd47d367-dir
   Image Type:   ARM Linux Kernel Image (uncompressed)
   Data Size:    4493360 Bytes = 4.3 MiB
   Load Address: 40008000
   Entry Point:  40008000
   Verifying Checksum ... OK
   Loading Kernel Image ... OK
Using machid 0x10bb from environment

Starting kernel ...

<6>Booting Linux on physical CPU 0
<6>Initializing cgroup subsys cpuset
<6>Initializing cgroup subsys cpu
<5>Linux version 3.4.104-00136-gd47d367-dirty (root@A20-OLinuXino) (gcc version 4.9.2 (Debian 4.9.2-10) ) #12 SMP PREEMPT Tue Jul 11 11:44:03 UTC 2017
CPU: ARMv7 Processor [410fc074] revision 4 (ARMv7), cr=10c5387d
CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
Machine: sun7i
<6>Memory Reserved:
<6>     SYS  : 0x43000000 - 0x4300ffff  (  64 kB)
<6>     VE   : 0x44000000 - 0x48ffffff  (  80 MB)
<6>     G2D  : 0x49000000 - 0x49ffffff  (  16 MB)
<6>     LCD  : 0x4a000000 - 0x4bffffff  (  32 MB)
Memory policy: ECC disabled, Data cache writealloc
<6>sunxi: Allwinner A20 (AW1651/sun7i) detected.
<7>On node 0 totalpages: 262144
<7>free_area_init_node: node 0, pgdat c0864880, node_mem_map d0000000
<7>  DMA zone: 512 pages used for memmap
<7>  DMA zone: 0 pages reserved
<7>  DMA zone: 65024 pages, LIFO batch:15
<7>  Normal zone: 1008 pages used for memmap
<7>  Normal zone: 128016 pages, LIFO batch:31
<7>  HighMem zone: 528 pages used for memmap
<7>  HighMem zone: 67056 pages, LIFO batch:15
<6>PERCPU: Embedded 7 pages/cpu @d0808000 s7680 r8192 d12800 u32768
<7>pcpu-alloc: s7680 r8192 d12800 u32768 alloc=8*4096<c>
<7>pcpu-alloc: <c>[0] <c>0 <c>[0] <c>1 <c>
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 260096
<5>Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait panic=10
<6>PID hash table entries: 4096 (order: 2, 16384 bytes)
<6>Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
<6>Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
<6>allocated 2097152 bytes of page_cgroup
<6>please try 'cgroup_disable=memory' option if you don't want memory cgroups
<6>Memory: 1024MB = 1024MB total
<5>Memory: 896860k/896860k available, 151716k reserved, 270336K highmem
<5>Virtual kernel memory layout:
    vector  : 0xffff0000 - 0xffff1000   (   4 kB)
    fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
    vmalloc : 0xf0000000 - 0xff000000   ( 240 MB)
    lowmem  : 0xc0000000 - 0xef800000   ( 760 MB)
    pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
    modules : 0xbf000000 - 0xbfe00000   (  14 MB)
      .text : 0xc0008000 - 0xc07d7adc   (7999 kB)
      .init : 0xc07d8000 - 0xc0810e00   ( 228 kB)
      .data : 0xc0812000 - 0xc086ba18   ( 359 kB)
       .bss : 0xc086ba3c - 0xc0939590   ( 823 kB)
<6>SLUB: Genslabs=11, HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
<6>Preemptible hierarchical RCU implementation.
<6>     RCU dyntick-idle grace-period acceleration is enabled.
<6>     Additional per-CPU info printed with stalls.
<6>NR_IRQS:192
<6>Architected local timer running at 24.00MHz.
<6>sched_clock: 32 bits at 24MHz, resolution 41ns, wraps every 178956ms
<2>start_kernel(): bug: interrupts were enabled early
<6>Console: colour dummy device 80x30
<6>Calibrating delay loop... <c>1816.98 BogoMIPS (lpj=9084928)
<6>pid_max: default: 32768 minimum: 301
<6>Security Framework initialized
<6>AppArmor: AppArmor initialized
<6>Mount-cache hash table entries: 512
<6>Initializing cgroup subsys cpuacct
<6>Initializing cgroup subsys memory
<6>Initializing cgroup subsys devices
<6>Initializing cgroup subsys freezer
<6>Initializing cgroup subsys blkio
<6>Initializing cgroup subsys perf_event
<6>CPU: Testing write buffer coherency: ok
<6>CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
<6>hw perfevents: enabled with ARMv7 Cortex-A7 PMU driver, 5 counters available
<6>Setting up static identity map for 0x40575cb0 - 0x40575d08
CPU1: Booted secondary processor
<6>CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
<6>Brought up 2 CPUs
<6>SMP: Total of 2 processors activated (3640.52 BogoMIPS).
<6>devtmpfs: initialized
<6>dummy:
<6>NET: Registered protocol family 16
<6>DMA: preallocated 256 KiB pool for atomic coherent allocations
<6>hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
<6>hw-breakpoint: maximum watchpoint size is 8 bytes.
<6>[ccu-inf] aw clock manager init
<6>[ccu-inf] aw_ccu_init
<6>[ccu-inf] script config pll3 to 297MHz
<6>[ccu-inf] script config pll4 to 300MHz
<6>[ccu-inf] script config pll6 to 600MHz
<6>[ccu-inf] script config pll7 to 297MHz
<6>[ccu-inf] script config pll8 to 336MHz
<6>Init eGon pin module V2.0
<6>bio: create slab <bio-0> at 0
<5>SCSI subsystem initialized
<7>libata version 3.00 loaded.
<6>usbcore: registered new interface driver usbfs
<6>usbcore: registered new interface driver hub
<6>usbcore: registered new device driver usb
<6>Linux media interface: v0.10
<6>Linux video capture interface: v2.00
<6>Advanced Linux Sound Architecture Driver Version 1.0.25.
<6>cfg80211: Calling CRDA to update world regulatory domain
<6>Switching to clocksource arch_sys_counter
<5>FS-Cache: Loaded
<6>CacheFiles: Loaded
<6>AppArmor: AppArmor Filesystem Enabled
[usb_manager]: CONFIG_USB_SW_SUNXI_USB0_OTG
[sw_hcd0]: usb host driver initialize........
[sw_hcd0]: open_usb_clock
[sw_hcd0]: host_init_state = 1
[sw_hcd0]: platform is usb host
[sw_hcd0]: sw_hcd_host0: ConfigData=0xde (UTMI-8, dyn FIFOs, bulk combine, bulk split, HB-ISO Rx (X), HB-ISO Tx (X), SoftConn)
[sw_hcd0]: sw_hcd_init_controller: sw_hcd_host0: USB Host mode controller at f1c13000 using PIO, IRQ 70
<6>sw_hcd_host0 sw_hcd_host0: sw_hcd host driver
<6>sw_hcd_host0 sw_hcd_host0: new USB bus registered, assigned bus number 1
<6>hub 1-0:1.0: USB hub found
<6>hub 1-0:1.0: 1 port detected
wrn: hcd is not enable, need not start hcd
[sw_hcd0]: sw_usb_host0_disable start
-------sw_hcd0_soft_disconnect---------
is_on = 0, hcd0_set_vbus_cnt = 0
[sw_hcd_host0]: Set USB Power Off
wrn: hcd is not enable, need not stop hcd
[sw_hcd0]: close_usb_clock
[sw_hcd0]: sw_usb_host0_disable end
[sw_udc]: udc_init: version 20080411
<6>NET: Registered protocol family 2
<6>IP route cache hash table entries: 32768 (order: 5, 131072 bytes)
<6>TCP established hash table entries: 131072 (order: 8, 1048576 bytes)
<6>TCP bind hash table entries: 65536 (order: 7, 786432 bytes)
<6>TCP: Hash tables configured (established 131072 bind 65536)
<6>TCP: reno registered
<6>UDP hash table entries: 512 (order: 2, 16384 bytes)
<6>UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
<6>NET: Registered protocol family 1
<6>RPC: Registered named UNIX socket transport module.
<6>RPC: Registered udp transport module.
<6>RPC: Registered tcp transport module.
<6>RPC: Registered tcp NFSv4.1 backchannel transport module.
<6>audit: initializing netlink socket (disabled)
<5>type=2000 audit(0.600:1): initialized
highmem bounce pool size: 64 pages
<5>VFS: Disk quotas dquot_6.5.2
Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
<5>NFS: Registering the id_resolver key type
<6>NTFS driver 2.1.30 [Flags: R/W].
<6>fuse init (API version 7.18)
<6>msgmni has been set to 1223
<6>alg: No test for stdrng (krng)
<6>Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
<6>io scheduler noop registered
<6>io scheduler deadline registered
<6>io scheduler cfq registered (default)
<6>hdmi_cec: bus registered
<6>Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
<6>[uart]: used uart info.: 0x1c
<6>[uart]: serial probe 2 irq 35 mapbase 0x01c28800
<6>sunxi-uart.2: ttyS0 at MMIO 0x1c28800 (irq = 35) is a U6_16550A
<6>console [ttyS0] enabled
<6>[uart]: serial probe 3 irq 36 mapbase 0x01c28c00
<6>sunxi-uart.3: ttyS1 at MMIO 0x1c28c00 (irq = 36) is a U6_16550A
<6>[uart]: serial probe 4 irq 49 mapbase 0x01c29000
<6>sunxi-uart.4: ttyS2 at MMIO 0x1c29000 (irq = 49) is a U6_16550A
<7>G2D: drv_g2d_init
<6>G2D: g2dmem: g2d_start=49000000, g2d_size=1000000
<6>G2D: head:c9000000,tail:ca000000
<6>G2D: Module initialized.major:250
<6>brd: module loaded
<6>loop: module loaded
nand driver is disabled
SATA AHCI Phy Power Failed!!
SATA AHCI Phy Calibration Failed!!
<6>sw_ahci sw_ahci.0: controller can't do PMP, turning off CAP_PMP
<4>sw_ahci sw_ahci.0: forcing PORTS_IMPL to 0x1
<6>sw_ahci sw_ahci.0: AHCI 0001.0100 32 slots 1 ports 3 Gbps 0x1 impl platform mode
<6>sw_ahci sw_ahci.0: flags: ncq sntf pm led clo only pio slum part ccc
<6>scsi0 : sw_ahci_platform
<6>ata1: SATA max UDMA/133 mmio [mem 0x01c18000-0x01c18fff] port 0x100 irq 88
<4>emac_init fetch emac using configuration failed
<6>emac driver is disabled
<6>PPP generic driver version 2.4.2
<6>PPP BSD Compression module registered
<6>PPP Deflate Compression module registered
<6>PPP MPPE Compression module registered
<6>NET: Registered protocol family 24
<6>ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
<6>ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[sw-ehci1]: open clock
[sw-ehci1]: Set USB Power ON
<6>sw-ehci sw-ehci.1: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
<6>sw-ehci sw-ehci.1: new USB bus registered, assigned bus number 2
<6>sw-ehci sw-ehci.1: irq 71, io mem 0x01c14000
<6>sw-ehci sw-ehci.1: USB 2.0 started, EHCI 1.00
<6>hub 2-0:1.0: USB hub found
<6>hub 2-0:1.0: 1 port detected
[sw-ohci1]: open clock
<6>sw-ohci sw-ohci.1: SW USB2.0 'Open' Host Controller (OHCI) Driver
<6>sw-ohci sw-ohci.1: new USB bus registered, assigned bus number 3
<6>sw-ohci sw-ohci.1: irq 96, io mem 0x01c14400
<6>hub 3-0:1.0: USB hub found
<6>hub 3-0:1.0: 1 port detected
[sw-ehci2]: open clock
<6>ata1: SATA link down (SStatus 0 SControl 300)
[sw-ehci2]: Set USB Power ON
<6>sw-ehci sw-ehci.2: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
<6>sw-ehci sw-ehci.2: new USB bus registered, assigned bus number 4
<6>sw-ehci sw-ehci.2: irq 72, io mem 0x01c1c000
<6>sw-ehci sw-ehci.2: USB 2.0 started, EHCI 1.00
<6>hub 4-0:1.0: USB hub found
<6>hub 4-0:1.0: 1 port detected
[sw-ohci2]: open clock
<6>sw-ohci sw-ohci.2: SW USB2.0 'Open' Host Controller (OHCI) Driver
<6>sw-ohci sw-ohci.2: new USB bus registered, assigned bus number 5
<6>sw-ohci sw-ohci.2: irq 97, io mem 0x01c1c400
<6>hub 5-0:1.0: USB hub found
<6>hub 5-0:1.0: 1 port detected
<6>mousedev: PS/2 mouse device common for all mice
===========================hv_keypad_init=====================
========HV Inital ===================
<3>tkey_fetch_sysconfig_para: tkey_unused.
hv_keypad_init: after fetch_sysconfig_para:  normal_i2c: 0x0. normal_i2c[1]: 0x0
<3>sunxi-rtc sunxi-rtc: Warning: RTC time is wrong!
<6>sunxi-rtc sunxi-rtc: rtc core: registered rtc as rtc0
<6>i2c /dev entries driver
config i2c gpio with gpio_config api
<6>axp_mfd 0-0034: AXP (CHIP ID: 0x41) detected
<6>axp_mfd 0-0034: AXP internal temperature monitoring enabled
<4>i2c i2c-0: Invalid probe address 0x00
<6>I2C: i2c-0: AW16XX I2C adapter
config i2c gpio with gpio_config api
<4>i2c i2c-1: Invalid probe address 0x00
<6>I2C: i2c-1: AW16XX I2C adapter
config i2c gpio with gpio_config api
<4>i2c i2c-2: Invalid probe address 0x00
<6>I2C: i2c-2: AW16XX I2C adapter
[ace_drv] start!!!
[ace_drv] init end!!!
[pa_drv] start!!!
[pa_drv] init end!!!
<6>axp20_ldo1: 1300 mV
<6>axp20_ldo2: 1800 <--> 3300 mV at 3000 mV
<6>axp20_ldo3: 700 <--> 3500 mV at 2800 mV
<6>axp20_ldo4: 1250 <--> 3300 mV at 2800 mV
<6>axp20_buck2: 700 <--> 2275 mV at 1450 mV
<3>somebody is trying to set dcdc3 range to (1300000, 1300000) uV
<3>but we keep dcdc3 = 1250000 uV from the bootloader
<6>axp20_buck3: 700 <--> 3500 mV at 1250 mV
<6>axp20_ldoio0: 1800 <--> 3300 mV at 2800 mV
<6>input: axp20-supplyer as /devices/platform/sunxi-i2c.0/i2c-0/0-0034/axp20-supplyer.28/input/input0
<4>axp20_ldo2: Failed to create debugfs directory
<6>cpuidle: using governor ladder
<6>cpuidle: using governor menu
<6>[mmc-msg] sw_mci_init
<6>[mmc-msg] MMC host used card: 0x5, boot card: 0x5, io_card 0
<6>[mmc-msg] sdc0 set round clock 400000, src 24000000
<6>[mmc-msg] sdc0 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set ios: clk 0Hz bm PP pm UP vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 Probe: base:0xf0148000 irq:64 sg_cpu:f014a000(4fc00000) ret 0.
<6>[mmc-msg] sdc0 power on
<6>[mmc-msg] sdc2 set round clock 400000, src 24000000
<6>[mmc-msg] sdc2 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc2 Probe: base:0xf014c000 irq:66 sg_cpu:f014e000(4fc01000) ret 0.
<6>[mmc-msg] sdc0 set round clock 400000, src 24000000
[mmc_pm]: failed to fetch sdio card configuration!
<6>sunxi_leds driver init
<7>Registered led device: green:ph02:led1
<6>ledtrig-cpu: registered to indicate activity on CPUs
<6>usbcore: registered new interface driver usbhid
<6>usbhid: USB HID core driver
<6>IPv4 over IPv4 tunneling driver
<6>TCP: cubic registered
<6>Initializing XFRM netlink socket
<6>NET: Registered protocol family 10
<6>IPv6 over IPv4 tunneling driver
<6>NET: Registered protocol family 17
<6>NET: Registered protocol family 15
<3>[mmc-err] smc 0 err, cmd 52,  RTO
[mmc_pm]: No sdio card, please check your config !!
<3>[mmc-err] smc 0 err, cmd 52,  RTO
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<5>Registering the dns_resolver key type
<6>VFP support v0.3: implementor 41 architecture 2 part 30 variant 7 rev 4
<5>Registering SWP/SWPB emulation handler
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<4>axp20_buck2: Failed to create debugfs directory
<6>[cpu_freq] INF:-------------------V-F Table-------------------
<6>[cpu_freq] INF:      voltage = 1450mv        frequency = 1008MHz
<6>[cpu_freq] INF:      voltage = 1425mv        frequency =  912MHz
<3>[mmc-err] smc 0 err, cmd 5,  RTO
<6>[cpu_freq] INF:      voltage = 1350mv        frequency =  864MHz
<3>[mmc-err] smc 0 err, cmd 5,  RTO
<6>[cpu_freq] INF:      voltage = 1250mv        frequency =  720MHz
<3>[mmc-err] smc 0 err, cmd 5,  RTO
<6>[cpu_freq] INF:      voltage = 1150mv        frequency =  528MHz
<3>[mmc-err] smc 0 err, cmd 5,  RTO
<6>[cpu_freq] INF:      voltage = 1100mv        frequency =  312MHz
<6>[cpu_freq] INF:      voltage = 1050mv        frequency =  144MHz
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[cpu_freq] INF:      voltage = 1000mv        frequency =    0MHz
<6>[cpu_freq] INF:-----------------------------------------------
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[cpu_freq] INF:sunxi_cpufreq_initcall, get cpu frequency from sysconfig, max freq: 1008MHz, min freq: 720MHz
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>registered taskstats version 1
<4>axp20_buck3: incomplete constraints, leaving on
<4>axp20_buck2: incomplete constraints, leaving on
<4>axp20_ldo4: incomplete constraints, leaving on
<4>axp20_ldo3: incomplete constraints, leaving on
<4>axp20_ldo2: incomplete constraints, leaving on
<4>axp20_ldo1: incomplete constraints, leaving on
<6>console [netcon0] enabled
<6>netconsole: network logging started
<6>sunxi-rtc sunxi-rtc: setting system clock to 2010-01-01 00:00:00 UTC (1262304000)
<6>ALSA device list:
<6>  #0: sunxi-CODEC  Audio Codec
<6>Waiting for root device /dev/mmcblk0p2...
<6>[mmc-msg] sdc0 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing SD-HS(SDR25) dt B
<6>[mmc-msg] sdc0 set ios: clk 50000000Hz bm PP pm ON vdd 3.3V width 1 timing SD-HS(SDR25) dt B
<6>[mmc-msg] sdc0 set round clock 42857143, src 600000000
<6>[mmc-msg] sdc0 set ios: clk 50000000Hz bm PP pm ON vdd 3.3V width 4 timing SD-HS(SDR25) dt B
<6>mmc0: new high speed SDHC card at address 59b4
<6>mmcblk0: mmc0:59b4 SMI   3.75 GiB
<6> mmcblk0: p1 p2
<6>[mmc-msg] sdc2 set ios: clk 0Hz bm PP pm UP vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc2 power on
<6>[mmc-msg] sdc2 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc2 set round clock 400000, src 24000000
<3>[mmc-err] smc 2 err, cmd 52,  RTO
<3>[mmc-err] smc 2 err, cmd 52,  RTO
<6>[mmc-msg] sdc2 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc2 set ios: clk 400000Hz bm PP pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<3>[mmc-err] smc 2 err, cmd 8,  RTO
<3>[mmc-err] smc 2 err, cmd 5,  RTO
<3>[mmc-err] smc 2 err, cmd 5,  RTO
<3>[mmc-err] smc 2 err, cmd 5,  RTO
<3>[mmc-err] smc 2 err, cmd 5,  RTO
<3>[mmc-err] smc 2 err, cmd 55,  RTO
<3>[mmc-err] smc 2 err, cmd 55,  RTO
<3>[mmc-err] smc 2 err, cmd 55,  RTO
<3>[mmc-err] smc 2 err, cmd 55,  RTO
<6>[mmc-msg] sdc2 set ios: clk 400000Hz bm OD pm ON vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<3>[mmc-err] smc 2 err, cmd 1,  RTO
<6>[mmc-msg] sdc2 set ios: clk 0Hz bm OD pm OFF vdd 3.3V width 1 timing LEGACY(SDR12) dt B
<6>[mmc-msg] sdc2 power off
<6>kjournald starting.  Commit interval 5 seconds
<6>EXT3-fs (mmcblk0p2): using internal journal
<6>EXT3-fs (mmcblk0p2): recovery complete
<6>EXT3-fs (mmcblk0p2): mounted filesystem with ordered data mode
<6>VFS: Mounted root (ext3 filesystem) on device 179:2.
<6>devtmpfs: mounted
<6>Freeing init memory: 224K
<30>systemd[1]: systemd 215 running in system mode. (+PAM +AUDIT +SELINUX +IMA +SYSVINIT +LIBCRYPTSETUP +GCRYPT +ACL +XZ -SECCOMP -APPARMOR)
<30>systemd[1]: Detected architecture 'arm'.
<30>systemd[1]: Set hostname to <A20-OLinuXino>.
<30>systemd[1]: Expecting device dev-ttyS0.device...
<30>systemd[1]: Starting Forward Password Requests to Wall Directory Watch.
<30>systemd[1]: Started Forward Password Requests to Wall Directory Watch.
<30>systemd[1]: Starting Remote File Systems (Pre).
<30>systemd[1]: Reached target Remote File Systems (Pre).
<30>systemd[1]: Starting Dispatch Password Requests to Console Directory Watch.
<30>systemd[1]: Started Dispatch Password Requests to Console Directory Watch.
<30>systemd[1]: Starting Paths.
<30>systemd[1]: Reached target Paths.
<30>systemd[1]: Starting Arbitrary Executable File Formats File System Automount Point.
<30>systemd[1]: Set up automount Arbitrary Executable File Formats File System Automount Point.
<30>systemd[1]: Starting Encrypted Volumes.
<30>systemd[1]: Reached target Encrypted Volumes.
<30>systemd[1]: Starting Swap.
<30>systemd[1]: Reached target Swap.
<30>systemd[1]: Starting Root Slice.
<30>systemd[1]: Created slice Root Slice.
<30>systemd[1]: Starting User and Session Slice.
<30>systemd[1]: Created slice User and Session Slice.
<30>systemd[1]: Starting /dev/initctl Compatibility Named Pipe.
<30>systemd[1]: Listening on /dev/initctl Compatibility Named Pipe.
<30>systemd[1]: Starting Delayed Shutdown Socket.
<30>systemd[1]: Listening on Delayed Shutdown Socket.
<30>systemd[1]: Starting Journal Socket (/dev/log).
<30>systemd[1]: Listening on Journal Socket (/dev/log).
<30>systemd[1]: Starting udev Control Socket.
<30>systemd[1]: Listening on udev Control Socket.
<30>systemd[1]: Starting udev Kernel Socket.
<30>systemd[1]: Listening on udev Kernel Socket.
<30>systemd[1]: Starting Journal Socket.
<30>systemd[1]: Listening on Journal Socket.
<30>systemd[1]: Starting System Slice.
<30>systemd[1]: Created slice System Slice.
<30>systemd[1]: Starting system-getty.slice.
<30>systemd[1]: Created slice system-getty.slice.
<30>systemd[1]: Starting system-serial\x2dgetty.slice.
<30>systemd[1]: Created slice system-serial\x2dgetty.slice.
<30>systemd[1]: Starting Increase datagram queue length...
<30>systemd[1]: Mounting Debug File System...
<30>systemd[1]: Started Set Up Additional Binary Formats.
<30>systemd[1]: Starting Load Kernel Modules...
<30>systemd[1]: Mounted Huge Pages File System.
<30>systemd[1]: Starting Create list of required static device nodes for the current kernel...
<30>systemd[1]: Starting udev Coldplug all Devices...
<30>systemd[1]: Mounted POSIX Message Queue File System.
<30>systemd[1]: Starting Slices.
<30>systemd[1]: Reached target Slices.
<30>systemd[1]: Expecting device dev-mmcblk0p1.device...
<30>systemd[1]: Mounted Debug File System.
<30>systemd[1]: Started Increase datagram queue length.
<30>systemd[1]: Started Create list of required static device nodes for the current kernel.
<30>systemd[1]: Starting Create Static Device Nodes in /dev...
<30>systemd[1]: Starting Syslog Socket.
<30>systemd[1]: Listening on Syslog Socket.
<30>systemd[1]: Starting Journal Service...
<6>sunxi disp driver loaded (/dev/disp api 1.0)
<30>systemd[1]: Started Journal Service.
<6>I2C: i2c-3: HDMI I2C adapter
<6>disp clks: lcd 74250000 pre_scale 1 hdmi 74250000 pll 297000000 2x 0
<6>Console: switching to colour frame buffer device 160x45
UMP<2>: Inserting UMP device driver. Compiled: Jul 11 2017, time: 07:53:56
UMP<2>: Using OS memory backend, allocation limit: 134217728
UMP: UMP device driver  loaded
<4>eth%d: device MAC address 32:0a:41:18:14:a4
[gmac]: sun6i_gmac platform driver registration completed
<30>systemd-udevd[82]: starting version 215
Mali: permit MALI_IOC_MEM_MAP_EXT ioctl for framebuffer (paddr=0x4A000000, size=33554432)
<6>mali: use config clk_div 1
<6>mali: clk_div 1
Mali: mali clock set completed, clock is  312000000 Hz
<6>mali: use config clk_div 1
<6>mali: clk_div 1
Mali: mali clock set completed, clock is  312000000 Hz
Mali: Mali device driver loaded
rtp_used == 1.
sun4i-ts: tp_press_threshold_enable is 0.
sun4i-ts: rtp_sensitive_level is 15.
sun4i-ts: rtp_exchange_x_y_flag is 0.
<6>input: sun4i-ts as /devices/platform/sun4i-ts/input/input1
[cedar dev]: install start!!!
[cedar dev]: install end!!!
<6>sunxi_gpio driver init ver 1.3
<6>gpiochip_add: registered GPIOs 1 to 64 on device: A1X_GPIO
<6>input: sun4i-keyboard as /devices/virtual/input/input2
[sw_udc]: [sw_usb_udc]: binding gadget driver 'g_ether'
[sw_udc]: alloc request: ep(0xc0853ed0, ep0, 64), req(0xee0b3a00)
WRN:L2728(drivers/usb/sunxi_usb/udc/sw_udc.c):ERR: usb device is not active
<4>g_ether gadget: using random self ethernet address
<4>g_ether gadget: using random host ethernet address
<6>usb0: MAC da:ab:58:3b:55:e4
<6>usb0: HOST MAC ca:f5:a2:d8:12:3a
ep_matches, wrn: endpoint already claimed, ep(0xc0853f1c, 0xeeb3fb80, ep1-bulk)
ep_matches, wrn: endpoint already claimed, ep(0xc0853f1c, 0xeeb3fb80, ep1-bulk)
ep_matches, wrn: endpoint already claimed, ep(0xc0853f68, 0xeeb3fb80, ep2-bulk)
[sw_udc]: alloc request: ep(0xc0853fb4, ep3-bulk, 512), req(0xee0b7d40)
ep_matches, wrn: endpoint already claimed, ep(0xc0853f1c, 0xeeb3fb80, ep1-bulk)
<6>g_ether gadget: Ethernet Gadget, version: Memorial Day 2008
<6>g_ether gadget: g_ether ready
WRN:L2762(drivers/usb/sunxi_usb/udc/sw_udc.c):ERR: usb device is not active
pwm-sunxi: pwm0 configured - period: 1000, duty_percent: 98, duty: 980
pwm-sunxi: pwm1 configured - period: 10000, duty_percent: 50, duty: 5000
<6>[CSI]Welcome to CSI driver
<6>[CSI]csi_init
<6>[CSI_ERR]csi_used=0,csi driver is not enabled!
<46>systemd-journald[80]: Received request to flush runtime journal from PID 1
<6>sunxi_gmac: probed
<6>eth0: PHY ID 001cc912 at 1 IRQ 0 (sunxi_gmac-0:01) active
<7>eth0: no IPv6 routers present
<6>ADDRCONF(NETDEV_UP): usb0: link is not ready
<4>Warning: this sunxi disp driver will see significant redesign.
<4>Applications using /dev/disp directly will break.
<4>For more information visit: http://linux-sunxi.org/Sunxi_disp_driver
<4>[DISP] layer allocated: 0,101
<6>[drm] Initialized drm 1.1.0 20060810
<6>Mali DRM initialize, driver name: mali_drm, version 2.1
<6>[drm] Initialized mali_drm 2.1.1 20101111 on minor 0
<6>Mali DRM initialize, driver name: mali_drm, version 2.1
<6>[drm] Initialized mali_drm 2.1.1 20101111 on minor 1
UMP<2>: New session opened



### 5 

U-Boot 2016.09-dirty (Apr 14 2017 - 15:34:55 +0300) Allwinner Technology

CPU:   Allwinner A20 (SUN7I)
Model: Olimex A20-OLinuXino-LIME2
I2C:   ready
DRAM:  1 GiB
MMC:   SUNXI SD/MMC: 0, SUNXI SD/MMC: 1
*** Warning - bad CRC, using default environment

In:    serial
Out:   serial
Err:   serial
SCSI:  AHCI PHY power up failed.
Net:   eth0: ethernet@01c50000
starting USB...
USB0:   USB EHCI 1.00
USB1:   USB OHCI 1.0
USB2:   USB EHCI 1.00
USB3:   USB OHCI 1.0
scanning bus 0 for devices... 1 USB Device(s) found
scanning bus 2 for devices... 1 USB Device(s) found
Hit any key to stop autoboot:  0
switch to partitions #0, OK
mmc0 is current device
Scanning mmc 0:1...
Found U-Boot script /boot.scr
reading /boot.scr
358 bytes read in 15 ms (22.5 KiB/s)
## Executing script at 43100000
reading script.bin
53924 bytes read in 53 ms (993.2 KiB/s)
reading uImage
4492128 bytes read in 339 ms (12.6 MiB/s)
## Booting kernel from Legacy Image at 42000000 ...
   Image Name:   Linux-3.4.103-00033-g9a1cd034181
   Image Type:   ARM Linux Kernel Image (uncompressed)
   Data Size:    4492064 Bytes = 4.3 MiB
   Load Address: 40008000
   Entry Point:  40008000
   Verifying Checksum ... OK
   Loading Kernel Image ... OK
Using machid 0x10bb from environment

Starting kernel ...

<6>Booting Linux on physical CPU 0
<6>Initializing cgroup subsys cpuset
<6>Initializing cgroup subsys cpu
<5>Linux version 3.4.103-00033-g9a1cd034181a-dirty (root@debian) (gcc version 4.9.2 20140904 (prerelease) (crosstool-NG linaro-1.13.1-4.9-2014.09 - Linaro GCC 4.9-2014.09) ) #44 SMP PREEMPT Fri Mar 10 08:50:33 EET 2017
CPU: ARMv7 Processor [410fc074] revision 4 (ARMv7), cr=10c5387d
CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
Machine: sun7i
<6>Memory Reserved:
<6>     SYS  : 0x43000000 - 0x4300ffff  (  64 kB)
<6>     VE   : 0x44000000 - 0x48ffffff  (  80 MB)
<6>     G2D  : 0x49000000 - 0x49ffffff  (  16 MB)
<6>     LCD  : 0x4a000000 - 0x4bffffff  (  32 MB)
Memory policy: ECC disabled, Data cache writealloc
<6>sunxi: Allwinner A20 (AW1651/sun7i) detected.
<7>On node 0 totalpages: 262144
<7>free_area_init_node: node 0, pgdat c0868a00, node_mem_map d0000000
<7>  DMA zone: 512 pages used for memmap
<7>  DMA zone: 0 pages reserved
<7>  DMA zone: 65024 pages, LIFO batch:15
<7>  Normal zone: 1008 pages used for memmap
<7>  Normal zone: 128016 pages, LIFO batch:31
<7>  HighMem zone: 528 pages used for memmap
<7>  HighMem zone: 67056 pages, LIFO batch:15
<6>PERCPU: Embedded 7 pages/cpu @d0808000 s7680 r8192 d12800 u32768
<7>pcpu-alloc: s7680 r8192 d12800 u32768 alloc=8*4096<c>
<7>pcpu-alloc: <c>[0] <c>0 <c>[0] <c>1 <c>
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 260096
<5>Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait panic=10
<6>PID hash table entries: 4096 (order: 2, 16384 bytes)
<6>Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
<6>Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
<6>allocated 2097152 bytes of page_cgroup
<6>please try 'cgroup_disable=memory' option if you don't want memory cgroups
<6>Memory: 1024MB = 1024MB total
<5>Memory: 896844k/896844k available, 151732k reserved, 270336K highmem
<5>Virtual kernel memory layout:
    vector  : 0xffff0000 - 0xffff1000   (   4 kB)
    fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
    vmalloc : 0xf0000000 - 0xff000000   ( 240 MB)
    lowmem  : 0xc0000000 - 0xef800000   ( 760 MB)
    pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
    modules : 0xbf000000 - 0xbfe00000   (  14 MB)
      .text : 0xc0008000 - 0xc07d2aa8   (7979 kB)
      .init : 0xc07d3000 - 0xc0815e00   ( 268 kB)
      .data : 0xc0816000 - 0xc086fbf8   ( 359 kB)
       .bss : 0xc086fc1c - 0xc093d790   ( 823 kB)
<6>SLUB: Genslabs=11, HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
<6>Preemptible hierarchical RCU implementation.
<6>     RCU dyntick-idle grace-period acceleration is enabled.
<6>     Additional per-CPU info printed with stalls.
<6>NR_IRQS:192
<6>Architected local timer running at 24.00MHz.
<6>sched_clock: 32 bits at 24MHz, resolution 41ns, wraps every 178956ms
<2>start_kernel(): bug: interrupts were enabled early
<6>Console: colour dummy device 80x30
<6>Calibrating delay loop... <c>1816.98 BogoMIPS (lpj=9084928)
<6>pid_max: default: 32768 minimum: 301
<6>Security Framework initialized
<6>AppArmor: AppArmor initialized
<6>Mount-cache hash table entries: 512
<6>Initializing cgroup subsys cpuacct
<6>Initializing cgroup subsys memory
<6>Initializing cgroup subsys devices
<6>Initializing cgroup subsys freezer
<6>Initializing cgroup subsys blkio
<6>Initializing cgroup subsys perf_event
<6>CPU: Testing write buffer coherency: ok
<6>CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
<6>hw perfevents: enabled with ARMv7 Cortex-A7 PMU driver, 5 counters available
<6>Setting up static identity map for 0x40574b78 - 0x40574bd0
CPU1: Booted secondary processor
<6>CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
<6>Brought up 2 CPUs
<6>SMP: Total of 2 processors activated (3640.52 BogoMIPS).
<6>devtmpfs: initialized
<6>dummy:
<6>NET: Registered protocol family 16
<6>DMA: preallocated 256 KiB pool for atomic coherent allocations
<6>hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
<6>hw-breakpoint: maximum watchpoint size is 8 bytes.
<6>[ccu-inf] aw clock manager init
<6>[ccu-inf] aw_ccu_init
<6>[ccu-inf] script config pll3 to 297MHz
<6>[ccu-inf] script config pll4 to 300MHz
<6>[ccu-inf] script config pll6 to 600MHz
<6>[ccu-inf] script config pll7 to 297MHz
<6>[ccu-inf] script config pll8 to 336MHz
<6>Init eGon pin module V2.0
<6>bio: create slab <bio-0> at 0
<5>SCSI subsystem initialized
<7>libata version 3.00 loaded.
<6>usbcore: registered new interface driver usbfs
<6>usbcore: registered new interface driver hub
<6>usbcore: registered new device driver usb
<6>Linux media interface: v0.10
<6>Linux video capture interface: v2.00
<6>Advanced Linux Sound Architecture Driver Version 1.0.25.
<6>cfg80211: Calling CRDA to update world regulatory domain
<6>Switching to clocksource arch_sys_counter
<5>FS-Cache: Loaded
<6>CacheFiles: Loaded
<6>AppArmor: AppArmor Filesystem Enabled
[usb_manager]: CONFIG_USB_SW_SUNXI_USB0_OTG
[sw_hcd0]: usb host driver initialize........
[sw_hcd0]: open_usb_clock
[sw_hcd0]: host_init_state = 1
[sw_hcd0]: platform is usb host
[sw_hcd0]: sw_hcd_host0: ConfigData=0xde (UTMI-8, dyn FIFOs, bulk combine, bulk split, HB-ISO Rx (X), HB-ISO Tx (X), SoftConn)
[sw_hcd0]: sw_hcd_init_controller: sw_hcd_host0: USB Host mode controller at f1c13000 using PIO, IRQ 70
<6>sw_hcd_host0 sw_hcd_host0: sw_hcd host driver
<6>sw_hcd_host0 sw_hcd_host0: new USB bus registered, assigned bus number 1
<6>hub 1-0:1.0: USB hub found
<6>hub 1-0:1.0: 1 port detected
wrn: hcd is not enable, need not start hcd
[sw_hcd0]: sw_usb_host0_disable start
-------sw_hcd0_soft_disconnect---------
is_on = 0, hcd0_set_vbus_cnt = 0
[sw_hcd_host0]: Set USB Power Off
wrn: hcd is not enable, need not stop hcd
[sw_hcd0]: close_usb_clock
[sw_hcd0]: sw_usb_host0_disable end
[sw_udc]: udc_init: version 20080411
<6>NET: Registered protocol family 2
<6>IP route cache hash table entries: 32768 (order: 5, 131072 bytes)
<6>TCP established hash table entries: 131072 (order: 8, 1048576 bytes)
<6>TCP bind hash table entries: 65536 (order: 7, 786432 bytes)
<6>TCP: Hash tables configured (established 131072 bind 65536)
<6>TCP: reno registered
<6>UDP hash table entries: 512 (order: 2, 16384 bytes)
<6>UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
<6>NET: Registered protocol family 1
<6>RPC: Registered named UNIX socket transport module.
<6>RPC: Registered udp transport module.
<6>RPC: Registered tcp transport module.
<6>RPC: Registered tcp NFSv4.1 backchannel transport module.
<6>audit: initializing netlink socket (disabled)
<5>type=2000 audit(0.600:1): initialized
highmem bounce pool size: 64 pages
<5>VFS: Disk quotas dquot_6.5.2
Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
<5>NFS: Registering the id_resolver key type
<6>NTFS driver 2.1.30 [Flags: R/W].
<6>fuse init (API version 7.18)
<6>msgmni has been set to 1223
<6>alg: No test for stdrng (krng)
<6>Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
<6>io scheduler noop registered
<6>io scheduler deadline registered
<6>io scheduler cfq registered (default)
<6>hdmi_cec: bus registered
<6>Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
<6>[uart]: used uart info.: 0x11
<6>[uart]: serial probe 0 irq 33 mapbase 0x01c28000
<6>sunxi-uart.0: ttyS0 at MMIO 0x1c28000 (irq = 33) is a U6_16550A
[    0.000000] Booting Linux on physical CPU 0
[    0.000000] Initializing cgroup subsys cpuset
[    0.000000] Initializing cgroup subsys cpu
[    0.000000] Linux version 3.4.103-00033-g9a1cd034181a-dirty (root@debian) (gcc version 4.9.2 20140904 (prerelease) (crosstool-NG linaro-1.13.1-4.9-2014.09 - Linaro GCC 4.9-2014.09) ) #44 SMP PREEMPT Fri Mar 10 08:50:33 EET 2017
[    0.000000] Memory Reserved:
[    0.000000]  SYS  : 0x43000000 - 0x4300ffff  (  64 kB)
[    0.000000]  VE   : 0x44000000 - 0x48ffffff  (  80 MB)
[    0.000000]  G2D  : 0x49000000 - 0x49ffffff  (  16 MB)
[    0.000000]  LCD  : 0x4a000000 - 0x4bffffff  (  32 MB)
[    0.000000] sunxi: Allwinner A20 (AW1651/sun7i) detected.
[    0.000000] PERCPU: Embedded 7 pages/cpu @d0808000 s7680 r8192 d12800 u32768
[    0.000000] Kernel command line: console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait panic=10
[    0.000000] PID hash table entries: 4096 (order: 2, 16384 bytes)
[    0.000000] Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
[    0.000000] Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
[    0.000000] allocated 2097152 bytes of page_cgroup
[    0.000000] please try 'cgroup_disable=memory' option if you don't want memory cgroups
[    0.000000] Memory: 1024MB = 1024MB total
[    0.000000] Memory: 896844k/896844k available, 151732k reserved, 270336K highmem
[    0.000000] Virtual kernel memory layout:
[    0.000000]     vector  : 0xffff0000 - 0xffff1000   (   4 kB)
[    0.000000]     fixmap  : 0xfff00000 - 0xfffe0000   ( 896 kB)
[    0.000000]     vmalloc : 0xf0000000 - 0xff000000   ( 240 MB)
[    0.000000]     lowmem  : 0xc0000000 - 0xef800000   ( 760 MB)
[    0.000000]     pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
[    0.000000]     modules : 0xbf000000 - 0xbfe00000   (  14 MB)
[    0.000000]       .text : 0xc0008000 - 0xc07d2aa8   (7979 kB)
[    0.000000]       .init : 0xc07d3000 - 0xc0815e00   ( 268 kB)
[    0.000000]       .data : 0xc0816000 - 0xc086fbf8   ( 359 kB)
[    0.000000]        .bss : 0xc086fc1c - 0xc093d790   ( 823 kB)
[    0.000000] SLUB: Genslabs=11, HWalign=64, Order=0-3, MinObjects=0, CPUs=2, Nodes=1
[    0.000000] Preemptible hierarchical RCU implementation.
[    0.000000]  RCU dyntick-idle grace-period acceleration is enabled.
[    0.000000]  Additional per-CPU info printed with stalls.
[    0.000000] NR_IRQS:192
[    0.000000] Architected local timer running at 24.00MHz.
[    0.000000] sched_clock: 32 bits at 24MHz, resolution 41ns, wraps every 178956ms
[    0.000000] start_kernel(): bug: interrupts were enabled early
[    0.000000] Console: colour dummy device 80x30
[    0.010886] Calibrating delay loop... 1816.98 BogoMIPS (lpj=9084928)
[    0.076005] pid_max: default: 32768 minimum: 301
[    0.079182] Security Framework initialized
[    0.082350] AppArmor: AppArmor initialized
[    0.085908] Mount-cache hash table entries: 512
[    0.090145] Initializing cgroup subsys cpuacct
[    0.093506] Initializing cgroup subsys memory
[    0.096930] Initializing cgroup subsys devices
[    0.100329] Initializing cgroup subsys freezer
[    0.103568] Initializing cgroup subsys blkio
[    0.107244] Initializing cgroup subsys perf_event
[    0.110807] CPU: Testing write buffer coherency: ok
[    0.116027] CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
[    0.123107] hw perfevents: enabled with ARMv7 Cortex-A7 PMU driver, 5 counters available
[    0.128646] Setting up static identity map for 0x40574b78 - 0x40574bd0
[    0.303570] CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
[    0.305586] Brought up 2 CPUs
[    0.310896] SMP: Total of 2 processors activated (3640.52 BogoMIPS).
[    0.314087] devtmpfs: initialized
[    0.319605] dummy:
[    0.323299] NET: Registered protocol family 16
[    0.329484] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.337081] hw-breakpoint: found 5 (+1 reserved) breakpoint and 4 watchpoint registers.
[    0.341905] hw-breakpoint: maximum watchpoint size is 8 bytes.
[    0.345060] [ccu-inf] aw clock manager init
[    0.347331] [ccu-inf] aw_ccu_init
[    0.351312] [ccu-inf] script config pll3 to 297MHz
[    0.355063] [ccu-inf] script config pll4 to 300MHz
[    0.358812] [ccu-inf] script config pll6 to 600MHz
[    0.362578] [ccu-inf] script config pll7 to 297MHz
[    0.366325] [ccu-inf] script config pll8 to 336MHz
[    0.369087] Init eGon pin module V2.0
[    0.377140] bio: create slab <bio-0> at 0
[    0.380593] SCSI subsystem initialized
[    0.388139] usbcore: registered new interface driver usbfs
[    0.392488] usbcore: registered new interface driver hub
[    0.396661] usbcore: registered new device driver usb
[    0.399742] Linux media interface: v0.10
[    0.403348] Linux video capture interface: v2.00
[    0.408943] Advanced Linux Sound Architecture Driver Version 1.0.25.
[    0.415117] cfg80211: Calling CRDA to update world regulatory domain
[    0.419626] Switching to clocksource arch_sys_counter
[    0.421730] FS-Cache: Loaded
[    0.423902] CacheFiles: Loaded
[    0.427744] AppArmor: AppArmor Filesystem Enabled
[    0.498188] sw_hcd_host0 sw_hcd_host0: sw_hcd host driver
[    0.504889] sw_hcd_host0 sw_hcd_host0: new USB bus registered, assigned bus number 1
[    0.508345] hub 1-0:1.0: USB hub found
[    0.511240] hub 1-0:1.0: 1 port detected
[    0.545495] NET: Registered protocol family 2
[    0.562524] IP route cache hash table entries: 32768 (order: 5, 131072 bytes)
[    0.569467] TCP established hash table entries: 131072 (order: 8, 1048576 bytes)
[    0.577154] TCP bind hash table entries: 65536 (order: 7, 786432 bytes)
[    0.583805] TCP: Hash tables configured (established 131072 bind 65536)
[    0.586010] TCP: reno registered
[    0.590890] UDP hash table entries: 512 (order: 2, 16384 bytes)
[    0.596240] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
[    0.599848] NET: Registered protocol family 1
[    0.605195] RPC: Registered named UNIX socket transport module.
[    0.608858] RPC: Registered udp transport module.
[    0.612515] RPC: Registered tcp transport module.
[    0.617999] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    0.623471] audit: initializing netlink socket (disabled)
[    0.627238] type=2000 audit(0.600:1): initialized
[    0.643530] VFS: Disk quotas dquot_6.5.2
[    0.655881] NFS: Registering the id_resolver key type
[    0.660528] NTFS driver 2.1.30 [Flags: R/W].
[    0.663891] fuse init (API version 7.18)
[    0.667372] msgmni has been set to 1223
[    0.675186] alg: No test for stdrng (krng)
[    0.681901] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 252)
[    0.684818] io scheduler noop registered
[    0.688044] io scheduler deadline registered
[    0.691739] io scheduler cfq registered (default)
[    0.694566] hdmi_cec: bus registered
[    0.700135] Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
[    0.704726] [uart]: used uart info.: 0x11
[    0.709419] [uart]: serial probe 0 irq 33 mapbase 0x01c28000
[    0.735833] sunxi-uart.0: ttyS0 at MMIO 0x1c28000 (irq = 33) is a U6_16550A
<6>console [ttyS0] enabled
[    1.362612] console [ttyS0] enabled
<6>[uart]: serial probe 4 irq 49 mapbase 0x01c29000
[    1.370973] [uart]: serial probe 4 irq 49 mapbase 0x01c29000
<6>sunxi-uart.4: ttyS1 at MMIO 0x1c29000 (irq = 49) is a U6_16550A
[    1.402867] sunxi-uart.4: ttyS1 at MMIO 0x1c29000 (irq = 49) is a U6_16550A
<7>G2D: drv_g2d_init
<6>G2D: g2dmem: g2d_start=49000000, g2d_size=1000000
[    1.417075] G2D: g2dmem: g2d_start=49000000, g2d_size=1000000
<6>G2D: head:c9000000,tail:ca000000
[    1.426060] G2D: head:c9000000,tail:ca000000
<6>G2D: Module initialized.major:250
[    1.433691] G2D: Module initialized.major:250
<6>brd: module loaded
[    1.441066] brd: module loaded
<4>------------[ cut here ]------------
[    1.449197] ------------[ cut here ]------------
<4>WARNING: at mm/percpu-vm.c:318 pcpu_alloc+0x964/0xa48()
[    1.459082] WARNING: at mm/percpu-vm.c:318 pcpu_alloc+0x964/0xa48()
<d>Modules linked in:
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0037464>] (warn_slowpath_common+0x54/0x64)
[<c0037464>] (warn_slowpath_common+0x54/0x64) from [<c0037510>] (warn_slowpath_null+0x1c/0x24)
[<c0037510>] (warn_slowpath_null+0x1c/0x24) from [<c00c58b8>] (pcpu_alloc+0x964/0xa48)
[<c00c58b8>] (pcpu_alloc+0x964/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>---[ end trace 7f6960f192a48872 ]---
[    1.539323] ---[ end trace 7f6960f192a48872 ]---
<4>------------[ cut here ]------------
[    1.547528] ------------[ cut here ]------------
<4>WARNING: at mm/vmalloc.c:106 vmap_page_range_noflush+0x154/0x1b0()
[    1.558326] WARNING: at mm/vmalloc.c:106 vmap_page_range_noflush+0x154/0x1b0()
<d>Modules linked in:
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0037464>] (warn_slowpath_common+0x54/0x64)
[<c0037464>] (warn_slowpath_common+0x54/0x64) from [<c0037510>] (warn_slowpath_null+0x1c/0x24)
[<c0037510>] (warn_slowpath_null+0x1c/0x24) from [<c00d5400>] (vmap_page_range_noflush+0x154/0x1b0)
[<c00d5400>] (vmap_page_range_noflush+0x154/0x1b0) from [<c00c54a4>] (pcpu_alloc+0x550/0xa48)
[<c00c54a4>] (pcpu_alloc+0x550/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>---[ end trace 7f6960f192a48873 ]---
[    1.648835] ---[ end trace 7f6960f192a48873 ]---
<4>PERCPU: allocation failed, size=40 align=4, failed to populate
[    1.659296] PERCPU: allocation failed, size=40 align=4, failed to populate
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c00c595c>] (pcpu_alloc+0xa08/0xa48)
[<c00c595c>] (pcpu_alloc+0xa08/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>------------[ cut here ]------------
[    1.721412] ------------[ cut here ]------------
<4>WARNING: at mm/percpu-vm.c:318 pcpu_alloc+0x964/0xa48()
[    1.731268] WARNING: at mm/percpu-vm.c:318 pcpu_alloc+0x964/0xa48()
<d>Modules linked in:
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0037464>] (warn_slowpath_common+0x54/0x64)
[<c0037464>] (warn_slowpath_common+0x54/0x64) from [<c0037510>] (warn_slowpath_null+0x1c/0x24)
[<c0037510>] (warn_slowpath_null+0x1c/0x24) from [<c00c58b8>] (pcpu_alloc+0x964/0xa48)
[<c00c58b8>] (pcpu_alloc+0x964/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>---[ end trace 7f6960f192a48874 ]---
[    1.811432] ---[ end trace 7f6960f192a48874 ]---
<4>------------[ cut here ]------------
[    1.819625] ------------[ cut here ]------------
<4>WARNING: at mm/vmalloc.c:106 vmap_page_range_noflush+0x154/0x1b0()
[    1.830418] WARNING: at mm/vmalloc.c:106 vmap_page_range_noflush+0x154/0x1b0()
<d>Modules linked in:
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0037464>] (warn_slowpath_common+0x54/0x64)
[<c0037464>] (warn_slowpath_common+0x54/0x64) from [<c0037510>] (warn_slowpath_null+0x1c/0x24)
[<c0037510>] (warn_slowpath_null+0x1c/0x24) from [<c00d5400>] (vmap_page_range_noflush+0x154/0x1b0)
[<c00d5400>] (vmap_page_range_noflush+0x154/0x1b0) from [<c00c54a4>] (pcpu_alloc+0x550/0xa48)
[<c00c54a4>] (pcpu_alloc+0x550/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>---[ end trace 7f6960f192a48875 ]---
[    1.920904] ---[ end trace 7f6960f192a48875 ]---
<4>PERCPU: allocation failed, size=40 align=4, failed to populate
[    1.931355] PERCPU: allocation failed, size=40 align=4, failed to populate
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c00c595c>] (pcpu_alloc+0xa08/0xa48)
[<c00c595c>] (pcpu_alloc+0xa08/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>------------[ cut here ]------------
[    1.993471] ------------[ cut here ]------------
<4>WARNING: at mm/percpu-vm.c:318 pcpu_alloc+0x964/0xa48()
[    2.003300] WARNING: at mm/percpu-vm.c:318 pcpu_alloc+0x964/0xa48()
<d>Modules linked in:
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0037464>] (warn_slowpath_common+0x54/0x64)
[<c0037464>] (warn_slowpath_common+0x54/0x64) from [<c0037510>] (warn_slowpath_null+0x1c/0x24)
[<c0037510>] (warn_slowpath_null+0x1c/0x24) from [<c00c58b8>] (pcpu_alloc+0x964/0xa48)
[<c00c58b8>] (pcpu_alloc+0x964/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>---[ end trace 7f6960f192a48876 ]---
[    2.083523] ---[ end trace 7f6960f192a48876 ]---
<4>------------[ cut here ]------------
[    2.091704] ------------[ cut here ]------------
<4>WARNING: at mm/vmalloc.c:106 vmap_page_range_noflush+0x154/0x1b0()
[    2.102495] WARNING: at mm/vmalloc.c:106 vmap_page_range_noflush+0x154/0x1b0()
<d>Modules linked in:
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0037464>] (warn_slowpath_common+0x54/0x64)
[<c0037464>] (warn_slowpath_common+0x54/0x64) from [<c0037510>] (warn_slowpath_null+0x1c/0x24)
[<c0037510>] (warn_slowpath_null+0x1c/0x24) from [<c00d5400>] (vmap_page_range_noflush+0x154/0x1b0)
[<c00d5400>] (vmap_page_range_noflush+0x154/0x1b0) from [<c00c54a4>] (pcpu_alloc+0x550/0xa48)
[<c00c54a4>] (pcpu_alloc+0x550/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>---[ end trace 7f6960f192a48877 ]---
[    2.192980] ---[ end trace 7f6960f192a48877 ]---
<4>PERCPU: allocation failed, size=40 align=4, failed to populate
[    2.203432] PERCPU: allocation failed, size=40 align=4, failed to populate
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c00c595c>] (pcpu_alloc+0xa08/0xa48)
[<c00c595c>] (pcpu_alloc+0xa08/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>------------[ cut here ]------------
[    2.265542] ------------[ cut here ]------------
<4>WARNING: at mm/percpu-vm.c:318 pcpu_alloc+0x964/0xa48()
[    2.275382] WARNING: at mm/percpu-vm.c:318 pcpu_alloc+0x964/0xa48()
<d>Modules linked in:
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0037464>] (warn_slowpath_common+0x54/0x64)
[<c0037464>] (warn_slowpath_common+0x54/0x64) from [<c0037510>] (warn_slowpath_null+0x1c/0x24)
[<c0037510>] (warn_slowpath_null+0x1c/0x24) from [<c00c58b8>] (pcpu_alloc+0x964/0xa48)
[<c00c58b8>] (pcpu_alloc+0x964/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>---[ end trace 7f6960f192a48878 ]---
[    2.355515] ---[ end trace 7f6960f192a48878 ]---
<4>------------[ cut here ]------------
[    2.363708] ------------[ cut here ]------------
<4>WARNING: at mm/vmalloc.c:106 vmap_page_range_noflush+0x154/0x1b0()
[    2.374488] WARNING: at mm/vmalloc.c:106 vmap_page_range_noflush+0x154/0x1b0()
<d>Modules linked in:
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0037464>] (warn_slowpath_common+0x54/0x64)
[<c0037464>] (warn_slowpath_common+0x54/0x64) from [<c0037510>] (warn_slowpath_null+0x1c/0x24)
[<c0037510>] (warn_slowpath_null+0x1c/0x24) from [<c00d5400>] (vmap_page_range_noflush+0x154/0x1b0)
[<c00d5400>] (vmap_page_range_noflush+0x154/0x1b0) from [<c00c54a4>] (pcpu_alloc+0x550/0xa48)
[<c00c54a4>] (pcpu_alloc+0x550/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>---[ end trace 7f6960f192a48879 ]---
[    2.464974] ---[ end trace 7f6960f192a48879 ]---
<4>PERCPU: allocation failed, size=40 align=4, failed to populate
[    2.475411] PERCPU: allocation failed, size=40 align=4, failed to populate
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c00c595c>] (pcpu_alloc+0xa08/0xa48)
[<c00c595c>] (pcpu_alloc+0xa08/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>------------[ cut here ]------------
[    2.537515] ------------[ cut here ]------------
<4>WARNING: at mm/percpu-vm.c:318 pcpu_alloc+0x964/0xa48()
[    2.547355] WARNING: at mm/percpu-vm.c:318 pcpu_alloc+0x964/0xa48()
<d>Modules linked in:
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0037464>] (warn_slowpath_common+0x54/0x64)
[<c0037464>] (warn_slowpath_common+0x54/0x64) from [<c0037510>] (warn_slowpath_null+0x1c/0x24)
[<c0037510>] (warn_slowpath_null+0x1c/0x24) from [<c00c58b8>] (pcpu_alloc+0x964/0xa48)
[<c00c58b8>] (pcpu_alloc+0x964/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>---[ end trace 7f6960f192a4887a ]---
[    2.627490] ---[ end trace 7f6960f192a4887a ]---
<4>------------[ cut here ]------------
[    2.635679] ------------[ cut here ]------------
<4>WARNING: at mm/vmalloc.c:106 vmap_page_range_noflush+0x154/0x1b0()
[    2.646471] WARNING: at mm/vmalloc.c:106 vmap_page_range_noflush+0x154/0x1b0()
<d>Modules linked in:
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0037464>] (warn_slowpath_common+0x54/0x64)
[<c0037464>] (warn_slowpath_common+0x54/0x64) from [<c0037510>] (warn_slowpath_null+0x1c/0x24)
[<c0037510>] (warn_slowpath_null+0x1c/0x24) from [<c00d5400>] (vmap_page_range_noflush+0x154/0x1b0)
[<c00d5400>] (vmap_page_range_noflush+0x154/0x1b0) from [<c00c54a4>] (pcpu_alloc+0x550/0xa48)
[<c00c54a4>] (pcpu_alloc+0x550/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<4>---[ end trace 7f6960f192a4887b ]---
[    2.736957] ---[ end trace 7f6960f192a4887b ]---
<4>PERCPU: allocation failed, size=40 align=4, failed to populate
[    2.747407] PERCPU: allocation failed, size=40 align=4, failed to populate
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c00c595c>] (pcpu_alloc+0xa08/0xa48)
[<c00c595c>] (pcpu_alloc+0xa08/0xa48) from [<c02d18ac>] (alloc_disk_node+0x3c/0xd4)
[<c02d18ac>] (alloc_disk_node+0x3c/0xd4) from [<c0357398>] (loop_add+0x10c/0x1f0)
[<c0357398>] (loop_add+0x10c/0x1f0) from [<c07f11cc>] (loop_init+0xf0/0x12c)
[<c07f11cc>] (loop_init+0xf0/0x12c) from [<c00086a0>] (do_one_initcall+0x114/0x16c)
[<c00086a0>] (do_one_initcall+0x114/0x16c) from [<c07d39f4>] (kernel_init+0x190/0x228)
[<c07d39f4>] (kernel_init+0x190/0x228) from [<c000f82c>] (kernel_thread_exit+0x0/0x8)
<6>loop: module loaded
[    2.807968] loop: module loaded
nand driver is disabled
SATA AHCI Phy Power Failed!!
SATA AHCI Phy Calibration Failed!!
<6>sw_ahci sw_ahci.0: controller can't do PMP, turning off CAP_PMP
[    3.018828] sw_ahci sw_ahci.0: controller can't do PMP, turning off CAP_PMP
<4>sw_ahci sw_ahci.0: forcing PORTS_IMPL to 0x1
[    3.030057] sw_ahci sw_ahci.0: forcing PORTS_IMPL to 0x1
<6>sw_ahci sw_ahci.0: AHCI 0001.0100 32 slots 1 ports 3 Gbps 0x1 impl platform mode
[    3.042805] sw_ahci sw_ahci.0: AHCI 0001.0100 32 slots 1 ports 3 Gbps 0x1 impl platform mode
<6>sw_ahci sw_ahci.0: flags: ncq sntf pm led clo only pio slum part ccc
[    3.057682] sw_ahci sw_ahci.0: flags: ncq sntf pm led clo only pio slum part ccc
<6>scsi0 : sw_ahci_platform
[    3.068572] scsi0 : sw_ahci_platform
<6>ata1: SATA max UDMA/133 mmio [mem 0x01c18000-0x01c18fff] port 0x100 irq 88
[    3.079385] ata1: SATA max UDMA/133 mmio [mem 0x01c18000-0x01c18fff] port 0x100 irq 88
<4>emac_init fetch emac using configuration failed
[    3.092113] emac_init fetch emac using configuration failed
<6>emac driver is disabled
[    3.100147] emac driver is disabled
<6>PPP generic driver version 2.4.2
[    3.106936] PPP generic driver version 2.4.2
<6>PPP BSD Compression module registered
[    3.115111] PPP BSD Compression module registered
<6>PPP Deflate Compression module registered
[    3.123833] PPP Deflate Compression module registered
<6>PPP MPPE Compression module registered
[    3.133951] PPP MPPE Compression module registered
<6>NET: Registered protocol family 24
[    3.142139] NET: Registered protocol family 24
<6>ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    3.152568] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
<6>ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    3.164331] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[sw-ehci1]: open clock
[sw-ehci1]: Set USB Power ON
<6>sw-ehci sw-ehci.1: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
[    3.202104] sw-ehci sw-ehci.1: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
<6>sw-ehci sw-ehci.1: new USB bus registered, assigned bus number 2
[    3.215899] sw-ehci sw-ehci.1: new USB bus registered, assigned bus number 2
<6>sw-ehci sw-ehci.1: irq 71, io mem 0x01c14000
[    3.227345] sw-ehci sw-ehci.1: irq 71, io mem 0x01c14000
<6>sw-ehci sw-ehci.1: USB 2.0 started, EHCI 1.00
[    3.254056] sw-ehci sw-ehci.1: USB 2.0 started, EHCI 1.00
<6>hub 2-0:1.0: USB hub found
[    3.262907] hub 2-0:1.0: USB hub found
<6>hub 2-0:1.0: 1 port detected
[    3.269550] hub 2-0:1.0: 1 port detected
[sw-ohci1]: open clock
<6>sw-ohci sw-ohci.1: SW USB2.0 'Open' Host Controller (OHCI) Driver
[    3.302293] sw-ohci sw-ohci.1: SW USB2.0 'Open' Host Controller (OHCI) Driver
<6>sw-ohci sw-ohci.1: new USB bus registered, assigned bus number 3
[    3.315655] sw-ohci sw-ohci.1: new USB bus registered, assigned bus number 3
<6>sw-ohci sw-ohci.1: irq 96, io mem 0x01c14400
[    3.327021] sw-ohci sw-ohci.1: irq 96, io mem 0x01c14400
<6>hub 3-0:1.0: USB hub found
[    3.396971] hub 3-0:1.0: USB hub found
<6>hub 3-0:1.0: 1 port detected
[    3.403639] hub 3-0:1.0: 1 port detected
[sw-ehci2]: open clock
<6>ata1: SATA link down (SStatus 0 SControl 300)
[sw-ehci2]: Set USB Power ON
[ <   3.434063] ata1: SATA link down (SStatus 0 SControl 300)
6>sw-ehci sw-ehci.2: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
[   < 3.448485] sw-ehci sw-ehci.2: SW USB2.0 'Enhanced' Host Controller (EHCI) Driver
6>sw-ehci sw-ehci.2: new USB bus registered, assigned bus number 4
[  <  3.461936] sw-ehci sw-ehci.2: new USB bus registered, assigned bus number 4
6>sw-ehci sw-ehci.2: irq 72, io mem 0x01c1c000
[    3.473222] sw-ehci sw-ehci.2: irq 72, io mem 0x01c1c000
<6>sw-ehci sw-ehci.2: USB 2.0 started, EHCI 1.00
[    3.494054] sw-ehci sw-ehci.2: USB 2.0 started, EHCI 1.00
<6>hub 4-0:1.0: USB hub found
[    3.502811] hub 4-0:1.0: USB hub found
<6>hub 4-0:1.0: 1 port detected
[    3.509457] hub 4-0:1.0: 1 port detected
[sw-ohci2]: open clock
<6>sw-ohci sw-ohci.2: SW USB2.0 'Open' Host Controller (OHCI) Driver
[    3.542134] sw-ohci sw-ohci.2: SW USB2.0 'Open' Host Controller (OHCI) Driver
<6>sw-ohci sw-ohci.2: new USB bus registered, assigned bus number 5
[    3.555491] sw-ohci sw-ohci.2: new USB bus registered, assigned bus number 5
<6>sw-ohci sw-ohci.2: irq 97, io mem 0x01c1c400
[    3.566849] sw-ohci sw-ohci.2: irq 97, io mem 0x01c1c400
<6>hub 5-0:1.0: USB hub found
[    3.636968] hub 5-0:1.0: USB hub found
<6>hub 5-0:1.0: 1 port detected
[    3.643646] hub 5-0:1.0: 1 port detected
<6>mousedev: PS/2 mouse device common for all mice
[    3.652621] mousedev: PS/2 mouse device common for all mice
===========================hv_keypad_init=====================
========HV Inital ===================
<3>tkey_fetch_sysconfig_para: tkey_unused.
[    3.671119] tkey_fetch_sysconfig_para: tkey_unused.
hv_keypad_init: after fetch_sysconfig_para:  normal_i2c: 0x0. normal_i2c[1]: 0x0
<3>sunxi-rtc sunxi-rtc: Error: Set LOSC to external failed.
[    3.688962] sunxi-rtc sunxi-rtc: Error: Set LOSC to external failed.
<3>sunxi-rtc sunxi-rtc: Warning: RTC time will be wrong!
[    3.700369] sunxi-rtc sunxi-rtc: Warning: RTC time will be wrong!
▒▒▒▒N▒▒▒B▒▒se.statistics.nr_wakeups_idle      : -1224318288154377536
avg_atom                           :          3754.345619
avg_per_cpu                        :             0.000001
nr_switches                        :           4001840520
nr_voluntary_switches              :                    0
nr_involuntary_switches            :                    0
se.load.weight                     :                    0
policy                             :                  292
prio                               :                    0
clock-delta                        :                  125
<1>Unable to handle kernel NULL pointer dereference at virtual address 00000000
[    3.766299] Unable to handle kernel NULL pointer dereference at virtual address 00000000
<1>pgd = c0004000
[    3.776051] pgd = c0004000
<1>[00000000] *pgd=00000000[    3.781105] [00000000] *pgd=00000000

<0>Internal error: Oops: 80000005 [#1] PREEMPT SMP ARM
[    3.789754] Internal error: Oops: 80000005 [#1] PREEMPT SMP ARM
<d>Modules linked in:[    3.797497] Modules linked in:

CPU: 0    Tainted: G        W     (3.4.103-00033-g9a1cd034181a-dirty #44)
[    3.807256] CPU: 0    Tainted: G        W     (3.4.103-00033-g9a1cd034181a-dirty #44)
PC is at 0x0
[    3.816301] PC is at 0x0
LR is at 0x0
[    3.820053] LR is at 0x0
pc : [<00000000>]    lr : [<00000000>]    psr: 60000013
sp : ef03bec8  ip : 00000007  fp : 00000000
[    3.831435] pc : [<00000000>]    lr : [<00000000>]    psr: 60000013
[    3.831440] sp : ef03bec8  ip : 00000007  fp : 00000000
r10: 00000000  r9 : 00000001  r8 : 00000000
[    3.846818] r10: 00000000  r9 : 00000001  r8 : 00000000
r7 : 00000000  r6 : 00000000  r5 : 00000000  r4 : c03e23bc
[    3.857246] r7 : 00000000  r6 : 00000000  r5 : 00000000  r4 : c03e23bc
r3 : 60000013  r2 : c082ffd4  r1 : 60000093  r0 : 0000004c
[    3.868975] r3 : 60000013  r2 : c082ffd4  r1 : 60000093  r0 : 0000004c
Flags: nZCv  IRQs on  FIQs on  Mode SVC_32  ISA ARM  Segment kernel
[    3.881485] Flags: nZCv  IRQs on  FIQs on  Mode SVC_32  ISA ARM  Segment kernel
Control: 10c5387d  Table: 4000406a  DAC: 00000015
[    3.893215] Control: 10c5387d  Table: 4000406a  DAC: 00000015

SP: 0xef03be48:
[    3.900611]
[    3.900613] SP: 0xef03be48:
be48 [    3.905329] be48  00000007 00000007 205bbe5c 205bbe5c 33202020 33202020 3935372e 3935372e 5d313532 5d313532 c0830020 c0830020 dfc3690f dfc3690f c00701d4 c00701d4

be68 [    3.920535] be68  00000000 00000000 60000013 60000013 ffffffff ffffffff ef03beb4 ef03beb4 00000000 00000000 c000e9f8 c000e9f8 0000004c 0000004c 60000093 60000093

be88 [    3.935741] be88  c082ffd4 c082ffd4 60000013 60000013 c03e23bc c03e23bc 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000001 00000001

bea8 [    3.950944] bea8  00000000 00000000 00000000 00000000 00000007 00000007 ef03bec8 ef03bec8 00000000 00000000 00000000 00000000 60000013 60000013 ffffffff ffffffff

bec8 [    3.966148] bec8  00000000 00000000 00000000 00000000 c07f4064 c07f4064 c0936394 c0936394 c0858d38 c0858d38 c0858d90 c0858d90 c0858d4c c0858d4c c086fc40 c086fc40

bee8 [    3.981353] bee8  00000000 00000000 c0800008 c0800008 c07f4064 c07f4064 c0567b8c c0567b8c c0858d4c c0858d4c c086fc40 c086fc40 c0858d90 c0858d90 c092da94 c092da94

bf08 [    3.996558] bf08  c086c940 c086c940 c0858d4c c0858d4c c086fc40 c086fc40 c0345fb8 c0345fb8 ef03bf2c ef03bf2c c005f478 c005f478 ee864d38 ee864d38 c0858d90 c0858d90

bf28 [    4.011765] bf28  c0858d4c c0858d4c c0858dc4 c0858dc4 ee864d80 ee864d80 c086fc40 c086fc40 000000ac 000000ac c0346348 c0346348 00000000 00000000 c0858d4c c0858d4c


R2: 0xc082ff54:
[    4.028184]
[    4.028187] R2: 0xc082ff54:
ff54 [    4.032900] ff54  00000018 00000018 00000019 00000019 0000001a 0000001a 0000001b 0000001b 0000001c 0000001c 0000001d 0000001d 0000001e 0000001e 0000001f 0000001f

ff74 [    4.048103] ff74  c087ed70 c087ed70 00080000 00080000 00000001 00000001 c082ff80 c082ff80 c082ff80 c082ff80 00000000 00000000 00000000 00000000 000001f4 000001f4

ff94 [    4.063306] ff94  0000000a 0000000a 00000001 00000001 00000000 00000000 ffff8b0c ffff8b0c 0000000f 0000000f 00000007 00000007 00000001 00000001 00000007 00000007

ffb4 [    4.078509] ffb4  00000000 00000000 00000000 00000000 00000001 00000001 c082ffc0 c082ffc0 c082ffc0 c082ffc0 00000000 00000000 00000000 00000000 00000000 00000000

ffd4 [    4.093712] ffd4  c082ffd4 c082ffd4 c082ffd4 c082ffd4 00000007 00000007 ffffffff ffffffff 00000000 00000000 00000001 00000001 ffffffff ffffffff 00000000 00000000

fff4 [    4.108915] fff4  00000000 00000000 00000001 00000001 00000000 00000000 00000000 00000000 c0830004 c0830004 c0830004 c0830004 00000000 00000000 00000000 00000000

0014 [    4.124118] 0014  00000001 00000001 00000000 00000000 00000000 00000000 c0830020 c0830020 c0830020 c0830020 00000000 00000000 c0039450 c0039450 c08689b8 c08689b8

0034 [    4.139319] 0034  00000000 00000000 00000001 00000001 c0701648 c0701648 c070164c c070164c c0701654 c0701654 c070165c c070165c c0701664 c0701664 c070166c c070166c


R4: 0xc03e233c:
[    4.155738]
[    4.155741] R4: 0xc03e233c:
233c [    4.160456] 233c  e303170c e303170c e1a02004 e1a02004 e2840f9a e2840f9a e34c103e e34c103e eb000565 eb000565 e1a0200b e1a0200b e1a0100b e1a0100b e2840fa6 e2840fa6

235c [    4.175660] 235c  ebf1cf1b ebf1cf1b e3033718 e3033718 e58452e0 e58452e0 e34c303e e34c303e e1a0100d e1a0100d e58432b8 e58432b8 e1a00004 e1a00004 eb0003cf eb0003cf

237c [    4.190863] 237c  e1500005 e1500005 0a000033 0a000033 e2845f62 e2845f62 e3a02014 e3a02014 e1a01009 e1a01009 e1a00005 e1a00005 ebfc2641 ebfc2641 e30b1990 e30b1990

239c [    4.206066] 239c  e1a02007 e1a02007 e34c1075 e34c1075 e1a00004 e1a00004 ebfd7fcd ebfd7fcd e1a00004 e1a00004 eb00078c eb00078c e1a00004 e1a00004 ebfd8582 ebfd8582

23bc [    4.221269] 23bc  e2506000 e2506000 e1a00004 e1a00004 0a000010 0a000010 ebfd804e ebfd804e e1a00004 e1a00004 e1a05006 e1a05006 ebf40115 ebf40115 e3060358 e3060358

23dc [    4.236473] 23dc  e1a01007 e1a01007 e34c0093 e34c0093 ebfc07c6 ebfc07c6 e30b19b8 e30b19b8 e1a03006 e1a03006 e1a02009 e1a02009 e1a00008 e1a00008 e34c1075 e34c1075

23fc [    4.251676] 23fc  ebfd82c9 ebfd82c9 e1a00005 e1a00005 e28dd02c e28dd02c e8bd8ff0 e8bd8ff0 eb000794 eb000794 e1a00004 e1a00004 eb000966 eb000966 e1a00004 e1a00004

241c [    4.266880] 241c  eb00088f eb00088f e594302c e594302c e30b1998 e30b1998 e1a02005 e1a02005 e1a00008 e1a00008 e34c1075 e34c1075 e3530000 e3530000 05943008 05943008

<0>Process swapper/0 (pid: 1, stack limit = 0xef03a2f0)
[    4.286594] Process swapper/0 (pid: 1, stack limit = 0xef03a2f0)
<0>Stack: (0xef03bec8 to 0xef03c000)
[    4.295896] Stack: (0xef03bec8 to 0xef03c000)
<0>bec0:                   00000000 00000000 c07f4064 c0936394 c0858d38 c0858d90
[    4.307369] bec0:                   00000000 00000000 c07f4064 c0936394 c0858d38 c0858d90
<0>bee0: c0858d4c c086fc40 00000000 c0800008 c07f4064 c0567b8c c0858d4c c086fc40
[    4.322650] bee0: c0858d4c c086fc40 00000000 c0800008 c07f4064 c0567b8c c0858d4c c086fc40
<0>bf00: c0858d90 c092da94 c086c940 c0858d4c c086fc40 c0345fb8 ef03bf2c c005f478
[    4.337930] bf00: c0858d90 c092da94 c086c940 c0858d4c c086fc40 c0345fb8 ef03bf2c c005f478
<0>bf20: ee864d38 c0858d90 c0858d4c c0858dc4 ee864d80 c086fc40 000000ac c0346348
[    4.353210] bf20: ee864d38 c0858d90 c0858d4c c0858dc4 ee864d80 c086fc40 000000ac c0346348
<0>bf40: 00000000 c0858d4c c03462bc c0344260 ef023660 ee864d38 00000000 c0858d4c
[    4.368489] bf40: 00000000 c0858d4c c03462bc c0344260 ef023660 ee864d38 00000000 c0858d4c
<0>bf60: c0852f18 c034554c c075bef0 ef03a020 c0858d4c ef03a020 c0800000 c086fc40
[    4.383769] bf60: c0852f18 c034554c c075bef0 ef03a020 c0858d4c ef03a020 c0800000 c086fc40
<0>bf80: c086fc40 c0346930 c086fc40 ef03a020 c0800000 c086fc40 c086fc40 c00086a0
[    4.399057] bf80: c086fc40 c0346930 c086fc40 ef03a020 c0800000 c086fc40 c086fc40 c00086a0
<0>bfa0: c06f5f80 c086a540 00000006 00000000 d080517a 60000013 ef03a008 c0812ef8
[    4.414345] bfa0: c06f5f80 c086a540 00000006 00000000 d080517a 60000013 ef03a008 c0812ef8
<0>bfc0: 00000006 c0800000 c086fc40 c086fc40 000000ac c0800008 00000000 c07d39f4
[    4.429625] bfc0: 00000006 c0800000 c086fc40 c086fc40 000000ac c0800008 00000000 c07d39f4
<0>bfe0: 00000006 00000006 c07d327c c000f81c 00000013 c000f82c ffffffff ffffffff
[    4.444913] bfe0: 00000006 00000006 c07d327c c000f81c 00000013 c000f82c ffffffff ffffffff
<0>Code: bad PC value
[    4.455081] Code: bad PC value
<4>---[ end trace 7f6960f192a4887c ]---
[    4.461766] ---[ end trace 7f6960f192a4887c ]---
<0>Kernel panic - not syncing: Attempted to kill init! exitcode=0x0000000b

[    4.473216] Kernel panic - not syncing: Attempted to kill init! exitcode=0x0000000b
[    4.473222]
<2>CPU1: stopping
[    4.484014] CPU1: stopping
[<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0013f5c>] (handle_IPI+0x1b8/0x1cc)
[    4.494211] [<c0015418>] (unwind_backtrace+0x0/0x12c) from [<c0013f5c>] (handle_IPI+0x1b8/0x1cc)
[<c0013f5c>] (handle_IPI+0x1b8/0x1cc) from [<c0008510>] (gic_handle_irq+0x54/0x58)
[    4.510283] [<c0013f5c>] (handle_IPI+0x1b8/0x1cc) from [<c0008510>] (gic_handle_irq+0x54/0x58)
[<c0008510>] (gic_handle_irq+0x54/0x58) from [<c000e900>] (__irq_svc+0x40/0x70)
[    4.525924] [<c0008510>] (gic_handle_irq+0x54/0x58) from [<c000e900>] (__irq_svc+0x40/0x70)
Exception stack(0xef065f88 to 0xef065fd0)
[    4.538002] Exception stack(0xef065f88 to 0xef065fd0)
5f80:                   ffffffed 00000001 0fffc000 00000000 c086fd08 c0577a30
[    4.549907] 5f80:                   ffffffed 00000001 0fffc000 00000000 c086fd08 c0577a30
5fa0: ef064000 ef064000 c082c710 ef064018 ef064000 00000000 ffff8c8d ef065fd0
[    4.564934] 5fa0: ef064000 ef064000 c082c710 ef064018 ef064000 00000000 ffff8c8d ef065fd0
5fc0: c000f8ec c000f8f0 60000013 ffffffff
[    4.576838] 5fc0: c000f8ec c000f8f0 60000013 ffffffff
[<c000e900>] (__irq_svc+0x40/0x70) from [<c000f8f0>] (default_idle+0x2c/0x30)
[    4.588748] [<c000e900>] (__irq_svc+0x40/0x70) from [<c000f8f0>] (default_idle+0x2c/0x30)
[<c000f8f0>] (default_idle+0x2c/0x30) from [<c000fbc4>] (cpu_idle+0xe4/0x118)
[    4.603779] [<c000f8f0>] (default_idle+0x2c/0x30) from [<c000fbc4>] (cpu_idle+0xe4/0x118)
[<c000fbc4>] (cpu_idle+0xe4/0x118) from [<4056a0b4>] (0x4056a0b4)
[    4.617768] [<c000fbc4>] (cpu_idle+0xe4/0x118) from [<4056a0b4>] (0x4056a0b4)
<6>[hotplug]: cpu(0) try to kill cpu(1)
[    4.628460] [hotplug]: cpu(0) try to kill cpu(1)
<3>[hotplug]: try to kill cpu:1 failed!
[    5.636497] [hotplug]: try to kill cpu:1 failed!
<0>Rebooting in 10 seconds..[    5.643547] Rebooting in 10 seconds..









U-Boot 2016.09-dirty (Sep 26 2017 - 09:01:26 +0000) Allwinner Technology

CPU:   Allwinner A20 (SUN7I)
Model: Olimex A20-OLinuXino-LIME2
I2C:   ready
DRAM:  1 GiB
MMC:   SUNXI SD/MMC: 0, SUNXI SD/MMC: 1
In:    serial
Out:   serial
Err:   serial
SCSI:  AHCI PHY power up failed.
Net:   eth0: ethernet@01c50000
starting USB...
USB0:   USB EHCI 1.00
USB1:   USB OHCI 1.0
USB2:   USB EHCI 1.00
USB3:   USB OHCI 1.0
scanning bus 0 for devices... 1 USB Device(s) found
scanning bus 2 for devices... 1 USB Device(s) found
Hit any key to stop autoboot:  0
=> printenv
arch=arm
baudrate=115200
board=sunxi
board_name=sunxi
boot_a_script=load ${devtype} ${devnum}:${distro_bootpart} ${scriptaddr} ${prefix}${script}; source ${scriptaddr}
boot_efi_binary=load ${devtype} ${devnum}:${distro_bootpart} ${kernel_addr_r} efi/boot/bootarm.efi; if fdt addr ${fdt_addr_r}; then bootefi ${kernel_addr_r} ${fdt_addr_r};else bootefi ${kernel_addr_r} ${fdtcontroladdr};fi
boot_extlinux=sysboot ${devtype} ${devnum}:${distro_bootpart} any ${scriptaddr} ${prefix}extlinux/extlinux.conf
boot_net_usb_start=usb start
boot_prefixes=/ /boot/
boot_script_dhcp=boot.scr.uimg
boot_scripts=boot.scr.uimg boot.scr
boot_targets=fel mmc0 scsi0 usb0 pxe dhcp
bootcmd=run distro_bootcmd
bootcmd_dhcp=run boot_net_usb_start; if dhcp ${scriptaddr} ${boot_script_dhcp}; then source ${scriptaddr}; fi;setenv efi_fdtfile ${fdtfile}; if test -z "${fdtfile}" -a -n "${soc}"; then setenv efi_fdtfile ${soc}-${board}${boardver}.dtb; fi; setenv efi_old_vci ${bootp_vci};setenv efi_old_arch ${bootp_arch};setenv bootp_vci PXEClient:Arch:00010:UNDI:003000;setenv bootp_arch 0xa;if dhcp ${kernel_addr_r}; then tftpboot ${fdt_addr_r} dtb/${efi_fdtfile};if fdt addr ${fdt_addr_r}; then bootefi ${kernel_addr_r} ${fdt_addr_r}; else bootefi ${kernel_addr_r} ${fdtcontroladdr};fi;fi;setenv bootp_vci ${efi_old_vci};setenv bootp_arch ${efi_old_arch};setenv efi_fdtfile;setenv efi_old_arch;setenv efi_old_vci;
bootcmd_fel=if test -n ${fel_booted} && test -n ${fel_scriptaddr}; then echo '(FEL boot)'; source ${fel_scriptaddr}; fi
bootcmd_mmc0=setenv devnum 0; run mmc_boot
bootcmd_pxe=run boot_net_usb_start; dhcp; if pxe get; then pxe boot; fi
bootcmd_scsi0=setenv devnum 0; run scsi_boot
bootcmd_usb0=setenv devnum 0; run usb_boot
bootdelay=2
bootm_size=0xa000000
console=ttyS0,115200
cpu=armv7
dfu_alt_info_ram=kernel ram 0x42000000 0x1000000;fdt ram 0x43000000 0x100000;ramdisk ram 0x43300000 0x4000000
distro_bootcmd=setenv scsi_need_init; for target in ${boot_targets}; do run bootcmd_${target}; done
efi_dtb_prefixes=/ /dtb/ /dtb/current/
ethaddr=02:8c:0b:41:63:de
fdt_addr_r=0x43000000
fdtcontroladdr=7af2d780
fdtfile=sun7i-a20-olinuxino-lime2-emmc.dtb
kernel_addr_r=0x42000000
load_efi_dtb=load ${devtype} ${devnum}:${distro_bootpart} ${fdt_addr_r} ${prefix}${efi_fdtfile}
mmc_boot=if mmc dev ${devnum}; then setenv devtype mmc; run scan_dev_for_boot_part; fi
preboot=usb start
pxefile_addr_r=0x43200000
ramdisk_addr_r=0x43300000
scan_dev_for_boot=echo Scanning ${devtype} ${devnum}:${distro_bootpart}...; for prefix in ${boot_prefixes}; do run scan_dev_for_extlinux; run scan_dev_for_scripts; done;run scan_dev_for_efi;
scan_dev_for_boot_part=part list ${devtype} ${devnum} -bootable devplist; env exists devplist || setenv devplist 1; for distro_bootpart in ${devplist}; do if fstype ${devtype} ${devnum}:${distro_bootpart} bootfstype; then run scan_dev_for_boot; fi; done
scan_dev_for_efi=setenv efi_fdtfile ${fdtfile}; if test -z "${fdtfile}" -a -n "${soc}"; then setenv efi_fdtfile ${soc}-${board}${boardver}.dtb; fi; for prefix in ${efi_dtb_prefixes}; do if test -e ${devtype} ${devnum}:${distro_bootpart} ${prefix}${efi_fdtfile}; then run load_efi_dtb; fi;done;if test -e ${devtype} ${devnum}:${distro_bootpart} efi/boot/bootarm.efi; then echo Found EFI removable media binary efi/boot/bootarm.efi; run boot_efi_binary; echo EFI LOAD FAILED: continuing...; fi; setenv efi_fdtfile
scan_dev_for_extlinux=if test -e ${devtype} ${devnum}:${distro_bootpart} ${prefix}extlinux/extlinux.conf; then echo Found ${prefix}extlinux/extlinux.conf; run boot_extlinux; echo SCRIPT FAILED: continuing...; fi
scan_dev_for_scripts=for script in ${boot_scripts}; do if test -e ${devtype} ${devnum}:${distro_bootpart} ${prefix}${script}; then echo Found U-Boot script ${prefix}${script}; run boot_a_script; echo SCRIPT FAILED: continuing...; fi; done
scriptaddr=0x43100000
scsi_boot=run scsi_init; if scsi dev ${devnum}; then setenv devtype scsi; run scan_dev_for_boot_part; fi
scsi_init=if ${scsi_need_init}; then setenv scsi_need_init false; scsi scan; fi
serial#=1651668c0b4163de
soc=sunxi
stderr=serial,vga
stdin=serial,usbkbd
stdout=serial,vga
usb_boot=usb start; if usb dev ${devnum}; then setenv devtype usb; run scan_dev_for_boot_part; fi

Environment size: 4328/131068 bytes







08b



08b

