# Mechrevo Code 01 Hardware Output Logs

# boot

```
-- Logs begin at Sun 2020-07-19 16:07:57 JST, end at Sun 2020-07-19 20:48:04 JST. --
Jul 19 16:47:21 code01 kernel: Linux version 5.7.9-arch1-1 (linux@archlinux) (gcc version 10.1.0 (GCC), GNU ld (GNU Binutils) 2.34.0) #1 SMP PREEMPT Thu, 16 Jul 2020 19:34:49 +0000
Jul 19 16:47:21 code01 kernel: Command line: initrd=\amd-ucode.img initrd=\intel-ucode.img initrd=\initramfs-linux.img root=/dev/nvme0n1p2 rw
Jul 19 16:47:21 code01 kernel: KERNEL supported cpus:
Jul 19 16:47:21 code01 kernel:   Intel GenuineIntel
Jul 19 16:47:21 code01 kernel:   AMD AuthenticAMD
Jul 19 16:47:21 code01 kernel:   Hygon HygonGenuine
Jul 19 16:47:21 code01 kernel:   Centaur CentaurHauls
Jul 19 16:47:21 code01 kernel:   zhaoxin   Shanghai  
Jul 19 16:47:21 code01 kernel: x86/fpu: Supporting XSAVE feature 0x001: 'x87 floating point registers'
Jul 19 16:47:21 code01 kernel: x86/fpu: Supporting XSAVE feature 0x002: 'SSE registers'
Jul 19 16:47:21 code01 kernel: x86/fpu: Supporting XSAVE feature 0x004: 'AVX registers'
Jul 19 16:47:21 code01 kernel: x86/fpu: xstate_offset[2]:  576, xstate_sizes[2]:  256
Jul 19 16:47:21 code01 kernel: x86/fpu: Enabled xstate features 0x7, context size is 832 bytes, using 'compacted' format.
Jul 19 16:47:21 code01 kernel: BIOS-provided physical RAM map:
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x0000000000000000-0x000000000009ffff] usable
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000000a0000-0x00000000000fffff] reserved
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x0000000000100000-0x0000000009bfefff] usable
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x0000000009bff000-0x0000000009ffffff] reserved
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x000000000a000000-0x000000000a1fffff] usable
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x000000000a200000-0x000000000a20cfff] ACPI NVS
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x000000000a20d000-0x00000000cb1dffff] usable
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000cb1e0000-0x00000000cc6fcfff] reserved
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000cc6fd000-0x00000000cc6fdfff] ACPI data
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000cc6fe000-0x00000000cc6fefff] reserved
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000cc6ff000-0x00000000cc74afff] ACPI data
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000cc74b000-0x00000000cc98bfff] ACPI NVS
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000cc98c000-0x00000000cd1fefff] reserved
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000cd1ff000-0x00000000cdffffff] usable
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000ce000000-0x00000000cfffffff] reserved
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000f0000000-0x00000000f7ffffff] reserved
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x00000000fd000000-0x00000000ffffffff] reserved
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x0000000100000000-0x000000040f33ffff] usable
Jul 19 16:47:21 code01 kernel: BIOS-e820: [mem 0x000000040f340000-0x00000004501fffff] reserved
Jul 19 16:47:21 code01 kernel: NX (Execute Disable) protection: active
Jul 19 16:47:21 code01 kernel: e820: update [mem 0xc84e5018-0xc84f3057] usable ==> usable
Jul 19 16:47:21 code01 kernel: e820: update [mem 0xc84e5018-0xc84f3057] usable ==> usable
Jul 19 16:47:21 code01 kernel: e820: update [mem 0xc7f6f018-0xc7f7c457] usable ==> usable
Jul 19 16:47:21 code01 kernel: e820: update [mem 0xc7f6f018-0xc7f7c457] usable ==> usable
Jul 19 16:47:21 code01 kernel: extended physical RAM map:
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x0000000000000000-0x000000000009ffff] usable
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000000a0000-0x00000000000fffff] reserved
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x0000000000100000-0x0000000009bfefff] usable
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x0000000009bff000-0x0000000009ffffff] reserved
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x000000000a000000-0x000000000a1fffff] usable
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x000000000a200000-0x000000000a20cfff] ACPI NVS
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x000000000a20d000-0x00000000c7f6f017] usable
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000c7f6f018-0x00000000c7f7c457] usable
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000c7f7c458-0x00000000c84e5017] usable
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000c84e5018-0x00000000c84f3057] usable
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000c84f3058-0x00000000cb1dffff] usable
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000cb1e0000-0x00000000cc6fcfff] reserved
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000cc6fd000-0x00000000cc6fdfff] ACPI data
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000cc6fe000-0x00000000cc6fefff] reserved
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000cc6ff000-0x00000000cc74afff] ACPI data
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000cc74b000-0x00000000cc98bfff] ACPI NVS
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000cc98c000-0x00000000cd1fefff] reserved
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000cd1ff000-0x00000000cdffffff] usable
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000ce000000-0x00000000cfffffff] reserved
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000f0000000-0x00000000f7ffffff] reserved
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x00000000fd000000-0x00000000ffffffff] reserved
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x0000000100000000-0x000000040f33ffff] usable
Jul 19 16:47:21 code01 kernel: reserve setup_data: [mem 0x000000040f340000-0x00000004501fffff] reserved
Jul 19 16:47:21 code01 kernel: efi: EFI v2.70 by American Megatrends
Jul 19 16:47:21 code01 kernel: efi:  ACPI=0xcc74a000  ACPI 2.0=0xcc74a014  TPMFinalLog=0xcc8d5000  SMBIOS=0xcd018000  SMBIOS 3.0=0xcd017000  MEMATTR=0xc84f4018  ESRT=0xc8595a98  RNG=0xcd04f018  TPMEventLog=0xc84f5018 
Jul 19 16:47:21 code01 kernel: efi: seeding entropy pool
Jul 19 16:47:21 code01 kernel: SMBIOS 3.2.0 present.
Jul 19 16:47:21 code01 kernel: DMI: MECHREVO Code 01 Series PF5NU1G/PF5NU1G, BIOS N.1.05MRO02 06/04/2020
Jul 19 16:47:21 code01 kernel: tsc: Fast TSC calibration using PIT
Jul 19 16:47:21 code01 kernel: tsc: Detected 2894.712 MHz processor
Jul 19 16:47:21 code01 kernel: e820: update [mem 0x00000000-0x00000fff] usable ==> reserved
Jul 19 16:47:21 code01 kernel: e820: remove [mem 0x000a0000-0x000fffff] usable
Jul 19 16:47:21 code01 kernel: last_pfn = 0x40f340 max_arch_pfn = 0x400000000
Jul 19 16:47:21 code01 kernel: MTRR default type: uncachable
Jul 19 16:47:21 code01 kernel: MTRR fixed ranges enabled:
Jul 19 16:47:21 code01 kernel:   00000-9FFFF write-back
Jul 19 16:47:21 code01 kernel:   A0000-DFFFF uncachable
Jul 19 16:47:21 code01 kernel:   E0000-FFFFF write-protect
Jul 19 16:47:21 code01 kernel: MTRR variable ranges enabled:
Jul 19 16:47:21 code01 kernel:   0 base 000000000000 mask FFFF80000000 write-back
Jul 19 16:47:21 code01 kernel:   1 base 000080000000 mask FFFFC0000000 write-back
Jul 19 16:47:21 code01 kernel:   2 base 0000C0000000 mask FFFFF0000000 write-back
Jul 19 16:47:21 code01 kernel:   3 disabled
Jul 19 16:47:21 code01 kernel:   4 disabled
Jul 19 16:47:21 code01 kernel:   5 disabled
Jul 19 16:47:21 code01 kernel:   6 disabled
Jul 19 16:47:21 code01 kernel:   7 disabled
Jul 19 16:47:21 code01 kernel: TOM2: 0000000430000000 aka 17152M
Jul 19 16:47:21 code01 kernel: x86/PAT: Configuration [0-7]: WB  WC  UC- UC  WB  WP  UC- WT  
Jul 19 16:47:21 code01 kernel: e820: update [mem 0xd0000000-0xffffffff] usable ==> reserved
Jul 19 16:47:21 code01 kernel: last_pfn = 0xce000 max_arch_pfn = 0x400000000
Jul 19 16:47:21 code01 kernel: esrt: Reserving ESRT space from 0x00000000c8595a98 to 0x00000000c8595ad0.
Jul 19 16:47:21 code01 kernel: e820: update [mem 0xc8595000-0xc8595fff] usable ==> reserved
Jul 19 16:47:21 code01 kernel: check: Scanning 1 areas for low memory corruption
Jul 19 16:47:21 code01 kernel: Using GB pages for direct mapping
Jul 19 16:47:21 code01 kernel: Secure boot disabled
Jul 19 16:47:21 code01 kernel: RAMDISK: [mem 0x7f0c6000-0x7fce7fff]
Jul 19 16:47:21 code01 kernel: ACPI: Early table checksum verification disabled
Jul 19 16:47:21 code01 kernel: ACPI: RSDP 0x00000000CC74A014 000024 (v02 ALASKA)
Jul 19 16:47:21 code01 kernel: ACPI: XSDT 0x00000000CC749728 0000EC (v01 ALASKA A M I    01072009 AMI  01000013)
Jul 19 16:47:21 code01 kernel: ACPI: FACP 0x00000000CC73D000 000114 (v06 ALASKA A M I    01072009 AMI  00010013)
Jul 19 16:47:21 code01 kernel: ACPI: DSDT 0x00000000CC734000 008660 (v02 ALASKA A M I    01072009 INTL 20120913)
Jul 19 16:47:21 code01 kernel: ACPI: FACS 0x00000000CC8D3000 000040
Jul 19 16:47:21 code01 kernel: ACPI: MSDM 0x00000000CC748000 000055 (v03 ALASKA A M I    01072009 AMI  01000013)
Jul 19 16:47:21 code01 kernel: ACPI: SDEV 0x00000000CC747000 00014E (v01                 00000000 AMI  00000000)
Jul 19 16:47:21 code01 kernel: ACPI: SSDT 0x00000000CC73F000 007216 (v02 AMD    AmdTable 00000002 MSFT 04000000)
Jul 19 16:47:21 code01 kernel: ACPI: IVRS 0x00000000CC73E000 0001A4 (v02 AMD    AmdTable 00000001 AMD  00000000)
Jul 19 16:47:21 code01 kernel: ACPI: FIDT 0x00000000CC733000 00009C (v01 ALASKA A M I    01072009 AMI  00010013)
Jul 19 16:47:21 code01 kernel: ACPI: MCFG 0x00000000CC732000 00003C (v01 ALASKA A M I    01072009 MSFT 00010013)
Jul 19 16:47:21 code01 kernel: ACPI: HPET 0x00000000CC731000 000038 (v01 ALASKA A M I    01072009 AMI  00000005)
Jul 19 16:47:21 code01 kernel: ACPI: SSDT 0x00000000CC730000 000228 (v01 AMD    STD3     00000001 INTL 20120913)
Jul 19 16:47:21 code01 kernel: ACPI: VFCT 0x00000000CC722000 00D484 (v01 ALASKA A M I    00000001 AMD  31504F47)
Jul 19 16:47:21 code01 kernel: ACPI: BGRT 0x00000000CC721000 000038 (v01 ALASKA A M I    01072009 AMI  00010013)
Jul 19 16:47:21 code01 kernel: ACPI: TPM2 0x00000000CC720000 00004C (v04 ALASKA A M I    00000001 AMI  00000000)
Jul 19 16:47:21 code01 kernel: ACPI: SSDT 0x00000000CC71C000 0039F4 (v01 AMD    AmdTable 00000001 AMD  00000001)
Jul 19 16:47:21 code01 kernel: ACPI: CRAT 0x00000000CC71B000 000F28 (v01 AMD    AmdTable 00000001 AMD  00000001)
Jul 19 16:47:21 code01 kernel: ACPI: CDIT 0x00000000CC71A000 000029 (v01 AMD    AmdTable 00000001 AMD  00000001)
Jul 19 16:47:21 code01 kernel: ACPI: SSDT 0x00000000CC719000 0000B9 (v01 AMD    AmdTable 00000001 INTL 20120913)
Jul 19 16:47:21 code01 kernel: ACPI: SSDT 0x00000000CC718000 00028D (v01 AMD    AmdTable 00000001 INTL 20120913)
Jul 19 16:47:21 code01 kernel: ACPI: SSDT 0x00000000CC717000 000C78 (v01 AMD    AmdTable 00000001 INTL 20120913)
Jul 19 16:47:21 code01 kernel: ACPI: SSDT 0x00000000CC715000 0010A5 (v01 AMD    AmdTable 00000001 INTL 20120913)
Jul 19 16:47:21 code01 kernel: ACPI: SSDT 0x00000000CC711000 0030C8 (v01 AMD    AmdTable 00000001 INTL 20120913)
Jul 19 16:47:21 code01 kernel: ACPI: WSMT 0x00000000CC710000 000028 (v01 ALASKA A M I    01072009 AMI  00010013)
Jul 19 16:47:21 code01 kernel: ACPI: APIC 0x00000000CC70F000 0000DE (v03 ALASKA A M I    01072009 AMI  00010013)
Jul 19 16:47:21 code01 kernel: ACPI: SSDT 0x00000000CC70E000 00007D (v01 AMD    AmdTable 00000001 INTL 20120913)
Jul 19 16:47:21 code01 kernel: ACPI: SSDT 0x00000000CC70D000 000517 (v01 AMD    AmdTable 00000001 INTL 20120913)
Jul 19 16:47:21 code01 kernel: ACPI: FPDT 0x00000000CC70C000 000044 (v01 ALASKA A M I    01072009 AMI  01000013)
Jul 19 16:47:21 code01 kernel: ACPI: Local APIC address 0xfee00000
Jul 19 16:47:21 code01 kernel: No NUMA configuration found
Jul 19 16:47:21 code01 kernel: Faking a node at [mem 0x0000000000000000-0x000000040f33ffff]
Jul 19 16:47:21 code01 kernel: NODE_DATA(0) allocated [mem 0x40f33c000-0x40f33ffff]
Jul 19 16:47:21 code01 kernel: Zone ranges:
Jul 19 16:47:21 code01 kernel:   DMA      [mem 0x0000000000001000-0x0000000000ffffff]
Jul 19 16:47:21 code01 kernel:   DMA32    [mem 0x0000000001000000-0x00000000ffffffff]
Jul 19 16:47:21 code01 kernel:   Normal   [mem 0x0000000100000000-0x000000040f33ffff]
Jul 19 16:47:21 code01 kernel:   Device   empty
Jul 19 16:47:21 code01 kernel: Movable zone start for each node
Jul 19 16:47:21 code01 kernel: Early memory node ranges
Jul 19 16:47:21 code01 kernel:   node   0: [mem 0x0000000000001000-0x000000000009ffff]
Jul 19 16:47:21 code01 kernel:   node   0: [mem 0x0000000000100000-0x0000000009bfefff]
Jul 19 16:47:21 code01 kernel:   node   0: [mem 0x000000000a000000-0x000000000a1fffff]
Jul 19 16:47:21 code01 kernel:   node   0: [mem 0x000000000a20d000-0x00000000cb1dffff]
Jul 19 16:47:21 code01 kernel:   node   0: [mem 0x00000000cd1ff000-0x00000000cdffffff]
Jul 19 16:47:21 code01 kernel:   node   0: [mem 0x0000000100000000-0x000000040f33ffff]
Jul 19 16:47:21 code01 kernel: Zeroed struct page in unavailable ranges: 20814 pages
Jul 19 16:47:21 code01 kernel: Initmem setup node 0 [mem 0x0000000000001000-0x000000040f33ffff]
Jul 19 16:47:21 code01 kernel: On node 0 totalpages: 4042418
Jul 19 16:47:21 code01 kernel:   DMA zone: 64 pages used for memmap
Jul 19 16:47:21 code01 kernel:   DMA zone: 25 pages reserved
Jul 19 16:47:21 code01 kernel:   DMA zone: 3999 pages, LIFO batch:0
Jul 19 16:47:21 code01 kernel:   DMA32 zone: 12976 pages used for memmap
Jul 19 16:47:21 code01 kernel:   DMA32 zone: 830419 pages, LIFO batch:63
Jul 19 16:47:21 code01 kernel:   Normal zone: 50125 pages used for memmap
Jul 19 16:47:21 code01 kernel:   Normal zone: 3208000 pages, LIFO batch:63
Jul 19 16:47:21 code01 kernel: ACPI: PM-Timer IO Port: 0x808
Jul 19 16:47:21 code01 kernel: ACPI: Local APIC address 0xfee00000
Jul 19 16:47:21 code01 kernel: ACPI: LAPIC_NMI (acpi_id[0xff] high edge lint[0x1])
Jul 19 16:47:21 code01 kernel: IOAPIC[0]: apic_id 17, version 33, address 0xfec00000, GSI 0-23
Jul 19 16:47:21 code01 kernel: IOAPIC[1]: apic_id 18, version 33, address 0xfec01000, GSI 24-55
Jul 19 16:47:21 code01 kernel: ACPI: INT_SRC_OVR (bus 0 bus_irq 0 global_irq 2 dfl dfl)
Jul 19 16:47:21 code01 kernel: ACPI: INT_SRC_OVR (bus 0 bus_irq 9 global_irq 9 low level)
Jul 19 16:47:21 code01 kernel: ACPI: IRQ0 used by override.
Jul 19 16:47:21 code01 kernel: ACPI: IRQ9 used by override.
Jul 19 16:47:21 code01 kernel: Using ACPI (MADT) for SMP configuration information
Jul 19 16:47:21 code01 kernel: ACPI: HPET id: 0x10228201 base: 0xfed00000
Jul 19 16:47:21 code01 kernel: e820: update [mem 0xc8419000-0xc84e2fff] usable ==> reserved
Jul 19 16:47:21 code01 kernel: smpboot: Allowing 16 CPUs, 0 hotplug CPUs
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0x00000000-0x00000fff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0x000a0000-0x000fffff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0x09bff000-0x09ffffff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0x0a200000-0x0a20cfff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xc7f6f000-0xc7f6ffff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xc7f7c000-0xc7f7cfff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xc8419000-0xc84e2fff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xc84e5000-0xc84e5fff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xc84f3000-0xc84f3fff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xc8595000-0xc8595fff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xcb1e0000-0xcc6fcfff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xcc6fd000-0xcc6fdfff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xcc6fe000-0xcc6fefff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xcc6ff000-0xcc74afff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xcc74b000-0xcc98bfff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xcc98c000-0xcd1fefff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xce000000-0xcfffffff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xd0000000-0xefffffff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xf0000000-0xf7ffffff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xf8000000-0xfcffffff]
Jul 19 16:47:21 code01 kernel: PM: hibernation: Registered nosave memory: [mem 0xfd000000-0xffffffff]
Jul 19 16:47:21 code01 kernel: [mem 0xd0000000-0xefffffff] available for PCI devices
Jul 19 16:47:21 code01 kernel: Booting paravirtualized kernel on bare hardware
Jul 19 16:47:21 code01 kernel: clocksource: refined-jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 6370452778343963 ns
Jul 19 16:47:21 code01 kernel: setup_percpu: NR_CPUS:320 nr_cpumask_bits:320 nr_cpu_ids:16 nr_node_ids:1
Jul 19 16:47:21 code01 kernel: percpu: Embedded 57 pages/cpu s196608 r8192 d28672 u262144
Jul 19 16:47:21 code01 kernel: pcpu-alloc: s196608 r8192 d28672 u262144 alloc=1*2097152
Jul 19 16:47:21 code01 kernel: pcpu-alloc: [0] 00 01 02 03 04 05 06 07 [0] 08 09 10 11 12 13 14 15 
Jul 19 16:47:21 code01 kernel: Built 1 zonelists, mobility grouping on.  Total pages: 3979228
Jul 19 16:47:21 code01 kernel: Policy zone: Normal
Jul 19 16:47:21 code01 kernel: Kernel command line: initrd=\amd-ucode.img initrd=\intel-ucode.img initrd=\initramfs-linux.img root=/dev/nvme0n1p2 rw
Jul 19 16:47:21 code01 kernel: Dentry cache hash table entries: 2097152 (order: 12, 16777216 bytes, linear)
Jul 19 16:47:21 code01 kernel: Inode-cache hash table entries: 1048576 (order: 11, 8388608 bytes, linear)
Jul 19 16:47:21 code01 kernel: mem auto-init: stack:byref_all, heap alloc:on, heap free:off
Jul 19 16:47:21 code01 kernel: Memory: 15711200K/16169672K available (12291K kernel code, 1461K rwdata, 7816K rodata, 1636K init, 3116K bss, 458472K reserved, 0K cma-reserved)
Jul 19 16:47:21 code01 kernel: random: get_random_u64 called from __kmem_cache_create+0x3e/0x600 with crng_init=0
Jul 19 16:47:21 code01 kernel: SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=16, Nodes=1
Jul 19 16:47:21 code01 kernel: ftrace: allocating 39713 entries in 156 pages
Jul 19 16:47:21 code01 kernel: ftrace: allocated 156 pages with 4 groups
Jul 19 16:47:21 code01 kernel: rcu: Preemptible hierarchical RCU implementation.
Jul 19 16:47:21 code01 kernel: rcu:         RCU dyntick-idle grace-period acceleration is enabled.
Jul 19 16:47:21 code01 kernel: rcu:         RCU restricting CPUs from NR_CPUS=320 to nr_cpu_ids=16.
Jul 19 16:47:21 code01 kernel: rcu:         RCU priority boosting: priority 1 delay 500 ms.
Jul 19 16:47:21 code01 kernel:         Tasks RCU enabled.
Jul 19 16:47:21 code01 kernel: rcu: RCU calculated value of scheduler-enlistment delay is 30 jiffies.
Jul 19 16:47:21 code01 kernel: rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=16
Jul 19 16:47:21 code01 kernel: NR_IRQS: 20736, nr_irqs: 1096, preallocated irqs: 16
Jul 19 16:47:21 code01 kernel: Console: colour dummy device 80x25
Jul 19 16:47:21 code01 kernel: printk: console [tty0] enabled
Jul 19 16:47:21 code01 kernel: ACPI: Core revision 20200326
Jul 19 16:47:21 code01 kernel: clocksource: hpet: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 133484873504 ns
Jul 19 16:47:21 code01 kernel: APIC: Switch to symmetric I/O mode setup
Jul 19 16:47:21 code01 kernel: AMD-Vi: ivrs, add hid:AMDI0020, uid:\_SB.FUR0, rdevid:160
Jul 19 16:47:21 code01 kernel: AMD-Vi: ivrs, add hid:AMDI0020, uid:\_SB.FUR1, rdevid:160
Jul 19 16:47:21 code01 kernel: AMD-Vi: ivrs, add hid:AMDI0020, uid:\_SB.FUR2, rdevid:160
Jul 19 16:47:21 code01 kernel: AMD-Vi: ivrs, add hid:AMDI0020, uid:\_SB.FUR3, rdevid:160
Jul 19 16:47:21 code01 kernel: Switched APIC routing to physical flat.
Jul 19 16:47:21 code01 kernel: ..TIMER: vector=0x30 apic1=0 pin1=2 apic2=-1 pin2=-1
Jul 19 16:47:21 code01 kernel: clocksource: tsc-early: mask: 0xffffffffffffffff max_cycles: 0x29b9bfe8066, max_idle_ns: 440795302207 ns
Jul 19 16:47:21 code01 kernel: Calibrating delay loop (skipped), value calculated using timer frequency.. 5791.65 BogoMIPS (lpj=9649040)
Jul 19 16:47:21 code01 kernel: pid_max: default: 32768 minimum: 301
Jul 19 16:47:21 code01 kernel: LSM: Security Framework initializing
Jul 19 16:47:21 code01 kernel: Yama: becoming mindful.
Jul 19 16:47:21 code01 kernel: Mount-cache hash table entries: 32768 (order: 6, 262144 bytes, linear)
Jul 19 16:47:21 code01 kernel: Mountpoint-cache hash table entries: 32768 (order: 6, 262144 bytes, linear)
Jul 19 16:47:21 code01 kernel: x86/cpu: User Mode Instruction Prevention (UMIP) activated
Jul 19 16:47:21 code01 kernel: LVT offset 1 assigned for vector 0xf9
Jul 19 16:47:21 code01 kernel: LVT offset 2 assigned for vector 0xf4
Jul 19 16:47:21 code01 kernel: Last level iTLB entries: 4KB 1024, 2MB 1024, 4MB 512
Jul 19 16:47:21 code01 kernel: Last level dTLB entries: 4KB 2048, 2MB 2048, 4MB 1024, 1GB 0
Jul 19 16:47:21 code01 kernel: Spectre V1 : Mitigation: usercopy/swapgs barriers and __user pointer sanitization
Jul 19 16:47:21 code01 kernel: Spectre V2 : Mitigation: Full AMD retpoline
Jul 19 16:47:21 code01 kernel: Spectre V2 : Spectre v2 / SpectreRSB mitigation: Filling RSB on context switch
Jul 19 16:47:21 code01 kernel: Spectre V2 : Enabling Restricted Speculation for firmware calls
Jul 19 16:47:21 code01 kernel: Spectre V2 : mitigation: Enabling conditional Indirect Branch Prediction Barrier
Jul 19 16:47:21 code01 kernel: Spectre V2 : User space: Mitigation: STIBP via seccomp and prctl
Jul 19 16:47:21 code01 kernel: Speculative Store Bypass: Mitigation: Speculative Store Bypass disabled via prctl and seccomp
Jul 19 16:47:21 code01 kernel: Freeing SMP alternatives memory: 32K
Jul 19 16:47:21 code01 kernel: smpboot: CPU0: AMD Ryzen 7 4800H with Radeon Graphics (family: 0x17, model: 0x60, stepping: 0x1)
Jul 19 16:47:21 code01 kernel: Performance Events: Fam17h+ core perfctr, AMD PMU driver.
Jul 19 16:47:21 code01 kernel: ... version:                0
Jul 19 16:47:21 code01 kernel: ... bit width:              48
Jul 19 16:47:21 code01 kernel: ... generic registers:      6
Jul 19 16:47:21 code01 kernel: ... value mask:             0000ffffffffffff
Jul 19 16:47:21 code01 kernel: ... max period:             00007fffffffffff
Jul 19 16:47:21 code01 kernel: ... fixed-purpose events:   0
Jul 19 16:47:21 code01 kernel: ... event mask:             000000000000003f
Jul 19 16:47:21 code01 kernel: rcu: Hierarchical SRCU implementation.
Jul 19 16:47:21 code01 kernel: NMI watchdog: Enabled. Permanently consumes one hw-PMU counter.
Jul 19 16:47:21 code01 kernel: smp: Bringing up secondary CPUs ...
Jul 19 16:47:21 code01 kernel: x86: Booting SMP configuration:
Jul 19 16:47:21 code01 kernel: .... node  #0, CPUs:        #1  #2  #3  #4  #5  #6  #7  #8
Jul 19 16:47:21 code01 kernel: TSC synchronization [CPU#0 -> CPU#8]:
Jul 19 16:47:21 code01 kernel: Measured 4727 cycles TSC warp between CPUs, turning off TSC clock.
Jul 19 16:47:21 code01 kernel: tsc: Marking TSC unstable due to check_tsc_sync_source failed
Jul 19 16:47:21 code01 kernel:   #9 #10 #11 #12 #13 #14 #15
Jul 19 16:47:21 code01 kernel: smp: Brought up 1 node, 16 CPUs
Jul 19 16:47:21 code01 kernel: smpboot: Max logical packages: 1
Jul 19 16:47:21 code01 kernel: smpboot: Total of 16 processors activated (92667.40 BogoMIPS)
Jul 19 16:47:21 code01 kernel: devtmpfs: initialized
Jul 19 16:47:21 code01 kernel: x86/mm: Memory block size: 128MB
Jul 19 16:47:21 code01 kernel: PM: Registering ACPI NVS region [mem 0x0a200000-0x0a20cfff] (53248 bytes)
Jul 19 16:47:21 code01 kernel: PM: Registering ACPI NVS region [mem 0xcc74b000-0xcc98bfff] (2363392 bytes)
Jul 19 16:47:21 code01 kernel: clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 6370867519511994 ns
Jul 19 16:47:21 code01 kernel: futex hash table entries: 4096 (order: 6, 262144 bytes, linear)
Jul 19 16:47:21 code01 kernel: pinctrl core: initialized pinctrl subsystem
Jul 19 16:47:21 code01 kernel: PM: RTC time: 07:47:20, date: 2020-07-19
Jul 19 16:47:21 code01 kernel: thermal_sys: Registered thermal governor 'fair_share'
Jul 19 16:47:21 code01 kernel: thermal_sys: Registered thermal governor 'bang_bang'
Jul 19 16:47:21 code01 kernel: thermal_sys: Registered thermal governor 'step_wise'
Jul 19 16:47:21 code01 kernel: thermal_sys: Registered thermal governor 'user_space'
Jul 19 16:47:21 code01 kernel: thermal_sys: Registered thermal governor 'power_allocator'
Jul 19 16:47:21 code01 kernel: NET: Registered protocol family 16
Jul 19 16:47:21 code01 kernel: audit: initializing netlink subsys (disabled)
Jul 19 16:47:21 code01 kernel: audit: type=2000 audit(1595144840.153:1): state=initialized audit_enabled=0 res=1
Jul 19 16:47:21 code01 kernel: cpuidle: using governor ladder
Jul 19 16:47:21 code01 kernel: cpuidle: using governor menu
Jul 19 16:47:21 code01 kernel: ACPI: bus type PCI registered
Jul 19 16:47:21 code01 kernel: acpiphp: ACPI Hot Plug PCI Controller Driver version: 0.5
Jul 19 16:47:21 code01 kernel: PCI: MMCONFIG for domain 0000 [bus 00-7f] at [mem 0xf0000000-0xf7ffffff] (base 0xf0000000)
Jul 19 16:47:21 code01 kernel: PCI: MMCONFIG at [mem 0xf0000000-0xf7ffffff] reserved in E820
Jul 19 16:47:21 code01 kernel: PCI: Using configuration type 1 for base access
Jul 19 16:47:21 code01 kernel: HugeTLB registered 1.00 GiB page size, pre-allocated 0 pages
Jul 19 16:47:21 code01 kernel: HugeTLB registered 2.00 MiB page size, pre-allocated 0 pages
Jul 19 16:47:21 code01 kernel: ACPI: Added _OSI(Module Device)
Jul 19 16:47:21 code01 kernel: ACPI: Added _OSI(Processor Device)
Jul 19 16:47:21 code01 kernel: ACPI: Added _OSI(3.0 _SCP Extensions)
Jul 19 16:47:21 code01 kernel: ACPI: Added _OSI(Processor Aggregator Device)
Jul 19 16:47:21 code01 kernel: ACPI: Added _OSI(Linux-Dell-Video)
Jul 19 16:47:21 code01 kernel: ACPI: Added _OSI(Linux-Lenovo-NV-HDMI-Audio)
Jul 19 16:47:21 code01 kernel: ACPI: Added _OSI(Linux-HPI-Hybrid-Graphics)
Jul 19 16:47:21 code01 kernel: ACPI BIOS Error (bug): Failure creating named object [\SMIB], AE_ALREADY_EXISTS (20200326/dsfield-634)
Jul 19 16:47:21 code01 kernel: fbcon: Taking over console
Jul 19 16:47:21 code01 kernel: ACPI Warning: NsLookup: Type mismatch on SMIB (Integer), searching for (RegionField) (20200326/nsaccess-697)
Jul 19 16:47:21 code01 kernel: ACPI BIOS Error (bug): Could not resolve symbol [\_SB.PCI0.GPP4.WLAN], AE_NOT_FOUND (20200326/dswload2-162)
Jul 19 16:47:21 code01 kernel: ACPI Error: AE_NOT_FOUND, During name lookup/catalog (20200326/psobject-220)
Jul 19 16:47:21 code01 kernel: ACPI: Skipping parse of AML opcode: Scope (0x0010)
Jul 19 16:47:21 code01 kernel: ACPI: 11 ACPI AML tables successfully acquired and loaded
Jul 19 16:47:21 code01 kernel: ACPI: [Firmware Bug]: BIOS _OSI(Linux) query ignored
Jul 19 16:47:21 code01 kernel: ACPI: EC: EC started
Jul 19 16:47:21 code01 kernel: ACPI: EC: interrupt blocked
Jul 19 16:47:21 code01 kernel: ACPI: EC: EC_CMD/EC_SC=0x66, EC_DATA=0x62
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PCI0.SBRG.EC0_: Boot DSDT EC used to handle transactions
Jul 19 16:47:21 code01 kernel: ACPI: Interpreter enabled
Jul 19 16:47:21 code01 kernel: ACPI: (supports S0 S3 S4 S5)
Jul 19 16:47:21 code01 kernel: ACPI: Using IOAPIC for interrupt routing
Jul 19 16:47:21 code01 kernel: PCI: Using host bridge windows from ACPI; if necessary, use "pci=nocrs" and report a bug
Jul 19 16:47:21 code01 kernel: ACPI: Enabled 4 GPEs in block 00 to 1F
Jul 19 16:47:21 code01 kernel: ACPI: Power Resource [P0S0] (on)
Jul 19 16:47:21 code01 kernel: ACPI: Power Resource [P3S0] (on)
Jul 19 16:47:21 code01 kernel: ACPI: Power Resource [P0S1] (on)
Jul 19 16:47:21 code01 kernel: ACPI: Power Resource [P3S1] (on)
Jul 19 16:47:21 code01 kernel: ACPI: Power Resource [PRWL] (on)
Jul 19 16:47:21 code01 kernel: ACPI: PCI Root Bridge [PCI0] (domain 0000 [bus 00-ff])
Jul 19 16:47:21 code01 kernel: acpi PNP0A08:00: _OSC: OS supports [ExtendedConfig ASPM ClockPM Segments MSI EDR HPX-Type3]
Jul 19 16:47:21 code01 kernel: acpi PNP0A08:00: _OSC: platform does not support [SHPCHotplug LTR DPC]
Jul 19 16:47:21 code01 kernel: acpi PNP0A08:00: _OSC: OS now controls [PCIeHotplug PME AER PCIeCapability]
Jul 19 16:47:21 code01 kernel: acpi PNP0A08:00: [Firmware Info]: MMCONFIG for domain 0000 [bus 00-7f] only partially covers this bridge
Jul 19 16:47:21 code01 kernel: PCI host bridge to bus 0000:00
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: root bus resource [io  0x0000-0x03af window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: root bus resource [io  0x03e0-0x0cf7 window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: root bus resource [io  0x03b0-0x03df window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: root bus resource [io  0x0d00-0xffff window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: root bus resource [mem 0x000a0000-0x000bffff window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: root bus resource [mem 0x000c0000-0x000dffff window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: root bus resource [mem 0xd0000000-0xfebfffff window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: root bus resource [mem 0xfee00000-0xffffffff window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: root bus resource [bus 00-ff]
Jul 19 16:47:21 code01 kernel: pci 0000:00:00.0: [1022:1630] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:00.2: [1022:1631] type 00 class 0x080600
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.0: [1022:1632] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.2: [1022:1634] type 01 class 0x060400
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.2: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.2: PME# supported from D0 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.3: [1022:1634] type 01 class 0x060400
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.3: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.3: PME# supported from D0 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:00:02.0: [1022:1632] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:02.4: [1022:1634] type 01 class 0x060400
Jul 19 16:47:21 code01 kernel: pci 0000:00:02.4: PME# supported from D0 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.0: [1022:1632] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1: [1022:1635] type 01 class 0x060400
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1: PME# supported from D0 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.2: [1022:1635] type 01 class 0x060400
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.2: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.2: PME# supported from D0 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:00:14.0: [1022:790b] type 00 class 0x0c0500
Jul 19 16:47:21 code01 kernel: pci 0000:00:14.3: [1022:790e] type 00 class 0x060100
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.0: [1022:1448] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.1: [1022:1449] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.2: [1022:144a] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.3: [1022:144b] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.4: [1022:144c] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.5: [1022:144d] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.6: [1022:144e] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.7: [1022:144f] type 00 class 0x060000
Jul 19 16:47:21 code01 kernel: pci 0000:01:00.0: [8086:2723] type 00 class 0x028000
Jul 19 16:47:21 code01 kernel: pci 0000:01:00.0: reg 0x10: [mem 0xfea00000-0xfea03fff 64bit]
Jul 19 16:47:21 code01 kernel: pci 0000:01:00.0: PME# supported from D0 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.2: PCI bridge to [bus 01]
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.2:   bridge window [mem 0xfea00000-0xfeafffff]
Jul 19 16:47:21 code01 kernel: pci 0000:02:00.0: [10ec:8168] type 00 class 0x020000
Jul 19 16:47:21 code01 kernel: pci 0000:02:00.0: reg 0x10: [io  0xf000-0xf0ff]
Jul 19 16:47:21 code01 kernel: pci 0000:02:00.0: reg 0x18: [mem 0xfe904000-0xfe904fff 64bit]
Jul 19 16:47:21 code01 kernel: pci 0000:02:00.0: reg 0x20: [mem 0xfe900000-0xfe903fff 64bit]
Jul 19 16:47:21 code01 kernel: pci 0000:02:00.0: supports D1 D2
Jul 19 16:47:21 code01 kernel: pci 0000:02:00.0: PME# supported from D0 D1 D2 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.3: PCI bridge to [bus 02]
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.3:   bridge window [io  0xf000-0xffff]
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.3:   bridge window [mem 0xfe900000-0xfe9fffff]
Jul 19 16:47:21 code01 kernel: pci 0000:03:00.0: [1987:5013] type 00 class 0x010802
Jul 19 16:47:21 code01 kernel: pci 0000:03:00.0: reg 0x10: [mem 0xfe800000-0xfe803fff 64bit]
Jul 19 16:47:21 code01 kernel: pci 0000:00:02.4: PCI bridge to [bus 03]
Jul 19 16:47:21 code01 kernel: pci 0000:00:02.4:   bridge window [mem 0xfe800000-0xfe8fffff]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: [1002:1636] type 00 class 0x030000
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: reg 0x10: [mem 0xd0000000-0xdfffffff 64bit pref]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: reg 0x18: [mem 0xe0000000-0xe01fffff 64bit pref]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: reg 0x20: [io  0xe000-0xe0ff]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: reg 0x24: [mem 0xfe600000-0xfe67ffff]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: BAR 0: assigned to efifb
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: PME# supported from D1 D2 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.1: [1002:1637] type 00 class 0x040300
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.1: reg 0x10: [mem 0xfe6c8000-0xfe6cbfff]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.1: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.1: PME# supported from D1 D2 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.2: [1022:15df] type 00 class 0x108000
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.2: reg 0x18: [mem 0xfe500000-0xfe5fffff]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.2: reg 0x24: [mem 0xfe6cc000-0xfe6cdfff]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.2: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.3: [1022:1639] type 00 class 0x0c0330
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.3: reg 0x10: [mem 0xfe400000-0xfe4fffff 64bit]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.3: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.3: PME# supported from D0 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.4: [1022:1639] type 00 class 0x0c0330
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.4: reg 0x10: [mem 0xfe300000-0xfe3fffff 64bit]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.4: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.4: PME# supported from D0 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.5: [1022:15e2] type 00 class 0x048000
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.5: reg 0x10: [mem 0xfe680000-0xfe6bffff]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.5: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.5: PME# supported from D0 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.6: [1022:15e3] type 00 class 0x040300
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.6: reg 0x10: [mem 0xfe6c0000-0xfe6c7fff]
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.6: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.6: PME# supported from D0 D3hot D3cold
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1: PCI bridge to [bus 04]
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1:   bridge window [io  0xe000-0xefff]
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1:   bridge window [mem 0xfe300000-0xfe6fffff]
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1:   bridge window [mem 0xd0000000-0xe01fffff 64bit pref]
Jul 19 16:47:21 code01 kernel: pci 0000:05:00.0: [1022:7901] type 00 class 0x010601
Jul 19 16:47:21 code01 kernel: pci 0000:05:00.0: reg 0x24: [mem 0xfe701000-0xfe7017ff]
Jul 19 16:47:21 code01 kernel: pci 0000:05:00.0: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:05:00.1: [1022:7901] type 00 class 0x010601
Jul 19 16:47:21 code01 kernel: pci 0000:05:00.1: reg 0x24: [mem 0xfe700000-0xfe7007ff]
Jul 19 16:47:21 code01 kernel: pci 0000:05:00.1: enabling Extended Tags
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.2: PCI bridge to [bus 05]
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.2:   bridge window [mem 0xfe700000-0xfe7fffff]
Jul 19 16:47:21 code01 kernel: ACPI: PCI Interrupt Link [LNKA] (IRQs 4 5 7 10 11 14 15) *0
Jul 19 16:47:21 code01 kernel: ACPI: PCI Interrupt Link [LNKB] (IRQs 4 5 7 10 11 14 15) *0
Jul 19 16:47:21 code01 kernel: ACPI: PCI Interrupt Link [LNKC] (IRQs 4 5 7 10 11 14 15) *0
Jul 19 16:47:21 code01 kernel: ACPI: PCI Interrupt Link [LNKD] (IRQs 4 5 7 10 11 14 15) *0
Jul 19 16:47:21 code01 kernel: ACPI: PCI Interrupt Link [LNKE] (IRQs 4 5 7 10 11 14 15) *0
Jul 19 16:47:21 code01 kernel: ACPI: PCI Interrupt Link [LNKF] (IRQs 4 5 7 10 11 14 15) *0
Jul 19 16:47:21 code01 kernel: ACPI: PCI Interrupt Link [LNKG] (IRQs 4 5 7 10 11 14 15) *0
Jul 19 16:47:21 code01 kernel: ACPI: PCI Interrupt Link [LNKH] (IRQs 4 5 7 10 11 14 15) *0
Jul 19 16:47:21 code01 kernel: ACPI: EC: interrupt unblocked
Jul 19 16:47:21 code01 kernel: ACPI: EC: event unblocked
Jul 19 16:47:21 code01 kernel: ACPI: EC: EC_CMD/EC_SC=0x66, EC_DATA=0x62
Jul 19 16:47:21 code01 kernel: ACPI: EC: GPE=0x3
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PCI0.SBRG.EC0_: Boot DSDT EC initialization complete
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PCI0.SBRG.EC0_: EC: Used to handle transactions and events
Jul 19 16:47:21 code01 kernel: iommu: Default domain type: Translated 
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: vgaarb: VGA device added: decodes=io+mem,owns=none,locks=none
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: vgaarb: bridge control possible
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: vgaarb: setting as boot device
Jul 19 16:47:21 code01 kernel: vgaarb: loaded
Jul 19 16:47:21 code01 kernel: SCSI subsystem initialized
Jul 19 16:47:21 code01 kernel: libata version 3.00 loaded.
Jul 19 16:47:21 code01 kernel: ACPI: bus type USB registered
Jul 19 16:47:21 code01 kernel: usbcore: registered new interface driver usbfs
Jul 19 16:47:21 code01 kernel: usbcore: registered new interface driver hub
Jul 19 16:47:21 code01 kernel: usbcore: registered new device driver usb
Jul 19 16:47:21 code01 kernel: pps_core: LinuxPPS API ver. 1 registered
Jul 19 16:47:21 code01 kernel: pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
Jul 19 16:47:21 code01 kernel: PTP clock support registered
Jul 19 16:47:21 code01 kernel: EDAC MC: Ver: 3.0.0
Jul 19 16:47:21 code01 kernel: Registered efivars operations
Jul 19 16:47:21 code01 kernel: PCI: Using ACPI for IRQ routing
Jul 19 16:47:21 code01 kernel: PCI: pci_cache_line_size set to 64 bytes
Jul 19 16:47:21 code01 kernel: Expanded resource Reserved due to conflict with PCI Bus 0000:00
Jul 19 16:47:21 code01 kernel: e820: reserve RAM buffer [mem 0x09bff000-0x0bffffff]
Jul 19 16:47:21 code01 kernel: e820: reserve RAM buffer [mem 0x0a200000-0x0bffffff]
Jul 19 16:47:21 code01 kernel: e820: reserve RAM buffer [mem 0xc7f6f018-0xc7ffffff]
Jul 19 16:47:21 code01 kernel: e820: reserve RAM buffer [mem 0xc8419000-0xcbffffff]
Jul 19 16:47:21 code01 kernel: e820: reserve RAM buffer [mem 0xc84e5018-0xcbffffff]
Jul 19 16:47:21 code01 kernel: e820: reserve RAM buffer [mem 0xc8595000-0xcbffffff]
Jul 19 16:47:21 code01 kernel: e820: reserve RAM buffer [mem 0xcb1e0000-0xcbffffff]
Jul 19 16:47:21 code01 kernel: e820: reserve RAM buffer [mem 0xce000000-0xcfffffff]
Jul 19 16:47:21 code01 kernel: e820: reserve RAM buffer [mem 0x40f340000-0x40fffffff]
Jul 19 16:47:21 code01 kernel: NetLabel: Initializing
Jul 19 16:47:21 code01 kernel: NetLabel:  domain hash size = 128
Jul 19 16:47:21 code01 kernel: NetLabel:  protocols = UNLABELED CIPSOv4 CALIPSO
Jul 19 16:47:21 code01 kernel: NetLabel:  unlabeled traffic allowed by default
Jul 19 16:47:21 code01 kernel: hpet0: at MMIO 0xfed00000, IRQs 2, 8, 0
Jul 19 16:47:21 code01 kernel: hpet0: 3 comparators, 32-bit 14.318180 MHz counter
Jul 19 16:47:21 code01 kernel: clocksource: Switched to clocksource hpet
Jul 19 16:47:21 code01 kernel: VFS: Disk quotas dquot_6.6.0
Jul 19 16:47:21 code01 kernel: VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
Jul 19 16:47:21 code01 kernel: pnp: PnP ACPI init
Jul 19 16:47:21 code01 kernel: system 00:00: [mem 0xf0000000-0xf7ffffff] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:00: Plug and Play ACPI device, IDs PNP0c01 (active)
Jul 19 16:47:21 code01 kernel: pnp 00:01: Plug and Play ACPI device, IDs PNP0b00 (active)
Jul 19 16:47:21 code01 kernel: pnp 00:02: Plug and Play ACPI device, IDs PNP0303 (active)
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x04d0-0x04d1] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x040b] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x04d6] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0c00-0x0c01] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0c14] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0c50-0x0c51] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0c52] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0c6c] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0c6f] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0cd0-0x0cd1] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0cd2-0x0cd3] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0cd4-0x0cd5] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0cd6-0x0cd7] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0cd8-0x0cdf] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0800-0x089f] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0b00-0x0b0f] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0b20-0x0b3f] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0900-0x090f] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [io  0x0910-0x091f] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [mem 0xfec00000-0xfec00fff] could not be reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [mem 0xfec01000-0xfec01fff] could not be reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [mem 0xfedc0000-0xfedc0fff] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [mem 0xfee00000-0xfee00fff] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [mem 0xfed80000-0xfed8ffff] could not be reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [mem 0xfec10000-0xfec10fff] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: [mem 0xff000000-0xffffffff] has been reserved
Jul 19 16:47:21 code01 kernel: system 00:03: Plug and Play ACPI device, IDs PNP0c02 (active)
Jul 19 16:47:21 code01 kernel: pnp: PnP ACPI: found 4 devices
Jul 19 16:47:21 code01 kernel: clocksource: acpi_pm: mask: 0xffffff max_cycles: 0xffffff, max_idle_ns: 2085701024 ns
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.2: PCI bridge to [bus 01]
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.2:   bridge window [mem 0xfea00000-0xfeafffff]
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.3: PCI bridge to [bus 02]
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.3:   bridge window [io  0xf000-0xffff]
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.3:   bridge window [mem 0xfe900000-0xfe9fffff]
Jul 19 16:47:21 code01 kernel: pci 0000:00:02.4: PCI bridge to [bus 03]
Jul 19 16:47:21 code01 kernel: pci 0000:00:02.4:   bridge window [mem 0xfe800000-0xfe8fffff]
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1: PCI bridge to [bus 04]
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1:   bridge window [io  0xe000-0xefff]
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1:   bridge window [mem 0xfe300000-0xfe6fffff]
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1:   bridge window [mem 0xd0000000-0xe01fffff 64bit pref]
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.2: PCI bridge to [bus 05]
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.2:   bridge window [mem 0xfe700000-0xfe7fffff]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: resource 4 [io  0x0000-0x03af window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: resource 5 [io  0x03e0-0x0cf7 window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: resource 6 [io  0x03b0-0x03df window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: resource 7 [io  0x0d00-0xffff window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: resource 8 [mem 0x000a0000-0x000bffff window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: resource 9 [mem 0x000c0000-0x000dffff window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: resource 10 [mem 0xd0000000-0xfebfffff window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:00: resource 11 [mem 0xfee00000-0xffffffff window]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:01: resource 1 [mem 0xfea00000-0xfeafffff]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:02: resource 0 [io  0xf000-0xffff]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:02: resource 1 [mem 0xfe900000-0xfe9fffff]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:03: resource 1 [mem 0xfe800000-0xfe8fffff]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:04: resource 0 [io  0xe000-0xefff]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:04: resource 1 [mem 0xfe300000-0xfe6fffff]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:04: resource 2 [mem 0xd0000000-0xe01fffff 64bit pref]
Jul 19 16:47:21 code01 kernel: pci_bus 0000:05: resource 1 [mem 0xfe700000-0xfe7fffff]
Jul 19 16:47:21 code01 kernel: NET: Registered protocol family 2
Jul 19 16:47:21 code01 kernel: tcp_listen_portaddr_hash hash table entries: 8192 (order: 5, 131072 bytes, linear)
Jul 19 16:47:21 code01 kernel: TCP established hash table entries: 131072 (order: 8, 1048576 bytes, linear)
Jul 19 16:47:21 code01 kernel: TCP bind hash table entries: 65536 (order: 8, 1048576 bytes, linear)
Jul 19 16:47:21 code01 kernel: TCP: Hash tables configured (established 131072 bind 65536)
Jul 19 16:47:21 code01 kernel: UDP hash table entries: 8192 (order: 6, 262144 bytes, linear)
Jul 19 16:47:21 code01 kernel: UDP-Lite hash table entries: 8192 (order: 6, 262144 bytes, linear)
Jul 19 16:47:21 code01 kernel: NET: Registered protocol family 1
Jul 19 16:47:21 code01 kernel: NET: Registered protocol family 44
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.1: D0 power state depends on 0000:04:00.0
Jul 19 16:47:21 code01 kernel: PCI: CLS 64 bytes, default 64
Jul 19 16:47:21 code01 kernel: Trying to unpack rootfs image as initramfs...
Jul 19 16:47:21 code01 kernel: Freeing initrd memory: 12424K
Jul 19 16:47:21 code01 kernel: pci 0000:00:00.2: AMD-Vi: IOMMU performance counters supported
Jul 19 16:47:21 code01 kernel: pci 0000:00:00.2: can't derive routing for PCI INT A
Jul 19 16:47:21 code01 kernel: pci 0000:00:00.2: PCI INT A: not connected
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.0: Adding to iommu group 0
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.2: Adding to iommu group 1
Jul 19 16:47:21 code01 kernel: pci 0000:00:01.3: Adding to iommu group 2
Jul 19 16:47:21 code01 kernel: pci 0000:00:02.0: Adding to iommu group 3
Jul 19 16:47:21 code01 kernel: pci 0000:00:02.4: Adding to iommu group 4
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.0: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.1: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:00:08.2: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:00:14.0: Adding to iommu group 6
Jul 19 16:47:21 code01 kernel: pci 0000:00:14.3: Adding to iommu group 6
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.0: Adding to iommu group 7
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.1: Adding to iommu group 7
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.2: Adding to iommu group 7
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.3: Adding to iommu group 7
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.4: Adding to iommu group 7
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.5: Adding to iommu group 7
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.6: Adding to iommu group 7
Jul 19 16:47:21 code01 kernel: pci 0000:00:18.7: Adding to iommu group 7
Jul 19 16:47:21 code01 kernel: pci 0000:01:00.0: Adding to iommu group 8
Jul 19 16:47:21 code01 kernel: pci 0000:02:00.0: Adding to iommu group 9
Jul 19 16:47:21 code01 kernel: pci 0000:03:00.0: Adding to iommu group 10
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.0: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.1: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.2: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.3: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.4: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.5: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:04:00.6: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:05:00.0: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:05:00.1: Adding to iommu group 5
Jul 19 16:47:21 code01 kernel: pci 0000:00:00.2: AMD-Vi: Found IOMMU cap 0x40
Jul 19 16:47:21 code01 kernel: pci 0000:00:00.2: AMD-Vi: Extended features (0x206d73ef22254ade):
Jul 19 16:47:21 code01 kernel:  PPR X2APIC NX GT IA GA PC GA_vAPIC
Jul 19 16:47:21 code01 kernel: AMD-Vi: Interrupt remapping enabled
Jul 19 16:47:21 code01 kernel: AMD-Vi: Virtual APIC enabled
Jul 19 16:47:21 code01 kernel: AMD-Vi: X2APIC enabled
Jul 19 16:47:21 code01 kernel: AMD-Vi: Lazy IO/TLB flushing enabled
Jul 19 16:47:21 code01 kernel: amd_uncore: AMD NB counters detected
Jul 19 16:47:21 code01 kernel: amd_uncore: AMD LLC counters detected
Jul 19 16:47:21 code01 kernel: LVT offset 0 assigned for vector 0x400
Jul 19 16:47:21 code01 kernel: perf: AMD IBS detected (0x000003ff)
Jul 19 16:47:21 code01 kernel: perf/amd_iommu: Detected AMD IOMMU #0 (2 banks, 4 counters/bank).
Jul 19 16:47:21 code01 kernel: check: Scanning for low memory corruption every 60 seconds
Jul 19 16:47:21 code01 kernel: Initialise system trusted keyrings
Jul 19 16:47:21 code01 kernel: Key type blacklist registered
Jul 19 16:47:21 code01 kernel: workingset: timestamp_bits=41 max_order=22 bucket_order=0
Jul 19 16:47:21 code01 kernel: zbud: loaded
Jul 19 16:47:21 code01 kernel: Key type asymmetric registered
Jul 19 16:47:21 code01 kernel: Asymmetric key parser 'x509' registered
Jul 19 16:47:21 code01 kernel: Block layer SCSI generic (bsg) driver version 0.4 loaded (major 245)
Jul 19 16:47:21 code01 kernel: io scheduler mq-deadline registered
Jul 19 16:47:21 code01 kernel: io scheduler kyber registered
Jul 19 16:47:21 code01 kernel: io scheduler bfq registered
Jul 19 16:47:21 code01 kernel: pcieport 0000:00:01.2: PME: Signaling with IRQ 26
Jul 19 16:47:21 code01 kernel: pcieport 0000:00:01.3: PME: Signaling with IRQ 27
Jul 19 16:47:21 code01 kernel: pcieport 0000:00:02.4: PME: Signaling with IRQ 28
Jul 19 16:47:21 code01 kernel: pcieport 0000:00:08.1: PME: Signaling with IRQ 29
Jul 19 16:47:21 code01 kernel: pcieport 0000:00:08.2: PME: Signaling with IRQ 30
Jul 19 16:47:21 code01 kernel: shpchp: Standard Hot Plug PCI Controller Driver version: 0.4
Jul 19 16:47:21 code01 kernel: efifb: probing for efifb
Jul 19 16:47:21 code01 kernel: efifb: framebuffer at 0xd0000000, using 8100k, total 8100k
Jul 19 16:47:21 code01 kernel: efifb: mode is 1920x1080x32, linelength=7680, pages=1
Jul 19 16:47:21 code01 kernel: efifb: scrolling: redraw
Jul 19 16:47:21 code01 kernel: efifb: Truecolor: size=8:8:8:8, shift=24:16:8:0
Jul 19 16:47:21 code01 kernel: Console: switching to colour frame buffer device 240x67
Jul 19 16:47:21 code01 kernel: fb0: EFI VGA frame buffer device
Jul 19 16:47:21 code01 kernel: input: Power Button as /devices/LNXSYSTM:00/LNXSYBUS:00/PNP0C0C:00/input/input0
Jul 19 16:47:21 code01 kernel: ACPI: Power Button [PWRB]
Jul 19 16:47:21 code01 kernel: input: Sleep Button as /devices/LNXSYSTM:00/LNXSYBUS:00/PNP0C0E:00/input/input1
Jul 19 16:47:21 code01 kernel: ACPI: Sleep Button [SLPB]
Jul 19 16:47:21 code01 kernel: input: Lid Switch as /devices/LNXSYSTM:00/LNXSYBUS:00/PNP0C0D:00/input/input2
Jul 19 16:47:21 code01 kernel: ACPI: Lid Switch [LID1]
Jul 19 16:47:21 code01 kernel: input: Power Button as /devices/LNXSYSTM:00/LNXPWRBN:00/input/input3
Jul 19 16:47:21 code01 kernel: ACPI: Power Button [PWRF]
Jul 19 16:47:21 code01 kernel: ACPI: Video Device [VGA] (multi-head: yes  rom: no  post: no)
Jul 19 16:47:21 code01 kernel: acpi device:28: registered as cooling_device0
Jul 19 16:47:21 code01 kernel: input: Video Bus as /devices/LNXSYSTM:00/LNXSYBUS:00/PNP0A08:00/device:27/LNXVIDEO:00/input/input4
Jul 19 16:47:21 code01 kernel: Monitor-Mwait will be used to enter C-1 state
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P000: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P001: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P002: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P003: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P004: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P005: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P006: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P007: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P008: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P009: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P00A: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P00B: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P00C: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P00D: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P00E: Found 3 idle states
Jul 19 16:47:21 code01 kernel: ACPI: \_SB_.PLTF.P00F: Found 3 idle states
Jul 19 16:47:21 code01 kernel: thermal LNXTHERM:00: registered as thermal_zone0
Jul 19 16:47:21 code01 kernel: ACPI: Thermal Zone [ECTZ] (48 C)
Jul 19 16:47:21 code01 kernel: Serial: 8250/16550 driver, 4 ports, IRQ sharing enabled
Jul 19 16:47:21 code01 kernel: AMD-Vi: AMD IOMMUv2 driver by Joerg Roedel <jroedel@suse.de>
Jul 19 16:47:21 code01 kernel: nvme nvme0: pci function 0000:03:00.0
Jul 19 16:47:21 code01 kernel: ahci 0000:05:00.0: version 3.0
Jul 19 16:47:21 code01 kernel: ahci 0000:05:00.0: enabling device (0000 -> 0002)
Jul 19 16:47:21 code01 kernel: ahci 0000:05:00.0: AHCI 0001.0301 32 slots 1 ports 6 Gbps 0x1 impl SATA mode
Jul 19 16:47:21 code01 kernel: ahci 0000:05:00.0: flags: 64bit ncq sntf ilck led clo only pmp fbs pio slum part 
Jul 19 16:47:21 code01 kernel: scsi host0: ahci
Jul 19 16:47:21 code01 kernel: ata1: SATA max UDMA/133 abar m2048@0xfe701000 port 0xfe701100 irq 33
Jul 19 16:47:21 code01 kernel: ahci 0000:05:00.1: enabling device (0000 -> 0002)
Jul 19 16:47:21 code01 kernel: ahci 0000:05:00.1: AHCI 0001.0301 32 slots 1 ports 6 Gbps 0x1 impl SATA mode
Jul 19 16:47:21 code01 kernel: ahci 0000:05:00.1: flags: 64bit ncq sntf ilck led clo only pmp fbs pio slum part 
Jul 19 16:47:21 code01 kernel: scsi host1: ahci
Jul 19 16:47:21 code01 kernel: ata2: SATA max UDMA/133 abar m2048@0xfe700000 port 0xfe700100 irq 36
Jul 19 16:47:21 code01 kernel: usbcore: registered new interface driver usbserial_generic
Jul 19 16:47:21 code01 kernel: usbserial: USB Serial support registered for generic
Jul 19 16:47:21 code01 kernel: rtc_cmos 00:01: RTC can wake from S4
Jul 19 16:47:21 code01 kernel: rtc_cmos 00:01: registered as rtc0
Jul 19 16:47:21 code01 kernel: rtc_cmos 00:01: setting system clock to 2020-07-19T07:47:20 UTC (1595144840)
Jul 19 16:47:21 code01 kernel: rtc_cmos 00:01: alarms up to one month, y3k, 114 bytes nvram, hpet irqs
Jul 19 16:47:21 code01 kernel: ledtrig-cpu: registered to indicate activity on CPUs
Jul 19 16:47:21 code01 kernel: drop_monitor: Initializing network drop monitor service
Jul 19 16:47:21 code01 kernel: NET: Registered protocol family 10
Jul 19 16:47:21 code01 kernel: Segment Routing with IPv6
Jul 19 16:47:21 code01 kernel: RPL Segment Routing with IPv6
Jul 19 16:47:21 code01 kernel: NET: Registered protocol family 17
Jul 19 16:47:21 code01 kernel: RAS: Correctable Errors collector initialized.
Jul 19 16:47:21 code01 kernel: microcode: CPU0: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU1: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU2: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU3: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU4: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU5: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU6: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU7: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU8: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU9: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU10: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU11: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU12: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU13: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU14: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: CPU15: patch_level=0x08600103
Jul 19 16:47:21 code01 kernel: microcode: Microcode Update Driver: v2.2.
Jul 19 16:47:21 code01 kernel: resctrl: L3 allocation detected
Jul 19 16:47:21 code01 kernel: resctrl: L3DATA allocation detected
Jul 19 16:47:21 code01 kernel: resctrl: L3CODE allocation detected
Jul 19 16:47:21 code01 kernel: resctrl: MB allocation detected
Jul 19 16:47:21 code01 kernel: resctrl: L3 monitoring detected
Jul 19 16:47:21 code01 kernel: IPI shorthand broadcast: enabled
Jul 19 16:47:21 code01 kernel: registered taskstats version 1
Jul 19 16:47:21 code01 kernel: Loading compiled-in X.509 certificates
Jul 19 16:47:21 code01 kernel: Loaded X.509 cert 'Build time autogenerated kernel key: c044a78f0b552ec9178e8ffb47587848fff83e25'
Jul 19 16:47:21 code01 kernel: zswap: loaded using pool lz4/z3fold
Jul 19 16:47:21 code01 kernel: Key type ._fscrypt registered
Jul 19 16:47:21 code01 kernel: Key type .fscrypt registered
Jul 19 16:47:21 code01 kernel: Key type fscrypt-provisioning registered
Jul 19 16:47:21 code01 kernel: Key type big_key registered
Jul 19 16:47:21 code01 kernel: PM:   Magic number: 12:410:774
Jul 19 16:47:21 code01 kernel: mem zero: hash matches
Jul 19 16:47:21 code01 kernel: Unstable clock detected, switching default tracing clock to "global"
                               If you want to keep using the local clock, then add:
                                 "trace_clock=local"
                               on the kernel command line
Jul 19 16:47:21 code01 kernel: nvme nvme0: missing or invalid SUBNQN field.
Jul 19 16:47:21 code01 kernel: nvme nvme0: allocated 128 MiB host memory buffer.
Jul 19 16:47:21 code01 kernel: nvme nvme0: 8/0/0 default/read/poll queues
Jul 19 16:47:21 code01 kernel:  nvme0n1: p1 p2 p3
Jul 19 16:47:21 code01 kernel: ata1: SATA link down (SStatus 0 SControl 300)
Jul 19 16:47:21 code01 kernel: ata2: SATA link down (SStatus 0 SControl 300)
Jul 19 16:47:21 code01 kernel: Freeing unused decrypted memory: 2040K
Jul 19 16:47:21 code01 kernel: Freeing unused kernel image (initmem) memory: 1636K
Jul 19 16:47:21 code01 kernel: Write protecting the kernel read-only data: 22528k
Jul 19 16:47:21 code01 kernel: Freeing unused kernel image (text/rodata gap) memory: 2044K
Jul 19 16:47:21 code01 kernel: Freeing unused kernel image (rodata/data gap) memory: 376K
Jul 19 16:47:21 code01 kernel: x86/mm: Checked W+X mappings: passed, no W+X pages found.
Jul 19 16:47:21 code01 kernel: Run /init as init process
Jul 19 16:47:21 code01 kernel:   with arguments:
Jul 19 16:47:21 code01 kernel:     /init
Jul 19 16:47:21 code01 kernel:   with environment:
Jul 19 16:47:21 code01 kernel:     HOME=/
Jul 19 16:47:21 code01 kernel:     TERM=linux
Jul 19 16:47:21 code01 kernel: i8042: PNP: PS/2 Controller [PNP0303:PS2K] at 0x60,0x64 irq 1
Jul 19 16:47:21 code01 kernel: i8042: PNP: PS/2 appears to have AUX port disabled, if this is incorrect please boot with i8042.nopnp
Jul 19 16:47:21 code01 kernel: serio: i8042 KBD port at 0x60,0x64 irq 1
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.3: xHCI Host Controller
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.3: new USB bus registered, assigned bus number 1
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.3: hcc params 0x0268ffe5 hci version 0x110 quirks 0x0000000000000410
Jul 19 16:47:21 code01 kernel: usb usb1: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 5.07
Jul 19 16:47:21 code01 kernel: usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
Jul 19 16:47:21 code01 kernel: usb usb1: Product: xHCI Host Controller
Jul 19 16:47:21 code01 kernel: usb usb1: Manufacturer: Linux 5.7.9-arch1-1 xhci-hcd
Jul 19 16:47:21 code01 kernel: usb usb1: SerialNumber: 0000:04:00.3
Jul 19 16:47:21 code01 kernel: hub 1-0:1.0: USB hub found
Jul 19 16:47:21 code01 kernel: hub 1-0:1.0: 4 ports detected
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.3: xHCI Host Controller
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.3: new USB bus registered, assigned bus number 2
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.3: Host supports USB 3.1 Enhanced SuperSpeed
Jul 19 16:47:21 code01 kernel: usb usb2: We don't know the algorithms for LPM for this host, disabling LPM.
Jul 19 16:47:21 code01 kernel: usb usb2: New USB device found, idVendor=1d6b, idProduct=0003, bcdDevice= 5.07
Jul 19 16:47:21 code01 kernel: usb usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1
Jul 19 16:47:21 code01 kernel: usb usb2: Product: xHCI Host Controller
Jul 19 16:47:21 code01 kernel: usb usb2: Manufacturer: Linux 5.7.9-arch1-1 xhci-hcd
Jul 19 16:47:21 code01 kernel: usb usb2: SerialNumber: 0000:04:00.3
Jul 19 16:47:21 code01 kernel: hub 2-0:1.0: USB hub found
Jul 19 16:47:21 code01 kernel: hub 2-0:1.0: 2 ports detected
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.4: xHCI Host Controller
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.4: new USB bus registered, assigned bus number 3
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.4: hcc params 0x0268ffe5 hci version 0x110 quirks 0x0000000000000410
Jul 19 16:47:21 code01 kernel: usb usb3: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 5.07
Jul 19 16:47:21 code01 kernel: usb usb3: New USB device strings: Mfr=3, Product=2, SerialNumber=1
Jul 19 16:47:21 code01 kernel: usb usb3: Product: xHCI Host Controller
Jul 19 16:47:21 code01 kernel: usb usb3: Manufacturer: Linux 5.7.9-arch1-1 xhci-hcd
Jul 19 16:47:21 code01 kernel: usb usb3: SerialNumber: 0000:04:00.4
Jul 19 16:47:21 code01 kernel: hub 3-0:1.0: USB hub found
Jul 19 16:47:21 code01 kernel: hub 3-0:1.0: 4 ports detected
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.4: xHCI Host Controller
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.4: new USB bus registered, assigned bus number 4
Jul 19 16:47:21 code01 kernel: xhci_hcd 0000:04:00.4: Host supports USB 3.1 Enhanced SuperSpeed
Jul 19 16:47:21 code01 kernel: usb usb4: We don't know the algorithms for LPM for this host, disabling LPM.
Jul 19 16:47:21 code01 kernel: usb usb4: New USB device found, idVendor=1d6b, idProduct=0003, bcdDevice= 5.07
Jul 19 16:47:21 code01 kernel: usb usb4: New USB device strings: Mfr=3, Product=2, SerialNumber=1
Jul 19 16:47:21 code01 kernel: usb usb4: Product: xHCI Host Controller
Jul 19 16:47:21 code01 kernel: usb usb4: Manufacturer: Linux 5.7.9-arch1-1 xhci-hcd
Jul 19 16:47:21 code01 kernel: usb usb4: SerialNumber: 0000:04:00.4
Jul 19 16:47:21 code01 kernel: hub 4-0:1.0: USB hub found
Jul 19 16:47:21 code01 kernel: hub 4-0:1.0: 2 ports detected
Jul 19 16:47:21 code01 kernel: input: AT Translated Set 2 keyboard as /devices/platform/i8042/serio0/input/input5
Jul 19 16:47:21 code01 kernel: EXT4-fs (nvme0n1p2): mounted filesystem with ordered data mode. Opts: (null)
Jul 19 16:47:21 code01 kernel: random: fast init done
Jul 19 16:47:21 code01 kernel: random: crng init done
Jul 19 16:47:21 code01 systemd[1]: Successfully credited entropy passed from boot loader.
Jul 19 16:47:21 code01 systemd[1]: systemd 245.6-8-arch running in system mode. (+PAM +AUDIT -SELINUX -IMA -APPARMOR +SMACK -SYSVINIT +UTMP +LIBCRYPTSETUP +GCRYPT +GNUTLS +ACL +XZ +LZ4 +SECCOMP +BLKID +ELFUTILS +KMOD +IDN2 -IDN +PCRE2 default-hierarchy=hybrid)
Jul 19 16:47:21 code01 systemd[1]: Detected architecture x86-64.
Jul 19 16:47:21 code01 systemd[1]: Set hostname to <code01>.
Jul 19 16:47:21 code01 systemd[1]: Created slice system-getty.slice.
Jul 19 16:47:21 code01 systemd[1]: Created slice system-modprobe.slice.
Jul 19 16:47:21 code01 systemd[1]: Created slice User and Session Slice.
Jul 19 16:47:21 code01 systemd[1]: Started Dispatch Password Requests to Console Directory Watch.
Jul 19 16:47:21 code01 systemd[1]: Started Forward Password Requests to Wall Directory Watch.
Jul 19 16:47:21 code01 systemd[1]: Set up automount Arbitrary Executable File Formats File System Automount Point.
Jul 19 16:47:21 code01 systemd[1]: Reached target Local Encrypted Volumes.
Jul 19 16:47:21 code01 systemd[1]: Reached target Login Prompts.
Jul 19 16:47:21 code01 systemd[1]: Reached target Paths.
Jul 19 16:47:21 code01 systemd[1]: Reached target Remote File Systems.
Jul 19 16:47:21 code01 systemd[1]: Reached target Slices.
Jul 19 16:47:21 code01 systemd[1]: Listening on Device-mapper event daemon FIFOs.
Jul 19 16:47:21 code01 systemd[1]: Listening on Process Core Dump Socket.
Jul 19 16:47:21 code01 systemd[1]: Listening on initctl Compatibility Named Pipe.
Jul 19 16:47:21 code01 systemd[1]: Listening on Journal Audit Socket.
Jul 19 16:47:21 code01 systemd[1]: Listening on Journal Socket (/dev/log).
Jul 19 16:47:21 code01 systemd[1]: Listening on Journal Socket.
Jul 19 16:47:21 code01 systemd[1]: Listening on udev Control Socket.
Jul 19 16:47:21 code01 systemd[1]: Listening on udev Kernel Socket.
Jul 19 16:47:21 code01 systemd[1]: Mounting Huge Pages File System...
Jul 19 16:47:21 code01 systemd[1]: Mounting POSIX Message Queue File System...
Jul 19 16:47:21 code01 systemd[1]: Mounting Kernel Debug File System...
Jul 19 16:47:21 code01 systemd[1]: Mounting Kernel Trace File System...
Jul 19 16:47:21 code01 systemd[1]: Starting Create list of static device nodes for the current kernel...
Jul 19 16:47:21 code01 systemd[1]: Starting Load Kernel Module drm...
Jul 19 16:47:21 code01 systemd[1]: Condition check resulted in Set Up Additional Binary Formats being skipped.
Jul 19 16:47:21 code01 systemd[1]: Condition check resulted in File System Check on Root Device being skipped.
Jul 19 16:47:21 code01 systemd[1]: Starting Journal Service...
Jul 19 16:47:21 code01 systemd[1]: Condition check resulted in Load Kernel Modules being skipped.
Jul 19 16:47:21 code01 systemd[1]: Condition check resulted in FUSE Control File System being skipped.
Jul 19 16:47:21 code01 systemd[1]: Mounting Kernel Configuration File System...
Jul 19 16:47:21 code01 systemd[1]: Starting Remount Root and Kernel File Systems...
Jul 19 16:47:21 code01 systemd[1]: Starting Apply Kernel Variables...
Jul 19 16:47:21 code01 kernel: Linux agpgart interface v0.103
Jul 19 16:47:21 code01 systemd[1]: Starting udev Coldplug all Devices...
Jul 19 16:47:21 code01 systemd[1]: Mounted Huge Pages File System.
Jul 19 16:47:21 code01 systemd[1]: Mounted POSIX Message Queue File System.
Jul 19 16:47:21 code01 systemd[1]: Mounted Kernel Debug File System.
Jul 19 16:47:21 code01 systemd[1]: Mounted Kernel Trace File System.
Jul 19 16:47:21 code01 systemd[1]: Finished Create list of static device nodes for the current kernel.
Jul 19 16:47:21 code01 systemd[1]: Mounted Kernel Configuration File System.
Jul 19 16:47:21 code01 kernel: EXT4-fs (nvme0n1p2): re-mounted. Opts: (null)
Jul 19 16:47:21 code01 systemd[1]: Finished Remount Root and Kernel File Systems.
Jul 19 16:47:21 code01 systemd[1]: Finished Apply Kernel Variables.
Jul 19 16:47:21 code01 systemd[1]: Condition check resulted in First Boot Wizard being skipped.
Jul 19 16:47:21 code01 systemd[1]: Condition check resulted in Rebuild Hardware Database being skipped.
Jul 19 16:47:21 code01 systemd[1]: Starting Load/Save Random Seed...
Jul 19 16:47:21 code01 systemd[1]: Starting Create System Users...
Jul 19 16:47:21 code01 systemd[1]: Finished Load/Save Random Seed.
Jul 19 16:47:21 code01 systemd[1]: modprobe@drm.service: Succeeded.
Jul 19 16:47:21 code01 systemd[1]: Finished Load Kernel Module drm.
Jul 19 16:47:21 code01 systemd[1]: Finished Create System Users.
Jul 19 16:47:21 code01 systemd[1]: Starting Create Static Device Nodes in /dev...
Jul 19 16:47:21 code01 systemd[1]: Finished Create Static Device Nodes in /dev.
Jul 19 16:47:21 code01 systemd[1]: Reached target Local File Systems (Pre).
Jul 19 16:47:21 code01 systemd[1]: Condition check resulted in Virtual Machine and Container Storage (Compatibility) being skipped.
Jul 19 16:47:21 code01 systemd[1]: Starting udev Kernel Device Manager...
Jul 19 16:47:21 code01 systemd[1]: Finished udev Coldplug all Devices.
Jul 19 16:47:21 code01 kernel: usb 1-3: new high-speed USB device number 2 using xhci_hcd
Jul 19 16:47:21 code01 systemd[1]: Started Journal Service.
Jul 19 16:47:21 code01 kernel: audit: type=1130 audit(1595144841.373:2): pid=1 uid=0 auid=4294967295 ses=4294967295 msg='unit=systemd-journald comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'
Jul 19 16:47:21 code01 kernel: usb 1-3: New USB device found, idVendor=04f2, idProduct=b65a, bcdDevice=22.10
Jul 19 16:47:21 code01 kernel: usb 1-3: New USB device strings: Mfr=3, Product=1, SerialNumber=2
Jul 19 16:47:21 code01 kernel: usb 1-3: Product: HD Webcam
Jul 19 16:47:21 code01 kernel: usb 1-3: Manufacturer: Chicony Electronics Co.,Ltd.
Jul 19 16:47:21 code01 kernel: usb 1-3: SerialNumber: 0001
Jul 19 16:47:21 code01 kernel: audit: type=1130 audit(1595144841.406:3): pid=1 uid=0 auid=4294967295 ses=4294967295 msg='unit=systemd-udevd comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'
Jul 19 16:47:21 code01 kernel: ACPI: AC Adapter [AC0] (off-line)
Jul 19 16:47:21 code01 kernel: acpi_cpufreq: overriding BIOS provided _PSD data
Jul 19 16:47:21 code01 kernel: hid: raw HID events driver (C) Jiri Kosina
Jul 19 16:47:21 code01 kernel: i2c_hid i2c-UNIW0001:00: supply vdd not found, using dummy regulator
Jul 19 16:47:21 code01 kernel: i2c_hid i2c-UNIW0001:00: supply vddl not found, using dummy regulator
Jul 19 16:47:21 code01 kernel: audit: type=1130 audit(1595144841.446:4): pid=1 uid=0 auid=4294967295 ses=4294967295 msg='unit=systemd-journal-flush comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'
Jul 19 16:47:21 code01 kernel: battery: ACPI: Battery Slot [BAT0] (battery present)
Jul 19 16:47:21 code01 kernel: Adding 33554428k swap on /dev/nvme0n1p3.  Priority:-2 extents:1 across:33554428k SSFS
Jul 19 16:47:21 code01 kernel: input: PC Speaker as /devices/platform/pcspkr/input/input6
Jul 19 16:47:21 code01 kernel: snd_pci_acp3x 0000:04:00.5: enabling device (0000 -> 0002)
Jul 19 16:47:21 code01 kernel: snd_pci_acp3x 0000:04:00.5: Invalid ACP audio mode : 0
Jul 19 16:47:21 code01 kernel: ccp 0000:04:00.2: enabling device (0000 -> 0002)
Jul 19 16:47:21 code01 kernel: ccp 0000:04:00.2: ccp: unable to access the device: you might be running a broken BIOS.
Jul 19 16:47:21 code01 kernel: cryptd: max_cpu_qlen set to 1000
Jul 19 16:47:21 code01 kernel: AVX2 version of gcm_enc/dec engaged.
Jul 19 16:47:21 code01 kernel: AES CTR mode by8 optimization enabled
Jul 19 16:47:21 code01 kernel: ccp 0000:04:00.2: tee enabled
Jul 19 16:47:21 code01 kernel: ccp 0000:04:00.2: psp enabled
Jul 19 16:47:21 code01 kernel: piix4_smbus 0000:00:14.0: SMBus Host Controller at 0xb00, revision 0
Jul 19 16:47:21 code01 kernel: piix4_smbus 0000:00:14.0: Using register 0x02 for SMBus port selection
Jul 19 16:47:21 code01 kernel: piix4_smbus 0000:00:14.0: Auxiliary SMBus Host Controller at 0xb20
Jul 19 16:47:21 code01 kernel: sp5100_tco: SP5100/SB800 TCO WatchDog Timer Driver
Jul 19 16:47:21 code01 kernel: sp5100-tco sp5100-tco: Using 0xfed80b00 for watchdog MMIO address
Jul 19 16:47:21 code01 kernel: sp5100-tco sp5100-tco: Watchdog hardware is disabled
Jul 19 16:47:21 code01 kernel: libphy: r8169: probed
Jul 19 16:47:21 code01 kernel: r8169 0000:02:00.0 eth0: RTL8168h/8111h, b0:25:aa:39:c5:78, XID 541, IRQ 67
Jul 19 16:47:21 code01 kernel: r8169 0000:02:00.0 eth0: jumbo features [frames: 9200 bytes, tx checksumming: ko]
Jul 19 16:47:21 code01 kernel: usb 1-4: new high-speed USB device number 3 using xhci_hcd
Jul 19 16:47:21 code01 kernel: cfg80211: Loading compiled-in X.509 certificates for regulatory database
Jul 19 16:47:21 code01 kernel: cfg80211: Loaded X.509 cert 'sforshee: 00b28ddf47aef9cea7'
Jul 19 16:47:21 code01 kernel: platform regulatory.0: Direct firmware load for regulatory.db failed with error -2
Jul 19 16:47:21 code01 kernel: cfg80211: failed to load regulatory.db
Jul 19 16:47:21 code01 kernel: usb 1-4: New USB device found, idVendor=05e3, idProduct=0608, bcdDevice=60.70
Jul 19 16:47:21 code01 kernel: usb 1-4: New USB device strings: Mfr=0, Product=1, SerialNumber=0
Jul 19 16:47:21 code01 kernel: usb 1-4: Product: USB2.0 Hub
Jul 19 16:47:21 code01 kernel: snd_hda_intel 0000:04:00.1: enabling device (0000 -> 0002)
Jul 19 16:47:21 code01 kernel: snd_hda_intel 0000:04:00.1: Handle vga_switcheroo audio client
Jul 19 16:47:21 code01 kernel: snd_hda_intel 0000:04:00.6: enabling device (0000 -> 0002)
Jul 19 16:47:21 code01 kernel: kvm: Nested Virtualization enabled
Jul 19 16:47:21 code01 kernel: SVM: kvm: Nested Paging enabled
Jul 19 16:47:21 code01 kernel: SVM: Virtual VMLOAD VMSAVE supported
Jul 19 16:47:21 code01 kernel: SVM: Virtual GIF supported
Jul 19 16:47:21 code01 kernel: Intel(R) Wireless WiFi driver for Linux
Jul 19 16:47:21 code01 kernel: Copyright(c) 2003- 2015 Intel Corporation
Jul 19 16:47:21 code01 kernel: iwlwifi 0000:01:00.0: enabling device (0000 -> 0002)
Jul 19 16:47:21 code01 kernel: MCE: In-kernel MCE decoding enabled.
Jul 19 16:47:21 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:21 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:21 code01 kernel: input: HD-Audio Generic HDMI/DP,pcm=3 as /devices/pci0000:00/0000:00:08.1/0000:04:00.1/sound/card0/input7
Jul 19 16:47:21 code01 kernel: iwlwifi 0000:01:00.0: api flags index 2 larger than supported by driver
Jul 19 16:47:21 code01 kernel: iwlwifi 0000:01:00.0: TLV_FW_FSEQ_VERSION: FSEQ Version: 68.3.35.22
Jul 19 16:47:21 code01 kernel: iwlwifi 0000:01:00.0: Found debug destination: EXTERNAL_DRAM
Jul 19 16:47:21 code01 kernel: iwlwifi 0000:01:00.0: Found debug configuration: 0
Jul 19 16:47:21 code01 kernel: iwlwifi 0000:01:00.0: loaded firmware version 53.c31ac674.0 cc-a0-53.ucode op_mode iwlmvm
Jul 19 16:47:21 code01 kernel: iwlwifi 0000:01:00.0: Direct firmware load for iwl-debug-yoyo.bin failed with error -2
Jul 19 16:47:21 code01 kernel: input: UNIW0001:00 093A:0255 Mouse as /devices/platform/AMDI0010:02/i2c-0/i2c-UNIW0001:00/0018:093A:0255.0001/input/input8
Jul 19 16:47:21 code01 kernel: input: UNIW0001:00 093A:0255 Touchpad as /devices/platform/AMDI0010:02/i2c-0/i2c-UNIW0001:00/0018:093A:0255.0001/input/input9
Jul 19 16:47:21 code01 kernel: hid-generic 0018:093A:0255.0001: input,hidraw0: I2C HID v1.00 Mouse [UNIW0001:00 093A:0255] on i2c-UNIW0001:00
Jul 19 16:47:21 code01 kernel: snd_hda_codec_realtek hdaudioC1D0: autoconfig for ALC269VC: line_outs=1 (0x14/0x0/0x0/0x0/0x0) type:speaker
Jul 19 16:47:21 code01 kernel: snd_hda_codec_realtek hdaudioC1D0:    speaker_outs=0 (0x0/0x0/0x0/0x0/0x0)
Jul 19 16:47:21 code01 kernel: snd_hda_codec_realtek hdaudioC1D0:    hp_outs=1 (0x15/0x0/0x0/0x0/0x0)
Jul 19 16:47:21 code01 kernel: snd_hda_codec_realtek hdaudioC1D0:    mono: mono_out=0x0
Jul 19 16:47:21 code01 kernel: snd_hda_codec_realtek hdaudioC1D0:    inputs:
Jul 19 16:47:21 code01 kernel: snd_hda_codec_realtek hdaudioC1D0:      Mic=0x18
Jul 19 16:47:21 code01 kernel: snd_hda_codec_realtek hdaudioC1D0:      Internal Mic=0x12
Jul 19 16:47:21 code01 kernel: hub 1-4:1.0: USB hub found
Jul 19 16:47:21 code01 kernel: hub 1-4:1.0: 4 ports detected
Jul 19 16:47:21 code01 kernel: usb: port power management may be unreliable
Jul 19 16:47:21 code01 kernel: input: HDA Digital PCBeep as /devices/pci0000:00/0000:00:08.1/0000:04:00.6/sound/card1/input10
Jul 19 16:47:21 code01 kernel: input: HD-Audio Generic Mic as /devices/pci0000:00/0000:00:08.1/0000:04:00.6/sound/card1/input11
Jul 19 16:47:21 code01 kernel: input: HD-Audio Generic Headphone as /devices/pci0000:00/0000:00:08.1/0000:04:00.6/sound/card1/input12
Jul 19 16:47:21 code01 kernel: input: UNIW0001:00 093A:0255 Mouse as /devices/platform/AMDI0010:02/i2c-0/i2c-UNIW0001:00/0018:093A:0255.0001/input/input13
Jul 19 16:47:21 code01 kernel: input: UNIW0001:00 093A:0255 Touchpad as /devices/platform/AMDI0010:02/i2c-0/i2c-UNIW0001:00/0018:093A:0255.0001/input/input14
Jul 19 16:47:21 code01 kernel: hid-multitouch 0018:093A:0255.0001: input,hidraw0: I2C HID v1.00 Mouse [UNIW0001:00 093A:0255] on i2c-UNIW0001:00
Jul 19 16:47:21 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:21 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:21 code01 kernel: r8169 0000:02:00.0 eno1: renamed from eth0
Jul 19 16:47:21 code01 kernel: Generic FE-GE Realtek PHY r8169-200:00: attached PHY driver [Generic FE-GE Realtek PHY] (mii_bus:phy_addr=r8169-200:00, irq=IGNORE)
Jul 19 16:47:21 code01 kernel: asus_wmi: ASUS WMI generic driver loaded
Jul 19 16:47:21 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:21 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:21 code01 kernel: [drm] amdgpu kernel modesetting enabled.
Jul 19 16:47:21 code01 kernel: Parsing CRAT table with 0 nodes
Jul 19 16:47:21 code01 kernel: Virtual CRAT table created for CPU
Jul 19 16:47:21 code01 kernel: Parsing CRAT table with 1 nodes
Jul 19 16:47:21 code01 kernel: Creating topology SYSFS entries
Jul 19 16:47:21 code01 kernel: Topology: Add CPU node
Jul 19 16:47:21 code01 kernel: Finished initializing topology
Jul 19 16:47:21 code01 kernel: checking generic (d0000000 7e9000) vs hw (d0000000 10000000)
Jul 19 16:47:21 code01 kernel: fb0: switching to amdgpudrmfb from EFI VGA
Jul 19 16:47:21 code01 kernel: Console: switching to colour dummy device 80x25
Jul 19 16:47:21 code01 kernel: amdgpu 0000:04:00.0: vgaarb: deactivate vga console
Jul 19 16:47:21 code01 kernel: amdgpu 0000:04:00.0: enabling device (0006 -> 0007)
Jul 19 16:47:21 code01 kernel: [drm] initializing kernel modesetting (RENOIR 0x1002:0x1636 0x1D05:0x109F 0xC6).
Jul 19 16:47:21 code01 kernel: [drm] register mmio base: 0xFE600000
Jul 19 16:47:21 code01 kernel: [drm] register mmio size: 524288
Jul 19 16:47:21 code01 kernel: [drm] PCIE atomic ops is not supported
Jul 19 16:47:21 code01 kernel: [drm] add ip block number 0 <soc15_common>
Jul 19 16:47:21 code01 kernel: [drm] add ip block number 1 <gmc_v9_0>
Jul 19 16:47:21 code01 kernel: [drm] add ip block number 2 <vega10_ih>
Jul 19 16:47:21 code01 kernel: [drm] add ip block number 3 <psp>
Jul 19 16:47:21 code01 kernel: [drm] add ip block number 4 <smu>
Jul 19 16:47:21 code01 kernel: [drm] add ip block number 5 <gfx_v9_0>
Jul 19 16:47:21 code01 kernel: [drm] add ip block number 6 <sdma_v4_0>
Jul 19 16:47:21 code01 kernel: [drm] add ip block number 7 <dm>
Jul 19 16:47:21 code01 kernel: [drm] add ip block number 8 <vcn_v2_0>
Jul 19 16:47:21 code01 kernel: [drm] add ip block number 9 <jpeg_v2_0>
Jul 19 16:47:21 code01 kernel: mousedev: PS/2 mouse device common for all mice
Jul 19 16:47:21 code01 kernel: r8169 0000:02:00.0 eno1: Link is Down
Jul 19 16:47:21 code01 kernel: ATOM BIOS: 113-RENOIR-026
Jul 19 16:47:21 code01 kernel: [drm] VCN decode is enabled in VM mode
Jul 19 16:47:21 code01 kernel: [drm] VCN encode is enabled in VM mode
Jul 19 16:47:21 code01 kernel: [drm] JPEG decode is enabled in VM mode
Jul 19 16:47:21 code01 kernel: [drm] vm size is 262144 GB, 4 levels, block size is 9-bit, fragment size is 9-bit
Jul 19 16:47:21 code01 kernel: amdgpu 0000:04:00.0: VRAM: 512M 0x000000F400000000 - 0x000000F41FFFFFFF (512M used)
Jul 19 16:47:21 code01 kernel: amdgpu 0000:04:00.0: GART: 1024M 0x0000000000000000 - 0x000000003FFFFFFF
Jul 19 16:47:21 code01 kernel: amdgpu 0000:04:00.0: AGP: 267419648M 0x000000F800000000 - 0x0000FFFFFFFFFFFF
Jul 19 16:47:21 code01 kernel: [drm] Detected VRAM RAM=512M, BAR=512M
Jul 19 16:47:21 code01 kernel: [drm] RAM width 128bits DDR4
Jul 19 16:47:21 code01 kernel: iwlwifi 0000:01:00.0: Detected Intel(R) Wi-Fi 6 AX200 160MHz, REV=0x340
Jul 19 16:47:21 code01 kernel: [TTM] Zone  kernel: Available graphics memory: 7929836 KiB
Jul 19 16:47:21 code01 kernel: [TTM] Zone   dma32: Available graphics memory: 2097152 KiB
Jul 19 16:47:21 code01 kernel: [TTM] Initializing pool allocator
Jul 19 16:47:21 code01 kernel: [TTM] Initializing DMA pool allocator
Jul 19 16:47:21 code01 kernel: asus_wmi: ASUS Management GUID not found
Jul 19 16:47:21 code01 kernel: [drm] amdgpu: 512M of VRAM memory ready
Jul 19 16:47:21 code01 kernel: [drm] amdgpu: 3072M of GTT memory ready.
Jul 19 16:47:21 code01 kernel: [drm] GART: num cpu pages 262144, num gpu pages 262144
Jul 19 16:47:21 code01 kernel: [drm] PCIE GART of 1024M enabled (table at 0x000000F400900000).
Jul 19 16:47:21 code01 kernel: [drm] use_doorbell being set to: [true]
Jul 19 16:47:21 code01 kernel: [drm] Loading DMUB firmware via PSP: version=0x00000000
Jul 19 16:47:21 code01 kernel: [drm] Found VCN firmware Version ENC: 1.7 DEC: 4 VEP: 0 Revision: 17
Jul 19 16:47:21 code01 kernel: [drm] PSP loading VCN firmware
Jul 19 16:47:22 code01 kernel: usb 1-4.3: new high-speed USB device number 4 using xhci_hcd
Jul 19 16:47:22 code01 kernel: usb 1-4.3: New USB device found, idVendor=0bda, idProduct=0129, bcdDevice=39.60
Jul 19 16:47:22 code01 kernel: usb 1-4.3: New USB device strings: Mfr=1, Product=2, SerialNumber=3
Jul 19 16:47:22 code01 kernel: usb 1-4.3: Product: USB2.0-CRW
Jul 19 16:47:22 code01 kernel: usb 1-4.3: Manufacturer: Generic
Jul 19 16:47:22 code01 kernel: usb 1-4.3: SerialNumber: 20100201396000000
Jul 19 16:47:22 code01 kernel: iwlwifi 0000:01:00.0: base HW address: a8:7e:ea:38:81:aa
Jul 19 16:47:22 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:22 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:22 code01 kernel: thermal thermal_zone1: failed to read out thermal zone (-61)
Jul 19 16:47:22 code01 kernel: iwlwifi 0000:01:00.0 wlp1s0: renamed from wlan0
Jul 19 16:47:22 code01 kernel: usb 1-4.4: new full-speed USB device number 5 using xhci_hcd
Jul 19 16:47:22 code01 kernel: usb 1-4.4: New USB device found, idVendor=8087, idProduct=0029, bcdDevice= 0.01
Jul 19 16:47:22 code01 kernel: usb 1-4.4: New USB device strings: Mfr=0, Product=0, SerialNumber=0
Jul 19 16:47:22 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:22 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:22 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:22 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:22 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:22 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:22 code01 kernel: sos fw version = 0x110049.
Jul 19 16:47:22 code01 kernel: [drm] reserve 0x400000 from 0xf41f800000 for PSP TMR
Jul 19 16:47:22 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:22 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:22 code01 kernel: smu driver if version = 0x0000000b, smu fw if version = 0x0000000e, smu fw version = 0x00374000 (55.64.0)
Jul 19 16:47:22 code01 kernel: SMU driver if version not matched
Jul 19 16:47:22 code01 kernel: SMU is initialized successfully!
Jul 19 16:47:22 code01 kernel: [drm] kiq ring mec 2 pipe 1 q 0
Jul 19 16:47:22 code01 kernel: [drm] Display Core initialized with v3.2.76!
Jul 19 16:47:22 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:22 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:22 code01 kernel: [drm] DMUB hardware initialized: version=0x01000000
Jul 19 16:47:22 code01 kernel: mc: Linux media interface: v0.10
Jul 19 16:47:22 code01 kernel: snd_hda_intel 0000:04:00.1: bound 0000:04:00.0 (ops amdgpu_dm_audio_component_bind_ops [amdgpu])
Jul 19 16:47:22 code01 kernel: [drm] Supports vblank timestamp caching Rev 2 (21.10.2013).
Jul 19 16:47:22 code01 kernel: [drm] VCN decode and encode initialized successfully(under DPG Mode).
Jul 19 16:47:22 code01 kernel: [drm] JPEG decode initialized successfully.
Jul 19 16:47:22 code01 kernel: kfd kfd: Allocated 3969056 bytes on gart
Jul 19 16:47:22 code01 kernel: Virtual CRAT table created for GPU
Jul 19 16:47:22 code01 kernel: Parsing CRAT table with 1 nodes
Jul 19 16:47:22 code01 kernel: Creating topology SYSFS entries
Jul 19 16:47:22 code01 kernel: Topology: Add dGPU node [0x1636:0x1002]
Jul 19 16:47:22 code01 kernel: kfd kfd: added device 1002:1636
Jul 19 16:47:22 code01 kernel: [drm] fb mappable at 0x410C7E000
Jul 19 16:47:22 code01 kernel: [drm] vram apper at 0x410000000
Jul 19 16:47:22 code01 kernel: [drm] size 8294400
Jul 19 16:47:22 code01 kernel: [drm] fb depth is 24
Jul 19 16:47:22 code01 kernel: [drm]    pitch is 7680
Jul 19 16:47:22 code01 kernel: fbcon: amdgpudrmfb (fb0) is primary device
Jul 19 16:47:22 code01 kernel: [drm:mod_hdcp_add_display_to_topology [amdgpu]] *ERROR* Failed to add display topology, DTM TA is not initialized.
Jul 19 16:47:22 code01 kernel: [drm] [Link 0] WARNING MOD_HDCP_STATUS_FAILURE IN STATE HDCP_UNINITIALIZED STAY COUNT 0
Jul 19 16:47:22 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:22 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:22 code01 kernel: videodev: Linux video capture interface: v2.00
Jul 19 16:47:22 code01 kernel: Console: switching to colour frame buffer device 240x67
Jul 19 16:47:22 code01 kernel: amdgpu 0000:04:00.0: fb0: amdgpudrmfb frame buffer device
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring gfx uses VM inv eng 0 on hub 0
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring comp_1.0.0 uses VM inv eng 1 on hub 0
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring comp_1.1.0 uses VM inv eng 4 on hub 0
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring comp_1.2.0 uses VM inv eng 5 on hub 0
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring comp_1.3.0 uses VM inv eng 6 on hub 0
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring comp_1.0.1 uses VM inv eng 7 on hub 0
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring comp_1.1.1 uses VM inv eng 8 on hub 0
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring comp_1.2.1 uses VM inv eng 9 on hub 0
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring comp_1.3.1 uses VM inv eng 10 on hub 0
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring kiq_2.1.0 uses VM inv eng 11 on hub 0
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring sdma0 uses VM inv eng 0 on hub 1
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring vcn_dec uses VM inv eng 1 on hub 1
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring vcn_enc0 uses VM inv eng 4 on hub 1
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring vcn_enc1 uses VM inv eng 5 on hub 1
Jul 19 16:47:23 code01 kernel: amdgpu 0000:04:00.0: ring jpeg_dec uses VM inv eng 6 on hub 1
Jul 19 16:47:23 code01 kernel: [drm] Initialized amdgpu 3.37.0 20150101 for 0000:04:00.0 on minor 0
Jul 19 16:47:23 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:23 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:23 code01 kernel: uvcvideo: Found UVC 1.00 device HD Webcam (04f2:b65a)
Jul 19 16:47:23 code01 kernel: uvcvideo: Failed to initialize entity for entity 6
Jul 19 16:47:23 code01 kernel: uvcvideo: Failed to register entities (-22).
Jul 19 16:47:23 code01 kernel: input: HD Webcam: HD Webcam as /devices/pci0000:00/0000:00:08.1/0000:04:00.3/usb1/1-3/1-3:1.0/input/input15
Jul 19 16:47:23 code01 kernel: usbcore: registered new interface driver uvcvideo
Jul 19 16:47:23 code01 kernel: USB Video Class driver (1.1.1)
Jul 19 16:47:23 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:23 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:23 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:23 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:23 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:23 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:23 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:23 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:23 code01 kernel: usbcore: registered new interface driver rtsx_usb
Jul 19 16:47:23 code01 kernel: EDAC amd64: F17h_M60h detected (node 0).
Jul 19 16:47:23 code01 kernel: EDAC amd64: Node 0: DRAM ECC disabled.
Jul 19 16:47:23 code01 kernel: Bluetooth: Core ver 2.22
Jul 19 16:47:23 code01 kernel: NET: Registered protocol family 31
Jul 19 16:47:23 code01 kernel: Bluetooth: HCI device and connection manager initialized
Jul 19 16:47:23 code01 kernel: Bluetooth: HCI socket layer initialized
Jul 19 16:47:23 code01 kernel: Bluetooth: L2CAP socket layer initialized
Jul 19 16:47:23 code01 kernel: Bluetooth: SCO socket layer initialized
Jul 19 16:47:23 code01 kernel: usbcore: registered new interface driver btusb
Jul 19 16:47:23 code01 kernel: Bluetooth: hci0: Firmware revision 0.0 build 212 week 13 2020
```

