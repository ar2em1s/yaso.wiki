I'm benchmarking yaso on 5 Ruby versions and they are officially supported by the gem:
* [2.5](https://github.com/Ar2emis/yaso/wiki/Benchmarks#25)
* [2.6](https://github.com/Ar2emis/yaso/wiki/Benchmarks#26)
* [2.7](https://github.com/Ar2emis/yaso/wiki/Benchmarks#27)
* [3.0](https://github.com/Ar2emis/yaso/wiki/Benchmarks#30)
* [3.1](https://github.com/Ar2emis/yaso/wiki/Benchmarks#31)

Yaso is a lightweight tool, and it provides a significant difference in speed compared to its analogs. With Ruby language evolution and performance optimisation yaso almost get to the speed limit that is set by pure ServiceObject pattern implementations. And it's one of the main targets of the gem. Your services will be **fast as \*uck** whenever you use yaso.

⚠️⚠️⚠️

The results below could slightly differ from the latest one. The latest benchmark results you can find in [GithubActions](https://github.com/Ar2emis/yaso/actions)

⚠️⚠️⚠️

## 2.5
### Services with 10 method steps

```
     Pure Service      502.270k (± 1.3%) i/s -        2.516M in   5.019096s
             Yaso       35.268k (± 1.6%) i/s -      177.821k in   5.059398s
       Interactor       17.954k (± 1.7%) i/s -       90.428k in   5.057605s
ActiveInteraction       30.603k (± 1.6%) i/s -      152.845k in   5.013419s
      Trailblazer        2.469k (± 2.4%) i/s -       12.348k in   5.041272s

Comparison:

     Pure Service:    502270.5 i/s
             Yaso:     35268.0 i/s - 14.24x   (± 0.29) slower
ActiveInteraction:     30603.4 i/s - 16.41x   (± 0.33) slower
       Interactor:     17954.5 i/s - 27.98x   (± 0.60) slower
      Trailblazer:      2469.2 i/s - 203.37x  (± 5.61) slower
```

### Services with 10 callable steps

```
     Pure Service       163.718k (± 2.5%) i/s -      813.464k in   5.007792s
             Yaso        41.911k (± 2.4%) i/s -      211.842k in   5.094074s
       Interactor        22.166k (± 1.8%) i/s -      112.176k in   5.083451s
ActiveInteraction         1.988k (± 3.2%) i/s -        9.890k in   5.042461s
      Trailblazer         2.525k (± 2.5%) i/s -       12.691k in   5.070536s

Comparison:
     Pure Service:     163717.9 i/s
             Yaso:      41911.2 i/s - 3.91x   (± 0.14) slower
       Interactor:      22166.2 i/s - 7.39x   (± 0.24) slower
      Trailblazer:       2524.7 i/s - 64.88x  (± 2.32) slower
ActiveInteraction:       1988.3 i/s - 82.29x  (± 3.38) slower
```

## 2.6
### Services with 10 method steps

```
     Pure Service       608.229k (± 1.8%) i/s -       3.059M in   5.050580s
        Decouplio        52.060k (± 1.0%) i/s -     262.050k in   5.041092s
             Yaso        74.318k (± 1.7%) i/s -     373.920k in   5.052565s
       Interactor        21.137k (± 1.5%) i/s -     105.497k in   5.009960s
ActiveInteraction        38.941k (± 1.1%) i/s -     195.052k in   5.017781s
      Trailblazer         5.209k (± 1.0%) i/s -      26.316k in   5.059966s


Comparison:

     Pure Service:     608228.7 i/s
             Yaso:      74317.6 i/s - 8.18x    (± 0.20) slower
        Decouplio:      52060.3 i/s - 11.69x   (± 0.24) slower
ActiveInteraction:      38940.8 i/s - 15.62x   (± 0.33) slower
       Interactor:      21136.9 i/s - 28.78x   (± 0.69) slower
      Trailblazer:       5209.4 i/s - 116.77x  (± 2.35) slower
```

### Services with 10 callable steps

```
     Pure Service    343.003k (± 1.3%) i/s -      1.739M in   5.081790s
        Decouplio     56.615k (± 1.1%) i/s -    284.100k in   5.025963s
             Yaso    112.140k (± 1.6%) i/s -    565.920k in   5.065238s
       Interactor     27.386k (± 1.5%) i/s -    138.100k in   5.060373s
ActiveInteraction      2.671k (± 1.0%) i/s -     13.400k in   5.025315s
      Trailblazer      5.004k (± 1.2%) i/s -     25.398k in   5.086240s

Comparison:
     Pure Service:   343003.0 i/s
             Yaso:   112140.1 i/s - 3.06x    (± 0.06) slower
        Decouplio:    56614.7 i/s - 6.06x    (± 0.11) slower
       Interactor:    27385.9 i/s - 12.53x   (± 0.25) slower
      Trailblazer:     5003.9 i/s - 68.55x   (± 1.21) slower
ActiveInteraction:     2670.8 i/s - 128.43x  (± 2.16) slower
```

## 2.7
### Services with 10 method steps

```
     Pure Service    497.530k (± 1.2%) i/s -      2.528M in   5.090646s
        Decouplio     60.612k (± 1.3%) i/s -    303.654k in   5.021653s
             Yaso     85.698k (± 1.7%) i/s -    434.238k in   5.085771s
       Interactor     19.098k (± 2.2%) i/s -     95.436k in   5.025938s
ActiveInteraction     27.385k (± 1.4%) i/s -    137.424k in   5.031494s
      Trailblazer      5.687k (± 1.7%) i/s -     28.520k in   5.031787s

Comparison:
     Pure Service:   497530.0 i/s
             Yaso:    85698.4 i/s - 5.81x   (± 0.12) slower
        Decouplio:    60611.7 i/s - 8.21x   (± 0.15) slower
ActiveInteraction:    27385.1 i/s - 18.17x  (± 0.34) slower
       Interactor:    19097.8 i/s - 26.05x  (± 0.65) slower
      Trailblazer:     5687.0 i/s - 87.49x  (± 1.83) slower
```

### Services with 10 callable steps

```
     Pure Service    295.147k (± 1.7%) i/s -      1.475M in   5.018674s
        Decouplio     65.901k (± 1.3%) i/s -    333.540k in   5.073485s
             Yaso    116.769k (± 1.3%) i/s -    589.212k in   5.058259s
       Interactor     24.770k (± 1.2%) i/s -    123.828k in   5.009916s
ActiveInteraction      1.715k (± 1.4%) i/s -      8.592k in   5.021418s
      Trailblazer      5.450k (± 1.7%) i/s -     27.587k in   5.080977s

Comparison:
     Pure Service:   295147.1 i/s
             Yaso:   116769.0 i/s - 2.53x    (± 0.06) slower
        Decouplio:    65901.4 i/s - 4.48x    (± 0.10) slower
       Interactor:    24769.8 i/s - 11.92x   (± 0.25) slower
      Trailblazer:     5450.0 i/s - 54.16x   (± 1.33) slower
ActiveInteraction:     1715.2 i/s - 172.10x  (± 3.88) slower
```

## 3.0
### Services with 10 method steps

```
     Pure Service    426.250k (± 1.6%) i/s -      2.130M in   5.010901s
        Decouplio     65.258k (± 1.8%) i/s -    330.350k in   5.081740s
             Yaso    107.324k (± 2.1%) i/s -    537.586k in   5.029946s
       Interactor     10.491k (± 1.9%) i/s -     52.150k in   5.008003s
ActiveInteraction     27.959k (± 1.1%) i/s -    139.700k in   5.003655s
      Trailblazer      5.477k (± 1.8%) i/s -     27.795k in   5.093255s

Comparison:
     Pure Service:   426249.7 i/s
             Yaso:   107323.9 i/s - 3.97x   (± 0.10) slower
        Decouplio:    65258.3 i/s - 6.53x   (± 0.16) slower
ActiveInteraction:    27959.3 i/s - 15.25x  (± 0.29) slower
       Interactor:    10491.4 i/s - 40.65x  (± 1.00) slower
      Trailblazer:     5476.8 i/s - 77.81x  (± 1.86) slower
```

### Services with 10 callable steps

```
     Pure Service    231.045k (± 1.5%) i/s -      1.161M in   5.039869s
        Decouplio     58.348k (± 1.3%) i/s -    293.150k in   5.036415s
             Yaso    133.856k (± 2.0%) i/s -    677.970k in   5.092377s
       Interactor     19.738k (± 1.2%) i/s -     99.100k in   5.031596s
ActiveInteraction      1.627k (± 1.3%) i/s -      8.250k in   5.084520s
      Trailblazer      5.634k (± 1.3%) i/s -     28.509k in   5.072569s


Comparison:
     Pure Service:   231044.9 i/s
             Yaso:   133856.2 i/s - 1.73x    (± 0.04) slower
        Decouplio:    58348.2 i/s - 3.96x    (± 0.08) slower
       Interactor:    19738.0 i/s - 11.71x   (± 0.22) slower
      Trailblazer:     5633.6 i/s - 41.02x   (± 0.80) slower
ActiveInteraction:     1627.0 i/s - 142.02x  (± 2.77) slower
```

## 3.1
### Services with 10 method steps

```
     Pure Service    631.430k (± 1.6%) i/s -      3.178M in   5.050940s
        Decouplio     89.709k (± 0.6%) i/s -    453.645k in   5.059880s
             Yaso    147.864k (± 1.0%) i/s -    754.551k in   5.108897s
       Interactor     15.339k (± 1.1%) i/s -     77.025k in   5.035505s
ActiveInteraction     41.068k (± 0.2%) i/s -    207.213k in   5.046025s
      Trailblazer      8.416k (± 0.5%) i/s -     42.559k in   5.058973s


Comparison:
     Pure Service:   631430.2 i/s
             Yaso:   147863.8 i/s - 4.27x   (± 0.08) slower
        Decouplio:    89708.7 i/s - 7.04x   (± 0.12) slower
ActiveInteraction:    41067.9 i/s - 15.37x  (± 0.24) slower
       Interactor:    15338.7 i/s - 41.18x  (± 0.80) slower
      Trailblazer:     8416.3 i/s - 75.03x  (± 1.24) slower
```

### Services with 10 callable steps

```
     Pure Service    337.028k (± 1.1%) i/s -      1.717M in   5.101347s
        Decouplio     80.606k (± 0.5%) i/s -    408.408k in   5.068438s
             Yaso    177.599k (± 0.8%) i/s -    888.450k in   5.006574s
       Interactor     28.579k (± 0.6%) i/s -    144.250k in   5.049833s
ActiveInteraction      2.513k (± 0.2%) i/s -     12.750k in   5.072978s
      Trailblazer      8.437k (± 0.4%) i/s -     42.900k in   5.085970s


Comparison:
     Pure Service:   337027.6 i/s
             Yaso:   177599.2 i/s - 1.90x    (± 0.03) slower
        Decouplio:    80606.0 i/s - 4.18x    (± 0.05) slower
       Interactor:    28579.1 i/s - 11.79x   (± 0.15) slower
      Trailblazer:     8437.1 i/s - 39.95x   (± 0.48) slower
ActiveInteraction:     2513.4 i/s - 134.11x  (± 1.49) slower
```