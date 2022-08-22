# General

## Personal Requirements

I was in a market for a lightweight Linux travel laptop that was slightly more portable (and most importantly) for a brighter and better display than my trusty [Mechrevo Code 01](2020-MECHREVO-Code-01-PF5NU1G.md).

I had seen some reviews of the Framework when it originally launched and while it looked interesting, I wasn't too convinced by either Tiger Lake (11th Gen Intel) or the modular ports (4 is a bit limiting, tbt), but I decided to put in pre-order a 12th-gen when it was announced in May 2022.  Doing a spelunk in the [official Framework Forums](https://community.frame.work/), I liked that there is a very active technical community of enthusiasts, and was satisfied that most of the worst teething issues of the original release were either being taken care of or being actively addressed.

This year, I was much more keen to get a Ryzen 6000 upgrade due to its better power efficiency, and if a decent option was released before the Framework shipped I would have canceled, but as July rolled around and shipping started, there still wasn't a single  Ryzen 6000 laptop available that met my requirements.

Although the Framework still has some warts, a **big** positive consideration is that with its [Marketplace](https://frame.work/marketplace), not only is it possible to repair/replace almost every single component of the laptop, but future upgrades, like a drop in motherboard replacement (Ryzen 7000?) or display (100% DCI-P3 high-refresh MiniLED?) are all real possibilities. Framework has been committed to being as open as possible, including [open sourcing their embedded controller](https://github.com/FrameworkComputer/EmbeddedController), documenting their [motherboard mechanicals and electricals](https://github.com/FrameworkComputer/Mainboard), providing things like [battery pinouts](https://github.com/FrameworkComputer/Mainboard/blob/main/Electrical/Pinouts.md#battery-interface), and of course a full set of [iFixit-style repair guides](https://guides.frame.work/c/Framework_Laptop). Buying a Framework laptop is more investing into a concept of repairable and upgradable laptops rather than just buying a device.

Still, I did have some upgrade goals that needed to be met. My shopping criteria:

* Linux friendly and works close to perfectly in (Arch btw) Linux

* My primary reason for upgrading: at least a 400 nit brightness display with 100% sRGB color gamut. Ideally 500 nit+, HiDPI (200ppi+), high refresh rate (120Hz), high color gamut (100% DCI-P3)

* Relatively lightweight. Ideally <1.3kg

* At least 32GB of RAM. Ideally 2 x SODIMM slots for 64GB of RAM

* A decent bump in performance from a Ryzen 4800H @ 54W

* Reasonable battery life. Ideally a >70Wh battery, and 8h+ of light usage

* Not having to deal w/ Nvidia drivers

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

* [My hw-probe results](https://linux-hardware.org/?probe=3f71cac385) (probably the most interesting bit spec geeks)

* [Framework Laptop - ArchWiki](https://wiki.archlinux.org/title/Framework_Laptop) (currently focused on 11th gen but will likely be updated in the future)

## My Configuration

The "DIY Edition" is basically a fully assembled unit, but you BYO memory, storage, and operating system and pay a bit less markup and get to pick the parts you want.

### Ordered From Framework

| Price  | Description          |
| ------ | -------------------- |
| $1,119 | i7-1260P DIY Edition |
| $18    | 2 x USB-A Modules    |
| $27    | 3 x USB-C Modules    |
| $19    | 1 x DP Module        |
| $19    | 1 x HDMI Module      |
| $19    | 1 x MicroSD Module   |

The barebones total comes out to about \$1200 and while some have complained about the Framework being overpriced, I'm not really seeing it. You'll pay a similar price for similar (BYO-specced) thin and light Linux workstations like the [Tuxedo Pulse 15 Gen2](https://www.tuxedocomputers.com/en/Linux-Hardware/Notebooks/15-16-inch/TUXEDO-Pulse-15-Gen2.tuxedo), [Slimbook Executive 14](https://slimbook.es/en/executive-en), or [Star Labs Starbook Mk V](https://us.starlabs.systems/products/starbook). Even with discounts, a BYO HP EliteBook 845 G9 is almost twice as expensive at \$2200. An IBM Thinkpad Z13 (35% off list) is also about that price, but with 32GB of RAM presoldered maximum, and if you wanted a Macbook with 64GB of RAM and 4TB of SSD (all first party of course, since *everything* is soldered) you will pay **\$4500** for the privilege.

### BYO Parts

Third party (Amazon referral links):

| Price | Description                                                                                                            |
| ----- | ---------------------------------------------------------------------------------------------------------------------- |
| $250  | [Kingston FURY Impact 64GB (2x32GB) 3200MHz DDR4 CL20 Laptop Memory Kit of 2 KF432S20IBK2/64](https://amzn.to/3JHoolq) |
| $520  | [INLAND Performance Plus 4TB PS5 NVMe 4.0 x 4 M.2 2280 SSD](https://amzn.to/3QxJEMC)                                   |

* The RAM is the only CL20 JEDEC sticks available but I noticed the price on this has gone up and you can get some [G.Skill RipJaws CL22s for >$100 cheaper now](https://amzn.to/3dcQsB3) (I've used these exact memory sticks before and they run perfectly at DDR4-3200 1.2V JEDEC) so you can save a lot of money there for a virtually unnoticeable performance difference.

* The INLAND (Microcenter brand) was the cheapest decent 4TB NVMe 4.0 SSD I could find - it uses a Phison E18 and Micron TLC and reviewed well. If you don't need 4.0 speeds are looking to get the best battery life, the [SK hynix P31](https://amzn.to/3Q5z3ZD) is probably still the [power efficiency king](https://www.anandtech.com/show/16012/the-sk-hynix-gold-p31-ssd-review/7). If you're going for <4TB and want a 4.0 drive, the [SK hynix P41 would be my choice](https://www.tomshardware.com/reviews/sk-hynix-platinum-p41-ssd-review).

### Accessories

Except for the laptop sleeve, I had all these previously, but here's a list of my current travel setup:

| Price | Description                                                                            |
| ----- | -------------------------------------------------------------------------------------- |
| $25   | [FINPAC Hard Laptop Sleeve Case](https://amzn.to/3BTz5zn)                              |
| $90   | [WOTOBEUS 130W USB C GaN Charger](https://amzn.to/3bOXQCj)                             |
| $15   | [2m 100W USB-C Charging Cable w/ LED Display](https://amzn.to/3vVM67O)                 |
| $40   | [Portable Aluminum Stand](https://amzn.to/3JPaU7h)                                     |
| $130  | [NuPhy Air 75](https://nuphy.com/products/air75)                                       |
| $100  | [Logitech MX Master 3S](https://amzn.to/3QdZ8pv)                                       |
| $15   | [Hermitshell Hard Travel Black Case for Logitech MX Master 3](https://amzn.to/3QtqbNa) |

* The case was found via a [recommendation in a case thread in the forums](https://community.frame.work/t/compatible-protective-case/2429) ([second thread](https://community.frame.work/t/suggestions-on-carry-bag-or-sleeve/3763)), it's a pretty stiff hard case, a great fit for the Framework, and quite cheap.

* The stand is a bit heavy (I'd probably go for a [Roost V3](https://www.therooststand.com/) if you're counting grams) but it lets you get an impressive amount of height and for the Framework, you can angle practically vertically as well, which is useful to get the screen closer.

* I've used the WOTOBEUS charger for several months (there's a slightly chonkier [200W version](https://amzn.to/3dq6A20) if you want more flexibility with simultaneous high-power draw devices) and while it gets pretty hot when maxed out, I haven't had any problems and even the 130W version means that I can use USB-C PD on port 1, fast charging on port 3, and a random USB-A device as well on port 4 (although I have 2 USB-A with my trusty [Mogics Donut](https://www.mogics.com/3824-2) already).

* I have various USB-C power monitor dongles, but I recently picked up a 100W cable that has one built in, which is neat. It only does 480Mbps data, so it's basically just a charging cable, but for what it does, it's great. 

## Alternatives Options

Here's a short list of the other laptops I was looking at, and some of the pros and cons

* [Asus ROG Zephyrus G14](https://rog.asus.com/laptops/rog-zephyrus/rog-zephyrus-g14-series/)
  
  * A bit unexpectedly, this ended up being my strongest contender vs the Framework.
  
  * It was the only Ryzen 6000 laptop that (mostly) matched my criteria, and while it has a dGPU, it's a muxed AMD GPU that doesn't affect battery life much when disabled. It actually [benched 28% better battery life on Notebookcheck's WiFi 1.3 tests](https://www.notebookcheck.net/Asus-ROG-Zephyrus-G14-GA402R-Gaming-Laptop-Review-AMD-Times-Two.608125.0.html#toc-7) vs the Framework 12th gen. It has a Ryzen 6900HS and w/ its gaming-focused (dual fan, vapor chamber) cooling solution, it can sustain 80W+ of power on the CPU. It also has a fantastic 14" QHD+ (16:10 2560x1600 ) 120Hz 500 nit 100% DCI-P3 (Pantone validated) 216ppi display, better than what the Framework currently offers.
  
  * The biggest con is that while still relatively compact, it weighs in at 1.7kg, so a fair bit heavier than I would like. The second con is that it only has a single SODIMM slot, and to get the GA402RK model which has 16GB soldered, you'd need to pay >\$2000 (which would let you get to 48GB max) - on the flip side, the [lowest specced GA402RJ is currently on sale at \$1400](https://www.bestbuy.com/site/asus-rog-zephyrus-14-wqxga-120hz-gaming-laptop-amd-ryzen-9-16gb-ddr5-memory-amd-radeon-rx-6700s-1tb-pcie-4-0-ssd/6494638.p?skuId=6494638) (which comes with 8GB soldered and let you max out a 40GB of memory), so the price wasn't so much as to really be a determining factor for me.
  
  * While Asus doesn't give a crap about Linux support (another big con), there is a small dedicated community that's [diligently worked on tools and compatibility](https://asus-linux.org/), and w/ some minor workarounds, [it looks like you can get the G14 fully functional in Linux](https://www.reddit.com/r/linuxhardware/comments/u5p1rs/zephyrus_g14_2022_hardware_compatibility_report/).

* [Tuxedo Pulse 15 Gen2](https://www.tuxedocomputers.com/en/Linux-Hardware/Notebooks/15-16-inch/TUXEDO-Pulse-15-Gen2.tuxedo)
  
  * [Announcement and Discussion](https://www.reddit.com/r/tuxedocomputers/comments/vrb1me/tuxedo_pulse_15_gen2_successor_with_wqhd_display/) - I love the way that XMG/Schenker/Tuxedo do their announcements and interact with the community. Well worth going through.
  
  * This is a refresh of the TongFang PF5NU1G that actually manages to fix basically most of the major niggles with the original version (USB-C DP output, 2nd M.2 slot, better and brighter display)
  
  * The main negative for me is that it's using a Ryzen 5700U @ 35W, which only about matches the previous 4800H in performance (although at 30% less power usage). As a 5700 (Zen2), not 5800 (Zen3) chip, it will also suffer from Retbleed mitigagions, which is another big ding.
  
  * While I think it's still a great Linux laptop option, and might top my recommendations for those that need a lightweight Linux workstation right now, it felt like a bit too much like a sidegrade for me, so I figure I'd rather try something new.

* [Slimbook Executive 14](https://slimbook.es/en/executive-en), [Schenker Vision 14](https://www.schenker-tech.de/en/schenker-vision-14-e22/)
  
  * The [Schenker Vision 14's announcement](https://www.reddit.com/r/XMG_gg/comments/wfyi54/launch_schenker_vision_14_with_i712700h_rtx_3050/) is even better than the Pulse 15's. Every manufacturer should provide the detailed performance and battery graphs for their laptops like this.
  
  * These appear to use variants of the [TongFang ID4H1](https://www.uniwill.com.tw/?page_id=1550) chassis w/ 99Wh batteries and Intel i7-12700H chips w/ a dual fan dual heat pipe cooling solution that can sustain 45W PL2.
  
  * If the Framewok hadn't shipped on time, I probably would have gone with one of these laptops, as they both ship globally in August/September, and would rolled the dice with being able to control power consumption on battery via RAPL.
  
  * While I would have loved to have the bigger battery, for me, the big reason I went with the Framework instead was that it felt like it had the best path for future upgrades. I'm looking forward to be able to do a simple motherboard or display swap in a year or two when there's something better instead of having to buy a brand new chassis.

* Star Labs Starbook Mk V
  
  * Star Labs get kudos for having a unique ODM design. It's pretty slick and they have a 5800U (Zen3) version, but only have a FHD 16:9 display option (which may be preferred by some, but not me).

* HP Dev One
  
  * For US customers, this is an interesting, decently specced option. It's a bit cheaper and basically a variant of an EliteBook 845 G8, but one big caveat is that it uses a FHD SureView display which has limited viewing angles and color weirdness. I'm glad HP is dipping their toes into the Linux laptop waters, and it's slightly cheaper than my top picks, but personally, it's just not super appealing to me.

* [Asus Vivobook S 14X OLED M5402](https://www.asus.com/Laptops/For-Home/Vivobook/Vivobook-S-14X-OLED-M5402-AMD-Ryzen-6000-Series/)
  
  * This was the laptop I was most looking forward to upgrading to. At 1.6kg, it is at the chonky end of the spectrum, and like the Asus G14, it only has 1 SODIMM slot, so you'll only be able to get to the same 40/48GB max memory like the G14.
  
  * The biggest problem though is that while it was announced months ago, as of August 2022, it's still not available for purchase anywhere.
  
  * A econdary problem is that the OLED display is the big selling point, but NBC did a [review of the Intel version](https://www.notebookcheck.net/Asus-VivoBook-S-14X-S5402Z-review-World-s-first-14-5-inch-2-8K-120-Hz-OLED-laptop.631583.0.html) and found the claimed 550-600 nits is only for HDR content, and for regular usage, the max brightness is <400 nits, and more importantly, that the PWM was measured at 240 Hz, which is low enough to [cause problems](https://www.dial.de/en-GB/projects/ieee-1789-a-new-standard-for-evaluating-flickering-leds/).

* [GPD WIN Max 2 (Ryzen 6800U)]((https://gpd.hk/gpdwinmax2))
  
  * While no Linux laptop manufacturers can seem to get Ryzen 6000s for their thin and lights, it seems like Chinese handheld manufacturers have [not had this problem]([The biggest unboxing of AMD Ryzen CPUs ever: 3,500 Ryzen 7 6800U chips - VideoCardz.com](https://videocardz.com/newz/the-biggest-unboxing-of-amd-ryzen-cpus-ever-3500-ryzen-7-6800u-chips)). ¯\\_(ツ)_/¯
  
  * Too small for my needs, but if something netbook sized can fulfill your productivity needs (single terminal/editor, notetaking, etc), this badboy has some crazy specs - up to 32GB of soldered LPDDR5-6400, dual M.2 (1 x 2280 + 1 x 2230), 4G LTE module, at 67Wh battery in a tiny 1kg package, at a $1300 price point ([early shipping Sep 2022](https://www.indiegogo.com/projects/gpd-win-max-2-handheld-gaming-pc-4g-lte-amd-6800u#/)) - oh, and it's a gaming handheld as well which [can run modern AAA games decently](https://www.youtube.com/watch?v=rHBLFVZAc7I).

## Other Framework Reviews

Notebookcheck has relatively thorough and standardized reviews that make it easy to compare with other devices and usually covers most of the bases. They don't do Linux testing, or get into the nitty gritty on many laptop specific issues, though (for the Framework this would include RTC/CMOS battery drain, suspend battery drain as the biggest ones IMO).

* [Framework Laptop 13.5 Intel 12th gen review: Like the Microsoft Surface, but actually repairable - NotebookCheck.net Reviews](https://www.notebookcheck.net/Framework-Laptop-13-5-Intel-12th-gen-review-Like-the-Microsoft-Surface-but-actually-repairable.633893.0.html#toc-5)
  
  * See also their 2021 11th gen review: [Framework Laptop 13.5 Review: If Microsoft Made A Repairable Surface Laptop, This Would Be It - NotebookCheck.net Reviews](https://www.notebookcheck.net/Framework-Laptop-13-5-Review-If-Microsoft-Made-A-Repairable-Surface-Laptop-This-Would-Be-It.551850.0.html)

This Liliputing is the most comprehensive written review I've found if you're looking for another perspective.

* [Framework Laptop Review: Modular, repairable, upgradeable laptop with a 12th-gen Intel Core processor - Liliputing](https://liliputing.com/framework-laptop-review-modular-repairable-upgradeable-laptop-with-a-12th-gen-intel-core-processor/)

# Performance and Benchmarks

## Build and Feel

* Overall, I was pleasantly surprised by the build quality. The aluminum finish is great, the edges and radiused corners feel good when picking it up, and the overall feel of the chassis is very solid. It feels as solid as 
- Some batches of first-gen Framework laptops had weak hinges, but those are actually manufacturing defects and should be replaced under warranty (see [one recent thread in the forums](https://community.frame.work/t/loose-hinge-problem-update-framework-support-experience-and-other-ramblings/19036)). The hinges on my Framework are very tight, with little wobble, and smooth action. They feel about as tight as you can have them and still being able to open it with one hand, which [matches the design goal](https://community.frame.work/t/explainer-lid-rigidity-hinge-force-the-cnc-top-cover-and-the-new-4-0kg-hinge-kit/19157).
- The first thing you have to do with the DIY laptop is install the memory and storage, which is all of 5 captive screws on the bottom to release the top plate. The whole process took only a couple of minutes and was quite painless. Great.

## Display Brightness

I'll probably revisit with some more display testing with a Calibrite ColorChecker Display Pro later, but for now, a basic brightness test with a cheap digital light meter:

|      | Framework (nits) | Code 01 (nits) |
| ---- | ---------------- | -------------- |
| 100% | 440              | 230            |
| 75%  | 337              | 178            |
| 50%  | 229              | 114            |
| 25%  | 109              | 47             |
| 1%   | 9                | 7              |

* My Code 01 has a [Sharp LQ156M1JW01](https://www.panelook.com/LQ156M1JW01_Sharp_15.6_LCM_overview_45233.html) which is supposed to be a 300 nit display. I'm not sure if it's dimmed over time, or if it was just a poor copy. NBC tested this same panel in this chassis [at 314 nits](https://www.notebookcheck.net/Tuxedo-Pulse-15-Laptop-Review-AMD-powered-15-inch-Linux-Ultrabook.528770.0.html#toc-3). Max brightness does not change when plugged in.
* Based on this testing, the Framework is almost twice as bright as my old laptop (90%).
* The Framework display (at center) is a fair bit brighter than the advertised 400 nits. It compares well w/ my Asus ROG M16 that claims 500 nits (but measures 454 nits).
* The Framework turns off the display completely at `light -S 0`

## Speakers

I also plan to do some more involved audio testing (I think I have my miniDSP UMIK-1 here, not in storage), but for now, a basic dB meter test just to see how loud it gets. This is an unscientific max volume measurement when playing [Crab Rave](https://www.youtube.com/watch?v=LDU_Txk06tM) from about 1:00 - 2:30 about ear level, about 20cm to the front of the laptop on my laptop stand, raised about 15cm, about 35cm from the back wall.

|              | Framework | Code 01 |
| ------------ | --------- | ------- |
| 100% (+0dB)  | 77.8      | 75.5    |
| 150% (+11dB) | 86.4      | 84.9    |

The Framework sounds a little better than my Code 01 (which was not very loud or good, so not a very high bar; both are also down-firing speakers) but slightly worse than a 2021 Asus ROG M16, and significantly worse than my desktop PC speakers (some tiny Presonus Eris E 3.5 monitors).

I'd say basically, it's good enough for some YouTube talking heads and Zoom calls, but anything else, and you should probably use a headset/headphones.

For audio, there's good/very specific information and testing in this thread:

* [Speakers sound quality - Framework Laptop - Framework Community](https://community.frame.work/t/speakers-sound-quality/1078)



## Geekbench

All test with Geekbench 5.4.5 for Linux on Arch Linux w/a 5.18.16 kernel at about 26-27C ambient.

Laptops were plugged in and on my laptop stand:

|             | [Framework 1260P](https://browser.geekbench.com/v5/cpu/16601415) | [Code 01 4800H](https://browser.geekbench.com/v5/cpu/16601160) | [5950X DIY Desktop](https://browser.geekbench.com/v5/cpu/16600437) |
| ----------- | ---------------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------ |
| Single-Core | 1921                                                             | 1261                                                           | 1771                                                               |
| Multi-Core  | 9658                                                             | 7738                                                           | 18178                                                              |

The Framework 1260P has a [substantial performance uplift](https://browser.geekbench.com/v5/cpu/compare/16601415?baseline=16601160) of about +50% on single-core and +25% on multi-core performance vs the Code 01 4800H. I've also included my 16C desktop workstation as a point of reference.

One thing to note is that there's been a recent  [almost 10% loss of performance on Zen2](https://www.phoronix.com/news/Retbleed-Ryzen-7-4800U) with the new retbleed mitigations, with maybe more in the future.

There's a huge spread in results, and the Geekbench search index doesn't appeared to be updated often, but here's [a comparison to the fastest 5.4.5 results I could find for the fastest 11th Gen Framework (i7-1185G7)](https://browser.geekbench.com/v5/cpu/compare/16601415?baseline=15391011).

Also, here's how the [unplugged performance compares](https://browser.geekbench.com/v5/cpu/compare/16601575?baseline=16601415) out of the box (no power setting tweaks like thermald, tlp, auto-cpufreq enabled) 

|             | [Framework 1260P plugged in](https://browser.geekbench.com/v5/cpu/16601415) | [Framework 1260P unplugged](https://browser.geekbench.com/v5/cpu/compare/16601575) |
| ----------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Single-Core | 1921                                                                        | 932                                                                                |
| Multi-Core  | 9658                                                                        | 6816                                                                               |

## Passmark

CPU Mark is another good, large data set  to do rough peak performance comparisons between processors.

|             | [Framework 1260P](https://www.passmark.com/baselines/V10/display.php?id=502056549209) | [Code 01 4800H](https://www.passmark.com/baselines/V10/display.php?id=502056637726) | [5950X DIY Desktop](https://www.passmark.com/baselines/V10/display.php?id=502056730883) |
| ----------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| CPU Mark    | 19991                                                                                 | 20718                                                                               | 47596                                                                                   |
| Memory Mark | 3495                                                                                  | 3113                                                                                | 3679                                                                                    |

For reference, here's the [average CPU Mark for these CPUs](https://www.cpubenchmark.net/compare/Intel-i7-1260P-vs-AMD-Ryzen-7-4800H-vs-AMD-Ryzen-9-5950X/4707vs3676vs3862) which look roughly in line:

|          | Intel Core i7-1260P | AMD Ryzen 7 4800H | AMD Ryzen 9 5950X |
| -------- | ------------------- | ----------------- | ----------------- |
| CPU Mark | 17206               | 18972             | 45856             |

## Battery on Idle

Using:

* Modules: 2 x USB-C, 2 x USB-A (nothing plugged in)

* Arch Linux with Linux 5.19.1-arch2-1

* `tlp` w/ default tlp.conf (PCIE_ASPM_ON_BAT did not seem to make a difference and isn't set)

* Measuring with [powerstat](https://github.com/ColinIanKing/powerstat)

|               | 0% Backlight | 43.5% (200nits) | 100% Backlight |
| ------------- | ------------ | --------------- | -------------- |
| Avg Power (W) | 3.34         | 4.01            | 5.46           |

* Display uses < 0.7W at 200 nits

* Display uses ~2.1W at 100% (440 nits)

### powerstat Summaries

@ 200 nits

```
Summary:
System: 4.01 Watts on average with standard deviation 0.05

C-State Resident Count Latency 
C10 99.569% 72599 230
C8 0.016% 1075 200
C6 0.016% 1127 170
C1E 0.042% 6887 2
POLL 0.000% 32 0
C0 0.357%

Histogram (of 30 power measurements)

Range (Watts) Count
3.934 - 3.957 2 ###########
3.958 - 3.981 6 ##################################
3.982 - 4.005 5 ############################
4.006 - 4.028 7 ########################################
4.029 - 4.052 5 ############################
4.053 - 4.076 4 ######################
4.077 - 4.100 0 
4.101 - 4.124 0 
4.125 - 4.148 0 
4.149 - 4.172 1 #####

Histogram (of 30 CPU utilization measurements)

Range (%CPU) Count
0.131 - 0.152 15 ########################################
0.153 - 0.173 9 ########################
0.174 - 0.194 2 #####
0.195 - 0.215 1 ##
0.216 - 0.237 1 ##
0.238 - 0.258 1 ##
0.259 - 0.279 0 
0.280 - 0.301 0 
0.302 - 0.322 0 
0.323 - 0.343 1 ##

Histogram (of 30 CPU average frequencies)

Range (GHz) Count
1.847 - 1.911 3 ######
1.912 - 1.977 0 
1.978 - 2.042 1 ##
2.043 - 2.107 0 
2.108 - 2.173 1 ##
2.174 - 2.238 0 
2.239 - 2.303 1 ##
2.304 - 2.368 0 
2.369 - 2.434 4 ########
2.435 - 2.499 20 ########################################

Histogram (of 30 thermal zone x86_pkg_temp readings)

Range (°C) Count
29.000 - 29.199 1 ##
29.200 - 29.399 0 
29.400 - 29.599 0 
29.600 - 29.799 0 
29.800 - 29.999 13 ################################
30.000 - 30.199 0 
30.200 - 30.399 0 
30.400 - 30.599 0 
30.600 - 30.799 0 
30.800 - 30.999 16 ########################################
```

@ 0% display

```
Summary:
System:   3.34 Watts on average with standard deviation 0.05  

C-State    Resident      Count Latency 
C10         99.487%     106814     230
C8           0.023%       1343     200
C6           0.022%       1443     170
C1E          0.070%       9081       2
POLL         0.000%        123       0
C0           0.398%

Histogram (of 30 power measurements)

Range (Watts) Count
3.250 - 3.269     5 ########################################
3.270 - 3.290     1 ########
3.291 - 3.311     5 ########################################
3.312 - 3.331     1 ########
3.332 - 3.352     5 ########################################
3.353 - 3.373     4 ################################
3.374 - 3.393     4 ################################
3.394 - 3.414     3 ########################
3.415 - 3.435     0 
3.436 - 3.455     2 ################

Histogram (of 30 CPU utilization measurements)

Range (%CPU)  Count
0.206 - 0.239     1 #####
0.240 - 0.272     2 ###########
0.273 - 0.305     4 ######################
0.306 - 0.338     6 ##################################
0.339 - 0.371     7 ########################################
0.372 - 0.404     5 ############################
0.405 - 0.438     2 ###########
0.439 - 0.471     0 
0.472 - 0.504     1 #####
0.505 - 0.537     2 ###########

Histogram (of 30 CPU average frequencies)

Range (GHz)   Count
1.742 - 1.817     1 ##
1.818 - 1.893     1 ##
1.894 - 1.969     0 
1.970 - 2.044     1 ##
2.045 - 2.120     0 
2.121 - 2.196     1 ##
2.197 - 2.272     1 ##
2.273 - 2.347     0 
2.348 - 2.423     9 ######################
2.424 - 2.499    16 ########################################

Histogram (of 30 thermal zone x86_pkg_temp readings)

Range (°C)    Count
30.000 - 30.199     5 ########
30.200 - 30.399     0 
30.400 - 30.599     0 
30.600 - 30.799     0 
30.800 - 30.999    24 ########################################
31.000 - 31.199     0 
31.200 - 31.399     0 
31.400 - 31.599     0 
31.600 - 31.799     0 
31.800 - 31.999     1 #
```

@ 100% Display

```
Summary:
System:   5.46 Watts on average with standard deviation 0.05  

C-State    Resident      Count Latency 
C10         99.686%      73158     230
C8           0.018%       1083     200
C6           0.016%       1172     170
C1E          0.046%       6815       2
POLL         0.000%         31       0
C0           0.234%

Histogram (of 30 power measurements)

Range (Watts) Count
5.386 - 5.404     4 ####################
5.405 - 5.422     5 #########################
5.423 - 5.441     4 ####################
5.442 - 5.459     1 #####
5.460 - 5.478     8 ########################################
5.479 - 5.496     3 ###############
5.497 - 5.515     1 #####
5.516 - 5.533     1 #####
5.534 - 5.551     2 ##########
5.552 - 5.570     1 #####

Histogram (of 30 CPU utilization measurements)

Range (%CPU)  Count
0.131 - 0.155    19 ########################################
0.156 - 0.180     6 ############
0.181 - 0.205     1 ##
0.206 - 0.230     0 
0.231 - 0.255     0 
0.256 - 0.280     0 
0.281 - 0.306     1 ##
0.307 - 0.331     0 
0.332 - 0.356     2 ####
0.357 - 0.381     1 ##

Histogram (of 30 CPU average frequencies)

Range (GHz)   Count
1.998 - 2.047     4 ########
2.048 - 2.098     1 ##
2.099 - 2.148     1 ##
2.149 - 2.198     0 
2.199 - 2.248     1 ##
2.249 - 2.298     1 ##
2.299 - 2.348     0 
2.349 - 2.399     3 ######
2.400 - 2.449     1 ##
2.450 - 2.499    18 ########################################

Histogram (of 30 thermal zone x86_pkg_temp readings)

Range (°C)    Count
28.000 - 28.299     1 ##
28.300 - 28.599     0 
28.600 - 28.899     0 
28.900 - 29.199     0 
29.200 - 29.499     0 
29.500 - 29.799     0 
29.800 - 30.099    15 ########################################
30.100 - 30.399     0 
30.400 - 30.699     0 
30.700 - 30.999    14 #####################################
```

## Sleep Performance

From my initial 5.18 install,  deep sleep is enabled by default

```shell
# cat /sys/power/mem_sleep
[s2idle] deep
```

WIP record sys power_supply and calc

## Sound

WIP db meter

 

# Arch Linux Setup and Compatibility

For a full guide, see my [Arch Linux Install Guide](Arch-Linux-Install-Guide), but here are some of the Framework specific tweaks.

Note, there is also forum thread of known/oustanding issues (more hardware oriented, than Linux specific) that may be of interest:

* [Known issues guide - Framework Laptop - Framework Community](https://community.frame.work/t/known-issues-guide/21089)

There is also a forum thread which serves as an official reference and discussion for Arch Linux compatibility issues:

* [Arch Linux on the Framework Laptop - Linux - Framework Community](https://community.frame.work/t/arch-linux-on-the-framework-laptop/3843)

## Full Drive Encryption w/ btrfs

### suspend-then-hibernate w/ Encryption

## Fingerprint Sensor

[Fingerprint scanner compatibility with linux (ubuntu, fedora, etc) - Linux - Framework Community](https://community.frame.work/t/fingerprint-scanner-compatibility-with-linux-ubuntu-fedora-etc/1501)

## Keyboard Function Keys

By default, the media keys don't work as they should on the 12th-gen board.

[12th gen not sending XF86MonBrightnessUp / Down - #19 by ConfuSomu - Linux - Framework Community](https://community.frame.work/t/12th-gen-not-sending-xf86monbrightnessup-down/20605)

To fix:

```shell
sudo echo 'blacklist hid-sensor-hub' > /etc/modprobe.d/framework-als-blacklist.conf
sudo mkinitcpio -p linux
# reboot the laptop
```

* https://community.frame.work/t/12th-gen-not-sending-xf86monbrightnessup-down/20605/11

# Interesting Forum Threads

* [Known issues guide - #16 - Framework Laptop - Framework Community](https://community.frame.work/t/known-issues-guide/21089)

* [Any issues with LUKS or full disk encryption in general? - Linux - Framework Community](https://community.frame.work/t/any-issues-with-luks-or-full-disk-encryption-in-general/10725)

* [[Exploring the Embedded Controller](https://community.frame.work/t/exploring-the-embedded-controller/12846)]

[[Guide] Automatically disable USB devices for battery savings - Linux - Framework Community](https://community.frame.work/t/guide-automatically-disable-usb-devices-for-battery-savings/20392)

[GitHub - TamtamHero/fw-fanctrl](https://github.com/TamtamHero/fw-fanctrl)

[Changing the fan temperture points with ectool - Linux - Framework Community](https://community.frame.work/t/changing-the-fan-temperture-points-with-ectool/17355)

https://community.frame.work/t/changing-the-fan-temperture-points-with-ectool/17355/4