# dmidecode

```
# dmidecode 3.2
Getting SMBIOS data from sysfs.
SMBIOS 3.2.0 present.
Table at 0xCD015000.

Handle 0x0000, DMI type 0, 26 bytes
BIOS Information
	Vendor: American Megatrends Inc.
	Version: N.1.05MRO02
	Release Date: 06/04/2020
	Address: 0xF0000
	Runtime Size: 64 kB
	ROM Size: 16 MB
	Characteristics:
		PCI is supported
		BIOS is upgradeable
		BIOS shadowing is allowed
		Boot from CD is supported
		Selectable boot is supported
		BIOS ROM is socketed
		EDD is supported
		5.25"/1.2 MB floppy services are supported (int 13h)
		3.5"/720 kB floppy services are supported (int 13h)
		3.5"/2.88 MB floppy services are supported (int 13h)
		Print screen service is supported (int 5h)
		8042 keyboard services are supported (int 9h)
		Serial services are supported (int 14h)
		Printer services are supported (int 17h)
		ACPI is supported
		USB legacy is supported
		BIOS boot specification is supported
		Targeted content distribution is supported
		UEFI is supported
	BIOS Revision: 5.16
	Firmware Revision: 1.1

Handle 0x0001, DMI type 1, 27 bytes
System Information
	Manufacturer: MECHREVO
	Product Name: Code 01 Series PF5NU1G
	Version: Standard
	Serial Number: XXX
	UUID: XXX
	Wake-up Type: Power Switch
	SKU Number: 0001
	Family: RENOIR

Handle 0x0002, DMI type 2, 15 bytes
Base Board Information
	Manufacturer: MECHREVO
	Product Name: PF5NU1G
	Version: Standard
	Serial Number: Standard
	Asset Tag: Standard
	Features:
		Board is a hosting board
		Board is replaceable
	Location In Chassis: Standard
	Chassis Handle: 0x0003
	Type: Motherboard
	Contained Object Handles: 0

Handle 0x0003, DMI type 3, 22 bytes
Chassis Information
	Manufacturer: MECHREVO
	Type: Notebook
	Lock: Not Present
	Version: Standard
	Serial Number: Standard
	Asset Tag: Standard
	Boot-up State: Safe
	Power Supply State: Safe
	Thermal State: Safe
	Security Status: None
	OEM Information: 0x00000000
	Height: Unspecified
	Number Of Power Cords: 1
	Contained Elements: 0
	SKU Number: Standard

Handle 0x0004, DMI type 10, 6 bytes
On Board Device Information
	Type: Video
	Status: Enabled
	Description:    To Be Filled By O.E.M.

Handle 0x0005, DMI type 11, 5 bytes
OEM Strings
	String 1: Standard
	String 2: Standard
	String 3: Standard
	String 4: Standard
	String 5: Standard
	String 6: Standard
	String 7: Standard
	String 8: Standard
	String 9: Standard
	String 10: Standard
	String 11: FGM-PF5NU1GXXX
	String 12: PF5NU1G
	String 13: Standard
	String 14: Standard
	String 15: Standard
	String 16: Standard
	String 17: Standard
	String 18: Standard
	String 19: Standard
	String 20: Standard

Handle 0x0006, DMI type 12, 5 bytes
System Configuration Options
	Option 1: Standard

Handle 0x0007, DMI type 32, 20 bytes
System Boot Information
	Status: No errors detected

Handle 0x0008, DMI type 43, 31 bytes
TPM Device
	Vendor ID: AMD
	Specification Version: 2.0	Firmware Revision: 3.42
	Description: AMD	Characteristics:
		Family configurable via platform software support
	OEM-specific Information: 0x00000000

Handle 0x0009, DMI type 18, 23 bytes
32-bit Memory Error Information
	Type: OK
	Granularity: Unknown
	Operation: Unknown
	Vendor Syndrome: Unknown
	Memory Array Address: Unknown
	Device Address: Unknown
	Resolution: Unknown

Handle 0x000A, DMI type 16, 23 bytes
Physical Memory Array
	Location: System Board Or Motherboard
	Use: System Memory
	Error Correction Type: None
	Maximum Capacity: 32 GB
	Error Information Handle: 0x0009
	Number Of Devices: 2

Handle 0x000B, DMI type 19, 31 bytes
Memory Array Mapped Address
	Starting Address: 0x00000000000
	Ending Address: 0x003FFFFFFFF
	Range Size: 16 GB
	Physical Array Handle: 0x000A
	Partition Width: 2

Handle 0x000C, DMI type 7, 27 bytes
Cache Information
	Socket Designation: L1 - Cache
	Configuration: Enabled, Not Socketed, Level 1
	Operational Mode: Write Back
	Location: Internal
	Installed Size: 512 kB
	Maximum Size: 512 kB
	Supported SRAM Types:
		Pipeline Burst
	Installed SRAM Type: Pipeline Burst
	Speed: 1 ns
	Error Correction Type: Multi-bit ECC
	System Type: Unified
	Associativity: 8-way Set-associative

Handle 0x000D, DMI type 7, 27 bytes
Cache Information
	Socket Designation: L2 - Cache
	Configuration: Enabled, Not Socketed, Level 2
	Operational Mode: Write Back
	Location: Internal
	Installed Size: 4096 kB
	Maximum Size: 4096 kB
	Supported SRAM Types:
		Pipeline Burst
	Installed SRAM Type: Pipeline Burst
	Speed: 1 ns
	Error Correction Type: Multi-bit ECC
	System Type: Unified
	Associativity: 8-way Set-associative

Handle 0x000E, DMI type 7, 27 bytes
Cache Information
	Socket Designation: L3 - Cache
	Configuration: Enabled, Not Socketed, Level 3
	Operational Mode: Write Back
	Location: Internal
	Installed Size: 8192 kB
	Maximum Size: 8192 kB
	Supported SRAM Types:
		Pipeline Burst
	Installed SRAM Type: Pipeline Burst
	Speed: 1 ns
	Error Correction Type: Multi-bit ECC
	System Type: Unified
	Associativity: 16-way Set-associative

Handle 0x000F, DMI type 4, 48 bytes
Processor Information
	Socket Designation: FP6
	Type: Central Processor
	Family: Zen
	Manufacturer: Advanced Micro Devices, Inc.
	ID: 01 0F 86 00 FF FB 8B 17
	Signature: Family 23, Model 96, Stepping 1
	Flags:
		FPU (Floating-point unit on-chip)
		VME (Virtual mode extension)
		DE (Debugging extension)
		PSE (Page size extension)
		TSC (Time stamp counter)
		MSR (Model specific registers)
		PAE (Physical address extension)
		MCE (Machine check exception)
		CX8 (CMPXCHG8 instruction supported)
		APIC (On-chip APIC hardware supported)
		SEP (Fast system call)
		MTRR (Memory type range registers)
		PGE (Page global enable)
		MCA (Machine check architecture)
		CMOV (Conditional move instruction supported)
		PAT (Page attribute table)
		PSE-36 (36-bit page size extension)
		CLFSH (CLFLUSH instruction supported)
		MMX (MMX technology supported)
		FXSR (FXSAVE and FXSTOR instructions supported)
		SSE (Streaming SIMD extensions)
		SSE2 (Streaming SIMD extensions 2)
		HTT (Multi-threading)
	Version: AMD Ryzen 7 4800H with Radeon Graphics         
	Voltage: 1.2 V
	External Clock: 100 MHz
	Max Speed: 4300 MHz
	Current Speed: 2900 MHz
	Status: Populated, Enabled
	Upgrade: None
	L1 Cache Handle: 0x000C
	L2 Cache Handle: 0x000D
	L3 Cache Handle: 0x000E
	Serial Number: Unknown
	Asset Tag: Unknown
	Part Number: Unknown
	Core Count: 8
	Core Enabled: 8
	Thread Count: 16
	Characteristics:
		64-bit capable
		Multi-Core
		Hardware Thread
		Execute Protection
		Enhanced Virtualization
		Power/Performance Control

Handle 0x0010, DMI type 18, 23 bytes
32-bit Memory Error Information
	Type: OK
	Granularity: Unknown
	Operation: Unknown
	Vendor Syndrome: Unknown
	Memory Array Address: Unknown
	Device Address: Unknown
	Resolution: Unknown

Handle 0x0011, DMI type 17, 84 bytes
Memory Device
	Array Handle: 0x000A
	Error Information Handle: 0x0010
	Total Width: 64 bits
	Data Width: 64 bits
	Size: 8192 MB
	Form Factor: SODIMM
	Set: None
	Locator: DIMM 0
	Bank Locator: P0 CHANNEL A
	Type: DDR4
	Type Detail: Synchronous Unbuffered (Unregistered)
	Speed: 3200 MT/s
	Manufacturer: Micron Technology
	Serial Number: XXX
	Asset Tag: Not Specified
	Part Number: 8ATF1G64HZ-3G2J1    
	Rank: 1
	Configured Memory Speed: 3200 MT/s
	Minimum Voltage: 1.2 V
	Maximum Voltage: 1.2 V
	Configured Voltage: 1.2 V
	Memory Technology: DRAM
	Memory Operating Mode Capability: Volatile memory
	Firmware Version: Unknown
	Module Manufacturer ID: Bank 1, Hex 0x2C
	Module Product ID: Unknown
	Memory Subsystem Controller Manufacturer ID: Unknown
	Memory Subsystem Controller Product ID: Unknown
	Non-Volatile Size: None
	Volatile Size: 8 GB
	Cache Size: None
	Logical Size: None

Handle 0x0012, DMI type 20, 35 bytes
Memory Device Mapped Address
	Starting Address: 0x00000000000
	Ending Address: 0x003FFFFFFFF
	Range Size: 16 GB
	Physical Device Handle: 0x0011
	Memory Array Mapped Address Handle: 0x000B
	Partition Row Position: Unknown
	Interleave Position: Unknown
	Interleaved Data Depth: Unknown

Handle 0x0013, DMI type 18, 23 bytes
32-bit Memory Error Information
	Type: OK
	Granularity: Unknown
	Operation: Unknown
	Vendor Syndrome: Unknown
	Memory Array Address: Unknown
	Device Address: Unknown
	Resolution: Unknown

Handle 0x0014, DMI type 17, 84 bytes
Memory Device
	Array Handle: 0x000A
	Error Information Handle: 0x0013
	Total Width: 64 bits
	Data Width: 64 bits
	Size: 8192 MB
	Form Factor: SODIMM
	Set: None
	Locator: DIMM 0
	Bank Locator: P0 CHANNEL B
	Type: DDR4
	Type Detail: Synchronous Unbuffered (Unregistered)
	Speed: 3200 MT/s
	Manufacturer: Micron Technology
	Serial Number: XXX
	Asset Tag: Not Specified
	Part Number: 8ATF1G64HZ-3G2J1    
	Rank: 1
	Configured Memory Speed: 3200 MT/s
	Minimum Voltage: 1.2 V
	Maximum Voltage: 1.2 V
	Configured Voltage: 1.2 V
	Memory Technology: DRAM
	Memory Operating Mode Capability: Volatile memory
	Firmware Version: Unknown
	Module Manufacturer ID: Bank 1, Hex 0x2C
	Module Product ID: Unknown
	Memory Subsystem Controller Manufacturer ID: Unknown
	Memory Subsystem Controller Product ID: Unknown
	Non-Volatile Size: None
	Volatile Size: 8 GB
	Cache Size: None
	Logical Size: None

Handle 0x0015, DMI type 20, 35 bytes
Memory Device Mapped Address
	Starting Address: 0x00000000000
	Ending Address: 0x003FFFFFFFF
	Range Size: 16 GB
	Physical Device Handle: 0x0014
	Memory Array Mapped Address Handle: 0x000B
	Partition Row Position: Unknown
	Interleave Position: Unknown
	Interleaved Data Depth: Unknown

Handle 0x0016, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J2304/J2300
	Internal Connector Type: None
	External Reference Designator: Keyboard
	External Connector Type: PS/2
	Port Type: Keyboard Port

Handle 0x0017, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J3811
	Internal Connector Type: None
	External Reference Designator: Touch pad
	External Connector Type: PS/2
	Port Type: Mouse Port

Handle 0x0018, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J1504
	Internal Connector Type: None
	External Reference Designator: USB 3.0
	External Connector Type: Access Bus (USB)
	Port Type: USB

Handle 0x0019, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J1500
	Internal Connector Type: None
	External Reference Designator: USB 3.1
	External Connector Type: Access Bus (USB)
	Port Type: USB

Handle 0x001A, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J1502
	Internal Connector Type: None
	External Reference Designator: USB 3.1
	External Connector Type: Access Bus (USB)
	Port Type: USB

Handle 0x001B, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J1501
	Internal Connector Type: None
	External Reference Designator: USB 3.1 Type-C
	External Connector Type: Access Bus (USB)
	Port Type: USB

Handle 0x001C, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J1503
	Internal Connector Type: None
	External Reference Designator: USB 3.1 Type-C
	External Connector Type: Access Bus (USB)
	Port Type: USB

Handle 0x001D, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J1300
	Internal Connector Type: None
	External Reference Designator: Network
	External Connector Type: RJ-45
	Port Type: Network Port

Handle 0x001E, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J1701
	Internal Connector Type: SAS/SATA Plug Receptacle
	External Reference Designator: Sata HDD
	External Connector Type: None
	Port Type: SATA

Handle 0x001F, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J1703
	Internal Connector Type: SAS/SATA Plug Receptacle
	External Reference Designator: Sata ODD
	External Connector Type: None
	Port Type: SATA

Handle 0x0020, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J1101
	Internal Connector Type: None
	External Reference Designator: DP0
	External Connector Type: None
	Port Type: Video Port

Handle 0x0021, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J1100
	Internal Connector Type: None
	External Reference Designator: DP1
	External Connector Type: None
	Port Type: Video Port

Handle 0x0022, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J2103
	Internal Connector Type: None
	External Reference Designator: Microphone
	External Connector Type: Mini Jack (headphones)
	Port Type: Audio Port

Handle 0x0023, DMI type 8, 9 bytes
Port Connector Information
	Internal Reference Designator: J2105
	Internal Connector Type: None
	External Reference Designator: Headphone
	External Connector Type: Mini Jack (headphones)
	Port Type: Audio Port

Handle 0x0024, DMI type 9, 17 bytes
System Slot Information
	Designation: J3604
	Type: x8 PCI Express x8
	Current Usage: Available
	Length: Short
	ID: 1
	Characteristics:
		3.3 V is provided
		PME signal is supported
		Hot-plug devices are supported
	Bus Address: 0200:00:01.1

Handle 0x0025, DMI type 9, 17 bytes
System Slot Information
	Designation: J3711
	Type: x1 M.2 Socket 1-SD
	Current Usage: In Use
	Length: Short
	Characteristics:
		3.3 V is provided
		PME signal is supported
		Hot-plug devices are supported
	Bus Address: 0000:00:01.2

Handle 0x0026, DMI type 9, 17 bytes
System Slot Information
	Designation: J3704
	Type: x2 M.2 Socket 3
	Current Usage: Available
	Length: Short
	Characteristics:
		3.3 V is provided
		PME signal is supported
		Hot-plug devices are supported
	Bus Address: 0200:00:01.7

Handle 0x0027, DMI type 9, 17 bytes
System Slot Information
	Designation: J3709
	Type: x1 M.2 Socket 1-SD
	Current Usage: Available
	Length: Short
	Characteristics:
		3.3 V is provided
		PME signal is supported
		Hot-plug devices are supported
	Bus Address: 0200:00:01.5

Handle 0x0028, DMI type 41, 11 bytes
Onboard Device
	Reference Designation: Onboard LAN Brodcom
	Type: Ethernet
	Status: Enabled
	Type Instance: 1
	Bus Address: 0000:02:00.0

Handle 0x0029, DMI type 41, 11 bytes
Onboard Device
	Reference Designation: HD Audio Controller
	Type: Sound
	Status: Enabled
	Type Instance: 1
	Bus Address: 0000:04:00.6

Handle 0x002A, DMI type 13, 22 bytes
BIOS Language Information
	Language Description Format: Long
	Installable Languages: 1
		en|US|iso8859-1
	Currently Installed Language: en|US|iso8859-1

Handle 0x002B, DMI type 127, 4 bytes
End Of Table
```

