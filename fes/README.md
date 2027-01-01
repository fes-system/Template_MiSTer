# FES port

This fork builds Template for the FES DE25 against the FES MiSTer shell
(fes-system/fes ADR 0011). Upstream: https://github.com/MiSTer-devel/Template_MiSTer. The `master` branch mirrors
upstream; port work is on `fes`. Port files live under `fes/`; every edit to
an upstream file is marked `FES:` with its reason.

Porting notes on clocks, for this and later forks: [PORTING.md](PORTING.md).

## Changes from upstream

- `Template.sv` declares `clk_sys` before `hps_io` uses it. Quartus Pro would
  otherwise make an implicit net of the name.
