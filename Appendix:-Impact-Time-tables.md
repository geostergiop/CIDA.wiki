Three growth rates (linear, logarithmic and exponential) are used by CIDA to model the evolution of impact, when a failure manifests itself in an infrastructure. These rates are used to pre-compute all possible values of impact `I(t)` in specific points `t` on CIDA's time scale (in min): `T = {15, 60, 180, 720, 1440, 2880, 10080, 20160, 40320, 60480 }`. 

The yellow line depicts the time point when the worst-case impact I will manifest (maximum impact value).

Tables below reference all possible combinations of impact, time point and growth rate of a failure in a Critical Infrastructure `(I,T,G)`. They are used as input to a fuzzy logic ranking system, to group impact and time values in fuzzy membership sets. Tables are provided below:

***

### Exponential (Fast evolution) Tables

![](https://github.com/geostergiop/CIDA/blob/master/CIPTIMEFL/impact_tables/exponent.jpg)

***

### Linear Tables

![](https://github.com/geostergiop/CIDA/blob/master/CIPTIMEFL/impact_tables/linear.jpg)

***

### Logarithmic (Slow evolution) Tables

![](https://github.com/geostergiop/CIDA/blob/master/CIPTIMEFL/impact_tables/logarithmic.jpg)