# inxi

`inxi -F -xxx`

```
System:
  Host: code01 Kernel: 5.7.9-arch1-1 x86_64 bits: 64 compiler: gcc v: 10.1.0 
  Desktop: Openbox 3.6.1 info: tint2 dm: LightDM 1.30.0 Distro: Arch Linux 
Machine:
  Type: Laptop System: MECHREVO product: Code 01 Series PF5NU1G v: Standard 
  serial: <superuser/root required> 
  Mobo: MECHREVO model: PF5NU1G v: Standard 
  serial: <superuser/root required> UEFI: American Megatrends v: N.1.05MRO02 
  date: 06/04/2020 
Battery:
  ID-1: BAT0 charge: 43.1 Wh condition: 91.6/91.6 Wh (100%) volts: 11.2/11.6 
  model: standard type: Li-ion serial: 00001 status: Discharging 
CPU:
  Topology: 8-Core model: AMD Ryzen 7 4800H with Radeon Graphics bits: 64 
  type: MT MCP arch: Zen rev: 1 L2 cache: 4096 KiB 
  flags: avx avx2 lm nx pae sse sse2 sse3 sse4_1 sse4_2 sse4a ssse3 svm 
  bogomips: 92666 
  Speed: 1814 MHz min/max: 1400/2900 MHz boost: enabled Core speeds (MHz): 
  1: 2481 2: 2537 3: 1397 4: 1397 5: 1397 6: 1397 7: 1397 8: 1397 9: 1274 
  10: 1272 11: 1274 12: 1274 13: 1277 14: 1274 15: 1397 16: 1397 
Graphics:
  Device-1: AMD Renoir vendor: Tongfang Hongkong Limited driver: amdgpu 
  v: kernel bus ID: 04:00.0 chip ID: 1002:1636 
  Device-2: Chicony HD Webcam type: USB driver: uvcvideo bus ID: 1-3:2 
  chip ID: 04f2:b65a serial: 0001 
  Display: x11 server: X.Org 1.20.8 compositor: picom v: git-e553e 
  driver: modesetting unloaded: vesa alternate: ati,fbdev 
  resolution: 1920x1080~60Hz s-dpi: 96 
  OpenGL: renderer: AMD RENOIR (DRM 3.37.0 5.7.9-arch1-1 LLVM 10.0.0) 
  v: 4.6 Mesa 20.1.3 direct render: Yes 
Audio:
  Device-1: AMD vendor: Tongfang Hongkong Limited driver: snd_hda_intel 
  v: kernel bus ID: 04:00.1 chip ID: 1002:1637 
  Device-2: AMD Raven/Raven2/FireFlight/Renoir Audio Processor 
  vendor: Tongfang Hongkong Limited driver: N/A bus ID: 04:00.5 
  chip ID: 1022:15e2 
  Device-3: AMD Family 17h HD Audio vendor: Tongfang Hongkong Limited 
  driver: snd_hda_intel v: kernel bus ID: 04:00.6 chip ID: 1022:15e3 
  Sound Server: ALSA v: k5.7.9-arch1-1 
Network:
  Device-1: Intel Wi-Fi 6 AX200 driver: iwlwifi v: kernel bus ID: 01:00.0 
  chip ID: 8086:2723 
  IF: wlp1s0 state: up mac: a8:7e:ea:38:81:aa 
  Device-2: Realtek RTL8111/8168/8411 PCI Express Gigabit Ethernet 
  vendor: Tongfang Hongkong Limited driver: r8169 v: kernel port: f000 
  bus ID: 02:00.0 chip ID: 10ec:8168 
  IF: eno1 state: down mac: b0:25:aa:39:c5:78 
Drives:
  Local Storage: total: 476.94 GiB used: 93.41 GiB (19.6%) 
  ID-1: /dev/nvme0n1 model: PM8512GPTCB4B8TF-E13T4 size: 476.94 GiB 
  speed: 31.6 Gb/s lanes: 4 serial: XXX rev: EDFM00.5 
  scheme: GPT
Sensors:
  System Temperatures: cpu: 39.5 C mobo: N/A gpu: amdgpu temp: 38 C 
  Fan Speeds (RPM): N/A 
Info:
  Processes: 407 Uptime: 3h 52m Memory: 15.12 GiB used: 6.57 GiB (43.4%) 
  Init: systemd v: 245 Compilers: gcc: 10.1.0 Packages: pacman: 591 
  Shell: fish v: 3.1.2 running in: termite inxi: 3.1.04
```

