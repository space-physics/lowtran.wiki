Methodology: Add first to ``reference/lowtran_driver.f``, test, then integrate to Python

Changes needed marked in **bold**, that is, add them to the Python API in ``lowtran.f`` instead of set as constants in ``lowtran.f`` as I previously did as a temporary measure.

## Card 1

* **IM: ADD to API, can we just leave it set to 1 for Model=0 for simplicity?**
* Model=0; itype=1; iemsct=0; imult=0
* M1-M6: still set to 0 to use JCHAR from 2C.1
* IMULT=0; tbound=0; salb=0; noprt=0

## Card 2
settings are provisional as we iterate to desired accuracy

* **ISEASN = 1 spring/summer   2 winter/fall**
* IHAZE=0 for now, could use 8 for worst case perhaps with VIS=...
* IVULCN = 0  (volcanic dust is for stratosphere only)
* ICLD=0 for now, no rain or clouds
* IVSA=0; VIS=0.;  WSS=0.; WHH=0.; RAINRT=0.; GNDALT=0

### Card 2A
clouds, not used   p.29 s.3.2.2.1

### Card 2B
visibility in clouds, not used p.30

## Card 2C
is a fundamental part of this MODEL=0 scenario
