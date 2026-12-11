ECE482 Simulation Files

Top-level design: cmos_test_chip/toplevel
All simulation inputs listed below are in this folder.
The Cadence library is supplied separately.

chip_tt.inc - Extracted top-level netlist using TT models.
chip_ff.inc - Extracted top-level netlist using FF models.

tb1_tt.cir - Control-register verification.
tb2_tt.cir - RO A and frequency-divider verification at TT.
tb2_ff.cir - RO A and frequency-divider verification at FF.
tb3_tt.cir - RO B programmable-load verification.
tb4_tt.cir - RO C rise-time and fall-time verification.
tb5_tt.cir - Shutdown, restart, and output-selection retention.

tb2_part6.cir - RO A NMOS VGS and VDS analysis.
tb3_part6.cir - RO B NMOS VGS and VDS analysis.
tb4_part6.cir - RO C NMOS VGS and VDS analysis.

gated_superbuf.inc - Extracted top-level with only gated superbuffer.
static_input_block.inc - Extracted top-level with only static input block.
static_freq_div.inc - Extracted top-level with only static frequency divider.
buf_with_input.inc - Extracted-toplevel with combined gated superbuffer and static input block.
buf_with_div.inc - Extracted-toplevel with combined gated superbuffer and static frequency divider.

power_tb1.cir - First power benchmark using final implementation.
power_tb2.cir - Second power benchmark using final implementation.

Run a test from this folder using:
hspice -i <testbench>.cir -o <output_name>