### lshw

```
code01
    description: Notebook
    product: Code 01 Series PF5NU1G (0001)
    vendor: MECHREVO
    version: Standard
    serial: XXX
    width: 64 bits
    capabilities: smbios-3.2.0 dmi-3.2.0 smp vsyscall32
    configuration: boot=normal chassis=notebook family=RENOIR sku=0001 uuid=XXX
  *-core
       description: Motherboard
       product: PF5NU1G
       vendor: MECHREVO
       physical id: 0
       version: Standard
       serial: Standard
       slot: Standard
     *-firmware
          description: BIOS
          vendor: American Megatrends Inc.
          physical id: 0
          version: N.1.05MRO02
          date: 06/04/2020
          size: 64KiB
          capacity: 16MiB
          capabilities: pci upgrade shadowing cdboot bootselect socketedrom edd int13floppy1200 int13floppy720 int13floppy2880 int5printscreen int9keyboard int14serial int17printer acpi usb biosbootspecification uefi
     *-memory
          description: System Memory
          physical id: a
          slot: System board or motherboard
          size: 16GiB
        *-bank:0
             description: SODIMM DDR4 Synchronous Unbuffered (Unregistered) 3200 MHz (0.3 ns)
             product: 8ATF1G64HZ-3G2J1
             vendor: Micron Technology
             physical id: 0
             serial: XXX
             slot: DIMM 0
             size: 8GiB
             width: 64 bits
             clock: 3200MHz (0.3ns)
        *-bank:1
             description: SODIMM DDR4 Synchronous Unbuffered (Unregistered) 3200 MHz (0.3 ns)
             product: 8ATF1G64HZ-3G2J1
             vendor: Micron Technology
             physical id: 1
             serial: XXX
             slot: DIMM 0
             size: 8GiB
             width: 64 bits
             clock: 3200MHz (0.3ns)
     *-cache:0
          description: L1 cache
          physical id: c
          slot: L1 - Cache
          size: 512KiB
          capacity: 512KiB
          clock: 1GHz (1.0ns)
          capabilities: pipeline-burst internal write-back unified
          configuration: level=1
     *-cache:1
          description: L2 cache
          physical id: d
          slot: L2 - Cache
          size: 4MiB
          capacity: 4MiB
          clock: 1GHz (1.0ns)
          capabilities: pipeline-burst internal write-back unified
          configuration: level=2
     *-cache:2
          description: L3 cache
          physical id: e
          slot: L3 - Cache
          size: 8MiB
          capacity: 8MiB
          clock: 1GHz (1.0ns)
          capabilities: pipeline-burst internal write-back unified
          configuration: level=3
     *-cpu
          description: CPU
          product: AMD Ryzen 7 4800H with Radeon Graphics
          vendor: Advanced Micro Devices [AMD]
          physical id: f
          bus info: cpu@0
          version: AMD Ryzen 7 4800H with Radeon Graphics
          serial: Unknown
          slot: FP6
          size: 1831MHz
          capacity: 2900MHz
          width: 64 bits
          clock: 100MHz
          capabilities: lm fpu fpu_exception wp vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ht syscall nx mmxext fxsr_opt pdpe1gb rdtscp x86-64 constant_tsc rep_good nopl nonstop_tsc cpuid extd_apicid aperfmperf pni pclmulqdq monitor ssse3 fma cx16 sse4_1 sse4_2 movbe popcnt aes xsave avx f16c rdrand lahf_lm cmp_legacy svm extapic cr8_legacy abm sse4a misalignsse 3dnowprefetch osvw ibs skinit wdt tce topoext perfctr_core perfctr_nb bpext perfctr_llc mwaitx cpb cat_l3 cdp_l3 hw_pstate ssbd mba ibrs ibpb stibp vmmcall fsgsbase bmi1 avx2 smep bmi2 cqm rdt_a rdseed adx smap clflushopt clwb sha_ni xsaveopt xsavec xgetbv1 xsaves cqm_llc cqm_occup_llc cqm_mbm_total cqm_mbm_local clzero irperf xsaveerptr rdpru wbnoinvd arat npt lbrv svm_lock nrip_save tsc_scale vmcb_clean flushbyasid decodeassists pausefilter pfthreshold avic v_vmsave_vmload vgif umip rdpid overflow_recov succor smca cpufreq
          configuration: cores=8 enabledcores=8 threads=16
     *-pci:0
          description: Host bridge
          product: Renoir Root Complex
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 100
          bus info: pci@0000:00:00.0
          version: 00
          width: 32 bits
          clock: 33MHz
        *-generic UNCLAIMED
             description: IOMMU
             product: Renoir IOMMU
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 0.2
             bus info: pci@0000:00:00.2
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: msi ht cap_list
             configuration: latency=0
        *-pci:0
             description: PCI bridge
             product: Renoir PCIe GPP Bridge
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 1.2
             bus info: pci@0000:00:01.2
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi ht normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:26 memory:fea00000-feafffff
           *-network
                description: Wireless interface
                product: Wi-Fi 6 AX200
                vendor: Intel Corporation
                physical id: 0
                bus info: pci@0000:01:00.0
                logical name: wlp1s0
                version: 1a
                serial: a8:7e:ea:38:81:aa
                width: 64 bits
                clock: 33MHz
                capabilities: pm msi pciexpress msix bus_master cap_list ethernet physical wireless
                configuration: broadcast=yes driver=iwlwifi driverversion=5.7.9-arch1-1 firmware=53.c31ac674.0 cc-a0-53.ucode ip=192.168.0.50 latency=0 link=yes multicast=yes wireless=IEEE 802.11
                resources: irq:71 memory:fea00000-fea03fff
        *-pci:1
             description: PCI bridge
             product: Renoir PCIe GPP Bridge
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 1.3
             bus info: pci@0000:00:01.3
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi ht normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:27 ioport:f000(size=4096) memory:fe900000-fe9fffff
           *-network
                description: Ethernet interface
                product: RTL8111/8168/8411 PCI Express Gigabit Ethernet Controller
                vendor: Realtek Semiconductor Co., Ltd.
                physical id: 0
                bus info: pci@0000:02:00.0
                logical name: eno1
                version: 15
                serial: b0:25:aa:39:c5:78
                width: 64 bits
                clock: 33MHz
                capabilities: pm msi pciexpress msix bus_master cap_list ethernet physical
                configuration: broadcast=yes driver=r8169 latency=0 multicast=yes
                resources: irq:24 ioport:f000(size=256) memory:fe904000-fe904fff memory:fe900000-fe903fff
        *-pci:2
             description: PCI bridge
             product: Renoir PCIe GPP Bridge
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 2.4
             bus info: pci@0000:00:02.4
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi ht normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:28 memory:fe800000-fe8fffff
           *-nvme
                description: NVMe device
                product: PM8512GPTCB4B8TF-E13T4
                vendor: Phison Electronics Corporation
                physical id: 0
                bus info: pci@0000:03:00.0
                logical name: /dev/nvme0
                version: EDFM00.5
                serial: XXX
                width: 64 bits
                clock: 33MHz
                capabilities: nvme pciexpress msix msi pm nvm_express bus_master cap_list
                configuration: driver=nvme latency=0 nqn=nqn.2014.08.org.nvmexpress:19871987036C07060C1103718123PM8512GPTCB4B8TF-E13T4 state=live
                resources: irq:32 memory:fe800000-fe803fff
              *-namespace
                   description: NVMe disk
                   physical id: 1
                   bus info: nvme@0:1
                   logical name: /dev/nvme0n1
                   size: 476GiB (512GB)
                   capabilities: gpt-1.00 partitioned partitioned:gpt
                   configuration: guid=XXX logicalsectorsize=512 sectorsize=512 wwid=XXX
        *-pci:3
             description: PCI bridge
             product: Renoir Internal PCIe GPP Bridge to Bus
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 8.1
             bus info: pci@0000:00:08.1
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:29 ioport:e000(size=4096) memory:fe300000-fe6fffff ioport:d0000000(size=270532608)
           *-display
                description: VGA compatible controller
                product: Renoir
                vendor: Advanced Micro Devices, Inc. [AMD/ATI]
                physical id: 0
                bus info: pci@0000:04:00.0
                version: c6
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix vga_controller bus_master cap_list
                configuration: driver=amdgpu latency=0
                resources: irq:54 memory:d0000000-dfffffff memory:e0000000-e01fffff ioport:e000(size=256) memory:fe600000-fe67ffff
           *-multimedia:0
                description: Audio device
                product: Advanced Micro Devices, Inc. [AMD/ATI]
                vendor: Advanced Micro Devices, Inc. [AMD/ATI]
                physical id: 0.1
                bus info: pci@0000:04:00.1
                version: 00
                width: 32 bits
                clock: 33MHz
                capabilities: pm pciexpress msi bus_master cap_list
                configuration: driver=snd_hda_intel latency=0
                resources: irq:70 memory:fe6c8000-fe6cbfff
           *-generic
                description: Encryption controller
                product: Family 17h (Models 10h-1fh) Platform Security Processor
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.2
                bus info: pci@0000:04:00.2
                version: 00
                width: 32 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix bus_master cap_list
                configuration: driver=ccp latency=0
                resources: irq:65 memory:fe500000-fe5fffff memory:fe6cc000-fe6cdfff
           *-usb:0
                description: USB controller
                product: Renoir USB 3.1
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.3
                bus info: pci@0000:04:00.3
                version: 00
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix xhci cap_list
                configuration: driver=xhci_hcd latency=0
                resources: irq:45 memory:fe400000-fe4fffff
              *-usbhost:0
                   product: xHCI Host Controller
                   vendor: Linux 5.7.9-arch1-1 xhci-hcd
                   physical id: 0
                   bus info: usb@1
                   logical name: usb1
                   version: 5.07
                   capabilities: usb-2.00
                   configuration: driver=hub slots=4 speed=480Mbit/s
                 *-usb:0
                      description: Video
                      product: HD Webcam
                      vendor: Chicony Electronics Co.,Ltd.
                      physical id: 3
                      bus info: usb@1:3
                      version: 22.10
                      serial: 0001
                      capabilities: usb-2.01
                      configuration: driver=uvcvideo maxpower=500mA speed=480Mbit/s
                 *-usb:1
                      description: USB hub
                      product: USB2.0 Hub
                      vendor: Genesys Logic, Inc.
                      physical id: 4
                      bus info: usb@1:4
                      version: 60.70
                      capabilities: usb-2.00
                      configuration: driver=hub maxpower=100mA slots=4 speed=480Mbit/s
                    *-usb:0
                         description: MMC Host
                         product: USB2.0-CRW
                         vendor: Generic
                         physical id: 3
                         bus info: usb@1:4.3
                         logical name: mmc0
                         version: 39.60
                         serial: 20100201396000000
                         capabilities: usb-2.00
                         configuration: driver=rtsx_usb maxpower=500mA speed=480Mbit/s
                    *-usb:1
                         description: Bluetooth wireless interface
                         vendor: Intel Corp.
                         physical id: 4
                         bus info: usb@1:4.4
                         version: 0.01
                         capabilities: bluetooth usb-2.01
                         configuration: driver=btusb maxpower=100mA speed=12Mbit/s
              *-usbhost:1
                   product: xHCI Host Controller
                   vendor: Linux 5.7.9-arch1-1 xhci-hcd
                   physical id: 1
                   bus info: usb@2
                   logical name: usb2
                   version: 5.07
                   capabilities: usb-3.10
                   configuration: driver=hub slots=2 speed=10000Mbit/s
           *-usb:1
                description: USB controller
                product: Renoir USB 3.1
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.4
                bus info: pci@0000:04:00.4
                version: 00
                width: 64 bits
                clock: 33MHz
                capabilities: pm pciexpress msi msix xhci cap_list
                configuration: driver=xhci_hcd latency=0
                resources: irq:54 memory:fe300000-fe3fffff
              *-usbhost:0
                   product: xHCI Host Controller
                   vendor: Linux 5.7.9-arch1-1 xhci-hcd
                   physical id: 0
                   bus info: usb@3
                   logical name: usb3
                   version: 5.07
                   capabilities: usb-2.00
                   configuration: driver=hub slots=4 speed=480Mbit/s
              *-usbhost:1
                   product: xHCI Host Controller
                   vendor: Linux 5.7.9-arch1-1 xhci-hcd
                   physical id: 1
                   bus info: usb@4
                   logical name: usb4
                   version: 5.07
                   capabilities: usb-3.10
                   configuration: driver=hub slots=2 speed=10000Mbit/s
           *-multimedia:1 UNCLAIMED
                description: Multimedia controller
                product: Raven/Raven2/FireFlight/Renoir Audio Processor
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.5
                bus info: pci@0000:04:00.5
                version: 01
                width: 32 bits
                clock: 33MHz
                capabilities: pm pciexpress msi cap_list
                configuration: latency=0
                resources: memory:fe680000-fe6bffff
           *-multimedia:2
                description: Audio device
                product: Family 17h (Models 10h-1fh) HD Audio Controller
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.6
                bus info: pci@0000:04:00.6
                version: 00
                width: 32 bits
                clock: 33MHz
                capabilities: pm pciexpress msi bus_master cap_list
                configuration: driver=snd_hda_intel latency=0
                resources: irq:34 memory:fe6c0000-fe6c7fff
        *-pci:4
             description: PCI bridge
             product: Renoir Internal PCIe GPP Bridge to Bus
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 8.2
             bus info: pci@0000:00:08.2
             version: 00
             width: 32 bits
             clock: 33MHz
             capabilities: pci pm pciexpress msi normal_decode bus_master cap_list
             configuration: driver=pcieport
             resources: irq:30 memory:fe700000-fe7fffff
           *-sata:0
                description: SATA controller
                product: FCH SATA Controller [AHCI mode]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0
                bus info: pci@0000:05:00.0
                version: 81
                width: 32 bits
                clock: 33MHz
                capabilities: sata pm pciexpress msi ahci_1.0 bus_master cap_list
                configuration: driver=ahci latency=0
                resources: irq:33 memory:fe701000-fe7017ff
           *-sata:1
                description: SATA controller
                product: FCH SATA Controller [AHCI mode]
                vendor: Advanced Micro Devices, Inc. [AMD]
                physical id: 0.1
                bus info: pci@0000:05:00.1
                version: 81
                width: 32 bits
                clock: 33MHz
                capabilities: sata pm pciexpress msi ahci_1.0 bus_master cap_list
                configuration: driver=ahci latency=0
                resources: irq:36 memory:fe700000-fe7007ff
        *-serial
             description: SMBus
             product: FCH SMBus Controller
             vendor: Advanced Micro Devices, Inc. [AMD]
             physical id: 14
             bus info: pci@0000:00:14.0
             version: 51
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
     *-pci:1
          description: Host bridge
          product: Renoir PCIe Dummy Host Bridge
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 101
          bus info: pci@0000:00:01.0
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:2
          description: Host bridge
          product: Renoir PCIe Dummy Host Bridge
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 102
          bus info: pci@0000:00:02.0
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:3
          description: Host bridge
          product: Renoir PCIe Dummy Host Bridge
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 103
          bus info: pci@0000:00:08.0
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:4
          description: Host bridge
          product: Renoir Device 24: Function 0
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 104
          bus info: pci@0000:00:18.0
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:5
          description: Host bridge
          product: Renoir Device 24: Function 1
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 105
          bus info: pci@0000:00:18.1
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:6
          description: Host bridge
          product: Renoir Device 24: Function 2
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 106
          bus info: pci@0000:00:18.2
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:7
          description: Host bridge
          product: Renoir Device 24: Function 3
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 107
          bus info: pci@0000:00:18.3
          version: 00
          width: 32 bits
          clock: 33MHz
          configuration: driver=k10temp
          resources: irq:0
     *-pci:8
          description: Host bridge
          product: Renoir Device 24: Function 4
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 108
          bus info: pci@0000:00:18.4
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:9
          description: Host bridge
          product: Renoir Device 24: Function 5
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 109
          bus info: pci@0000:00:18.5
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:10
          description: Host bridge
          product: Renoir Device 24: Function 6
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 10a
          bus info: pci@0000:00:18.6
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pci:11
          description: Host bridge
          product: Renoir Device 24: Function 7
          vendor: Advanced Micro Devices, Inc. [AMD]
          physical id: 10b
          bus info: pci@0000:00:18.7
          version: 00
          width: 32 bits
          clock: 33MHz
     *-pnp00:00
          product: System Board
          physical id: 1
          capabilities: pnp
          configuration: driver=system
     *-pnp00:01
          product: AT Real-Time Clock
          physical id: 2
          capabilities: pnp
          configuration: driver=rtc_cmos
     *-pnp00:02
          product: IBM Enhanced keyboard controller (101/2-key)
          physical id: 3
          capabilities: pnp
          configuration: driver=i8042 kbd
     *-pnp00:03
          product: Motherboard registers
          physical id: 4
          capabilities: pnp
          configuration: driver=system
```

