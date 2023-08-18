I had a Batch 1 [Framework AMD Ryzen 7 7840U Mainboard Kit](https://frame.work/products/mainboard-kit-amd-ryzen-7040-series) order but cancelled when it was clear there wouldn't be ECC support (despite the chip's [ECC capability](https://www.amd.com/en/product/13186)). I picked up a MBA earlier in the year because [my 12th Gen Framework](https://github.com/lhl/linuxlaptops/wiki/2022-Framework-Laptop-DIY-Edition-12th-Gen-Intel-Batch-1) wasn't cutting it on battery life for all-day travel and while my original thought was that it would be fun to upgrade and see if I could give it another go w/ the improvements that a Ryzen upgrade could bring, being able to move it for use as a home server later was a big part of the draw.

However, as it turns out, soon after cancelling, I ended up relocating my Ryzen 5950X workstation and repurposing it as a full-time multi-GPU AI dev box and needed a home workstation. I tried using the Framework as my main workstation for bit. That was honestly fine, but I had [seen some good benchmark scores](https://fediverse.randomfoo.net/notice/AWZhiXBD0blmoGXtnE) for the Ryzen 7000s and eventually I decided that I wanted to test it out for myself, so why not.

There are actually quite a few of these Ryzen 7000 mini PCs floating around. The highest end alternative to the UM790 Pro is the [Beelink GTR7 Pro](https://www.servethehome.com/beelink-gtr7-pro-review-a-faster-amd-ryzen-9-mini-pc/), and it looks like a good choice as well, but I went for the Minisforum for a couple reasons:
* The Beelink had inadequate bottom-plate cooling for the RAM and SSDs. DDR5 and PCIe 4.0 SSDs both are quite hot now and the UM790 Pro had better temps in the technical reviews I could find (Chinese-only - western reviewers need to step up their temp measuring game). This bit Minisforum hard with their UM690 and was something they specifically worked on/improved greatly for the UM790. It looks like Beelink is learning their lesson now and is actually going to be shipping new bottom plates with better ventilation to existing/new owners.
* Beelink was not selling a barebones or a 64GB version, so it would have been more expensive to get to 64GB.
* Minisforum had an active Discord, while Beelink seems to have just their [forums](https://forum.bee-link.com/forum.php?mod=forumdisplay&fid=243) (or I suppose [r/MiniPCs](https://www.reddit.com/r/MiniPCs/)).
* The GTR7 has a (pointless?) proprietary power supply plug that's not a deal-killer, but the future PITA potential is very high...
* A minor factor, but while I like the colorways, the amount of "GTR" logos plastered everywhere seems a bit excessive. The chassis is a little larger than the Minisforum, but that's neglible. Both are too tall to fit in a 1U.
* Also minor, it comes with an AX200 WiFi 6 vs an AX210 WiFi 6E card.

The GTR7/GTR7 Pros have some pros though. I prefer 1 x DP + 1 x HDMI vs 2 x HDMI of the UM790. Having 2 x 2.5GbE NICs is nice. Both of these units have 2 full 40Gbps USB 4.0 ports (some might prefer the GTR7's front/back placement, I don't much care either way) and support for 2 x PCIe 4.0 M.2 slots. There are more of these mini PCs than you can shake a stick at though, and if you're looking for a big list of specs, [this Mini PC Guide spreadsheet](https://docs.google.com/spreadsheets/d/1IjCpi4_z_WfO0G53E_mWNv0qV3mLOh0ZgUNdmHmmgc8/edit#gid=1054800310) maintained by [u/SerMumble](https://www.reddit.com/user/SerMumble/) is really something.

My unit arrived around 2023-07-31 (the first batch of non-barebones kits). I ordered the 64GB DDR5-5600 / 1TB SSD version and it came with:
* AMI BIOS 1.04, EC 2.06
* 2 x Kingston [CBD56S46BD8HA-32](https://www.memorybenchmark.net/ram.php?ram=Kingston+CBD56S46BD8HA-32+32GB) 32GB DDR5-5600
* 1TB Kingston [KINGSTON OM8PGP41024Q-A0](https://www.mouser.com/ProductDetail/Kingston/OM8SEP41024Q-A0?qs=vvQtp7zwQdOzG%2FNwjPXOWQ%3D%3D) NVMe PCIe 4.0 x4
* A clean, non-setup Windows 11 w/ OEM AMD drivers 22.40.03.38 ([image](https://www.minisforum.com/new/support#/support/page/download/79))

As of this writing, in the US, you can get the barebone kit for $519 ($270 less than the 64GB/1TB kit) and you can get 2x32GB DDR5-5600 SODIMMs for as low as $170 although certain kits are not JEDEC or have low throttling temps and might not work well. Crucial and Kingston Impact Fury 5600's have been confirmed to work, but it's probably worth checking [their forums](https://bbs.minisforum.com/forums/ryzen%E2%84%A2-9-7940hs.190/) or [Discord](https://discord.gg/AHxfwFFRCu) to double check.

# Windows Benchmarks
I'd never actually touched Windows 11 before, so I had a quick poke around, mostly with the intention of running a couple benchmarks. One thing worth noting, in turns out Win11 now [requires some acrobatics](https://www.tomshardware.com/how-to/install-windows-11-without-microsoft-account) to create an offline account. The meme is that Windows 11 is now basically spyware OOTB, which may or may not be fair, but for those who are actually using Windows, I'd recommend running something like [O&O ShutUp](https://www.oo-software.com/en/shutup10) that can give you some control over your telemetry options.

## Geekbench
Surprisingly, there's basically no performance difference between performance for these drivers despite the 3 month difference.
### 22.40.03.38
OEM preinstalled drivers (2023-04-28)
| Type                                     | Score |
|------------------------------------------|-------|
| [Single-Core](https://browser.geekbench.com/v6/cpu/2286416) | 2623  |
| [Multi-Core](https://browser.geekbench.com/v6/cpu/2286416)  | 13547 |
| [OpenCL](https://browser.geekbench.com/v6/compute/806967)      | 33871 |
| [Vulkan](https://browser.geekbench.com/v6/compute/806990)      | 37019 |
### 23.7.2 Drivers
First compatible [AMD released drivers](https://www.amd.com/en/support/apu/amd-ryzen-pro-processors/amd-ryzen-7-pro-processors-radeon-graphics/amd-ryzen-7-pro) (2023-07-25)
| Type                                                        | Score |
|-------------------------------------------------------------|-------|
| [Single-Core Score](https://browser.geekbench.com/v6/cpu/2286936) | 2580  |
| [Multi-Core Score](https://browser.geekbench.com/v6/cpu/2286936)  | 13588 |
| [OpenCL](https://browser.geekbench.com/v6/compute/807169)         | 32888 |
| [Vulkan](https://browser.geekbench.com/v6/compute/807182)         | 37058 |
## CrystalDiskInfo
Since I pulled the included drive, here's some benchmarks and info. First the [CrystalDiskInfo](https://crystalmark.info/en/download/):

```
----------------------------------------------------------------------------
CrystalDiskInfo 9.1.1 (C) 2008-2023 hiyohiyo
                            	Crystal Dew World: https://crystalmark.info/
----------------------------------------------------------------------------

	OS : Windows 11 Professional [10.0 Build 22621] (x64)
  Date : 2023/08/16 8:57:20

-- Controller Map ----------------------------------------------------------
 - Microsoft Storage Spaces Controller [SCSI]
 + Standard NVM Express Controller [SCSI]
   - KINGSTON OM8PGP41024Q-A0

-- Disk List ---------------------------------------------------------------
 (01) KINGSTON OM8PGP41024Q-A0 : 1024.2 GB [0/0/0, sq] - nv

----------------------------------------------------------------------------
 (01) KINGSTON OM8PGP41024Q-A0
----------------------------------------------------------------------------
       	Model : KINGSTON OM8PGP41024Q-A0
    	Firmware : ELFK0S.6
   Serial Number : XXX
   	Disk Size : 1024.2 GB
   	Interface : NVM Express
    	Standard : NVM Express 1.4
   Transfer Mode : PCIe 4.0 x4 | PCIe 4.0 x4
  Power On Hours : 0 hours
  Power On Count : 11 count
  	Host Reads : 104 GB
 	Host Writes : 100 GB
 	Temperature : 32 C (89 F)
   Health Status : Good (100 %)
    	Features : S.M.A.R.T., TRIM, VolatileWriteCache
	Drive Letter : C:

```

## CrystalDiskMark
And [CrystaliskMark](https://crystalmark.info/en/download/) results:
```
------------------------------------------------------------------------------
CrystalDiskMark 8.0.4 x64 (C) 2007-2021 hiyohiyo
                              	Crystal Dew World: https://crystalmark.info/
------------------------------------------------------------------------------
* MB/s = 1,000,000 bytes/s [SATA/600 = 600,000,000 bytes/s]
* KB = 1000 bytes, KiB = 1024 bytes

[Read]
  SEQ	1MiB (Q=  8, T= 1):  4795.149 MB/s [   4573.0 IOPS] <  1748.46 us>
  SEQ	1MiB (Q=  1, T= 1):  2253.813 MB/s [   2149.4 IOPS] <   465.05 us>
  RND	4KiB (Q= 32, T= 1):   505.928 MB/s [ 123517.6 IOPS] <   250.86 us>
  RND	4KiB (Q=  1, T= 1):	60.269 MB/s [  14714.1 IOPS] <	67.88 us>

[Write]
  SEQ	1MiB (Q=  8, T= 1):  3951.092 MB/s [   3768.1 IOPS] <  2117.30 us>
  SEQ	1MiB (Q=  1, T= 1):  3707.050 MB/s [   3535.3 IOPS] <   282.63 us>
  RND	4KiB (Q= 32, T= 1):   736.102 MB/s [ 179712.4 IOPS] <   177.62 us>
  RND	4KiB (Q=  1, T= 1):   187.869 MB/s [  45866.5 IOPS] <	21.73 us>

Profile: Default
   Test: 1 GiB (x5) [C: 11% (103/953GiB)]
   Mode: [Admin]
   Time: Measure 5 sec / Interval 5 sec
   Date: 2023/08/17 1:23:18
 	OS: Windows 11 Professional [10.0 Build 22621] (x64)
```

This is an OEM/embedded drive and won't win drag races, but looks totally cromulent and the sequential reads/writes would have been considered top-tier just a few years ago.

## AMD Driver Details
Just for reference here are the AMD Adrenalin dumps for the OEM 22.40.03.38:
```
APU - AMD Radeon 780M Graphics - Primary/Integrated
VRAM - 2048 MB - DDR5 2800 MHz
Graphics - AMD Radeon 780M Graphics
Graphics Manufacturer - Built by AMD
Usable Memory Size - 2048 MB
Core Clock - 2799 MHz
Memory Type - DDR5
Memory Clock - 2800 MHz
Memory Bit Rate - 5.60 Gbps
Total Memory Bandwidth - 89 GByte/s
BIOS Part Number - 113-PHXGENERIC-001
BIOS Version - 022.012.000.016
BIOS Date - 2023/03/28 03:12
Device ID - 15BF
Revision ID - C1
Vendor ID - 1002
SubSystem ID - 0124
SubSystem Vendor ID - 1002
Bus Type - PCI
Current Bus Settings - PCI

APU - AMD Radeon 780M Graphics - Primary/Integrated
VRAM - 2048 MB - DDR5 2800 MHz
Driver Version - 22.40.03.38-230428a-391535C-ATI
AMD Windows Driver Version - 31.0.14003.38003
Direct3D API Version - 12.2
Vulkan™ API Version - 1.3.237
OpenCL™ API Version - 2.0
OpenGL® API Version - 4.6
Direct3D® Driver Version - 9.14.10.01525
Vulkan™ Driver Version - 2.0.250
OpenCL® Driver Version - 31.0.14003.38003
OpenGL® Driver Version - 23.04.221211_b5b27f1
2D Driver Version - 8.1.1.1634
2D Driver File Path - /REGISTRY/MACHINE/SYSTEM/CurrentControlSet/Control/Class/{4d36e968-e325-11ce-bfc1-08002be10318}/0001
UI Version - 2023.0428.2157.1963
AMD Audio Driver Version - 10.0.1.24
Driver Provider - Advanced Micro Devices, Inc.
Windows Edition - Windows 11 Professional (64 bit)
Windows Version - 22H2

CPU - AMD Ryzen 9 7940HS w/ Radeon 780M Graphics - 8 Cores
RAM - 64 GB
Model - AMD Ryzen 9 7940HS w/ Radeon 780M Graphics
Processor Speed - 3.99 GHz
Cores - 8
Threads - 16
RAM - 64 GB
```

And when updated to 23.7.2:
```
APU - AMD Radeon 780M Graphics - Primary/Integrated
VRAM - 2048 MB - DDR5 2800 MHz
Driver Version - 23.10.23.02-230720a-394441C-AMD-Software-Adrenalin-Edition
AMD Windows Driver Version - 31.0.21023.2012
Direct3D API Version - 12.2
Vulkan™ API Version - 1.3.250
OpenCL™ API Version - 2.0
OpenGL® API Version - 4.6
Direct3D® Driver Version - 9.14.10.01526
Vulkan™ Driver Version - 2.0.270
OpenCL® Driver Version - 31.0.21023.2010
OpenGL® Driver Version - 23.07.230531_53c0013
2D Driver Version - 8.1.1.1634
2D Driver File Path - /REGISTRY/MACHINE/SYSTEM/CurrentControlSet/Control/Class/{4d36e968-e325-11ce-bfc1-08002be10318}/0000
UI Version - 2023.0725.0042.1980
AMD Audio Driver Version - 10.0.1.27
Driver Provider - Advanced Micro Devices, Inc.
Windows Edition - Windows 11 Professional (64 bit)
Windows Version - 22H2
```


# Hardware
## sensors-detect
```
❯ sudo sensors-detect

# sensors-detect version 3.6.0+git
# System: Micro Computer (HK) Tech Limited F7BSC [Default string]
# Board: Shenzhen Meigao Electronic Equipment Co.,Ltd F7BSC
# Kernel: 6.4.10-arch1-1 x86_64
# Processor: AMD Ryzen 9 7940HS w/ Radeon 780M Graphics (25/116/1)

This program will help you determine which kernel modules you need
to load to use lm_sensors most effectively. It is generally safe
and recommended to accept the default answers to all questions,
unless you know what you're doing.

Some south bridges, CPUs or memory controllers contain embedded sensors.
Do you want to scan for them? This is totally safe. (YES/no):
Silicon Integrated Systems SIS5595...                       No
VIA VT82C686 Integrated Sensors...                          No
VIA VT8231 Integrated Sensors...                            No
AMD K8 thermal sensors...                                   No
AMD Family 10h thermal sensors...                           No
AMD Family 11h thermal sensors...                           No
AMD Family 12h and 14h thermal sensors...                   No
AMD Family 15h thermal sensors...                           No
AMD Family 16h thermal sensors...                           No
AMD Family 17h thermal sensors...                           No
AMD Family 15h power sensors...                             No
AMD Family 16h power sensors...                             No
Hygon Family 18h thermal sensors...                         No
AMD Family 19h thermal sensors...                           No
Intel digital thermal sensor...                             No
Intel AMB FB-DIMM thermal sensor...                         No
Intel 5500/5520/X58 thermal sensor...                       No
VIA C7 thermal sensor...                                    No
VIA Nano thermal sensor...                                  No

Some Super I/O chips contain embedded sensors. We have to write to
standard I/O ports to probe them. This is usually safe.
Do you want to scan for Super I/O sensors? (YES/no):
Probing for Super-I/O at 0x2e/0x2f
Trying family `National Semiconductor/ITE'...               Yes
Found unknown chip with ID 0x5571
Probing for Super-I/O at 0x4e/0x4f
Trying family `National Semiconductor/ITE'...               No
Trying family `SMSC'...                                     No
Trying family `VIA/Winbond/Nuvoton/Fintek'...               No
Trying family `ITE'...                                      No

Some systems (mainly servers) implement IPMI, a set of common interfaces
through which system health data may be retrieved, amongst other things.
We first try to get the information from SMBIOS. If we don't find it
there, we have to read from arbitrary I/O ports to probe for such
interfaces. This is normally safe. Do you want to scan for IPMI
interfaces? (YES/no):
Probing for `IPMI BMC KCS' at 0xca0...                      No
Probing for `IPMI BMC SMIC' at 0xca8...                     No

Some hardware monitoring chips are accessible through the ISA I/O ports.
We have to write to arbitrary I/O ports to probe them. This is usually
safe though. Yes, you do have ISA I/O ports even if you do not have any
ISA slots! Do you want to scan the ISA I/O ports? (YES/no):
Probing for `National Semiconductor LM78' at 0x290...       No
Probing for `National Semiconductor LM79' at 0x290...       No
Probing for `Winbond W83781D' at 0x290...                   No
Probing for `Winbond W83782D' at 0x290...                   No

Lastly, we can probe the I2C/SMBus adapters for connected hardware
monitoring devices. This is the most risky part, and while it works
reasonably well on most systems, it has been reported to cause trouble
on some systems.
Do you want to probe the I2C/SMBus adapters now? (YES/no):
Using driver `i2c-piix4' for device 0000:00:14.0: AMD KERNCZ SMBus

Next adapter: SMBus PIIX4 adapter port 0 at ff00 (i2c-0)
Do you want to scan it? (YES/no/selectively):

Next adapter: SMBus PIIX4 adapter port 2 at ff00 (i2c-1)
Do you want to scan it? (YES/no/selectively):

Next adapter: SMBus PIIX4 adapter port 1 at ff20 (i2c-2)
Do you want to scan it? (YES/no/selectively):
```


## lshw
```
❯ sudo lshw
zen2
    description: Desktop Computer
    product: F7BSC (Default string)
    vendor: Micro Computer (HK) Tech Limited
    version: Default string
    serial: Default string
    width: 64 bits
    capabilities: smbios-3.5.0 dmi-3.5.0 smp vsyscall32
    configuration: boot=normal chassis=desktop family=Default string sku=Default string uuid=b5919280-25c7-11ee-aeb4-d8dc86f65900
  *-core
       description: Motherboard
       product: F7BSC
       vendor: Shenzhen Meigao Electronic Equipment Co.,Ltd
       physical id: 0
       version: Default string
       serial: Default string
       slot: Default string
     *-firmware
          description: BIOS
          vendor: American Megatrends International, LLC.
          physical id: 0
          version: 1.04
          date: 07/07/2023
          size: 64KiB
          capacity: 32MiB
          capabilities: pci upgrade shadowing cdboot bootselect socketedrom edd acpi biosbootspecification uefi
     *-cache:0
          description: L1 cache
          physical id: b
          slot: L1 - Cache
          size: 512KiB
          capacity: 512KiB
          clock: 1GHz (1.0ns)
          capabilities: pipeline-burst internal write-back unified
          configuration: level=1
     *-cache:1
          description: L2 cache
          physical id: c
          slot: L2 - Cache
          size: 8MiB
          capacity: 8MiB
          clock: 1GHz (1.0ns)
          capabilities: pipeline-burst internal write-back unified
          configuration: level=2
     *-cache:2
          description: L3 cache
          physical id: d
          slot: L3 - Cache
          size: 16MiB
          capacity: 16MiB
          clock: 1GHz (1.0ns)
          capabilities: pipeline-burst internal write-back unified
          configuration: level=3
     *-cpu
          description: CPU
          product: AMD Ryzen 9 7940HS w/ Radeon 780M Graphics
          vendor: Advanced Micro Devices [AMD]
          physical id: e
          bus info: cpu@0
          version: 25.116.1
          serial: Unknown
          slot: FP8
          size: 2065MHz
          capacity: 6843MHz
          width: 64 bits
          clock: 100MHz
          capabilities: lm fpu fpu_exception wp vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ht syscall nx mmxext fxsr_opt pdpe1gb rdtscp x86-64 constant_tsc rep_good amd_lbr_v2 nopl nonstop_tsc cpuid extd_apicid aperfmperf rapl pni pclmulqdq monitor ssse3 fma cx16 sse4_1 sse4_2 x2apic movbe popcnt aes xsave avx f16c rdrand lahf_lm cmp_legacy svm extapic cr8_legacy abm sse4a misalignsse 3dnowprefetch osvw ibs skinit wdt tce topoext perfctr_core perfctr_nb bpext perfctr_llc mwaitx cpb cat_l3 cdp_l3 hw_pstate ssbd mba perfmon_v2 ibrs ibpb stibp ibrs_enhanced vmmcall fsgsbase bmi1 avx2 smep bmi2 erms invpcid cqm rdt_a avx512f avx512dq rdseed adx smap avx512ifma clflushopt clwb avx512cd sha_ni avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves cqm_llc cqm_occup_llc cqm_mbm_total cqm_mbm_local avx512_bf16 clzero irperf xsaveerptr rdpru wbnoinvd cppc arat npt lbrv svm_lock nrip_save tsc_scale vmcb_clean flushbyasid decodeassists pausefilter pfthreshold v_vmsave_vmload vgif x2avic v_spec_ctrl vnmi avx512vbmi umip pku ospke avx512_vbmi2 gfni vaes vpclmulqdq avx512_vnni avx512_bitalg avx512_vpopcntdq rdpid overflow_recov succor smca flush_l1d cpufreq
          configuration: cores=8 enabledcores=8 microcode=175128833 threads=16
     *-memory
          description: System Memory
          physical id: 10
          slot: System board or motherboard
          size: 64GiB
        *-bank:0
             description: SODIMM Synchronous Unbuffered (Unregistered) 5600 MHz (0.2 ns)
             product: CBD56S46BD8HA-32
             vendor: Kingston
             physical id: 0
             serial: B80CE987
             slot: DIMM 0
             size: 32GiB
             width: 64 bits
             clock: 1305MHz (0.8ns)
        *-bank:1
             description: SODIMM Synchronous Unbuffered (Unregistered) 5600 MHz (0.2 ns)
             product: CBD56S46BD8HA-32
             vendor: Kingston
             physical id: 1
             serial: CB0CD2A3
             slot: DIMM 0
             size: 32GiB
             width: 64 bits
             clock: 1305MHz (0.8ns)
     *-pci:0
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 100
          bus info: pci@0000:00:00.0
          version: 00
          width: 32 bits
          clock: 33MHz
        *-generic UNCLAIMED
             description: IOMMU
             product: Advanced Micro Devices, Inc. [AMD]
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 0.2
             bus info: pci@0000:00:00.2
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: msi ht bus_master cap_list
             configuration: latency=0
        *-pci:0
             description: PCI bridge
             product: Advanced Micro Devices, Inc. [AMD]
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 1.2
             bus info: pci@0000:00:01.2
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi ht normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:29 memory:dcd00000-dcdfffff
           *-nvme
                description: NVMe device
                product: CT4000P3SSD8
                vendor: Micron/Crucial Technology
                physical id: 0
                bus info: pci@0000:01:00.0
                logical name: /dev/nvme1
                version: P9CR30A
                serial: 2305E6A5A3AF
                width: 64 bits
                clock: 33MHz
                capabilities: nvme pciexpress msix msi pm nvm_express bus_master cap_list
                configuration: driver=nvme latency=0 nqn=nqn.2014.08.org.nvmexpress:c0a9c0a92305E6A5A3AF        CT4000P3SSD8 state=live
                resources: irq:48 memory:dcd00000-dcd03fff
              *-namespace:0
                   description: NVMe disk
                   physical id: 0
                   logical name: hwmon2
              *-namespace:1
                   description: NVMe disk
                   physical id: 2
                   logical name: /dev/ng1n1
              *-namespace:2
                   description: NVMe disk
                   physical id: 1
                   bus info: nvme@1:1
                   logical name: /dev/nvme1n1
                   size: 3726GiB (4TB)
                   capabilities: gpt-1.00 partitioned partitioned:gpt
                   configuration: guid=3c05919d-2c5c-274c-87c1-1fc76598ed83 logicalsectorsize=512 sectorsize=512 wwid=nvme.c0a9-323330354536413541334146-435434303030503353534438-00000001
                 *-volume
                      description: EXT4 volume
                      vendor: Linux
                      physical id: 1
                      bus info: nvme@1:1,1
                      logical name: /dev/nvme1n1p1
                      logical name: /data
                      version: 1.0
                      serial: 0adb639a-fbc8-415c-a4b0-97f7f8a610b6
                      size: 3726GiB
                      capabilities: journaled extended_attributes large_files huge_files dir_nlink recover 64bit extents ext4 ext2 initialized
                      configuration: created=2023-03-18 00:44:02 filesystem=ext4 label=4TB-P3-data lastmountpoint=/data modified=2023-08-17 12:10:52 mount.fstype=ext4 mount.options=rw,relatime mounted=2023-08-17 12:10:52 state=mounted
        *-pci:1
             description: PCI bridge
             product: Advanced Micro Devices, Inc. [AMD]
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 2.1
             bus info: pci@0000:00:02.1
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi ht normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:30 ioport:f000(size=4096) memory:dcc00000-dccfffff
           *-network
                description: Ethernet interface
                product: RTL8125 2.5GbE Controller
                vendor: Realtek Semiconductor Co., Ltd.
                physical id: 0
                bus info: pci@0000:02:00.0
                logical name: enp2s0
                version: 05
                serial: 58:47:ca:71:95:3c
                size: 2500Mbit/s
                capacity: 2500Mbit/s
                width: 64 bits
                clock: 33MHz
                capabilities: pm msi pciexpress msix vpd bus_master cap_list ethernet physical tp mii 10bt 10bt-fd 100bt 100bt-fd 1000bt-fd 2500bt-fd autonegotiation
                configuration: autonegotiation=on broadcast=yes driver=r8169 driverversion=6.4.10-arch1-1 duplex=full firmware=rtl8125b-2_0.0.2 07/13/20 ip=192.168.1.243 latency=0 link=yes multicast=yes port=twisted pair speed=2.5Gbit/s
                resources: irq:69 ioport:f000(size=256) memory:dcc00000-dcc0ffff memory:dcc10000-dcc13fff
        *-pci:2
             description: PCI bridge
             product: Advanced Micro Devices, Inc. [AMD]
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 2.3
             bus info: pci@0000:00:02.3
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi ht normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:31 memory:dcb00000-dcbfffff
           *-network DISABLED
                description: Wireless interface
                product: Wi-Fi 6 AX210/AX211/AX411 160MHz
                vendor: Intel Corporation
                physical id: 0
                bus info: pci@0000:03:00.0
                logical name: wlp3s0
                version: 1a
                serial: 02:45:47:4f:1e:61
                width: 64 bits
                clock: 33MHz
                capabilities: pm msi pciexpress msix bus_master cap_list ethernet physical wireless
                configuration: broadcast=yes driver=iwlwifi driverversion=6.4.10-arch1-1 firmware=78.3bfdc55f.0 ty-a0-gf-a0-78.uc latency=0 link=no multicast=yes wireless=IEEE 802.11
                resources: irq:45 memory:dcb00000-dcb03fff
        *-pci:3
             description: PCI bridge
             product: Advanced Micro Devices, Inc. [AMD]
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 2.4
             bus info: pci@0000:00:02.4
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi ht normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:32 memory:dca00000-dcafffff
           *-nvme
                description: NVMe device
                product: Sabrent Rocket 4.0 2TB
                vendor: Phison Electronics Corporation
                physical id: 0
                bus info: pci@0000:04:00.0
                logical name: /dev/nvme0
                version: EGFM11.0
                serial: 0546079618F377151364
                width: 64 bits
                clock: 33MHz
                capabilities: nvme pciexpress msix msi pm nvm_express bus_master cap_list
                configuration: driver=nvme latency=0 nqn=nqn.2014.08.org.nvmexpress:198719870546079618F377151364Sabrent Rocket 4.0 2TB state=live
                resources: irq:47 memory:dca00000-dca03fff
              *-namespace:0
                   description: NVMe disk
                   physical id: 0
                   logical name: hwmon1
              *-namespace:1
                   description: NVMe disk
                   physical id: 2
                   logical name: /dev/ng0n1
              *-namespace:2
                   description: NVMe disk
                   physical id: 1
                   bus info: nvme@0:1
                   logical name: /dev/nvme0n1
                   size: 1863GiB (2TB)
                   capabilities: gpt-1.00 partitioned partitioned:gpt
                   configuration: guid=b973087a-1dbf-7349-8a46-f7d94c13d1e8 logicalsectorsize=512 sectorsize=512 wwid=nvme.1987-3035343630373936313846333737313531333634-53616272656e7420526f636b657420342e3020325442-00000001
                 *-volume:0
                      description: Windows FAT volume
                      vendor: mkfs.fat
                      physical id: 1
                      bus info: nvme@0:1,1
                      logical name: /dev/nvme0n1p1
                      logical name: /boot
                      version: FAT32
                      serial: e2e7-4281
                      size: 1022MiB
                      capacity: 1023MiB
                      capabilities: boot fat initialized
                      configuration: FATs=2 filesystem=fat mount.fstype=vfat mount.options=rw,relatime,fmask=0022,dmask=0022,codepage=437,iocharset=ascii,shortname=mixed,utf8,errors=remount-ro state=mounted
                 *-volume:1
                      description: EXT4 volume
                      vendor: Linux
                      physical id: 2
                      bus info: nvme@0:1,2
                      logical name: /dev/nvme0n1p2
                      logical name: /
                      version: 1.0
                      serial: 6ad6add1-2fe9-4d20-8cae-ff9a92c74c16
                      size: 1800GiB
                      capabilities: journaled extended_attributes large_files huge_files dir_nlink recover 64bit extents ext4 ext2 initialized
                      configuration: created=2019-07-25 06:25:44 filesystem=ext4 lastmountpoint=/ modified=2023-08-17 12:10:50 mount.fstype=ext4 mount.options=rw,relatime mounted=2023-08-17 12:10:50 state=mounted
                 *-volume:2
                      description: Linux swap volume
                      vendor: Linux
                      physical id: 3
                      bus info: nvme@0:1,3
                      logical name: /dev/nvme0n1p3
                      version: 1
                      serial: 024cc008-a79c-49f1-9557-b9da6d80f5e5
                      size: 62GiB
                      capacity: 62GiB
                      capabilities: nofs swap initialized
                      configuration: filesystem=swap pagesize=4096
        *-pci:4
             description: PCI bridge
             product: Advanced Micro Devices, Inc. [AMD]
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 3.1
             bus info: pci@0000:00:03.1
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi ht normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:33 ioport:a000(size=16384) memory:c4000000-dbffffff ioport:6c00000000(size=68719476736)
        *-pci:5
             description: PCI bridge
             product: Advanced Micro Devices, Inc. [AMD]
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 4.1
             bus info: pci@0000:00:04.1
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi ht normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:34 ioport:6000(size=16384) memory:ac000000-c3ffffff ioport:5c00000000(size=68719476736)
        *-pci:6
             description: PCI bridge
             product: Advanced Micro Devices, Inc. [AMD]
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 8.1
             bus info: pci@0000:00:08.1
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:35 ioport:e000(size=4096) memory:dc000000-dc5fffff ioport:7c00000000(size=276824064)
           *-display
                description: VGA compatible controller
                product: Phoenix1
                vendor: Advanced Micro Devices, Inc. [AMD/ATI]
                physical id: 0
                bus info: pci@0000:c5:00.0
                logical name: /dev/fb0
                version: c1
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix vga_controller bus_master cap_list fb
                configuration: depth=32 driver=amdgpu latency=0 mode=3840x2160 resolution=3840,2160 visual=truecolor xres=3840 yres=2160
                resources: iomemory:7c0-7bf irq:43 memory:7c00000000-7c0fffffff memory:dc000000-dc1fffff ioport:e000(size=256) memory:dc500000-dc57ffff
           *-multimedia:0
                description: Audio device
                product: Rembrandt Radeon High Definition Audio Controller
                vendor: Advanced Micro Devices, Inc. [AMD/ATI]
                physical id: 0.1
                bus info: pci@0000:c5:00.1
                logical name: card0
                logical name: /dev/snd/controlC0
                logical name: /dev/snd/hwC0D0
                logical name: /dev/snd/pcmC0D3p
                logical name: /dev/snd/pcmC0D7p
                logical name: /dev/snd/pcmC0D8p
                logical name: /dev/snd/pcmC0D9p
                version: 00
                width: 32 bits
                clock: 33MHz
                capabilities: pm pciexpress msi bus_master cap_list
                configuration: driver=snd_hda_intel latency=0
                resources: irq:121 memory:dc5c8000-dc5cbfff
              *-input:0
                   product: HD-Audio Generic HDMI/DP,pcm=3
                   physical id: 0
                   logical name: input4
                   logical name: /dev/input/event4
              *-input:1
                   product: HD-Audio Generic HDMI/DP,pcm=7
                   physical id: 1
                   logical name: input5
                   logical name: /dev/input/event5
              *-input:2
                   product: HD-Audio Generic HDMI/DP,pcm=8
                   physical id: 2
                   logical name: input6
                   logical name: /dev/input/event8
              *-input:3
                   product: HD-Audio Generic HDMI/DP,pcm=9
                   physical id: 3
                   logical name: input7
                   logical name: /dev/input/event9
           *-generic
                description: Encryption controller
                product: Advanced Micro Devices, Inc. [AMD]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.2
                bus info: pci@0000:c5:00.2
                version: 00
                width: 32 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix bus_master cap_list
                configuration: driver=ccp latency=0
                resources: irq:38 memory:dc400000-dc4fffff memory:dc5cc000-dc5cdfff
           *-usb:0
                description: USB controller
                product: Advanced Micro Devices, Inc. [AMD]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.3
                bus info: pci@0000:c5:00.3
                version: 00
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix xhci bus_master cap_list
                configuration: driver=xhci_hcd latency=0
                resources: irq:42 memory:dc300000-dc3fffff
              *-usbhost:0
                   product: xHCI Host Controller
                   vendor: Linux 6.4.10-arch1-1 xhci-hcd
                   physical id: 0
                   bus info: usb@1
                   logical name: usb1
                   version: 6.04
                   capabilities: usb-2.00
                   configuration: driver=hub slots=5 speed=480Mbit/s
                 *-usb:0
                      description: USB hub
                      product: USB2.0 Hub
                      vendor: VIA Labs, Inc.
                      physical id: 1
                      bus info: usb@1:1
                      version: 90.13
                      serial: 000000001
                      capabilities: usb-2.10
                      configuration: driver=hub slots=2 speed=480Mbit/s
                    *-usb
                         description: USB hub
                         vendor: Microchip Technology, Inc. (formerly SMSC)
                         physical id: 1
                         bus info: usb@1:1.1
                         version: 0.a0
                         capabilities: usb-2.00
                         configuration: driver=hub maxpower=2mA slots=1 speed=480Mbit/s
                       *-usb
                            description: Audio device
                            product: AG06/AG03
                            vendor: Yamaha Corporation
                            physical id: 1
                            bus info: usb@1:1.1.1
                            logical name: card3
                            logical name: /dev/snd/controlC3
                            logical name: dmmidi3
                            logical name: midi3
                            logical name: /dev/snd/midiC3D0
                            logical name: /dev/snd/pcmC3D0c
                            logical name: /dev/snd/pcmC3D0p
                            version: 1.10
                            capabilities: usb-2.00 audio-control
                            configuration: driver=snd-usb-audio maxpower=500mA speed=480Mbit/s
                 *-usb:1
                      description: USB hub
                      product: USB2.0 Hub
                      vendor: VIA Labs, Inc.
                      physical id: 2
                      bus info: usb@1:2
                      version: 90.13
                      serial: 000000001
                      capabilities: usb-2.10
                      configuration: driver=hub slots=2 speed=480Mbit/s
                    *-usb:0
                         description: Keyboard
                         product: AKKO AKKO 3068BT
                         vendor: AKKO
                         physical id: 1
                         bus info: usb@1:2.1
                         logical name: input10
                         logical name: /dev/input/event10
                         logical name: input11
                         logical name: /dev/input/event11
                         logical name: input12
                         logical name: /dev/input/event12
                         logical name: input3
                         logical name: /dev/input/event3
                         logical name: input3::capslock
                         logical name: input3::compose
                         logical name: input3::kana
                         logical name: input3::numlock
                         logical name: input3::scrolllock
                         version: 1.05
                         capabilities: usb-2.00 usb
                         configuration: driver=usbhid maxpower=400mA speed=12Mbit/s
                    *-usb:1
                         description: Mouse
                         product: ROCCAT ROCCAT Kone Pro Air Dongle System Control
                         vendor: ROCCAT
                         physical id: 2
                         bus info: usb@1:2.2
                         logical name: input13
                         logical name: /dev/input/event13
                         logical name: /dev/input/mouse0
                         logical name: input14
                         logical name: /dev/input/event14
                         logical name: input15
                         logical name: /dev/input/event15
                         logical name: input16
                         logical name: /dev/input/event16
                         version: 4.19
                         capabilities: usb-2.00 usb
                         configuration: driver=usbhid maxpower=500mA speed=12Mbit/s
                 *-usb:2
                      description: Bluetooth wireless interface
                      product: AX210 Bluetooth
                      vendor: Intel Corp.
                      physical id: 5
                      bus info: usb@1:5
                      version: 0.00
                      capabilities: bluetooth usb-2.01
                      configuration: driver=btusb maxpower=100mA speed=12Mbit/s
              *-usbhost:1
                   product: xHCI Host Controller
                   vendor: Linux 6.4.10-arch1-1 xhci-hcd
                   physical id: 1
                   bus info: usb@2
                   logical name: usb2
                   version: 6.04
                   capabilities: usb-3.10
                   configuration: driver=hub slots=2 speed=10000Mbit/s
                 *-usb:0
                      description: USB hub
                      product: USB3.1 Hub
                      vendor: VIA Labs, Inc.
                      physical id: 1
                      bus info: usb@2:1
                      version: 90.13
                      serial: 000000001
                      capabilities: usb-3.20
                      configuration: driver=hub slots=2 speed=10000Mbit/s
                 *-usb:1
                      description: USB hub
                      product: USB3.1 Hub
                      vendor: VIA Labs, Inc.
                      physical id: 2
                      bus info: usb@2:2
                      version: 90.13
                      serial: 000000001
                      capabilities: usb-3.20
                      configuration: driver=hub slots=2 speed=10000Mbit/s
           *-usb:1
                description: USB controller
                product: Advanced Micro Devices, Inc. [AMD]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.4
                bus info: pci@0000:c5:00.4
                version: 00
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix xhci bus_master cap_list
                configuration: driver=xhci_hcd latency=0
                resources: irq:44 memory:dc200000-dc2fffff
              *-usbhost:0
                   product: xHCI Host Controller
                   vendor: Linux 6.4.10-arch1-1 xhci-hcd
                   physical id: 0
                   bus info: usb@3
                   logical name: usb3
                   version: 6.04
                   capabilities: usb-2.00
                   configuration: driver=hub slots=1 speed=480Mbit/s
              *-usbhost:1
                   product: xHCI Host Controller
                   vendor: Linux 6.4.10-arch1-1 xhci-hcd
                   physical id: 1
                   bus info: usb@4
                   logical name: usb4
                   version: 6.04
                   capabilities: usb-3.10
                   configuration: driver=hub slots=1 speed=10000Mbit/s
           *-multimedia:1
                description: Multimedia controller
                product: ACP/ACP3X/ACP6x Audio Coprocessor
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.5
                bus info: pci@0000:c5:00.5
                logical name: card2
                logical name: /dev/snd/controlC2
                logical name: /dev/snd/pcmC2D0c
                version: 63
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi bus_master cap_list
                configuration: driver=snd_pci_ps latency=0
                resources: iomemory:7c0-7bf irq:120 memory:dc580000-dc5bffff memory:7c10000000-7c107fffff
           *-multimedia:2
                description: Audio device
                product: Family 17h/19h HD Audio Controller
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.6
                bus info: pci@0000:c5:00.6
                logical name: card1
                logical name: /dev/snd/controlC1
                logical name: /dev/snd/hwC1D0
                logical name: /dev/snd/pcmC1D0c
                logical name: /dev/snd/pcmC1D0p
                version: 00
                width: 32 bits
                clock: 33MHz
                capabilities: pm pciexpress msi bus_master cap_list
                configuration: driver=snd_hda_intel latency=0
                resources: irq:122 memory:dc5c0000-dc5c7fff
              *-input:0
                   product: HD-Audio Generic Mic
                   physical id: 0
                   logical name: input8
                   logical name: /dev/input/event6
              *-input:1
                   product: HD-Audio Generic Headphone
                   physical id: 1
                   logical name: input9
                   logical name: /dev/input/event7
        *-pci:7
             description: PCI bridge
             product: Advanced Micro Devices, Inc. [AMD]
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 8.2
             bus info: pci@0000:00:08.2
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:36 memory:dc900000-dc9fffff ioport:7c10900000(size=1048576)
           *-generic:0 UNCLAIMED
                description: Non-Essential Instrumentation
                product: Advanced Micro Devices, Inc. [AMD]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0
                bus info: pci@0000:c6:00.0
                version: 00
                width: 32 bits
                clock: 33MHz
                capabilities: pm pciexpress msi cap_list
                configuration: latency=0
           *-generic:1 UNCLAIMED
                description: Signal processing controller
                product: Advanced Micro Devices, Inc. [AMD]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.1
                bus info: pci@0000:c6:00.1
                version: 00
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix cap_list
                configuration: latency=0
                resources: iomemory:7c0-7bf memory:dc900000-dc97ffff memory:dc9c0000-dc9c1fff memory:7c10900000-7c1093ffff memory:dc980000-dc9bffff
        *-pci:8
             description: PCI bridge
             product: Advanced Micro Devices, Inc. [AMD]
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 8.3
             bus info: pci@0000:00:08.3
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:37 memory:dc600000-dc8fffff
           *-generic UNCLAIMED
                description: Non-Essential Instrumentation
                product: Advanced Micro Devices, Inc. [AMD]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0
                bus info: pci@0000:c7:00.0
                version: 00
                width: 32 bits
                clock: 33MHz
                capabilities: pm pciexpress cap_list
                configuration: latency=0
           *-usb:0
                description: USB controller
                product: Advanced Micro Devices, Inc. [AMD]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.3
                bus info: pci@0000:c7:00.3
                version: 00
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix xhci bus_master cap_list
                configuration: driver=xhci_hcd latency=0
                resources: irq:46 memory:dc700000-dc7fffff
              *-usbhost:0
                   product: xHCI Host Controller
                   vendor: Linux 6.4.10-arch1-1 xhci-hcd
                   physical id: 0
                   bus info: usb@5
                   logical name: usb5
                   version: 6.04
                   capabilities: usb-2.00
                   configuration: driver=hub slots=1 speed=480Mbit/s
              *-usbhost:1
                   product: xHCI Host Controller
                   vendor: Linux 6.4.10-arch1-1 xhci-hcd
                   physical id: 1
                   bus info: usb@6
                   logical name: usb6
                   version: 6.04
                   capabilities: usb-3.10
                   configuration: driver=hub slots=1 speed=10000Mbit/s
           *-usb:1
                description: USB controller
                product: Advanced Micro Devices, Inc. [AMD]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.4
                bus info: pci@0000:c7:00.4
                version: 00
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix xhci bus_master cap_list
                configuration: driver=xhci_hcd latency=0
                resources: irq:52 memory:dc600000-dc6fffff
              *-usbhost:0
                   product: xHCI Host Controller
                   vendor: Linux 6.4.10-arch1-1 xhci-hcd
                   physical id: 0
                   bus info: usb@7
                   logical name: usb7
                   version: 6.04
                   capabilities: usb-2.00
                   configuration: driver=hub slots=1 speed=480Mbit/s
              *-usbhost:1
                   product: xHCI Host Controller
                   vendor: Linux 6.4.10-arch1-1 xhci-hcd
                   physical id: 1
                   bus info: usb@8
                   logical name: usb8
                   version: 6.04
                   capabilities: usb-3.10
                   configuration: driver=hub slots=1 speed=10000Mbit/s
           *-usb:2
                description: USB controller
                product: Advanced Micro Devices, Inc. [AMD]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.5
                bus info: pci@0000:c7:00.5
                version: 00
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix usb4_host_interface bus_master cap_list
                configuration: driver=thunderbolt latency=0
                resources: irq:69 memory:dc880000-dc8fffff
           *-usb:3
                description: USB controller
                product: Advanced Micro Devices, Inc. [AMD]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.6
                bus info: pci@0000:c7:00.6
                version: 00
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix usb4_host_interface bus_master cap_list
                configuration: driver=thunderbolt latency=0
                resources: irq:103 memory:dc800000-dc87ffff
        *-serial
             description: SMBus
             product: FCH SMBus Controller
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 14
             bus info: pci@0000:00:14.0
             version: 71
             width: 32 bits
             clock: 66MHz
             configuration: driver=piix4_smbus latency=0
             resources: irq:0
        *-isa
             description: ISA bridge
             product: FCH LPC Bridge
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 14.3
             bus info: pci@0000:00:14.3
             version: 51
             width: 32 bits
             clock: 66MHz
             capabilities: isa bus_master
             configuration: latency=0
           *-pnp00:00
                product: System Board
                physical id: 0
                capabilities: pnp
                configuration: driver=system
           *-pnp00:01
                product: AT Real-Time Clock
                physical id: 1
                capabilities: pnp
                configuration: driver=rtc_cmos
           *-pnp00:02
                product: Motherboard registers
                physical id: 2
                capabilities: pnp
                configuration: driver=system
     *-pci:1
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 101
          bus info: pci@0000:00:01.0
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:2
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 102
          bus info: pci@0000:00:02.0
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:3
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 103
          bus info: pci@0000:00:03.0
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:4
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 104
          bus info: pci@0000:00:04.0
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:5
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 105
          bus info: pci@0000:00:08.0
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:6
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 106
          bus info: pci@0000:00:18.0
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:7
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 107
          bus info: pci@0000:00:18.1
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:8
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 108
          bus info: pci@0000:00:18.2
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:9
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 109
          bus info: pci@0000:00:18.3
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:10
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 10a
          bus info: pci@0000:00:18.4
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:11
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 10b
          bus info: pci@0000:00:18.5
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:12
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 10c
          bus info: pci@0000:00:18.6
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:13
          description: Host bridge
          product: Advanced Micro Devices, Inc. [AMD]
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 10d
          bus info: pci@0000:00:18.7
          version: 00
          width: 32 bits
          clock: 33MHz
  *-input:0
       product: Power Button
       physical id: 1
       logical name: input0
       logical name: /dev/input/event0
       capabilities: platform
  *-input:1
       product: Video Bus
       physical id: 2
       logical name: input1
       logical name: /dev/input/event1
       capabilities: platform
  *-input:2
       product: keyd virtual keyboard
       physical id: 3
       logical name: input17
       logical name: /dev/input/event17
       capabilities: usb
  *-input:3
       product: keyd virtual pointer
       physical id: 4
       logical name: input18
       logical name: /dev/input/event18
       logical name: /dev/input/js0
       logical name: /dev/input/mouse1
       capabilities: usb
  *-input:4
       product: PC Speaker
       physical id: 5
       logical name: input2
       logical name: /dev/input/event2
       capabilities: isa
```


```
dmesg
```

## i2cdetect
```
❯ sudo i2cdetect -l
i2c-0	smbus     	SMBus PIIX4 adapter port 0 at ff00	SMBus adapter
i2c-1	smbus     	SMBus PIIX4 adapter port 2 at ff00	SMBus adapter
i2c-2	smbus     	SMBus PIIX4 adapter port 1 at ff20	SMBus adapter
i2c-3	i2c       	AMDGPU DM i2c hw bus 0          	I2C adapter
i2c-4	i2c       	AMDGPU DM i2c hw bus 1          	I2C adapter
i2c-5	i2c       	AMDGPU DM i2c hw bus 2          	I2C adapter
i2c-6	i2c       	AMDGPU DM i2c hw bus 3          	I2C adapter
i2c-7	i2c       	AMDGPU DM i2c hw bus 4          	I2C adapter
i2c-8	i2c       	AMDGPU DM i2c hw bus 5          	I2C adapter
i2c-9	i2c       	AMDGPU DM i2c hw bus 6          	I2C adapter
i2c-10	i2c       	AMDGPU DM i2c hw bus 7          	I2C adapter
i2c-11	i2c       	AMDGPU DM i2c hw bus 8          	I2C adapter
i2c-12	i2c       	AMDGPU DM aux hw bus 2          	I2C adapter
i2c-13	i2c       	AMDGPU DM aux hw bus 3          	I2C adapter
i2c-14	i2c       	AMDGPU DM aux hw bus 4          	I2C adapter
i2c-15	i2c       	AMDGPU DM aux hw bus 5          	I2C adapter
i2c-16	i2c       	AMDGPU DM aux hw bus 6          	I2C adapter
i2c-17	i2c       	AMDGPU DM aux hw bus 7          	I2C adapter
i2c-18	i2c       	AMDGPU DM aux hw bus 8          	I2C adapter
```

## decode-dimms
```
yay -S i2c-tools
sudo modprobe eeprom # at24, ee1004
sudo decode-dimms

i2c-detect - check dmesg outputs, make sure you are i2c smbus
```

## hw-probe
```
# https://wiki.archlinux.org/title/Hardware_probe
paru -S hw-probe acpica mesa-utils smartmontools

# https://linux-hardware.org/?view=howto
sudo -E hw-probe -all -upload
```
 https://linux-hardware.org/?probe=94b9b057b4
 

# Projects
* Make sure our logger works
* SPD output - can we get memory temperature?
* RyzenAdj - see what we can get for tuning
* fan-control - I2C or ACPI?


# DUMP
https://raw.githubusercontent.com/wiki/lhl/linuxlaptops/Mechrevo%20Code%2001%20(TongFang%20PF5NU1G)%20Information%208009025fdefc40118ab0ea973e7e0988/TongFang%20EC%20and%20WMI%20Stuff%20298187ff605a4d20a09658bec918cbf9.md


https://www.reddit.com/r/MiniPCs/comments/129x0mm/minisforum_um_series_fixes_megathread/

https://www.flashrom.org/Flashrom

Fans
https://askubuntu.com/questions/1145968/how-to-see-all-my-fans-in-sensors
https://forum.manjaro.org/t/asus-zenbook-um3402ya-fan-doesnt-work-at-all/137612
https://wiki.gentoo.org/wiki/Fan_speed_control/lm_sensors%27_fancontrol
https://askubuntu.com/questions/22108/how-to-control-fan-speed

https://absolutelybaching.com/minisforum-um250-thermals/

https://itsfoss.com/coolero/

https://github.com/lm-sensors/lm-sensors/issues/154
https://github.com/t-8ch/linux-gigabyte-wmi-driver

FE: https://github.com/Rem0o/FanControl.Releases/tree/master

HW Support
https://github.com/LibreHardwareMonitor/LibreHardwareMonitor
https://github.com/falahati/NvAPIWrapper

Framework Fan Control
https://community.frame.work/t/changing-the-fan-temperture-points-with-ectool/17355
https://www.howett.net/posts/2021-12-framework-ec/



# Arch


# Environment
```
paru -S atuin starship
```
## Utils
```
paru -S btop dstat htop
paru -S git-lfs
paru -S lsof
paru -S wget
```

## GPU

```
# Vulkan
paru -S vulkan-radeon amdvlk

paru -S opencl-headers opencl-clhpp

paru -S opencl-amd

# supports AMD APUs but not gfx1103/gfx1103_r1?
# paru -S opencl-clover-mesa

# rusticl is faster and maintained but doesn't support AMD?
# paru -S opencl-rusticl-mesa

paru -S clblast-git
```

## GUI
```
paru -S gnome gnome-extras
paru -S mpv vlc
```


conda init fish