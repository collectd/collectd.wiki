This page contains some example configurations for the [Intel PMU plugin](Plugin-Intel-PMU "wikilink"). This page is meant as a cookbook, so if you have a configuration for an aspect not handled here or a daemon not present, please feel free to add anything that's useful for you.

## Collect only HWCacheEvents

```
 <Plugin intel_pmu>
  HWCacheEvents true
  KernelPMUEvents false
  SWEvents false
 </Plugin>
```

## Collect only KernelPMUevents

```
 <Plugin intel_pmu>
  HWCacheEvents false
  KernelPMUEvents true
  SWEvents false
 </Plugin>
```

## Collect only SWEvents

```
 <Plugin intel_pmu>
  HWCacheEvents false
  KernelPMUEvents false
  SWEvents true
 </Plugin>
```

## Enable hardware specific events

A single value or comma separated list of values should be used for `HWSpecificEvents` parameter.

```
 <Plugin intel_pmu>
  HWCacheEvents false
  KernelPMUEvents false
  SWEvents false
  HWSpecificEvents "L2_RQSTS.CODE_RD_HIT,L2_RQSTS.CODE_RD_MISS"
 </Plugin>
```

## See also

  - [Intel PMU plugin high level design document](https://wiki.opnfv.org/display/fastpath/PMU)
  - [Intel PMU plugin](Plugin-Intel-PMU "wikilink")