# tlp-stat

```
--- TLP 1.3.1 --------------------------------------------

+++ Configured Settings:
defaults.conf L0004: TLP_ENABLE="1"
defaults.conf L0005: TLP_PERSISTENT_DEFAULT="0"
defaults.conf L0006: DISK_IDLE_SECS_ON_AC="0"
defaults.conf L0007: DISK_IDLE_SECS_ON_BAT="2"
defaults.conf L0008: MAX_LOST_WORK_SECS_ON_AC="15"
defaults.conf L0009: MAX_LOST_WORK_SECS_ON_BAT="60"
defaults.conf L0010: CPU_ENERGY_PERF_POLICY_ON_AC="balance_performance"
defaults.conf L0011: CPU_ENERGY_PERF_POLICY_ON_BAT="balance_power"
defaults.conf L0012: SCHED_POWERSAVE_ON_AC="0"
defaults.conf L0013: SCHED_POWERSAVE_ON_BAT="1"
defaults.conf L0014: NMI_WATCHDOG="0"
defaults.conf L0015: DISK_DEVICES="nvme0n1 sda"
defaults.conf L0016: DISK_APM_LEVEL_ON_AC="254 254"
defaults.conf L0017: DISK_APM_LEVEL_ON_BAT="128 128"
defaults.conf L0018: DISK_IOSCHED="keep keep"
defaults.conf L0019: SATA_LINKPWR_ON_AC="med_power_with_dipm max_performance"
defaults.conf L0020: SATA_LINKPWR_ON_BAT="med_power_with_dipm min_power"
defaults.conf L0021: AHCI_RUNTIME_PM_TIMEOUT="15"
defaults.conf L0022: PCIE_ASPM_ON_AC="default"
defaults.conf L0023: PCIE_ASPM_ON_BAT="default"
defaults.conf L0024: RADEON_POWER_PROFILE_ON_AC="default"
defaults.conf L0025: RADEON_POWER_PROFILE_ON_BAT="default"
defaults.conf L0026: RADEON_DPM_PERF_LEVEL_ON_AC="auto"
defaults.conf L0027: RADEON_DPM_PERF_LEVEL_ON_BAT="auto"
defaults.conf L0028: WIFI_PWR_ON_AC="off"
defaults.conf L0029: WIFI_PWR_ON_BAT="on"
defaults.conf L0030: WOL_DISABLE="Y"
defaults.conf L0031: SOUND_POWER_SAVE_ON_AC="0"
defaults.conf L0032: SOUND_POWER_SAVE_ON_BAT="1"
defaults.conf L0033: SOUND_POWER_SAVE_CONTROLLER="Y"
defaults.conf L0034: BAY_POWEROFF_ON_AC="0"
defaults.conf L0035: BAY_POWEROFF_ON_BAT="0"
defaults.conf L0036: BAY_DEVICE="sr0"
defaults.conf L0037: RUNTIME_PM_ON_AC="on"
defaults.conf L0038: RUNTIME_PM_ON_BAT="auto"
defaults.conf L0039: RUNTIME_PM_DRIVER_BLACKLIST="amdgpu mei_me nouveau nvidia pcieport radeon"
defaults.conf L0040: USB_AUTOSUSPEND="1"
defaults.conf L0041: USB_BLACKLIST_BTUSB="0"
defaults.conf L0042: USB_BLACKLIST_PHONE="0"
defaults.conf L0043: USB_BLACKLIST_PRINTER="1"
defaults.conf L0044: USB_BLACKLIST_WWAN="0"
defaults.conf L0045: USB_AUTOSUSPEND_DISABLE_ON_SHUTDOWN="0"
defaults.conf L0046: RESTORE_DEVICE_STATE_ON_STARTUP="0"
defaults.conf L0047: RESTORE_THRESHOLDS_ON_BAT="0"
defaults.conf L0048: NATACPI_ENABLE="1"
defaults.conf L0049: TPACPI_ENABLE="1"
defaults.conf L0050: TPSMAPI_ENABLE="1"

+++ System Info
System         = MECHREVO Standard Code 01 Series PF5NU1G
BIOS           = N.1.05MRO02
Kernel         = 5.7.9-arch1-1 #1 SMP PREEMPT Thu, 16 Jul 2020 19:34:49 +0000 x86_64
/proc/cmdline  = initrd=\amd-ucode.img initrd=\intel-ucode.img initrd=\initramfs-linux.img root=/dev/nvme0n1p2 rw
Init system    = systemd 
Boot mode      = UEFI

+++ TLP Status
State          = enabled
RDW state      = not installed
Last run       = 08:24:50 PM,    169 sec(s) ago
Mode           = battery
Power source   = battery

Notice: systemd-rfkill.service is not masked -- invoke "systemctl mask systemd-rfkill.service" to correct this!
Notice: systemd-rfkill.socket is not masked -- invoke "systemctl mask systemd-rfkill.socket" to correct this!

+++ Processor
CPU model      = AMD Ryzen 7 4800H with Radeon Graphics

/sys/devices/system/cpu/cpu0/cpufreq/scaling_driver    = acpi-cpufreq
/sys/devices/system/cpu/cpu0/cpufreq/scaling_governor  = schedutil
/sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu0/cpufreq/scaling_min_freq  =  1400000 [kHz]
/sys/devices/system/cpu/cpu0/cpufreq/scaling_max_freq  =  2900000 [kHz]
/sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu10/cpufreq/scaling_driver   = acpi-cpufreq
/sys/devices/system/cpu/cpu10/cpufreq/scaling_governor = schedutil
/sys/devices/system/cpu/cpu10/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu10/cpufreq/scaling_min_freq =  1400000 [kHz]
/sys/devices/system/cpu/cpu10/cpufreq/scaling_max_freq =  2900000 [kHz]
/sys/devices/system/cpu/cpu10/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu11/cpufreq/scaling_driver   = acpi-cpufreq
/sys/devices/system/cpu/cpu11/cpufreq/scaling_governor = schedutil
/sys/devices/system/cpu/cpu11/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu11/cpufreq/scaling_min_freq =  1400000 [kHz]
/sys/devices/system/cpu/cpu11/cpufreq/scaling_max_freq =  2900000 [kHz]
/sys/devices/system/cpu/cpu11/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu12/cpufreq/scaling_driver   = acpi-cpufreq
/sys/devices/system/cpu/cpu12/cpufreq/scaling_governor = schedutil
/sys/devices/system/cpu/cpu12/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu12/cpufreq/scaling_min_freq =  1400000 [kHz]
/sys/devices/system/cpu/cpu12/cpufreq/scaling_max_freq =  2900000 [kHz]
/sys/devices/system/cpu/cpu12/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu13/cpufreq/scaling_driver   = acpi-cpufreq
/sys/devices/system/cpu/cpu13/cpufreq/scaling_governor = schedutil
/sys/devices/system/cpu/cpu13/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu13/cpufreq/scaling_min_freq =  1400000 [kHz]
/sys/devices/system/cpu/cpu13/cpufreq/scaling_max_freq =  2900000 [kHz]
/sys/devices/system/cpu/cpu13/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu14/cpufreq/scaling_driver   = acpi-cpufreq
/sys/devices/system/cpu/cpu14/cpufreq/scaling_governor = schedutil
/sys/devices/system/cpu/cpu14/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu14/cpufreq/scaling_min_freq =  1400000 [kHz]
/sys/devices/system/cpu/cpu14/cpufreq/scaling_max_freq =  2900000 [kHz]
/sys/devices/system/cpu/cpu14/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu15/cpufreq/scaling_driver   = acpi-cpufreq
/sys/devices/system/cpu/cpu15/cpufreq/scaling_governor = schedutil
/sys/devices/system/cpu/cpu15/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu15/cpufreq/scaling_min_freq =  1400000 [kHz]
/sys/devices/system/cpu/cpu15/cpufreq/scaling_max_freq =  2900000 [kHz]
/sys/devices/system/cpu/cpu15/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu1/cpufreq/scaling_driver    = acpi-cpufreq
/sys/devices/system/cpu/cpu1/cpufreq/scaling_governor  = schedutil
/sys/devices/system/cpu/cpu1/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu1/cpufreq/scaling_min_freq  =  1400000 [kHz]
/sys/devices/system/cpu/cpu1/cpufreq/scaling_max_freq  =  2900000 [kHz]
/sys/devices/system/cpu/cpu1/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu2/cpufreq/scaling_driver    = acpi-cpufreq
/sys/devices/system/cpu/cpu2/cpufreq/scaling_governor  = schedutil
/sys/devices/system/cpu/cpu2/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu2/cpufreq/scaling_min_freq  =  1400000 [kHz]
/sys/devices/system/cpu/cpu2/cpufreq/scaling_max_freq  =  2900000 [kHz]
/sys/devices/system/cpu/cpu2/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu3/cpufreq/scaling_driver    = acpi-cpufreq
/sys/devices/system/cpu/cpu3/cpufreq/scaling_governor  = schedutil
/sys/devices/system/cpu/cpu3/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu3/cpufreq/scaling_min_freq  =  1400000 [kHz]
/sys/devices/system/cpu/cpu3/cpufreq/scaling_max_freq  =  2900000 [kHz]
/sys/devices/system/cpu/cpu3/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu4/cpufreq/scaling_driver    = acpi-cpufreq
/sys/devices/system/cpu/cpu4/cpufreq/scaling_governor  = schedutil
/sys/devices/system/cpu/cpu4/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu4/cpufreq/scaling_min_freq  =  1400000 [kHz]
/sys/devices/system/cpu/cpu4/cpufreq/scaling_max_freq  =  2900000 [kHz]
/sys/devices/system/cpu/cpu4/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu5/cpufreq/scaling_driver    = acpi-cpufreq
/sys/devices/system/cpu/cpu5/cpufreq/scaling_governor  = schedutil
/sys/devices/system/cpu/cpu5/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu5/cpufreq/scaling_min_freq  =  1400000 [kHz]
/sys/devices/system/cpu/cpu5/cpufreq/scaling_max_freq  =  2900000 [kHz]
/sys/devices/system/cpu/cpu5/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu6/cpufreq/scaling_driver    = acpi-cpufreq
/sys/devices/system/cpu/cpu6/cpufreq/scaling_governor  = schedutil
/sys/devices/system/cpu/cpu6/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu6/cpufreq/scaling_min_freq  =  1400000 [kHz]
/sys/devices/system/cpu/cpu6/cpufreq/scaling_max_freq  =  2900000 [kHz]
/sys/devices/system/cpu/cpu6/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu7/cpufreq/scaling_driver    = acpi-cpufreq
/sys/devices/system/cpu/cpu7/cpufreq/scaling_governor  = schedutil
/sys/devices/system/cpu/cpu7/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu7/cpufreq/scaling_min_freq  =  1400000 [kHz]
/sys/devices/system/cpu/cpu7/cpufreq/scaling_max_freq  =  2900000 [kHz]
/sys/devices/system/cpu/cpu7/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu8/cpufreq/scaling_driver    = acpi-cpufreq
/sys/devices/system/cpu/cpu8/cpufreq/scaling_governor  = schedutil
/sys/devices/system/cpu/cpu8/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu8/cpufreq/scaling_min_freq  =  1400000 [kHz]
/sys/devices/system/cpu/cpu8/cpufreq/scaling_max_freq  =  2900000 [kHz]
/sys/devices/system/cpu/cpu8/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpu9/cpufreq/scaling_driver    = acpi-cpufreq
/sys/devices/system/cpu/cpu9/cpufreq/scaling_governor  = schedutil
/sys/devices/system/cpu/cpu9/cpufreq/scaling_available_governors = performance schedutil 
/sys/devices/system/cpu/cpu9/cpufreq/scaling_min_freq  =  1400000 [kHz]
/sys/devices/system/cpu/cpu9/cpufreq/scaling_max_freq  =  2900000 [kHz]
/sys/devices/system/cpu/cpu9/cpufreq/scaling_available_frequencies = 2900000 1700000 1400000 [kHz]

/sys/devices/system/cpu/cpufreq/boost                  = 1

Intel EPB: unsupported CPU.

/sys/module/workqueue/parameters/power_efficient       = Y
/proc/sys/kernel/nmi_watchdog                          = 0

+++ Temperatures
Fan speed              = (not available)

+++ File System
/proc/sys/vm/laptop_mode               =     2
/proc/sys/vm/dirty_writeback_centisecs =  6000
/proc/sys/vm/dirty_expire_centisecs    =  6000
/proc/sys/vm/dirty_ratio               =    20
/proc/sys/vm/dirty_background_ratio    =    10

+++ Storage Devices
Devices = nvme0n1 sda

/dev/nvme0n1:
  Type      = NVMe
  Model     = PM8512GPTCB4B8TF-E13T4                  
  Firmware  = EDFM00.5
  Scheduler = [none] mq-deadline kyber bfq (multi queue)

  Runtime PM: control = auto, autosuspend_delay_ms = (not available)

  SMART info:
    Critical Warning:                   0x00
    Temperature:                        21 Celsius
    Available Spare:                    100%
    Available Spare Threshold:          5%
    Percentage Used:                    0%
    Data Units Written:                 686,916 [351 GB]
    Power Cycles:                       24
    Power On Hours:                     6
    Unsafe Shutdowns:                   8
    Media and Data Integrity Errors:    0

/dev/sda: not present.

+++ AHCI Link Power Management (ALPM)
/sys/class/scsi_host/host0/link_power_management_policy  = med_power_with_dipm
/sys/class/scsi_host/host1/link_power_management_policy  = med_power_with_dipm

+++ AHCI Host Controller Runtime Power Management
/sys/bus/pci/devices/0000:05:00.0/ata1/power/control = auto
/sys/bus/pci/devices/0000:05:00.1/ata2/power/control = auto

+++ Wireless
bluetooth = on
wifi      = on
wwan      = none (no device)

hci0(btusb)                   : bluetooth, not connected
wlp1s0(iwlwifi)               : wifi, connected, power management = on

+++ Audio
/sys/module/snd_hda_intel/parameters/power_save            = 1
/sys/module/snd_hda_intel/parameters/power_save_controller = Y

+++ PCIe Active State Power Management
/sys/module/pcie_aspm/parameters/policy = [default] performance powersave powersupersave

+++ Runtime Power Management
Device blacklist = (not configured)
Driver blacklist = amdgpu mei_me nouveau nvidia pcieport radeon

/sys/bus/pci/devices/0000:00:00.0/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:00:00.2/power/control = auto (0x080600, IOMMU, no driver)
/sys/bus/pci/devices/0000:00:01.0/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:00:01.2/power/control = auto (0x060400, PCI bridge, pcieport)
/sys/bus/pci/devices/0000:00:01.3/power/control = auto (0x060400, PCI bridge, pcieport)
/sys/bus/pci/devices/0000:00:02.0/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:00:02.4/power/control = auto (0x060400, PCI bridge, pcieport)
/sys/bus/pci/devices/0000:00:08.0/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:00:08.1/power/control = auto (0x060400, PCI bridge, pcieport)
/sys/bus/pci/devices/0000:00:08.2/power/control = auto (0x060400, PCI bridge, pcieport)
/sys/bus/pci/devices/0000:00:14.0/power/control = auto (0x0c0500, SMBus, piix4_smbus)
/sys/bus/pci/devices/0000:00:14.3/power/control = auto (0x060100, ISA bridge, no driver)
/sys/bus/pci/devices/0000:00:18.0/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:00:18.1/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:00:18.2/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:00:18.3/power/control = auto (0x060000, Host bridge, k10temp)
/sys/bus/pci/devices/0000:00:18.4/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:00:18.5/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:00:18.6/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:00:18.7/power/control = auto (0x060000, Host bridge, no driver)
/sys/bus/pci/devices/0000:01:00.0/power/control = auto (0x028000, Network controller, iwlwifi)
/sys/bus/pci/devices/0000:02:00.0/power/control = auto (0x020000, Ethernet controller, r8169)
/sys/bus/pci/devices/0000:03:00.0/power/control = auto (0x010802, Non-Volatile memory controller, nvme)
/sys/bus/pci/devices/0000:04:00.0/power/control = auto (0x030000, VGA compatible controller, amdgpu)
/sys/bus/pci/devices/0000:04:00.1/power/control = auto (0x040300, Audio device, snd_hda_intel)
/sys/bus/pci/devices/0000:04:00.2/power/control = auto (0x108000, Encryption controller, ccp)
/sys/bus/pci/devices/0000:04:00.3/power/control = auto (0x0c0330, USB controller, xhci_hcd)
/sys/bus/pci/devices/0000:04:00.4/power/control = auto (0x0c0330, USB controller, xhci_hcd)
/sys/bus/pci/devices/0000:04:00.5/power/control = auto (0x048000, Multimedia controller, no driver)
/sys/bus/pci/devices/0000:04:00.6/power/control = auto (0x040300, Audio device, snd_hda_intel)
/sys/bus/pci/devices/0000:05:00.0/power/control = auto (0x010601, SATA controller, ahci)
/sys/bus/pci/devices/0000:05:00.1/power/control = auto (0x010601, SATA controller, ahci)

+++ USB
Autosuspend         = enabled
Device whitelist    = (not configured)
Device blacklist    = (not configured)
Bluetooth blacklist = disabled
Phone blacklist     = disabled
WWAN blacklist      = disabled

Bus 004 Device 001 ID 1d6b:0003 control = auto, autosuspend_delay_ms =    0 -- Linux Foundation 3.0 root hub (hub)
Bus 003 Device 001 ID 1d6b:0002 control = auto, autosuspend_delay_ms =    0 -- Linux Foundation 2.0 root hub (hub)
Bus 002 Device 001 ID 1d6b:0003 control = auto, autosuspend_delay_ms =    0 -- Linux Foundation 3.0 root hub (hub)
Bus 001 Device 005 ID 8087:0029 control = auto, autosuspend_delay_ms = 2000 -- Intel Corp. USB2.0 Hub (btusb)
Bus 001 Device 004 ID 0bda:0129 control = auto, autosuspend_delay_ms = 2000 -- Realtek Semiconductor Corp. RTS5129 Card Reader Controller (rtsx_usb)
Bus 001 Device 003 ID 05e3:0608 control = auto, autosuspend_delay_ms =    0 -- Genesys Logic, Inc. Hub (hub)
Bus 001 Device 002 ID 04f2:b65a control = auto, autosuspend_delay_ms = 2000 -- Chicony Electronics Co., Ltd HD Webcam (uvcvideo)
Bus 001 Device 001 ID 1d6b:0002 control = auto, autosuspend_delay_ms =    0 -- Linux Foundation 2.0 root hub (hub)

+++ Battery Features: Charge Thresholds and Recalibrate
natacpi    = inactive (laptop not supported)
tpacpi-bat = inactive (laptop not supported)
tp-smapi   = inactive (laptop not supported)

+++ Battery Status: BAT0
/sys/class/power_supply/BAT0/manufacturer                   = OEM
/sys/class/power_supply/BAT0/model_name                     = standard
/sys/class/power_supply/BAT0/cycle_count                    = (not supported)
/sys/class/power_supply/BAT0/charge_full_design             =   7900 [mAh]
/sys/class/power_supply/BAT0/charge_full                    =   7900 [mAh]
/sys/class/power_supply/BAT0/charge_now                     =   3871 [mAh]
/sys/class/power_supply/BAT0/current_now                    =   1055 [mA]
/sys/class/power_supply/BAT0/status                         = Discharging

Charge                                                      =   49.0 [%]
Capacity                                                    =  100.0 [%]
```

