### Check for error/warnings in logs:
```
grep -ir -E "err|warn" *
```

### If you forget to set output folder (and use "latest") before run, run in cmor output folder:
```
find [PATH] -depth -type d -name latest -execdir mv -T {} v20261130 \;
```

### *Tier1*, after all cmorized

Before move, remove `pr`, `mrrod`, `clqvi` (from tier1 runs, see comments in `run_tier1.sh`)
