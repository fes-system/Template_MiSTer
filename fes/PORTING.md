# Porting a core to the FES MiSTer shell: clocks

Notes for anyone forking a MiSTer core for the FES DE25, based on what the
first ports (Template, NES) ran into. The shell's own rules are in
fes-system/fes, `sources/misteross/boards/de25nano/mister_shell/README.md`.
This page covers the clock side.

## Check before you fit

From a fes checkout, run these against your fork before starting a
20-minute Quartus fit:

```sh
python3 sources/misteross/boards/de25nano/mister_shell/build.py check --port <fork>
python3 sources/misteross/boards/de25nano/mister_shell/build.py plan --port <fork>
```

`check` lists every reason the shell would refuse the port. `plan` prints
the clock arrangement the shell will build, and for each of the core's
outputs (and each retune setting) the clock it actually gets and the error
in ppm. Fork CI runs `check`. `plan` is the quick way to see a clock
problem.

## How the shell makes the core's clocks

Keep the core's clocks in its one `pll` (`rtl/pll.v` plus one
`rtl/pll/*_0002.v`), fed by `CLK_50M`, as upstream has them. Don't add PLLs
of your own or change the core's frequencies to suit the DE25. The shell
reads the core's `altera_pll` settings and makes all its clocks with one
integer Agilex 5 IOPLL on the board's 50 MHz:

- a plain one, when the core never retunes it;
- an HVIO one that the shell retunes, when the core does (`pll_cfg`, as NES
  does between NTSC and PAL), with counters of its own for every setting;
- an HVIO one whose divider alternates between C and C+1, for a PLL with a
  single output that is too far off otherwise.

All outputs of one IOPLL come off the same VCO, so their ratios stay exact.
The error `plan` shows is a common scaling of all of them: the core runs that
many ppm fast or slow. NES is 136 ppm slow (NTSC) or 361 ppm fast (PAL), at
most 1.3 s in an hour.

The shell refuses a port whose clocks are more than 400 ppm off. If yours
hits that, report it in fes rather than retuning the core. The fix belongs in
the shell's solver, where every later core gets it.

Two things look right in simulation and in timing, and fail on the DE25:

- **One PLL behind another.** The second one can report a lock while its
  outputs stand still, and then the core does not start.
- **A phase on a PLL that the core retunes.** After a retune all its outputs
  rise together, while the timing analysis still counts on the phase. The
  shell refuses such a port. Upstream's phase for `CLK_VIDEO` is for an
  analogue output, so ask for 0 ps there.

The [PLL rules](https://github.com/fes-system/fes/blob/main/sources/misteross/cores/fes-common/rtl/clock/README.md#pll-rules-for-de25-cores)
in fes say why, and hold for every DE25 core.

## A core that retunes its PLL

If `rtl/pll.v` exposes `reconfig_to_pll` / `reconfig_from_pll` and the core
has one `pll_cfg`, the shell retunes its own IOPLL whenever the core writes
`pll_cfg`. An integer-N PLL needs nothing more.

A fractional PLL (`fractional_vco_multiplier = "true"`) that retunes by
writing new `K` values needs `fes/pll_reconfig_profiles.json`. It gives every
output's target frequency for each `K` the core writes:

```json
{
  "profiles": [
    {"k": 2537933971, "targets_hz": [85909088.0, 42954544.0, 21477272.0]},
    {"k": 2201376898, "targets_hz": [85125480.0, 42562740.0, 21281370.0]}
  ]
}
```

That is NES's file. Work each target out from the Cyclone V PLL the core was
written for:

    f_out = 50 MHz * (M + K / 2^32) / (N * C)

Read M, N and each output's C from `rtl/pll/pll_0002.v`: each counter is its
`_hi_div` plus its `_lo_div`, and a bypassed counter (`n_cnt_bypass_en
"true"`) is 1. NES has M = 4 + 4 = 8, N = 1 and C0 = 3 + 2 = 5, so
K = 2537933971 gives 50 MHz * 8.5909 / 5 = 85.909 MHz. List the outputs in
`outclk` order. Take the `K` values from where the core writes `pll_cfg`.
At most 16 profiles and 7 outputs.

## Hardware check

A retuned core is checked on a kit by the shell's conformance run. NES runs
the 240p Test Suite and timing cartridges for both regions after a real
retune. Use freely redistributable homebrew only (ADR 0011).

## Constraints

- The port's own SDC keeps only `derive_pll_clocks` and
  `derive_clock_uncertainty`. The shell names every crossing it adds.
- A constraint the core really needs (an SDRAM multicycle, a false path into
  its own synchroniser) goes into `fes/port.sdc` in the fork and is reviewed
  there. It names nodes as `"${base}|emu|..."`.
- A register that `fes/port.sdc` looks for by name takes `(* preserve *)` in
  the RTL. Without it the fitter may keep the register in one build and take
  it away in the next.
- In Quartus Pro SDC, write a bus index plainly inside braces:
  `{u_sync|lock_sync[0]}`. An escaped index (`lock_sync\[0\]`) silently
  matches nothing, so the constraint never applies and nothing warns you.
- A query that may match nothing in some builds takes `-nowarn`. An empty
  `get_pins` without it trips signoff check TMC-20026.
