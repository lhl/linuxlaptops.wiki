# General

## Personal Requirements

I was in a market for a lightweight Linux travel laptop that was slightly more portable (and most importantly) for a brighter and better display than my trusty [Mechrevo Code 01](2020-MECHREVO-Code-01-PF5NU1G.md).

I had seen some reviews of the Framework when it originally launched and while it looked interesting, I wasn't too convinced by either Tiger Lake (11th Gen Intel) or the modular ports (4 is a bit limiting, tbt), but I decided to put in pre-order a 12th-gen when it was announced in May 2022.  Doing a spelunk in the [Official Framework Forums](https://community.frame.work/), I liked that there is a very active technical community of enthusiasts, and was satisfied that most of the worst teething issues of the original release were either being taken care of or being actively addressed.

This year, I was much more keen to get a Ryzen 6000 upgrade due to its better power efficiency, and if a decent option was released before the Framework shipped I would have canceled, but as July rolled around and shipping started, there still isn't a single compelling (for my needs) Ryzen 6000 laptop available.

Although the Framework still has some warts, a **big** positive consideration is that with its [Marketplace](https://frame.work/marketplace), not only is it possible to repair/replace almost every single component of the laptop, but future upgrades, like a drop in motherboard replacement (Ryzen 7000?) or display (100% DCI-P3 high-refresh MiniLED?) are all possibilities. Framework has been committed to being as open as possible, including [open sourcing their embedded controller](https://github.com/FrameworkComputer/EmbeddedController), documenting their [motherboard mechanicals and electricals](https://github.com/FrameworkComputer/Mainboard), providing things like [battery pinouts](https://github.com/FrameworkComputer/Mainboard/blob/main/Electrical/Pinouts.md#battery-interface), and of course a full set of [iFixit-style repair guides](https://guides.frame.work/c/Framework_Laptop). Buying a Framework laptop is more investing into a concept of repairable and upgradable laptops rather than simply buying a device.

Still, I did have some upgrade goals. My shopping criteria:

* Linux friendly and works close to perfectly in (Arch btw) Linux (non-negotiable)

* My primary reason for upgrading: at least a 400 nit brightness display with 100% sRGB color gamut. Ideally 500 nit+, HiDPI (200ppi+), high refresh rate (120Hz), high color gamut (100% DCI-P3)

* Relatively lightweight. Ideally <1.3kg

* At least 32GB of RAM. Ideally 2 x SODIMM slots for 64GB of RAM

* A decent bump up from a Ryzen 4800H @ 54W for CPU performance

* Decent battery life. Ideally a >70Wh battery, and 8h+ of light usage

* Would rather not have to deal w/ Nvidia drivers

## Specs

Rather than listing everything, a few highlights of my particular Framework:

* [Intel Core i7-1260P](https://ark.intel.com/content/www/us/en/ark/products/226254/intel-core-i71260p-processor-18m-cache-up-to-4-70-ghz.htmlhttps://ark.intel.com/content/www/us/en/ark/products/226254/intel-core-i71260p-processor-18m-cache-up-to-4-70-ghz.html) (4P+8E cores) @ 30W PL1, 64W PL2

* 2 x DDR4-3200 SODIMMs

* 1 x M.2 NVMe 4.0 Gen4

* 13.5" 3:2 2256x1504 (200ppi) 60Hz 400+ nit 100% sRGB IPS ([BOE095F](https://www.panelook.com/NE135FBM-N41-BOE-13-5-IPS-LCM-22561504-415nits-WLED-eDP-40pins-BOE08BC-detail_104498.html)) display

* 55Wh battery ([FRANBBAT01](https://www.laptop-battery-shop.com/other-franbbat01-4icp65967-154v-3678mah-original-batteries-p-9121.html))

* 4 x USB4 (uncertified TB) [Framework Expansion Cards](https://github.com/FrameworkComputer/ExpansionCards) for ports

For more details:

* [Official Framework Laptop Comparison Chart](https://frame.work/laptop-comparison)

* [My hw-probe results](https://linux-hardware.org/?probe=3f71cac385) (probably the most interesting bit for nerds atm)

* [Framework Laptop - ArchWiki](https://wiki.archlinux.org/title/Framework_Laptop) (currently focused on 11th gen but will likely be updated in the future)

## My Configuration

The "DIY Edition" is basically a fully assembled unit, but you BYO memory, storage, and operating system and pay a bit less markup/pick the parts you want.

### Ordered From Framework

| Price  | Description          |
| ------ | -------------------- |
| $1,119 | i7-1260P DIY Edition |
| $18    | 2 x USB-A Modules    |
| $27    | 3 x USB-C Modules    |
| $19    | 1 x DP Module        |
| $19    | 1 x HDMI Module      |
| $19    | 1 x MicroSD Module   |

While some have complained about the Framework being overpriced, I'm not seeing it. You'll pay a similar price (~$1200) for similar (BYO-specced) ultrathin Linux workstations like the [Tuxedo Pulse 15 Gen2](https://www.tuxedocomputers.com/en/Linux-Hardware/Notebooks/15-16-inch/TUXEDO-Pulse-15-Gen2.tuxedo), [Slimbook Executive 14](https://slimbook.es/en/executive-en), or [Star Labs Starbook Mk V](https://us.starlabs.systems/products/starbook). Even with discounts, a BYO HP EliteBook 845 G9 is almost twice as expensive at \$2200. An IBM Thinkpad Z13 (35% off list) is also about that price, but with 32GB of RAM presoldered maximum, and if you wanted a Macbook with 64GB of RAM and 4TB of SSD (all first party of course, since *everything* is soldered) you will pay \$4500 for the privilege.

### BYO Parts

Third party (Amazon referral links):

| Price | Description                                                                                                                                                                       |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| $250  | [Kingston FURY Impact 64GB (2x32GB) 3200MHz DDR4 CL20 Laptop Memory Kit of 2 KF432S20IBK2/64, Black](https://amzn.to/3JHoolq)                                                     |
| $520  | [INLAND Performance Plus 4TB PS5 SSD PCIe NVMe 4.0 x 4 M.2 2280 TLC 3D NAND Internal Solid State Drive, R/W Speed up to 7200MB/s and 6800MB/s, 3000 TBW](https://amzn.to/3QxJEMC) |

* The RAM is the only CL20 JEDEC sticks available but I noticed the price on this has gone up and you can get some [G.Skill RipJaws CL22s for >$100 cheaper now](https://amzn.to/3dcQsB3) (I've used these exact memory sticks before and they run perfectly at DDR4-3200 1.2V JEDEC) so you can save a lot of money there for probably an unnoticeable performance difference

* The INLAND (Microcenter brand) was the cheapest 4TB NVMe 4.0 SSD I could find - it uses a Phison E18 and Micron TLC and reviewed well. If you don't need 4.0 speeds are looking to get the best battery life, the [SK hynix P31](https://amzn.to/3Q5z3ZD) is the [power efficiency king](https://www.anandtech.com/show/16012/the-sk-hynix-gold-p31-ssd-review/7). If you're going for <4TB and want a 4.0 drive, the [SK hynix P41 probably you're best bet](https://www.tomshardware.com/reviews/sk-hynix-platinum-p41-ssd-review).

### Accessories

| Price | Description                                                                            |
| ----- | -------------------------------------------------------------------------------------- |
| $25   | [FINPAC Hard Laptop Sleeve Case](https://amzn.to/3BTz5zn)                              |
| $40   | [Portable Aluminum Stand](https://amzn.to/3JPaU7h)                                     |
| $130  | [NuPhy Air 75](https://nuphy.com/products/air75)                                       |
| $100  | [Logitech MX Master 3S](https://amzn.to/3QdZ8pv)                                       |
| $15   | [Hermitshell Hard Travel Black Case for Logitech MX Master 3](https://amzn.to/3QtqbNa) |

* The case was found via a [recommendation in a case thread in the forums](https://community.frame.work/t/compatible-protective-case/2429) ([second thread](https://community.frame.work/t/suggestions-on-carry-bag-or-sleeve/3763)), it's a pretty stiff hard case, a great fit for the Framework, and quite cheap.

* The stand is a bit heavy (I'd probably go for a [Roost V3](https://www.therooststand.com/) if you're counting grams) but it lets you get an impressive amount of height and for the Framework, you can angle practically vertically as well, which is useful to get the screen closer.

## Alternatives Options

Here's a short list of the other laptops I was looking at, and some of the pros and cons

* Asus ROG Zephyrus G14
  
  * A bit unexpectedly, this ended up being the strongest contender vs the Framework.
  
  * It was the only Ryzen 6000 laptop that (mostly) matched my criteria, and while it has a dGPU, it's a muxed AMD GPU that didn't affect battery life much. It actually [benched 28% better battery life on Notebookcheck's WiFi 1.3 tests](https://www.notebookcheck.net/Asus-ROG-Zephyrus-G14-GA402R-Gaming-Laptop-Review-AMD-Times-Two.608125.0.html#toc-7) vs the Framework 12th gen. It has a Ryzen 6900HS and w/ its gaming-focused (dual fan, vapor chamber) cooling solution, it can easily sustain 80W+ of power on the CPU. It also has a fantastic 14" QHD+ (16:10 2560x1600) 120Hz 500 nit 100% DCI-P3 (Pantone validated) display, so a significantly better display than what the Framework currently offers.
  
  * The biggest con is that while relatively compact, it is 1.7kg, so a fair bit heavier than I would like. The second con is that it only has a single SODIMM slot, and to get the GA402RK model which has 16GB soldered, you'd need to pay >\$2000 (which would let you get to 48GB max) - on the flip side, a [lowest specced GA402RJ is currently \$1400](https://www.bestbuy.com/site/asus-rog-zephyrus-14-wqxga-120hz-gaming-laptop-amd-ryzen-9-16gb-ddr5-memory-amd-radeon-rx-6700s-1tb-pcie-4-0-ssd/6494638.p?skuId=6494638) (which comes with 8GB soldered and let you max out a 40GB of memory), so the price wasn't so much as to really be a determining factor for me.
  
  * While Asus doesn't give a crap about Linux support, there is a small dedicated community that's [diligently worked on tools and compatibility](https://asus-linux.org/), and w/ some minor workarounds, [it looks like you can get the G14 fully functional in Linux](https://www.reddit.com/r/linuxhardware/comments/u5p1rs/zephyrus_g14_2022_hardware_compatibility_report/).
  
  * Edged

* Tuxedo Pulse 15 Gen2
  
  * [Announcement and Discussion](https://www.reddit.com/r/tuxedocomputers/comments/vrb1me/tuxedo_pulse_15_gen2_successor_with_wqhd_display/) - I love the way that XMG/Schenker/Tuxedo do their announcements and interact with the community. Well worth going through.
  
  * This is a refresh of the PF5NU1G that actually manages to fix basically all of the previous niggles.
  
  * The main negative is that it's using a 5700U @ 35W, which only about matches the 4800H (although at 30% less power usage) performance. As a 5700, not 5800, it inherits a Zen2 core and will also suffer from Retbleed mitigagions.
  
  * While I think it's still a great Linux laptop option (and would probably be the one I'd recommend to most people looking for a lightweight Linux workstation), especially with the improvements (2nd M.2 slot, USB-C DP output, much improved display), it felt like a bit of a sidegrade in my case, and I would rather try something new. Still,

* Slimbook Executive 14, Schenker Vision 14
  
  * The [Schenker Vision 14's announcement](https://www.reddit.com/r/XMG_gg/comments/wfyi54/launch_schenker_vision_14_with_i712700h_rtx_3050/) is even better than the Pulse 15's. Really epic performance and battery graphs.
  
  * These appear to use variants of the TongFang ID4H1 chassis w/ 99Wh batteries and Intel i7-12700H chips w/ a dual fan dual heat pipe cooling solution that can sustain 45W on the chip. The stats otherwise basically match the Framework, except with much better battery life.
  
  * If the Framewok hadn't shipped on time, I probably would have gone with one of these laptops, as they both ship globally in August, and rolled the dice with being able to control power consumption on battery via RAPL.
  
  * In the end, I do feel pretty positive about going with Framework since it feels like it's the best path for future upgrades. I'm looking forward to be able to simple swap a motherboard or display in a year or two when there's something significantly better. 

* Starbook Mk V
  
  * Pretty slick and I wanted to give them a shoutout since they have a 5800U (Zen3) version, but only a FHD 16:9 display, which is outclassed by some of the other options available.

* HP Dev One
  
  * For US customers, this is an interesting, decently specced option. It's a bit cheaper and basically a variant of an EliteBook 845 G8, but one big caveat is that it uses a FHD SureView display which has limited viewing angles and color weirdness. I'm glad HP is dipping their toes into the Linux laptop waters, and it's slightly cheaper than my top picks, but personally, it's just not super appealing to me.

* Asus Vivobook S 14X OLED M5402
  
  * This was the laptop I was most looking forward to upgrading to. At 1.6kg, it is at the chonky end of the spectrum, and like the Asus G14, it only has 1 SODIMM slot, however, 
  
  * Announced months ago, but sadly, is still vapor.

## Other Reviews

Notebookcheck has relatively thorough and standardized reviews that make it easy to compare with other devices and usually covers most of the bases. They don't do Linux testing, or get into the nitty gritty on many laptop specific issues, though (for the Framework this would include RTC/CMOS battery drain, suspend battery drain as the biggest ones IMO).

* [Framework Laptop 13.5 Intel 12th gen review: Like the Microsoft Surface, but actually repairable - NotebookCheck.net Reviews](https://www.notebookcheck.net/Framework-Laptop-13-5-Intel-12th-gen-review-Like-the-Microsoft-Surface-but-actually-repairable.633893.0.html#toc-5)
  
  * See also their 2021 11th gen review: [Framework Laptop 13.5 Review: If Microsoft Made A Repairable Surface Laptop, This Would Be It - NotebookCheck.net Reviews](https://www.notebookcheck.net/Framework-Laptop-13-5-Review-If-Microsoft-Made-A-Repairable-Surface-Laptop-This-Would-Be-It.551850.0.html)

# Performance and Benchmarks

# Arch Linux Setup
