I'm benchmarking yaso on 5 Ruby versions and they are officially supported by the gem:
* [2.5](https://github.com/Ar2emis/yaso/wiki/Benchmarks#25)
* [2.6](https://github.com/Ar2emis/yaso/wiki/Benchmarks#26)
* 2.7
* 3.0
* 3.1

Yaso is a lightweight tool, and it provides a significant difference in speed compared to its analogs. With Ruby language evolution and performance optimisation yaso almost get to the speed limit that is set by pure ServiceObject pattern implementations. And it's one of the main targets of the gem. Your services will be **fast as \*uck** whenever you use yaso.

⚠️⚠️⚠️
The results below could slightly differentiate from the latest one. The latest benchmark results you can find in [GithubActions](https://github.com/Ar2emis/yaso/actions)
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