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
reads the core's `altera_pll` settings and builds Agilex 5 IOPLLs for them,
picking the closest arrangement automatically:

- one integer IOPLL, when it comes within 50 ppm;
- two cascaded IOPLLs, or one HVIO IOPLL whose divider alternates between
  C and C+1, for a fixed clock it cannot hit directly;
- for a core that retunes its PLL at run time (`pll_cfg`, as NES does
  between NTSC and PAL): one HVIO IOPLL the shell retunes, fed by a fixed
  first IOPLL when that brings every setting closer.

All outputs of one IOPLL come off the same VCO, so their ratios stay exact.
The error `plan` shows is a common scaling of all of them: the core runs that
many ppm fast or slow. NES lands at +24.5 ppm (NTSC) and +14.1 ppm (PAL).

The shell refuses a port whose clocks it can only reach within more than
200 ppm. If yours hits that, report it in fes rather than retuning the core.
The fix belongs in the shell's solver, where every later core gets it.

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
  its own synchroniser) is reviewed in fes as
  `config/port-sdc/<core_id>.sdc`. It names nodes as `"${base}|emu|..."`.
- In Quartus Pro SDC, write a bus index plainly inside braces:
  `{u_sync|lock_sync[0]}`. An escaped index (`lock_sync\[0\]`) silently
  matches nothing, so the constraint never applies and nothing warns you.
- A query that may match nothing in some builds takes `-nowarn`. An empty
  `get_pins` without it trips signoff check TMC-20026.

## Agilex 5 facts behind the shell's choices

- Quartus cannot cascade any IOPLL into an HVIO IOPLL (errors 22851, then
  175005: no HVIO site has CAN_CASCADE). The retune first stage therefore runs
  at twice the HVIO reference and a fabric register halves it.
- Compensation moves the core's clocks against the shell's. The first stage
  uses normal compensation and the HVIO IOPLL direct. That keeps the core's
  clocks about where one IOPLL on `CLK_50M` would put them, which the shell's
  crossings are timed for.
