# Renoir Power/Thermal Tuning

[https://github.com/FlyGoat/RyzenAdj](https://github.com/FlyGoat/RyzenAdj)

- Use `cpuid` branch for Renoir: [https://github.com/FlyGoat/RyzenAdj/tree/cpuid](https://github.com/FlyGoat/RyzenAdj/tree/cpuid)
- TDP, STAPM, Power Limits appear to work
- See: [https://github.com/FlyGoat/RyzenAdj/issues/52](https://github.com/FlyGoat/RyzenAdj/issues/52)

Will thermal limit around 60W

```bash
sudo ./ryzenadj -a 65000 -b 65000 -c 60000 -f 95
```

Ryzen SMU - linux kernel driver that exposes SMU

[https://gitlab.com/leogx9r/ryzen_smu](https://gitlab.com/leogx9r/ryzen_smu)

```bash
Retrieved SMU Version: v55.64.0
Processor Code Name: Renoir
PM Table: Supported
SMN Offset[0x50200]: 0x00001930

Everything seems to be working properly!

================ PBO LIMITS ================
TjMax: 54.00 °C
Temp:  5.98 °C
Core:  0.0000 W
SoC:   0.00 W /  inf A / 4.300024 V
PPT:   5.62 W /   45 W (12.49%)
TDC:   4.72 A /   65 A (7.26%)
EDC:   4.72 A /   58 A (8.14%)
============================================
```

- Has an issue with the SMU version, may be wrong

Info on SMU IDs: [https://github.com/FlyGoat/ryzen_nb_smu/issues/3](https://github.com/FlyGoat/ryzen_nb_smu/issues/3)

ZenStates - also has SMU info (Windows)

[https://github.com/irusanov/ZenStates/blob/dev/Utils/SMU.cs](https://github.com/irusanov/ZenStates/blob/dev/Utils/SMU.cs)

[https://github.com/irusanov/ZenStates](https://github.com/irusanov/ZenStates)

ACPI methods for overriding STAPM values?

[https://github.com/sibradzic/stapmlifier](https://github.com/sibradzic/stapmlifier)

Renoir Mobile Tuning (Windows)

[https://github.com/sbski/Renoir-Mobile-Tuning](https://github.com/sbski/Renoir-Mobile-Tuning)