# lspci

`lspci -k`

```
00:00.0 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir Root Complex
	Subsystem: Tongfang Hongkong Limited Device 109f
00:00.2 IOMMU: Advanced Micro Devices, Inc. [AMD] Renoir IOMMU
	Subsystem: Tongfang Hongkong Limited Device 109f
00:01.0 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir PCIe Dummy Host Bridge
00:01.2 PCI bridge: Advanced Micro Devices, Inc. [AMD] Renoir PCIe GPP Bridge
	Kernel driver in use: pcieport
00:01.3 PCI bridge: Advanced Micro Devices, Inc. [AMD] Renoir PCIe GPP Bridge
	Kernel driver in use: pcieport
00:02.0 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir PCIe Dummy Host Bridge
00:02.4 PCI bridge: Advanced Micro Devices, Inc. [AMD] Renoir PCIe GPP Bridge
	Kernel driver in use: pcieport
00:08.0 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir PCIe Dummy Host Bridge
00:08.1 PCI bridge: Advanced Micro Devices, Inc. [AMD] Renoir Internal PCIe GPP Bridge to Bus
	Kernel driver in use: pcieport
00:08.2 PCI bridge: Advanced Micro Devices, Inc. [AMD] Renoir Internal PCIe GPP Bridge to Bus
	Kernel driver in use: pcieport
00:14.0 SMBus: Advanced Micro Devices, Inc. [AMD] FCH SMBus Controller (rev 51)
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel driver in use: piix4_smbus
	Kernel modules: i2c_piix4, sp5100_tco
00:14.3 ISA bridge: Advanced Micro Devices, Inc. [AMD] FCH LPC Bridge (rev 51)
	Subsystem: Tongfang Hongkong Limited Device 109f
00:18.0 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir Device 24: Function 0
00:18.1 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir Device 24: Function 1
00:18.2 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir Device 24: Function 2
00:18.3 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir Device 24: Function 3
	Kernel driver in use: k10temp
	Kernel modules: k10temp
00:18.4 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir Device 24: Function 4
00:18.5 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir Device 24: Function 5
00:18.6 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir Device 24: Function 6
00:18.7 Host bridge: Advanced Micro Devices, Inc. [AMD] Renoir Device 24: Function 7
01:00.0 Network controller: Intel Corporation Wi-Fi 6 AX200 (rev 1a)
	Subsystem: Intel Corporation Device 0084
	Kernel driver in use: iwlwifi
	Kernel modules: iwlwifi
02:00.0 Ethernet controller: Realtek Semiconductor Co., Ltd. RTL8111/8168/8411 PCI Express Gigabit Ethernet Controller (rev 15)
	DeviceName: Onboard LAN Brodcom
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel driver in use: r8169
	Kernel modules: r8169
03:00.0 Non-Volatile memory controller: Phison Electronics Corporation Device 5013 (rev 01)
	Subsystem: Phison Electronics Corporation Device 5013
	Kernel driver in use: nvme
04:00.0 VGA compatible controller: Advanced Micro Devices, Inc. [AMD/ATI] Renoir (rev c6)
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel driver in use: amdgpu
	Kernel modules: amdgpu
04:00.1 Audio device: Advanced Micro Devices, Inc. [AMD/ATI] Device 1637
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel driver in use: snd_hda_intel
	Kernel modules: snd_hda_intel
04:00.2 Encryption controller: Advanced Micro Devices, Inc. [AMD] Family 17h (Models 10h-1fh) Platform Security Processor
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel driver in use: ccp
	Kernel modules: ccp
04:00.3 USB controller: Advanced Micro Devices, Inc. [AMD] Renoir USB 3.1
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel driver in use: xhci_hcd
	Kernel modules: xhci_pci
04:00.4 USB controller: Advanced Micro Devices, Inc. [AMD] Renoir USB 3.1
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel driver in use: xhci_hcd
	Kernel modules: xhci_pci
04:00.5 Multimedia controller: Advanced Micro Devices, Inc. [AMD] Raven/Raven2/FireFlight/Renoir Audio Processor (rev 01)
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel modules: snd_pci_acp3x
04:00.6 Audio device: Advanced Micro Devices, Inc. [AMD] Family 17h (Models 10h-1fh) HD Audio Controller
	DeviceName: HD Audio Controller
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel driver in use: snd_hda_intel
	Kernel modules: snd_hda_intel
05:00.0 SATA controller: Advanced Micro Devices, Inc. [AMD] FCH SATA Controller [AHCI mode] (rev 81)
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel driver in use: ahci
05:00.1 SATA controller: Advanced Micro Devices, Inc. [AMD] FCH SATA Controller [AHCI mode] (rev 81)
	Subsystem: Tongfang Hongkong Limited Device 109f
	Kernel driver in use: ahci
```

