![](../../workflows/gds/badge.svg) ![](../../workflows/docs/badge.svg) ![](../../workflows/test/badge.svg) ![](../../workflows/fpga/badge.svg)

# Clock_7 — 7-Segment LED Desk Clock

A 24-hour digital desk clock in Verilog, designed to be manufactured on a real chip
through [Tiny Tapeout](https://tinytapeout.com). Hours, minutes, and seconds are
displayed on six 7-segment digits driven over SPI by a MAX7219, with push-button
controls for setting the time.

**Author:** Adriel Babalola · **Project type:** Tiny Tapeout ASIC design
(Verilog, 1x1 tile) · **License:** Apache 2.0

## Project description

A simple digital clock that displays hours, minutes, and seconds in 24-hour
format. Since there are not enough output pins to directly drive six 7-segment
displays, the display data is shifted out over SPI to a MAX7219 in 7-segment mode.

The time can be set using the `hours_set` and `minutes_set` inputs. When `set_fast`
is high, the selected value increments quickly; otherwise it increments at a slower
rate. Rolling over the minutes does not affect the hours setting. If `hours_set`
and `minutes_set` are pressed at the same time, the seconds are cleared to zero.

A block diagram of the design is shown below.

![Clock_7 block diagram](docs/block-diagram.png)

## Features

- 24-hour `HH:MM:SS` timekeeping
- MAX7219 7-segment display driver over SPI
- Debounced buttons for setting hours and minutes
- Fast/slow increment mode for time setting
- Seconds reset when both set buttons are held
- Designed for the Tiny Tapeout 1x1 tile flow

## Pinout

| Pin | Name | Description |
| --- | --- | --- |
| `ui[0]` | `refclk` | 32.768 kHz reference clock |
| `ui[2]` | Fast/Slow Set | Selects fast or slow increment rate |
| `ui[3]` | Set Hours | Increment the hours |
| `ui[4]` | Set Minutes | Increment the minutes |
| `uio[0]` | Display CS | MAX7219 chip select |
| `uio[1]` | Display MOSI | SPI data out |
| `uio[3]` | Display SCK | SPI clock |

Unused pins are left unconnected. The full pinout is defined in [info.yaml](info.yaml).

## How to test

1. Apply the Tiny Tapeout system clock (50 MHz) to the design.
2. Apply a 32.768 kHz signal to the `refclk` input (`ui[0]`).
3. Connect a MAX7219 7-segment display module to the bidirectional PMOD
   (`uio[0]` = CS, `uio[1]` = MOSI, `uio[3]` = SCK). See the
   [Tiny Tapeout SPI pinout](https://tinytapeout.com/specs/pinouts/#spi) for reference.
4. Use the `hours_set` and `minutes_set` buttons to set the time. Hold `set_fast`
   for faster increments. Press both set buttons together to reset the seconds.

The project datasheet lives in [docs/info.md](docs/info.md).

## Repository layout

| Path | Contents |
| --- | --- |
| [`src/`](src) | Verilog source files for the design |
| [`src/input/`](src/input) | Clock generation, reference clock sync, button debounce |
| [`src/core/`](src/core) | Time register, display and output controllers |
| [`src/output/`](src/output) | BCD conversion, MAX7219 driver, SPI output |
| [`test/`](test) | Testbenches and cocotb test setup |
| [`me_learning/`](me_learning) | Small VHDL/Verilog learning examples |
| [`docs/`](docs) | Datasheet and diagrams |
| [`info.yaml`](info.yaml) | Tiny Tapeout project metadata and pinout |

## Local simulation

This project can be simulated locally (including on Windows) using the
[OSS-CAD-Suite](https://github.com/YosysHQ/oss-cad-suite-build/releases) from
YosysHQ. For setup instructions, see
[Open Source IC Resources](https://r2.ieee.org/columbus-ssccas/resources/open-source-ic-tools/)
on the Columbus SSCS/CAS website.

> [!CAUTION]
> OSS-CAD-Suite must be installed to a path without spaces.

Clone the repository next to the OSS-CAD-Suite installation, then open the
environment with [start.bat](start.bat). The script assumes PortableGit is installed
in the same directory as `oss-cad-suite`; adjust it if your layout differs.

### Testbench simulation

In general, a testbench can be compiled and run with:

```batch
iverilog -o sim\<testbench>.vvp test\<testbench>.v src\<verilog file 1>.v src\<verilog file 2>.v ...
vvp sim\<testbench>.vvp -fst
```

Assuming there were no errors, view the result with:

```batch
gtkwave <testbench>.fst
```

Commands for the key testbenches:

* [`clk_gen_tb`](test/clk_gen_tb.v):

  ```batch
  iverilog -o sim\clk_gen_tb.vvp test\clk_gen_tb.v src\input\refclk_sync.v src\input\clk_gen.v
  vvp sim\clk_gen_tb.vvp -fst
  ```

* [`clock_register_tb`](test/clock_register_tb.v):

  ```batch
  iverilog -o sim\clock_register_tb.vvp test\clock_register_tb.v src\core\clock_register.v src\input\button_debounce.v src\input\refclk_sync.v src\input\clk_gen.v
  vvp sim\clock_register_tb.vvp -fst
  ```

* [`tiny_tapeout_tb`](test/tiny_tapeout_tb.v):

  ```batch
  iverilog -o sim\tiny_tapeout_tb.vvp test\tiny_tapeout_tb.v src\tt_um_clock_7.v src\clock_wrapper.v src\input\refclk_sync.v src\input\clk_gen.v src\input\button_debounce.v src\core\clock_register.v src\core\decimal_point_controller.v src\core\display_controller.v src\core\output_wrapper.v src\output\clock_to_bcd.v src\output\binary_to_bcd.v src\output\max7219_settings.v src\output\max7219.v src\test\bcd_to_7seg.v src\test\test_max7219_moc.v src\test\test_7seg_to_bcd.v
  vvp sim\tiny_tapeout_tb.vvp -fst
  ```

A `make`-based cocotb setup is also available in [`test/`](test). See
[test/README.md](test/README.md) for details.

### Show elaborated block diagram

It is useful to see what the synthesis tool does with the design. Run Yosys (via a
helper script) to generate a block diagram:

```batch
elaborate_json.bat <top_module> <list of input files>
```

This writes the design to `output.json` and copies it to your clipboard (assuming no
errors). Paste the output into [netlistsvg](https://neilturley.dev/netlistsvg/) to
view the diagram. For example:

```batch
elaborate_json.bat clk_gen src\input\clk_gen.v
```

On Linux/macOS, use [elaborate_json.sh](elaborate_json.sh) instead.

## References

- [Tiny Tapeout](https://tinytapeout.com) — project submission and documentation
- [Fall 2024 Columbus SSCS/CAS Tiny Tapeout Workshop](https://r2.ieee.org/columbus-ssccas/blog/2024/01/14/tiny-tapeout-workshop-announcement/)
- [Columbus SSCS/CAS Open Source IC Resources](https://r2.ieee.org/columbus-ssccas/resources/open-source-ic-tools/)
- [OSS-CAD-Suite](https://github.com/YosysHQ/oss-cad-suite-build/releases) — local simulation toolchain
- [Tiny Tapeout SPI pinout](https://tinytapeout.com/specs/pinouts/#spi)
- [Tiny Tapeout FAQ](https://tinytapeout.com/faq/)
- [Tiny Tapeout digital design lessons](https://tinytapeout.com/digital_design/)
- [netlistsvg](https://neilturley.dev/netlistsvg/) — block diagram viewer

## Origin, acknowledgements, and changes

Clock_7 is based on the example project created for the **Fall 2024 Columbus
SSCS/CAS Tiny Tapeout Workshop**, run by the
[Columbus chapter of IEEE SSCS/CAS](https://r2.ieee.org/columbus-ssccas/blog/2024/01/14/tiny-tapeout-workshop-announcement/).
The original design, source files, testbenches, workshop materials, and helper
scripts were created by **Samuel Ellicott** and are Copyright © 2024 Samuel
Ellicott, licensed under the Apache License 2.0. The upstream example intentionally
leaves several modules unfinished as workshop exercises.

**This repository is Adriel Babalola's completed implementation of that workshop
project.** It is not an original design from scratch; the acknowledgement above is
intentional and the original copyright notices are retained in the source files.

Work completed or changed for this version:

- Finished `clk_gen` (all four strobe outputs) and added the completed
  `clock_register` implementation.
- Renamed the top module to `tt_um_clock_7` to meet Tiny Tapeout naming rules.
- Updated `info.yaml`, testbenches, makefiles, and documentation for submission.
- Added small VHDL/Verilog learning examples under [`me_learning/`](me_learning).

**Workshop host:** [IEEE Columbus SSCS/CAS chapter](https://r2.ieee.org/columbus-ssccas/)
(Fall 2024 Tiny Tapeout Workshop).

This project is distributed under the [Apache License 2.0](LICENSE). All original
copyright and license notices remain in place.

