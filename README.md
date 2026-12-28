# Uniform tilings

SageMath program for the paper *There are exactly 53 uniform tilings of the plane by regular polygons, star polygons and apeirogons*.

`ut_search.sage` carries out the exhaustive search of Section 4 for M = 10, 18 and 24:

```
sage ut_search.sage
```

It prints

```
M = 10: 595 pairs, 0 uniform tilings, 0 of them with apeirogons
M = 18: 5761 pairs, 8 uniform tilings, 4 of them with apeirogons
M = 24: 23680 pairs, 53 uniform tilings, 28 of them with apeirogons
```

followed by the vertex symbols of the 53 tilings, where `oo` stands for an apeirogon. It takes a few minutes and was tested with SageMath 10.8.