# lsusb

`lsusb -v`

```
Bus 004 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               3.10
  bDeviceClass            9 Hub
  bDeviceSubClass         0 
  bDeviceProtocol         3 
  bMaxPacketSize0         9
  idVendor           0x1d6b Linux Foundation
  idProduct          0x0003 3.0 root hub
  bcdDevice            5.07
  iManufacturer           3 Linux 5.7.9-arch1-1 xhci-hcd
  iProduct                2 xHCI Host Controller
  iSerial                 1 0000:04:00.4
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x001f
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0004  1x 4 bytes
        bInterval              12
        bMaxBurst               0
Hub Descriptor:
  bLength              12
  bDescriptorType      42
  nNbrPorts             2
  wHubCharacteristic 0x000a
    No power switching (usb 1.0)
    Per-port overcurrent protection
  bPwrOn2PwrGood       10 * 2 milli seconds
  bHubContrCurrent      0 milli Ampere
  bHubDecLat          0.0 micro seconds
  wHubDelay             0 nano seconds
  DeviceRemovable    0x00
 Hub Port Status:
   Port 1: 0000.02a0 lowspeed L1
   Port 2: 0000.02a0 lowspeed L1
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength       0x0023
  bNumDeviceCaps          2
  SuperSpeed USB Device Capability:
    bLength                10
    bDescriptorType        16
    bDevCapabilityType      3
    bmAttributes         0x02
      Latency Tolerance Messages (LTM) Supported
    wSpeedsSupported   0x0008
      Device can operate at SuperSpeed (5Gbps)
    bFunctionalitySupport   3
      Lowest fully-functional device speed is SuperSpeed (5Gbps)
    bU1DevExitLat           0 micro seconds
    bU2DevExitLat           0 micro seconds
  SuperSpeedPlus USB Device Capability:
    bLength                20
    bDescriptorType        16
    bDevCapabilityType     10
    bmAttributes         0x00000001
      Sublink Speed Attribute count 1
      Sublink Speed ID count 0
    wFunctionalitySupport   0x0001
    bmSublinkSpeedAttr[0]   0x00050034
      Speed Attribute ID: 4 5Gb/s Symmetric RX SuperSpeed
    bmSublinkSpeedAttr[1]   0x000500b4
      Speed Attribute ID: 4 5Gb/s Symmetric TX SuperSpeed
Device Status:     0x0001
  Self Powered

Bus 003 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 
  bDeviceProtocol         1 Single TT
  bMaxPacketSize0        64
  idVendor           0x1d6b Linux Foundation
  idProduct          0x0002 2.0 root hub
  bcdDevice            5.07
  iManufacturer           3 Linux 5.7.9-arch1-1 xhci-hcd
  iProduct                2 xHCI Host Controller
  iSerial                 1 0000:04:00.4
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0019
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0004  1x 4 bytes
        bInterval              12
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             4
  wHubCharacteristic 0x000a
    No power switching (usb 1.0)
    Per-port overcurrent protection
    TT think time 8 FS bits
  bPwrOn2PwrGood       10 * 2 milli seconds
  bHubContrCurrent      0 milli Ampere
  DeviceRemovable    0x00
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0100 power
   Port 2: 0000.0100 power
   Port 3: 0000.0100 power
   Port 4: 0000.0100 power
Device Status:     0x0001
  Self Powered

Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               3.10
  bDeviceClass            9 Hub
  bDeviceSubClass         0 
  bDeviceProtocol         3 
  bMaxPacketSize0         9
  idVendor           0x1d6b Linux Foundation
  idProduct          0x0003 3.0 root hub
  bcdDevice            5.07
  iManufacturer           3 Linux 5.7.9-arch1-1 xhci-hcd
  iProduct                2 xHCI Host Controller
  iSerial                 1 0000:04:00.3
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x001f
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0004  1x 4 bytes
        bInterval              12
        bMaxBurst               0
Hub Descriptor:
  bLength              12
  bDescriptorType      42
  nNbrPorts             2
  wHubCharacteristic 0x000a
    No power switching (usb 1.0)
    Per-port overcurrent protection
  bPwrOn2PwrGood       10 * 2 milli seconds
  bHubContrCurrent      0 milli Ampere
  bHubDecLat          0.0 micro seconds
  wHubDelay             0 nano seconds
  DeviceRemovable    0x00
 Hub Port Status:
   Port 1: 0000.02a0 lowspeed L1
   Port 2: 0000.02a0 lowspeed L1
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength       0x0023
  bNumDeviceCaps          2
  SuperSpeed USB Device Capability:
    bLength                10
    bDescriptorType        16
    bDevCapabilityType      3
    bmAttributes         0x02
      Latency Tolerance Messages (LTM) Supported
    wSpeedsSupported   0x0008
      Device can operate at SuperSpeed (5Gbps)
    bFunctionalitySupport   3
      Lowest fully-functional device speed is SuperSpeed (5Gbps)
    bU1DevExitLat           0 micro seconds
    bU2DevExitLat           0 micro seconds
  SuperSpeedPlus USB Device Capability:
    bLength                20
    bDescriptorType        16
    bDevCapabilityType     10
    bmAttributes         0x00000001
      Sublink Speed Attribute count 1
      Sublink Speed ID count 0
    wFunctionalitySupport   0x0001
    bmSublinkSpeedAttr[0]   0x00050034
      Speed Attribute ID: 4 5Gb/s Symmetric RX SuperSpeed
    bmSublinkSpeedAttr[1]   0x000500b4
      Speed Attribute ID: 4 5Gb/s Symmetric TX SuperSpeed
Device Status:     0x0001
  Self Powered

Bus 001 Device 005: ID 8087:0029 Intel Corp. USB2.0 Hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.01
  bDeviceClass          224 Wireless
  bDeviceSubClass         1 Radio Frequency
  bDeviceProtocol         1 Bluetooth
  bMaxPacketSize0        64
  idVendor           0x8087 Intel Corp.
  idProduct          0x0029 
  bcdDevice            0.01
  iManufacturer           0 
  iProduct                0 
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x00c8
    bNumInterfaces          2
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           3
      bInterfaceClass       224 Wireless
      bInterfaceSubClass      1 Radio Frequency
      bInterfaceProtocol      1 Bluetooth
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x02  EP 2 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x82  EP 2 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0040  1x 64 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           2
      bInterfaceClass       224 Wireless
      bInterfaceSubClass      1 Radio Frequency
      bInterfaceProtocol      1 Bluetooth
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x03  EP 3 OUT
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0000  1x 0 bytes
        bInterval               1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0000  1x 0 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       1
      bNumEndpoints           2
      bInterfaceClass       224 Wireless
      bInterfaceSubClass      1 Radio Frequency
      bInterfaceProtocol      1 Bluetooth
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x03  EP 3 OUT
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0009  1x 9 bytes
        bInterval               1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0009  1x 9 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       2
      bNumEndpoints           2
      bInterfaceClass       224 Wireless
      bInterfaceSubClass      1 Radio Frequency
      bInterfaceProtocol      1 Bluetooth
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x03  EP 3 OUT
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0011  1x 17 bytes
        bInterval               1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0011  1x 17 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       3
      bNumEndpoints           2
      bInterfaceClass       224 Wireless
      bInterfaceSubClass      1 Radio Frequency
      bInterfaceProtocol      1 Bluetooth
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x03  EP 3 OUT
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0019  1x 25 bytes
        bInterval               1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0019  1x 25 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       4
      bNumEndpoints           2
      bInterfaceClass       224 Wireless
      bInterfaceSubClass      1 Radio Frequency
      bInterfaceProtocol      1 Bluetooth
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x03  EP 3 OUT
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0021  1x 33 bytes
        bInterval               1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0021  1x 33 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       5
      bNumEndpoints           2
      bInterfaceClass       224 Wireless
      bInterfaceSubClass      1 Radio Frequency
      bInterfaceProtocol      1 Bluetooth
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x03  EP 3 OUT
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0031  1x 49 bytes
        bInterval               1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0031  1x 49 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       6
      bNumEndpoints           2
      bInterfaceClass       224 Wireless
      bInterfaceSubClass      1 Radio Frequency
      bInterfaceProtocol      1 Bluetooth
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x03  EP 3 OUT
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x003f  1x 63 bytes
        bInterval               1
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            1
          Transfer Type            Isochronous
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x003f  1x 63 bytes
        bInterval               1
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength       0x000c
  bNumDeviceCaps          1
  USB 2.0 Extension Device Capability:
    bLength                 7
    bDescriptorType        16
    bDevCapabilityType      2
    bmAttributes   0x0000040e
      BESL Link Power Management (LPM) Supported
    BESL value     1024 us 
Device Status:     0x0001
  Self Powered

Bus 001 Device 004: ID 0bda:0129 Realtek Semiconductor Corp. RTS5129 Card Reader Controller
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass          255 Vendor Specific Class
  bDeviceSubClass       255 Vendor Specific Subclass
  bDeviceProtocol       255 Vendor Specific Protocol
  bMaxPacketSize0        64
  idVendor           0x0bda Realtek Semiconductor Corp.
  idProduct          0x0129 RTS5129 Card Reader Controller
  bcdDevice           39.60
  iManufacturer           1 Generic
  iProduct                2 USB2.0-CRW
  iSerial                 3 20100201396000000
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0027
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          4 CARD READER
    bmAttributes         0xa0
      (Bus Powered)
      Remote Wakeup
    MaxPower              500mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           3
      bInterfaceClass       255 Vendor Specific Class
      bInterfaceSubClass      6 
      bInterfaceProtocol     80 
      iInterface              5 Bulk-In, Bulk-Out, Interface
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x01  EP 1 OUT
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x82  EP 2 IN
        bmAttributes            2
          Transfer Type            Bulk
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               0
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0003  1x 3 bytes
        bInterval              10
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               2.00
  bDeviceClass            0 
  bDeviceSubClass         0 
  bDeviceProtocol         0 
  bMaxPacketSize0        64
  bNumConfigurations      1
Device Status:     0x0000
  (Bus Powered)

Bus 001 Device 003: ID 05e3:0608 Genesys Logic, Inc. Hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 
  bDeviceProtocol         1 Single TT
  bMaxPacketSize0        64
  idVendor           0x05e3 Genesys Logic, Inc.
  idProduct          0x0608 Hub
  bcdDevice           60.70
  iManufacturer           0 
  iProduct                1 USB2.0 Hub
  iSerial                 0 
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0019
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower              100mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0001  1x 1 bytes
        bInterval              12
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             4
  wHubCharacteristic 0x00e4
    Ganged power switching
    Compound device
    Ganged overcurrent protection
    TT think time 32 FS bits
    Port indicators
  bPwrOn2PwrGood       50 * 2 milli seconds
  bHubContrCurrent    100 milli Ampere
  DeviceRemovable    0x1c
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0100 power
   Port 2: 0000.0100 power
   Port 3: 0000.0503 highspeed power enable connect
   Port 4: 0000.0103 power enable connect
Device Qualifier (for other device speed):
  bLength                10
  bDescriptorType         6
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 
  bDeviceProtocol         0 Full speed (or root) hub
  bMaxPacketSize0        64
  bNumConfigurations      1
Device Status:     0x0001
  Self Powered

Bus 001 Device 002: ID 04f2:b65a Chicony Electronics Co., Ltd HD Webcam
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.01
  bDeviceClass          239 Miscellaneous Device
  bDeviceSubClass         2 
  bDeviceProtocol         1 Interface Association
  bMaxPacketSize0        64
  idVendor           0x04f2 Chicony Electronics Co., Ltd
  idProduct          0xb65a 
  bcdDevice           22.10
  iManufacturer           3 Chicony Electronics Co.,Ltd.
  iProduct                1 HD Webcam
  iSerial                 2 0001
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x02ef
    bNumInterfaces          2
    bConfigurationValue     1
    iConfiguration          4 USB Camera
    bmAttributes         0x80
      (Bus Powered)
    MaxPower              500mA
    Interface Association:
      bLength                 8
      bDescriptorType        11
      bFirstInterface         0
      bInterfaceCount         2
      bFunctionClass         14 Video
      bFunctionSubClass       3 Video Interface Collection
      bFunctionProtocol       0 
      iFunction               5 HD Webcam
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass        14 Video
      bInterfaceSubClass      1 Video Control
      bInterfaceProtocol      0 
      iInterface              5 HD Webcam
      VideoControl Interface Descriptor:
        bLength                13
        bDescriptorType        36
        bDescriptorSubtype      1 (HEADER)
        bcdUVC               1.00
        wTotalLength       0x006b
        dwClockFrequency       15.000000MHz
        bInCollection           1
        baInterfaceNr( 0)       1
      VideoControl Interface Descriptor:
        bLength                18
        bDescriptorType        36
        bDescriptorSubtype      2 (INPUT_TERMINAL)
        bTerminalID             1
        wTerminalType      0x0201 Camera Sensor
        bAssocTerminal          0
        iTerminal               0 
        wObjectiveFocalLengthMin      0
        wObjectiveFocalLengthMax      0
        wOcularFocalLength            0
        bControlSize                  3
        bmControls           0x0000000e
          Auto-Exposure Mode
          Auto-Exposure Priority
          Exposure Time (Absolute)
      VideoControl Interface Descriptor:
        bLength                11
        bDescriptorType        36
        bDescriptorSubtype      5 (PROCESSING_UNIT)
      Warning: Descriptor too short
        bUnitID                 2
        bSourceID               1
        wMaxMultiplier          0
        bControlSize            2
        bmControls     0x0000157f
          Brightness
          Contrast
          Hue
          Saturation
          Sharpness
          Gamma
          White Balance Temperature
          Backlight Compensation
          Power Line Frequency
          White Balance Temperature, Auto
        iProcessing             0 
        bmVideoStandards     0x09
          None
          SECAM - 625/50
      VideoControl Interface Descriptor:
        bLength                 9
        bDescriptorType        36
        bDescriptorSubtype      3 (OUTPUT_TERMINAL)
        bTerminalID             3
        wTerminalType      0x0101 USB Streaming
        bAssocTerminal          0
        bSourceID               6
        iTerminal               0 
      VideoControl Interface Descriptor:
        bLength                27
        bDescriptorType        36
        bDescriptorSubtype      6 (EXTENSION_UNIT)
        bUnitID                 4
        guidExtensionCode         {1229a78c-47b4-4094-b0ce-db07386fb938}
        bNumControl             2
        bNrPins                 1
        baSourceID( 0)          2
        bControlSize            2
        bmControls( 0)       0x00
        bmControls( 1)       0x06
        iExtension              0 
      VideoControl Interface Descriptor:
        bLength                29
        bDescriptorType        36
        bDescriptorSubtype      6 (EXTENSION_UNIT)
        bUnitID                 6
        guidExtensionCode         {26b8105a-0713-4870-979d-da79444bb68e}
        bNumControl             4
        bNrPins                 1
        baSourceID( 0)          4
        bControlSize            4
        bmControls( 0)       0x04
        bmControls( 1)       0x00
        bmControls( 2)       0x00
        bmControls( 3)       0x07
        iExtension              7 (error)
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x83  EP 3 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0010  1x 16 bytes
        bInterval               6
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       0
      bNumEndpoints           0
      bInterfaceClass        14 Video
      bInterfaceSubClass      2 Video Streaming
      bInterfaceProtocol      0 
      iInterface              0 
      VideoStreaming Interface Descriptor:
        bLength                            15
        bDescriptorType                    36
        bDescriptorSubtype                  1 (INPUT_HEADER)
        bNumFormats                         2
        wTotalLength                   0x01e5
        bEndPointAddress                  129
        bmInfo                              0
        bTerminalLink                       3
        bStillCaptureMethod                 1
        bTriggerSupport                     1
        bTriggerUsage                       0
        bControlSize                        1
        bmaControls( 0)                     0
        bmaControls( 1)                     0
      VideoStreaming Interface Descriptor:
        bLength                            11
        bDescriptorType                    36
        bDescriptorSubtype                  6 (FORMAT_MJPEG)
        bFormatIndex                        1
        bNumFrameDescriptors                7
        bFlags                              1
          Fixed-size samples: Yes
        bDefaultFrameIndex                  1
        bAspectRatioX                       0
        bAspectRatioY                       0
        bmInterlaceFlags                 0x00
          Interlaced stream or variable: No
          Fields per frame: 1 fields
          Field 1 first: No
          Field pattern: Field 1 only
        bCopyProtect                        0
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  7 (FRAME_MJPEG)
        bFrameIndex                         1
        bmCapabilities                   0x01
          Still image supported
        wWidth                            640
        wHeight                           480
        dwMinBitRate                147456000
        dwMaxBitRate                147456000
        dwMaxVideoFrameBufferSize      614400
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  7 (FRAME_MJPEG)
        bFrameIndex                         2
        bmCapabilities                   0x01
          Still image supported
        wWidth                            160
        wHeight                           120
        dwMinBitRate                  9216000
        dwMaxBitRate                  9216000
        dwMaxVideoFrameBufferSize       38400
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  7 (FRAME_MJPEG)
        bFrameIndex                         3
        bmCapabilities                   0x01
          Still image supported
        wWidth                            176
        wHeight                           144
        dwMinBitRate                 12165120
        dwMaxBitRate                 12165120
        dwMaxVideoFrameBufferSize       50688
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  7 (FRAME_MJPEG)
        bFrameIndex                         4
        bmCapabilities                   0x01
          Still image supported
        wWidth                            320
        wHeight                           240
        dwMinBitRate                 36864000
        dwMaxBitRate                 36864000
        dwMaxVideoFrameBufferSize      153600
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  7 (FRAME_MJPEG)
        bFrameIndex                         5
        bmCapabilities                   0x01
          Still image supported
        wWidth                            352
        wHeight                           288
        dwMinBitRate                 48660480
        dwMaxBitRate                 48660480
        dwMaxVideoFrameBufferSize      202752
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  7 (FRAME_MJPEG)
        bFrameIndex                         6
        bmCapabilities                   0x01
          Still image supported
        wWidth                            640
        wHeight                           360
        dwMinBitRate                110592000
        dwMaxBitRate                110592000
        dwMaxVideoFrameBufferSize      460800
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  7 (FRAME_MJPEG)
        bFrameIndex                         7
        bmCapabilities                   0x01
          Still image supported
        wWidth                           1280
        wHeight                           720
        dwMinBitRate                442368000
        dwMaxBitRate                442368000
        dwMaxVideoFrameBufferSize     1843200
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                             6
        bDescriptorType                    36
        bDescriptorSubtype                 13 (COLORFORMAT)
        bColorPrimaries                     1 (BT.709,sRGB)
        bTransferCharacteristics            1 (BT.709)
        bMatrixCoefficients                 4 (SMPTE 170M (BT.601))
      VideoStreaming Interface Descriptor:
        bLength                            27
        bDescriptorType                    36
        bDescriptorSubtype                  4 (FORMAT_UNCOMPRESSED)
        bFormatIndex                        2
        bNumFrameDescriptors                7
        guidFormat                            {32595559-0000-0010-8000-00aa00389b71}
        bBitsPerPixel                      16
        bDefaultFrameIndex                  1
        bAspectRatioX                       0
        bAspectRatioY                       0
        bmInterlaceFlags                 0x00
          Interlaced stream or variable: No
          Fields per frame: 2 fields
          Field 1 first: No
          Field pattern: Field 1 only
        bCopyProtect                        0
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  5 (FRAME_UNCOMPRESSED)
        bFrameIndex                         1
        bmCapabilities                   0x01
          Still image supported
        wWidth                            640
        wHeight                           480
        dwMinBitRate                147456000
        dwMaxBitRate                147456000
        dwMaxVideoFrameBufferSize      614400
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  5 (FRAME_UNCOMPRESSED)
        bFrameIndex                         2
        bmCapabilities                   0x01
          Still image supported
        wWidth                            160
        wHeight                           120
        dwMinBitRate                  9216000
        dwMaxBitRate                  9216000
        dwMaxVideoFrameBufferSize       38400
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  5 (FRAME_UNCOMPRESSED)
        bFrameIndex                         3
        bmCapabilities                   0x01
          Still image supported
        wWidth                            176
        wHeight                           144
        dwMinBitRate                 12165120
        dwMaxBitRate                 12165120
        dwMaxVideoFrameBufferSize       50688
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  5 (FRAME_UNCOMPRESSED)
        bFrameIndex                         4
        bmCapabilities                   0x01
          Still image supported
        wWidth                            320
        wHeight                           240
        dwMinBitRate                 36864000
        dwMaxBitRate                 36864000
        dwMaxVideoFrameBufferSize      153600
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  5 (FRAME_UNCOMPRESSED)
        bFrameIndex                         5
        bmCapabilities                   0x01
          Still image supported
        wWidth                            352
        wHeight                           288
        dwMinBitRate                 48660480
        dwMaxBitRate                 48660480
        dwMaxVideoFrameBufferSize      202752
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  5 (FRAME_UNCOMPRESSED)
        bFrameIndex                         6
        bmCapabilities                   0x01
          Still image supported
        wWidth                            640
        wHeight                           360
        dwMinBitRate                110592000
        dwMaxBitRate                110592000
        dwMaxVideoFrameBufferSize      460800
        dwDefaultFrameInterval         333333
        bFrameIntervalType                  1
        dwFrameInterval( 0)            333333
      VideoStreaming Interface Descriptor:
        bLength                            30
        bDescriptorType                    36
        bDescriptorSubtype                  5 (FRAME_UNCOMPRESSED)
        bFrameIndex                         7
        bmCapabilities                   0x01
          Still image supported
        wWidth                           1280
        wHeight                           720
        dwMinBitRate                147456000
        dwMaxBitRate                147456000
        dwMaxVideoFrameBufferSize     1843200
        dwDefaultFrameInterval        1000000
        bFrameIntervalType                  1
        dwFrameInterval( 0)           1000000
      VideoStreaming Interface Descriptor:
        bLength                             6
        bDescriptorType                    36
        bDescriptorSubtype                 13 (COLORFORMAT)
        bColorPrimaries                     1 (BT.709,sRGB)
        bTransferCharacteristics            1 (BT.709)
        bMatrixCoefficients                 4 (SMPTE 170M (BT.601))
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       1
      bNumEndpoints           1
      bInterfaceClass        14 Video
      bInterfaceSubClass      2 Video Streaming
      bInterfaceProtocol      0 
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            5
          Transfer Type            Isochronous
          Synch Type               Asynchronous
          Usage Type               Data
        wMaxPacketSize     0x0080  1x 128 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       2
      bNumEndpoints           1
      bInterfaceClass        14 Video
      bInterfaceSubClass      2 Video Streaming
      bInterfaceProtocol      0 
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            5
          Transfer Type            Isochronous
          Synch Type               Asynchronous
          Usage Type               Data
        wMaxPacketSize     0x0200  1x 512 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       3
      bNumEndpoints           1
      bInterfaceClass        14 Video
      bInterfaceSubClass      2 Video Streaming
      bInterfaceProtocol      0 
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            5
          Transfer Type            Isochronous
          Synch Type               Asynchronous
          Usage Type               Data
        wMaxPacketSize     0x0400  1x 1024 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       4
      bNumEndpoints           1
      bInterfaceClass        14 Video
      bInterfaceSubClass      2 Video Streaming
      bInterfaceProtocol      0 
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            5
          Transfer Type            Isochronous
          Synch Type               Asynchronous
          Usage Type               Data
        wMaxPacketSize     0x0b00  2x 768 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       5
      bNumEndpoints           1
      bInterfaceClass        14 Video
      bInterfaceSubClass      2 Video Streaming
      bInterfaceProtocol      0 
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            5
          Transfer Type            Isochronous
          Synch Type               Asynchronous
          Usage Type               Data
        wMaxPacketSize     0x0c00  2x 1024 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       6
      bNumEndpoints           1
      bInterfaceClass        14 Video
      bInterfaceSubClass      2 Video Streaming
      bInterfaceProtocol      0 
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            5
          Transfer Type            Isochronous
          Synch Type               Asynchronous
          Usage Type               Data
        wMaxPacketSize     0x1380  3x 896 bytes
        bInterval               1
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        1
      bAlternateSetting       7
      bNumEndpoints           1
      bInterfaceClass        14 Video
      bInterfaceSubClass      2 Video Streaming
      bInterfaceProtocol      0 
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            5
          Transfer Type            Isochronous
          Synch Type               Asynchronous
          Usage Type               Data
        wMaxPacketSize     0x1400  3x 1024 bytes
        bInterval               1
Binary Object Store Descriptor:
  bLength                 5
  bDescriptorType        15
  wTotalLength       0x0021
  bNumDeviceCaps          1
  Platform Device Capability:
    bLength                28
    bDescriptorType        16
    bDevCapabilityType      5
    bReserved               0
    PlatformCapabilityUUID    {d8dd60df-4589-4cc7-9cd2-659d9e648a9f}
    CapabilityData[0]    0x00
    CapabilityData[1]    0x00
    CapabilityData[2]    0x00
    CapabilityData[3]    0x0a
    CapabilityData[4]    0xe8
    CapabilityData[5]    0x00
    CapabilityData[6]    0x5f
    CapabilityData[7]    0x00
Device Status:     0x0000
  (Bus Powered)

Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Device Descriptor:
  bLength                18
  bDescriptorType         1
  bcdUSB               2.00
  bDeviceClass            9 Hub
  bDeviceSubClass         0 
  bDeviceProtocol         1 Single TT
  bMaxPacketSize0        64
  idVendor           0x1d6b Linux Foundation
  idProduct          0x0002 2.0 root hub
  bcdDevice            5.07
  iManufacturer           3 Linux 5.7.9-arch1-1 xhci-hcd
  iProduct                2 xHCI Host Controller
  iSerial                 1 0000:04:00.3
  bNumConfigurations      1
  Configuration Descriptor:
    bLength                 9
    bDescriptorType         2
    wTotalLength       0x0019
    bNumInterfaces          1
    bConfigurationValue     1
    iConfiguration          0 
    bmAttributes         0xe0
      Self Powered
      Remote Wakeup
    MaxPower                0mA
    Interface Descriptor:
      bLength                 9
      bDescriptorType         4
      bInterfaceNumber        0
      bAlternateSetting       0
      bNumEndpoints           1
      bInterfaceClass         9 Hub
      bInterfaceSubClass      0 
      bInterfaceProtocol      0 Full speed (or root) hub
      iInterface              0 
      Endpoint Descriptor:
        bLength                 7
        bDescriptorType         5
        bEndpointAddress     0x81  EP 1 IN
        bmAttributes            3
          Transfer Type            Interrupt
          Synch Type               None
          Usage Type               Data
        wMaxPacketSize     0x0004  1x 4 bytes
        bInterval              12
Hub Descriptor:
  bLength               9
  bDescriptorType      41
  nNbrPorts             4
  wHubCharacteristic 0x000a
    No power switching (usb 1.0)
    Per-port overcurrent protection
    TT think time 8 FS bits
  bPwrOn2PwrGood       10 * 2 milli seconds
  bHubContrCurrent      0 milli Ampere
  DeviceRemovable    0x18
  PortPwrCtrlMask    0xff
 Hub Port Status:
   Port 1: 0000.0100 power
   Port 2: 0000.0100 power
   Port 3: 0000.0503 highspeed power enable connect
   Port 4: 0000.0503 highspeed power enable connect
Device Status:     0x0001
  Self Powered
```

# Xorg

`/var/log/Xorg.0.log`

```
[  3525.458] (II) modeset(0): glamor X acceleration enabled on AMD RENOIR (DRM 3.37.0, 5.7.9-arch1-1, LLVM 10.0.0)
[  3525.458] (II) modeset(0): glamor initialized
[  3525.459] (II) modeset(0): Output eDP-1 has no monitor section
[  3525.459] (II) modeset(0): Output HDMI-1 has no monitor section
[  3525.459] (WW) EDID timing clock 138.50 exceeds claimed max 135MHz, fixing
[  3525.459] (II) modeset(0): EDID for output eDP-1
[  3525.459] (II) modeset(0): Manufacturer: SHP  Model: 14c3  Serial#: 0
[  3525.459] (II) modeset(0): Year: 2019  Week: 9
[  3525.459] (II) modeset(0): EDID Version: 1.4
[  3525.459] (II) modeset(0): Digital Display Input
[  3525.459] (II) modeset(0): 8 bits per channel
[  3525.459] (II) modeset(0): Digital interface is DisplayPort
[  3525.459] (II) modeset(0): Max Image Size [cm]: horiz.: 34  vert.: 19
[  3525.459] (II) modeset(0): Gamma: 2.20
[  3525.459] (II) modeset(0): No DPMS capabilities specified
[  3525.459] (II) modeset(0): Supported color encodings: RGB 4:4:4 
[  3525.459] (II) modeset(0): Default color space is primary color space
[  3525.459] (II) modeset(0): First detailed timing is preferred mode
[  3525.459] (II) modeset(0): Preferred mode is native pixel format and refresh rate
[  3525.459] (II) modeset(0): Display is continuous-frequency
[  3525.459] (II) modeset(0): redX: 0.640 redY: 0.329   greenX: 0.300 greenY: 0.600
[  3525.459] (II) modeset(0): blueX: 0.149 blueY: 0.060   whiteX: 0.312 whiteY: 0.328
[  3525.459] (II) modeset(0): Manufacturer's mask: 0
[  3525.459] (II) modeset(0): Supported detailed timing:
[  3525.459] (II) modeset(0): clock: 138.5 MHz   Image Size:  344 x 194 mm
[  3525.459] (II) modeset(0): h_active: 1920  h_sync: 1968  h_sync_end 2000 h_blank_end 2080 h_border: 0
[  3525.459] (II) modeset(0): v_active: 1080  v_sync: 1083  v_sync_end 1088 v_blanking: 1109 v_border: 0
[  3525.459] (II) modeset(0): Ranges: V min: 48 V max: 60 Hz, H min: 66 H max: 66 kHz, PixClock max 139 MHz
[  3525.459] (II) modeset(0): Monitor name: LQ156M1JW01
[  3525.459] (II) modeset(0): EDID (in hex):
[  3525.459] (II) modeset(0): 	00ffffffffffff004d10c31400000000
[  3525.459] (II) modeset(0): 	091d0104a522137807de50a3544c9926
[  3525.459] (II) modeset(0): 	0f505400000001010101010101010101
[  3525.459] (II) modeset(0): 	0101010101011a3680a070381d403020
[  3525.459] (II) modeset(0): 	350058c210000018000000fd00303c42
[  3525.460] (II) modeset(0): 	420d010a202020202020000000100000
[  3525.460] (II) modeset(0): 	000000000000000000000000000000fc
[  3525.460] (II) modeset(0): 	004c513135364d314a5730310a20006b
[  3525.460] (II) modeset(0): Printing probed modes for output eDP-1
[  3525.460] (II) modeset(0): Modeline "1920x1080"x60.0  138.50  1920 1968 2000 2080  1080 1083 1088 1109 -hsync -vsync (66.6 kHz eP)
[  3525.460] (II) modeset(0): Modeline "1680x1050"x60.0  138.50  1680 1968 2000 2080  1050 1083 1088 1109 -hsync -vsync (66.6 kHz e)
[  3525.460] (II) modeset(0): Modeline "1280x1024"x60.0  138.50  1280 1968 2000 2080  1024 1083 1088 1109 -hsync -vsync (66.6 kHz e)
[  3525.460] (II) modeset(0): Modeline "1440x900"x60.0  138.50  1440 1968 2000 2080  900 1083 1088 1109 -hsync -vsync (66.6 kHz e)
[  3525.460] (II) modeset(0): Modeline "1280x800"x60.0  138.50  1280 1968 2000 2080  800 1083 1088 1109 -hsync -vsync (66.6 kHz e)
[  3525.460] (II) modeset(0): Modeline "1280x720"x60.0  138.50  1280 1968 2000 2080  720 1083 1088 1109 -hsync -vsync (66.6 kHz e)
[  3525.460] (II) modeset(0): Modeline "1024x768"x60.0  138.50  1024 1968 2000 2080  768 1083 1088 1109 -hsync -vsync (66.6 kHz e)
[  3525.460] (II) modeset(0): Modeline "800x600"x60.0  138.50  800 1968 2000 2080  600 1083 1088 1109 -hsync -vsync (66.6 kHz e)
[  3525.460] (II) modeset(0): Modeline "640x480"x60.0  138.50  640 1968 2000 2080  480 1083 1088 1109 -hsync -vsync (66.6 kHz e)
[  3525.460] (II) modeset(0): EDID for output HDMI-1
[  3525.460] (II) modeset(0): Output eDP-1 connected
[  3525.460] (II) modeset(0): Output HDMI-1 disconnected
[  3525.460] (II) modeset(0): Using exact sizes for initial modes
[  3525.460] (II) modeset(0): Output eDP-1 using initial mode 1920x1080 +0+0
[  3525.460] (==) modeset(0): Using gamma correction (1.0, 1.0, 1.0)
[  3525.460] (==) modeset(0): DPI set to (96, 96)
```

# xrandr

`xrandr --query`

```bash
Screen 0: minimum 320 x 200, current 1920 x 1080, maximum 16384 x 16384
eDP-1 connected primary 1920x1080+0+0 (normal left inverted right x axis y axis) 344mm x 194mm
   1920x1080     60.04*+
   1680x1050     60.04  
   1280x1024     60.04  
   1440x900      60.04  
   1280x800      60.04  
   1280x720      60.04  
   1024x768      60.04  
   800x600       60.04  
   640x480       60.04  
HDMI-1 connected (normal left inverted right x axis y axis)
   2560x1440     59.95 + 144.01   120.00    99.95  
   3840x2160     60.00    50.00    59.94  
   3200x1800     59.94  
   2048x1536     85.00    75.00    60.00  
   1920x1440     85.00    75.00    60.00  
   1856x1392     75.00    60.01  
   1792x1344     75.00    60.01  
   2048x1152     59.99    59.98    59.90    59.91  
   1920x1200     59.95    59.88    59.95  
   1920x1080     60.01    59.97    59.96    60.00    60.00    50.00    59.94    59.93    30.00    29.97  
   1600x1200     59.95    85.00    75.00    70.00    65.00    60.00  
   1680x1050     59.95    59.95    59.88  
   1400x1050     74.76    59.98  
   1600x900      59.99    59.94    59.95    59.82  
   1280x1024     85.02    75.02    60.02  
   1440x900      59.90  
   1400x900      59.96    59.88  
   1280x960      85.00    60.00  
   1440x810      60.00    59.97  
   1368x768      59.88    59.85  
   1280x800      59.95    59.99    59.97    59.81    59.91  
   1152x864      75.00  
   1280x720      60.00    59.99    59.86    60.00    50.00    59.94    59.74  
   1440x576      50.00  
   1024x768      85.00    75.05    60.04    85.00    75.03    70.07    60.00  
   1024x768i     86.96  
   960x720       85.00    75.00    60.00  
   1440x480      60.00    59.94  
   928x696       75.00    60.05  
   896x672       75.05    60.01  
   1024x576      59.95    59.96    59.90    59.82  
   960x600       59.93    60.00  
   832x624       74.55  
   960x540       59.96    59.99    59.63    59.82  
   800x600       85.00    75.00    70.00    65.00    60.00    85.14    72.19    75.00    60.32    56.25  
   840x525       60.01    59.88  
   864x486       59.92    59.57  
   720x576       50.00  
   700x525       74.76    59.98  
   800x450       59.95    59.82  
   720x480       60.00    59.94  
   640x512       85.02    75.02    60.02  
   700x450       59.96    59.88  
   640x480       85.09    60.00    85.01    75.00    72.81    75.00    66.67    60.00    59.94  
   720x405       59.51    58.99  
   720x400       85.04    70.08  
   684x384       59.88    59.85  
   640x400       59.88    59.98    85.08  
   576x432       75.00  
   640x360       59.86    59.83    59.84    59.32  
   640x350       85.08  
   512x384       85.00    75.03    70.07    60.00  
   512x384i      87.06  
   512x288       60.00    59.92  
   416x312       74.66  
   480x270       59.63    59.82  
   400x300       85.27    72.19    75.12    60.32    56.34  
   432x243       59.92    59.57  
   320x240       85.18    72.81    75.00    60.05  
   360x202       59.51    59.13  
   360x200       85.04  
   320x200       85.27  
   320x180       59.84    59.32  
   320x175       85.27
```

# vainfo

```bash
vainfo: VA-API version: 1.8 (libva 2.8.0)
vainfo: Driver version: Mesa Gallium driver 20.1.3 for AMD RENOIR (DRM 3.38.0, 5.8.0-rc6-1-mainline, LLVM 10.0.0)
vainfo: Supported profile and entrypoints
      VAProfileMPEG2Simple            :	VAEntrypointVLD
      VAProfileMPEG2Main              :	VAEntrypointVLD
      VAProfileVC1Simple              :	VAEntrypointVLD
      VAProfileVC1Main                :	VAEntrypointVLD
      VAProfileVC1Advanced            :	VAEntrypointVLD
      VAProfileH264ConstrainedBaseline:	VAEntrypointVLD
      VAProfileH264ConstrainedBaseline:	VAEntrypointEncSlice
      VAProfileH264Main               :	VAEntrypointVLD
      VAProfileH264Main               :	VAEntrypointEncSlice
      VAProfileH264High               :	VAEntrypointVLD
      VAProfileH264High               :	VAEntrypointEncSlice
      VAProfileHEVCMain               :	VAEntrypointVLD
      VAProfileHEVCMain               :	VAEntrypointEncSlice
      VAProfileHEVCMain10             :	VAEntrypointVLD
      VAProfileHEVCMain10             :	VAEntrypointEncSlice
      VAProfileJPEGBaseline           :	VAEntrypointVLD
      VAProfileVP9Profile0            :	VAEntrypointVLD
      VAProfileVP9Profile2            :	VAEntrypointVLD
      VAProfileNone                   :	VAEntrypointVideoProc
```

# vdpauinfo

```bash
display: :0   screen: 0
API version: 1
Information string: G3DVL VDPAU Driver Shared Library version 1.0

Video surface:

name   width height types
-------------------------------------------
420    16384 16384  NV12 YV12 
422    16384 16384  UYVY YUYV 
444    16384 16384  Y8U8V8A8 V8U8Y8A8 
420_16 16384 16384  
422_16 16384 16384  
444_16 16384 16384  

Decoder capabilities:

name                        level macbs width height
----------------------------------------------------
MPEG1                          --- not supported ---
MPEG2_SIMPLE                    3 65536  4096  4096
MPEG2_MAIN                      3 65536  4096  4096
H264_BASELINE                  52 65536  4096  4096
H264_MAIN                      52 65536  4096  4096
H264_HIGH                      52 65536  4096  4096
VC1_SIMPLE                      1 65536  4096  4096
VC1_MAIN                        2 65536  4096  4096
VC1_ADVANCED                    4 65536  4096  4096
MPEG4_PART2_SP                  3 65536  4096  4096
MPEG4_PART2_ASP                 5 65536  4096  4096
DIVX4_QMOBILE                  --- not supported ---
DIVX4_MOBILE                   --- not supported ---
DIVX4_HOME_THEATER             --- not supported ---
DIVX4_HD_1080P                 --- not supported ---
DIVX5_QMOBILE                  --- not supported ---
DIVX5_MOBILE                   --- not supported ---
DIVX5_HOME_THEATER             --- not supported ---
DIVX5_HD_1080P                 --- not supported ---
H264_CONSTRAINED_BASELINE       0 65536  4096  4096
H264_EXTENDED                  --- not supported ---
H264_PROGRESSIVE_HIGH          --- not supported ---
H264_CONSTRAINED_HIGH          --- not supported ---
H264_HIGH_444_PREDICTIVE       --- not supported ---
VP9_PROFILE_0                  --- not supported ---
VP9_PROFILE_1                  --- not supported ---
VP9_PROFILE_2                  --- not supported ---
VP9_PROFILE_3                  --- not supported ---
HEVC_MAIN                      186 139264  8192  4352
HEVC_MAIN_10                   186 139264  8192  4352
HEVC_MAIN_STILL                --- not supported ---
HEVC_MAIN_12                   --- not supported ---
HEVC_MAIN_444                  --- not supported ---
HEVC_MAIN_444_10               --- not supported ---
HEVC_MAIN_444_12               --- not supported ---

Output surface:

name              width height nat types
----------------------------------------------------
B8G8R8A8         16384 16384    y  NV12 YV12 UYVY YUYV Y8U8V8A8 V8U8Y8A8 P010 P016 A8I8 I8A8 
R8G8B8A8         16384 16384    y  NV12 YV12 UYVY YUYV Y8U8V8A8 V8U8Y8A8 P010 P016 A8I8 I8A8 
R10G10B10A2      16384 16384    y  NV12 YV12 UYVY YUYV Y8U8V8A8 V8U8Y8A8 P010 P016 A8I8 I8A8 
B10G10R10A2      16384 16384    y  NV12 YV12 UYVY YUYV Y8U8V8A8 V8U8Y8A8 P010 P016 A8I8 I8A8 

Bitmap surface:

name              width height
------------------------------
B8G8R8A8         16384 16384
R8G8B8A8         16384 16384
R10G10B10A2      16384 16384
B10G10R10A2      16384 16384
A8               16384 16384

Video mixer:

feature name                    sup
------------------------------------
DEINTERLACE_TEMPORAL             y
DEINTERLACE_TEMPORAL_SPATIAL     -
INVERSE_TELECINE                 -
NOISE_REDUCTION                  y
SHARPNESS                        y
LUMA_KEY                         y
HIGH QUALITY SCALING - L1        y
HIGH QUALITY SCALING - L2        -
HIGH QUALITY SCALING - L3        -
HIGH QUALITY SCALING - L4        -
HIGH QUALITY SCALING - L5        -
HIGH QUALITY SCALING - L6        -
HIGH QUALITY SCALING - L7        -
HIGH QUALITY SCALING - L8        -
HIGH QUALITY SCALING - L9        -

parameter name                  sup      min      max
-----------------------------------------------------
VIDEO_SURFACE_WIDTH              y        48     4096
VIDEO_SURFACE_HEIGHT             y        48     4096
CHROMA_TYPE                      y  
LAYERS                           y         0        4

attribute name                  sup      min      max
-----------------------------------------------------
BACKGROUND_COLOR                 y  
CSC_MATRIX                       y  
NOISE_REDUCTION_LEVEL            y      0.00     1.00
SHARPNESS_LEVEL                  y     -1.00     1.00
LUMA_KEY_MIN_LUMA                y  
LUMA_KEY_MAX_LUMA                y
```

# xinput

[https://wiki.archlinux.org/index.php/libinput](https://wiki.archlinux.org/index.php/libinput)

```bash
# xinput list
⎡ Virtual core pointer                    	id=2	[master pointer  (3)]
⎜   ↳ Virtual core XTEST pointer              	id=4	[slave  pointer  (2)]
⎜   ↳ UNIW0001:00 093A:0255 Mouse             	id=11	[slave  pointer  (2)]
⎜   ↳ UNIW0001:00 093A:0255 Touchpad          	id=12	[slave  pointer  (2)]
⎣ Virtual core keyboard                   	id=3	[master keyboard (2)]
    ↳ Virtual core XTEST keyboard             	id=5	[slave  keyboard (3)]
    ↳ Power Button                            	id=6	[slave  keyboard (3)]
    ↳ Video Bus                               	id=7	[slave  keyboard (3)]
    ↳ Power Button                            	id=8	[slave  keyboard (3)]
    ↳ Sleep Button                            	id=9	[slave  keyboard (3)]
    ↳ AT Translated Set 2 keyboard            	id=13	[slave  keyboard (3)]
    ↳ HD Webcam: HD Webcam                    	id=10	[slave  keyboard (3)]
# xinput list-props 12 
Device 'UNIW0001:00 093A:0255 Touchpad':
	Device Enabled (148):	1
	Coordinate Transformation Matrix (150):	1.000000, 0.000000, 0.000000, 0.000000, 1.000000, 0.000000, 0.000000, 0.000000, 1.000000
	libinput Tapping Enabled (301):	0
	libinput Tapping Enabled Default (302):	0
	libinput Tapping Drag Enabled (303):	1
	libinput Tapping Drag Enabled Default (304):	1
	libinput Tapping Drag Lock Enabled (305):	0
	libinput Tapping Drag Lock Enabled Default (306):	0
	libinput Tapping Button Mapping Enabled (307):	1, 0
	libinput Tapping Button Mapping Default (308):	1, 0
	libinput Natural Scrolling Enabled (283):	0
	libinput Natural Scrolling Enabled Default (284):	0
	libinput Disable While Typing Enabled (309):	1
	libinput Disable While Typing Enabled Default (310):	1
	libinput Scroll Methods Available (285):	1, 1, 0
	libinput Scroll Method Enabled (286):	1, 0, 0
	libinput Scroll Method Enabled Default (287):	1, 0, 0
	libinput Click Methods Available (311):	1, 1
	libinput Click Method Enabled (312):	1, 0
	libinput Click Method Enabled Default (313):	1, 0
	libinput Middle Emulation Enabled (314):	0
	libinput Middle Emulation Enabled Default (315):	0
	libinput Accel Speed (292):	0.000000
	libinput Accel Speed Default (293):	0.000000
	libinput Left Handed Enabled (297):	0
	libinput Left Handed Enabled Default (298):	0
	libinput Send Events Modes Available (268):	1, 1
	libinput Send Events Mode Enabled (269):	0, 0
	libinput Send Events Mode Enabled Default (270):	0, 0
	Device Node (271):	"/dev/input/event12"
	Device Product ID (272):	2362, 597
	libinput Drag Lock Buttons (299):	<no items>
	libinput Horizontal Scroll Enabled (300):	1
```