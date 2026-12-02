# CL-4 Combination Lock ASIC — Physical Verification Results

> **Purpose:** Detailed record of the uploaded synthesis, floorplanning, placement, CTS, routing, STA, antenna and IR-drop results for the CL-4 project. This document is intended to support the project report and should be read alongside the project verification plan/checklist and the original tool reports.
>
> **Implementation context:** The numerical physical-design results in this document are from the uploaded standalone OpenROAD flow targeting the GF180MCU `gf180mcuD` platform and `gf180mcu_fd_sc_mcu7t5v0` standard-cell library. Do not combine these numbers with a separate Tiny Tapeout/LibreLane run unless the run identity is confirmed to be the same.

## 1. Executive summary

The uploaded standalone OpenROAD run progressed through synthesis, floorplanning, tap/endcap insertion, PDN generation, global placement, design repair, detailed placement, CTS, timing repair, global routing, antenna checking, multi-corner STA and IR-drop analysis.

Key reported outcomes:

- Synthesis: **279 mapped cells**, **7,832.4736 µm²** mapped cell area, including **4,105.0240 µm²** sequential area (**52.41%**).
- Floorplan: **200 µm × 150 µm** die; **27,264.384 µm²** core; reported effective utilization **28.7%** at floorplan.
- Tap/endcap insertion: **72 endcaps** and **173 tapcells**.
- Placement: **452 total instances** in the placement database (279 movable and 173 fixed); reported utilization **32.182%**.
- CTS: **55 sinks covered**, **9 clock buffers**, **3 clock-tree levels**, and **0.30 ns** setup skew in the CTS log.
- Timing repair: OpenROAD reports no setup or hold violations at that repair stage; `worst slack max = 799995.44 ns`, `worst slack min = 0.50 ns`, and `tns max = 0.00` in that log.
- Global routing: **329 routed nets**, **2,287 vias**, **15,573 µm** total wirelength, and **zero reported routing overflow**.
- Antenna: **0 net violations** and **0 pin violations**.
- IR drop: VDD and VSS shapes reported connected; worst reported drop **1.23e−08 V on VDD** and **7.36e−09 V on VSS**, each displayed as **0.00%**.
- Estimated total power in the IR report: **8.07e−08 W (80.7 nW)** under the report's modeled conditions.
- STA electrical design-rule reports contain maximum-capacitance and SS-corner maximum-slew warnings/violations. These are recorded transparently below and, according to the project owner's signoff decision, are **accepted warnings rather than signoff-blocking errors**.

**Important interpretation:** Positive setup/hold slack, zero global-routing overflow and zero antenna violations are separate checks. They do not erase the reported max-capacitance/max-slew warnings. The project owner has stated that these warnings are accepted for this project; this document preserves their measured values rather than hiding them.

## 2. Scope, source files and flow stages

### 2.1 Uploaded physical evidence reviewed

The following files were available in the current workspace and used for this summary:

- `synth.log`, `synth_stat.rpt`
- `02_floorplan.log`
- `03_tap.log`
- `04_pdn.log`
- `05_gpl.log`
- `06_repair_design.log`
- `07_dpl.log`
- `08_cts.log`
- `09_rsz_timing.log`
- `10_grt.log`
- `11_antenna.log`
- `16_irdrop.log`
- STA reports for setup, hold, skew, drive/design-rule and unconstrained paths at FF, SS and TT, including nominal FF reports.
- `CL4_Verification_Plan_Updated.xlsx` (verification checklist/plan and execution records).

The verification workbook is primarily a functional verification plan and execution summary; it is not a detailed physical signoff checklist. Physical results below are therefore taken from the uploaded OpenROAD and STA reports.

### 2.2 Flow stages represented

1. Yosys synthesis and technology mapping.
2. Floorplan and standard-cell row creation.
3. Tapcell and endcap insertion.
4. Power-distribution network generation.
5. Global placement and pin placement.
6. Electrical design repair and buffering.
7. Detailed placement/legalization.
8. Clock-tree synthesis.
9. Setup/hold timing repair.
10. Global routing and congestion analysis.
11. Antenna checking.
12. Multi-corner static timing analysis.
13. Power estimation and IR-drop analysis.

The current uploaded set does not include a standalone detailed-routing log (`12_drt.log`) or a final DRC/LVS report. Therefore, no detailed-routing DRC or LVS count is asserted in this document. Global routing results are reported separately and must not be represented as detailed-routing signoff.

## 3. Synthesis statistics

Source: `synth_stat.rpt`.

| Metric | Reported value |
|---|---:|
| Top module | `tt_um_CL4_LNMIIT` |
| Wires | 263 |
| Wire bits | 298 |
| Public wires | 73 |
| Public wire bits | 108 |
| Ports | 8 |
| Port bits | 43 |
| Mapped cells | 279 |
| Total mapped cell area | 7,832.4736 µm² |
| Sequential cell area | 4,105.0240 µm² |
| Sequential area fraction | 52.41% |
| D flip-flops (`dffrnq_1`) | 55 |

### 3.1 Mapped cell breakdown

| Cell type | Count | Area (µm²) |
|---|---:|---:|
| `and2_1` | 7 | 122.931 |
| `and3_1` | 6 | 131.712 |
| `and4_1` | 2 | 48.294 |
| `aoi211_1` | 1 | 21.952 |
| `aoi21_1` | 9 | 158.054 |
| `aoi221_1` | 1 | 24.147 |
| `aoi22_1` | 13 | 256.838 |
| `buf_1` | 24 | 316.109 |
| `clkinv_1` | 23 | 201.958 |
| `dffrnq_1` | 55 | 4,105.024 |
| `mux2_2` | 2 | 65.856 |
| `nand2_1` | 23 | 252.448 |
| `nand3_1` | 10 | 153.664 |
| `nand4_1` | 3 | 59.270 |
| `nor2_1` | 28 | 368.794 |
| `nor3_1` | 14 | 245.862 |
| `nor4_1` | 1 | 21.952 |
| `oai211_1` | 4 | 87.808 |
| `oai21_1` | 13 | 228.301 |
| `oai221_1` | 1 | 26.342 |
| `oai22_1` | 1 | 21.952 |
| `oai31_1` | 5 | 120.736 |
| `oai32_1` | 1 | 26.342 |
| `or2_1` | 5 | 87.808 |
| `or3_1` | 4 | 87.808 |
| `or4_1` | 3 | 79.027 |
| `tieh` | 1 | 8.781 |
| `tiel` | 1 | 8.781 |
| `xnor2_1` | 9 | 256.838 |
| `xor2_1` | 9 | 237.082 |

The sequential area is approximately half of the mapped cell area. This is consistent with a controller that contains button synchronizer/debounce state, FSM state, stored code digits, counters and timers. Cell area is standard-cell area; it is not the die area or core area.

## 4. Floorplan and physical dimensions

Source: `02_floorplan.log`.

| Metric | Reported value |
|---|---:|
| Die lower-left | (0.000, 0.000) µm |
| Die upper-right | (200.000, 150.000) µm |
| Die dimensions | 200 µm × 150 µm |
| Die area | 30,000 µm² |
| Core lower-left | (3.360, 3.920) µm |
| Core upper-right | (196.560, 145.040) µm |
| Core area | 27,264.384 µm² |
| Total instance area at floorplan | 7,832.474 µm² |
| Effective utilization | 0.287 (28.7%) |
| Number of instances at floorplan | 279 |
| Standard-cell rows | 36 |
| Sites per row | 345 |

The floorplan log reports 36 rows, each with 345 sites. The core area is the placement region; the mapped cell area is the sum of standard-cell areas. These are different quantities.

## 5. Tapcell, endcap and PDN stages

### 5.1 Tapcell and endcap insertion

Source: `03_tap.log`.

| Inserted physical cells | Count |
|---|---:|
| Endcaps | 72 |
| Tapcells | 173 |

Tapcells establish well/substrate connections. Endcaps are inserted at row boundaries as required by the standard-cell physical layout methodology.

### 5.2 Power distribution network

Source: `04_pdn.log`.

The PDN log records insertion of the `stdcell_grid`. The later IR-drop report provides connectivity evidence:

- All shapes on net `VDD` are reported connected.
- All shapes on net `VSS` are reported connected.

The uploaded PDN log itself is brief and does not include a detailed count of straps, stripes or vias, so those quantities are not inferred here.

## 6. Global placement and pin placement

Source: `05_gpl.log`.

### 6.1 Placement database statistics

| Metric | Reported value |
|---|---:|
| Total instances | 452 |
| Movable instances | 279 |
| Fixed instances | 173 |
| Dummy instances | 0 |
| Number of nets | 298 |
| Number of pins (placement initialization) | 974 |
| Number of pins (later placement report) | 1,017 |
| Fixed-instance area | 759.539 µm² |
| Movable-instance area | 8,529.706 µm² |
| Standard-cell area at placement | 8,529.706 µm² |
| Core area | 27,264.384 µm² |
| Placement utilization | 32.182% |
| Target placement density | 0.6000 |
| Final placement iteration | 377 |
| Final global-placement overflow value | 0.0992 |
| Final placement area | 8,529.71 µm² |
| Available free area | 26,504.8448 µm² |
| Minimum feasible density | 0.3300 |

The placement log includes two pin-count snapshots (974 and 1,017) at different points in the run. Both are retained as reported rather than silently choosing one.

### 6.2 Pin placement

| Metric | Reported value |
|---|---:|
| Available I/O slots | 618 |
| Number of I/Os | 43 |
| I/Os with sink | 30 |
| I/Os without sink | 13 |
| Slots per section | 200 |
| I/O nets HPWL | 1,103.77 µm |
| Pin assignment | Successfully assigned to sections |

### 6.3 Placement congestion optimization

The global-placement log shows the overflow metric decreasing during optimization, reaching **0.0992** at iteration 377. The log also reports:

- Placed cell area: 8,529.7059 µm².
- Available free area: 26,504.8448 µm².
- Final placement area: 8,529.71 µm².
- Routability optimization target congestion: 1.0100 (from the earlier project notes; the uploaded log's final placement output should be used as primary evidence).

The `0.0992` value is the global-placement overflow metric at the final iteration; it is not the same as global-routing overflow. The later global-routing report explicitly shows zero routing overflow.

## 7. Electrical design repair

Source: `06_repair_design.log`.

| Repair statistic | Reported value |
|---|---:|
| Initial input delay buffers inserted | 5 (`dlyb_1`) |
| Initial slew violations detected | 7 |
| Initial fanout violations detected | 3 |
| Instances resized | 6 |
| Buffers inserted during repair | 14 |
| Nets repaired | 5 |
| Remaining repair-table items | 0 |
| Area increase reported | +6.8% |
| Tie-low cells inserted | 17 |
| Tie-high cells inserted | 1 |
| Floating-net warning at this stage | 2 nets: VDD and VSS |

The repair table reaches zero remaining items after resizing and buffering. The log also contains a warning that VDD and VSS were floating at this intermediate repair stage. The later IR report says all VDD and VSS shapes are connected. Present these as stage-specific observations, not as contradictory final conclusions.

## 8. Detailed placement and legalization

Source: `07_dpl.log`.

| Metric | Reported value |
|---|---:|
| Total displacement | 1,330.6 µm |
| Average displacement | 2.4 µm |
| Maximum displacement | 14.3 µm |
| Original HPWL | 5,936.7 µm |
| Legalized HPWL | 7,148.4 µm |
| HPWL increase due to legalization | 20% |
| Instances mirrored | 112 |
| HPWL before optimization | 7,148.4 µm |
| HPWL after optimization | 6,917.0 µm |
| HPWL change after optimization | −3.2% |

HPWL is half-perimeter wire length, a placement/routing estimate. Legalization can increase HPWL because cells are moved onto legal sites. The subsequent optimization reduces it by 3.2% from the legalized value.

## 9. Clock-tree synthesis (CTS)

Source: `08_cts.log`.

| Metric | Reported value |
|---|---:|
| Clock net | `clk` |
| Clock sinks covered | 55 |
| Clock sinks reported in final clock-net summary | 56 |
| Clock buffers created | 9 |
| Clock nets created | 9 |
| Clock-tree levels | 3 |
| Minimum buffers in clock path | 2 |
| Maximum buffers in clock path | 2 |
| Average sink wire length | 224.32 µm |
| Dummy loads inserted | 1 |
| Setup skew | 0.30 ns |
| Source clock latency in reported path | 0.85 ns |
| Target clock latency in reported path | −0.76 ns |
| Clock uncertainty | 0.25 ns |
| CRPR | −0.04 ns |

The CTS report states that 55 sinks were covered during tree construction, while the final clock-net summary reports 56 sinks including the inserted dummy load. Retain this distinction when explaining the sink count.

The CTS log describes a three-level tree with horizontal, vertical and horizontal regional structure. The setup skew reported by the CTS stage is **0.30 ns**.

## 10. Timing repair

Source: `09_rsz_timing.log`.

| Metric | Reported value |
|---|---:|
| Setup violations found by repair stage | 0 |
| Hold violations found by repair stage | 0 |
| Worst max slack | 799,995.44 ns |
| Worst min slack | 0.50 ns |
| TNS max | 0.00 |
| Placement displacement during this repair step | 0.0 µm |
| HPWL before/after | 8,144.0 µm / 8,144.0 µm |

This is the timing-repair stage's summary. The much larger maximum slack is a consequence of the very long 1 ms clock period (1,000,000 ns) and should not be described as a datapath delay. Detailed STA results are listed in Section 13.

## 11. Global routing and congestion

Source: `10_grt.log`.

### 11.1 Routing setup and totals

| Metric | Reported value |
|---|---:|
| Minimum routing layer | Metal2 |
| Maximum routing layer | Metal5 |
| Macros | 0 |
| Blockages | 0 |
| Clock nets found | 10 |
| Minimum net degree | 2 |
| Maximum net degree | 11 |
| Final vias | 2,287 |
| Final 3D routing usage | 7,966 |
| Routed nets | 329 |
| Total wirelength | 15,573 µm |
| Total routing resources | 13,654 |
| Total routing demand | 1,105 |
| Total routing usage | 8.09% |
| Total overflow | 0 |

### 11.2 Layer-by-layer congestion

| Layer | Direction | Derated resource | Demand | Usage | Horizontal overflow | Vertical overflow | Total overflow |
|---|---|---:|---:|---:|---:|---:|---:|
| Metal1 | — | 0 | 0 | 0.00% | 0 | 0 | 0 |
| Metal2 | Vertical | 3,680 | 504 | 13.70% | 0 | 0 | 0 |
| Metal3 | Horizontal | 3,896 | 590 | 15.14% | 0 | 0 | 0 |
| Metal4 | Vertical | 3,680 | 3 | 0.08% | 0 | 0 | 0 |
| Metal5 | Horizontal | 2,398 | 8 | 0.33% | 0 | 0 | 0 |
| **Total** | — | **13,654** | **1,105** | **8.09%** | **0** | **0** | **0** |

The highest reported layer usage is Metal3 at 15.14%, followed by Metal2 at 13.70%. All layers show zero horizontal, vertical and total overflow. This indicates no global-routing congestion overflow in the reported run.

**Scope note:** These are global-routing estimates. They are not a substitute for a detailed-routing DRC report.

## 12. Antenna verification

Source: `11_antenna.log`.

| Antenna check | Result |
|---|---:|
| Net antenna violations | 0 |
| Pin antenna violations | 0 |
| Total antenna violations reported | 0 |

The antenna checker reports zero net and zero pin violations. This is a clean result for the uploaded antenna-check stage.

## 13. Static timing analysis (STA)

### 13.1 STA report set

The uploaded STA report set includes setup, hold, skew, drive/design-rule and unconstrained reports for FF, SS and TT, plus nominal FF reports. The run logs include:

- `15_sta_max_ff.log`
- `15_sta_max_ss.log`
- `15_sta_max_tt.log`
- `15_sta_min_ff.log`
- `15_sta_min_ss.log`
- `15_sta_min_tt.log`
- `15_sta_nom_ff.log`

The corresponding report files use prefixes such as `sta_max_ff_setup.rpt`, `sta_min_ss_hold.rpt`, `sta_max_ss_drv.rpt` and `sta_max_tt_skew.rpt`.

The clock period represented in the STA setup is **1,000,000 ns (1 ms)**, corresponding to 1 kHz. The very large setup slack values must be interpreted in that context.

### 13.2 Setup timing reports

The setup reports show positive slack (`MET`) for the reported paths. The visible path types include:

- An input reset path from `rst_n` to a recovery check at a flip-flop.
- A register-to-output path, for example from an internal register to `uo_out[0]` or `uo_out[4]`.

| Report corner | Reset recovery path slack (ns) | Reported register-to-output path slack (ns) |
|---|---:|---:|
| Max FF | 799,999.562 | 799,997.688 |
| Max SS | 799,998.750 | 799,991.125 |
| Max TT | 799,999.375 | 799,996.250 |
| Min FF | 799,999.625 | 799,997.688 |
| Min SS | 799,998.750 | 799,991.188 |
| Min TT | 799,999.375 | 799,996.250 |

These are the displayed slacks for the paths in the uploaded setup reports, not a claim that every possible internal logic path has been exhaustively represented by these excerpts. The reports should be interpreted together with the active constraints and unconstrained-path reports.

### 13.3 Hold timing reports

The hold reports show positive slack (`MET`) for the two displayed path/check types: a reset removal check and an ordinary register-to-register path.

| Report corner | Reset removal check slack (ns) | Register-to-register hold slack (ns) |
|---|---:|---:|
| Max FF | 1.208 | 0.175 |
| Max SS | 4.987 | 1.320 |
| Max TT | 2.319 | 0.508 |
| Min FF | 1.163 | 0.173 |
| Min SS | 4.850 | 1.316 |
| Min TT | 2.246 | 0.506 |
| Nominal FF | 1.184 | 0.174 |

The smallest displayed register-to-register hold slack is **0.173 ns** in the minimum FF report. The smallest displayed reset-removal slack is **1.163 ns** in the minimum FF report. These values are reported separately because reset-removal checks and ordinary data-path hold checks are not the same check.

### 13.4 Clock skew by corner

| Corner | Setup skew |
|---|---:|
| FF | 0.28 ns |
| SS | 0.35 ns |
| TT | 0.30 ns |

The CTS summary reports 0.30 ns setup skew. The per-corner STA skew reports differ slightly, with the largest shown value being 0.35 ns at SS.

### 13.5 Electrical design-rule reports (DRV)

The `drv` reports include maximum-capacitance and maximum-slew checks. The project owner has stated that these remaining warnings are accepted for this project and are not considered signoff-blocking errors. They are nevertheless included here as measured report results.

#### Maximum capacitance

| Report | Pin | Limit | Reported capacitance | Slack | Tool status |
|---|---|---:|---:|---:|---|
| Max FF | `clkbuf_0_clk/Z` | 0.20 | 0.21 | −0.01 | VIOLATED |
| Max TT | `clkbuf_0_clk/Z` | 0.20 | 0.21 | −0.01 | VIOLATED |
| Min FF | `clkbuf_0_clk/Z` | 0.20 | 0.21 | −0.01 | VIOLATED |
| Min TT | `clkbuf_0_clk/Z` | 0.20 | 0.20 | −0.00 | VIOLATED (rounded) |
| Nominal FF | `clkbuf_0_clk/Z` | 0.20 | 0.21 | −0.01 | VIOLATED |

#### Maximum slew

The SS-corner reports contain multiple maximum-slew violations. The specified limit is **3.00 ns**.

| Report | Worst displayed slew | Limit | Worst displayed slack |
|---|---:|---:|---:|
| Max SS | 4.52 ns | 3.00 ns | −1.52 ns |
| Min SS | 4.21 ns | 3.00 ns | −1.21 ns |

The max SS report lists multiple pins at 4.52 ns, with additional reported values around 4.41 ns and 4.01 ns. The min SS report lists multiple pins at 4.21 ns and additional values around 3.82 ns. The full pin-by-pin lists remain in `sta_max_ss_drv.rpt` and `sta_min_ss_drv.rpt`.

#### Signoff interpretation

- Setup/hold timing reports show positive slack for the displayed checks.
- The `drv` reports still flag maximum-capacitance and maximum-slew conditions.
- The project owner has reviewed and accepted these warnings for this project.
- The report should describe them as **accepted electrical design-rule warnings**, while preserving the values and not calling the `drv` reports violation-free.

### 13.6 Unconstrained-path consideration

Unconstrained-path reports were uploaded for FF, SS and TT. They should be retained with the STA evidence. The setup reports visibly show reset recovery and register-to-output checks; therefore, the final technical report should avoid claiming that every internal path is constrained unless the complete unconstrained reports and active SDC have been checked. The uploaded `top.sdc` contains template placeholders and should not alone be treated as proof of the exact active constraints.

## 14. Power estimation and IR-drop analysis

Source: `16_irdrop.log`.

### 14.1 Estimated power breakdown

| Group | Internal power (W) | Switching power (W) | Leakage power (W) | Total power (W) | Share |
|---|---:|---:|---:|---:|---:|
| Sequential | 1.37e−08 | 3.50e−10 | 1.03e−08 | 2.44e−08 | 30.2% |
| Combinational | 1.24e−09 | 1.28e−09 | 1.28e−08 | 1.53e−08 | 19.0% |
| Clock | 1.19e−08 | 5.38e−09 | 2.37e−08 | 4.10e−08 | 50.8% |
| Macro | 0 | 0 | 0 | 0 | 0.0% |
| Pad | 0 | 0 | 0 | 0 | 0.0% |
| **Total** | **2.69e−08** | **7.01e−09** | **4.68e−08** | **8.07e−08** | **100.0%** |

Power composition percentages:

- Internal: 33.3%.
- Switching: 8.7%.
- Leakage: 58.0%.

The clock group accounts for 50.8% of the reported total power, sequential logic 30.2%, and combinational logic 19.0%. These are tool-estimated values under the activity and conditions used by the uploaded report, not measured silicon power.

### 14.2 VDD analysis

| Metric | Reported value |
|---|---:|
| Supply voltage | 3.30 V |
| Worst-case voltage | 3.30 V |
| Average voltage | 3.30 V |
| Average IR drop | 3.49e−09 V |
| Worst-case IR drop | 1.23e−08 V |
| Percentage drop | 0.00% |
| Connectivity | All VDD shapes connected |

### 14.3 VSS analysis

| Metric | Reported value |
|---|---:|
| Supply voltage | 0.00 V |
| Worst-case voltage | 7.36e−09 V |
| Average voltage | 3.09e−09 V |
| Average IR drop | 3.09e−09 V |
| Worst-case IR drop | 7.36e−09 V |
| Percentage drop | 0.00% |
| Connectivity | All VSS shapes connected |

The report therefore shows connected VDD/VSS shapes and extremely small calculated voltage drops for the modeled conditions. The displayed percentage drop is rounded to 0.00%; it should not be interpreted as mathematically exact zero.

## 15. Physical verification summary table

| Stage/check | Key reported result | Interpretation / project status |
|---|---|---|
| Synthesis | 279 cells; 7,832.4736 µm² area | Synthesis completed; mapped area recorded |
| Floorplan | 200 × 150 µm die; 27,264.384 µm² core; 28.7% utilization | Floorplan established |
| Tap/endcap | 173 tapcells; 72 endcaps | Inserted |
| PDN | `stdcell_grid` inserted | Later IR report confirms VDD/VSS connectivity |
| Global placement | 452 instances; 32.182% utilization | Placement completed |
| Design repair | 6 resized; 14 buffers; repair table remaining = 0 | Repair step completed; intermediate VDD/VSS floating warning later checked by PDN/IR |
| Detailed placement | 112 mirrored; HPWL optimized to 6,917.0 µm | Legalization/optimization completed |
| CTS | 55 sinks covered; 9 buffers; 3 levels; 0.30 ns skew | Clock tree built |
| Timing repair | 0 setup and 0 hold violations found by repair stage | Repair-stage timing checks passed |
| Global routing | 329 nets; 2,287 vias; 15,573 µm wirelength; 0 overflow | No global-routing overflow reported |
| Antenna | 0 net; 0 pin violations | Antenna check clean |
| STA setup/hold | Positive slack for displayed checks across FF/SS/TT | Positive reported timing slack; see path/constraint caveats |
| STA DRV | Max-capacitance and SS max-slew warnings/violations | Accepted by project owner; values retained in Section 13.5 |
| IR drop | VDD/VSS connected; worst drop 0.00% as displayed | IR/connectivity results acceptable in uploaded report |
| Detailed-route DRC | Detailed-route report not in current upload set | Do not assert a final detailed-route DRC count from these files |
| LVS | LVS report not in current upload set | No LVS pass/fail claim made here |

## 16. Recommended figures for the final project report

Use the uploaded layout screenshots as visual evidence, with captions that identify the flow and view:

1. **OpenROAD routed design view:** use the OpenROAD GUI screenshot to show the physical implementation and routing layers.
2. **KLayout GDS view:** use the KLayout screenshot to show the generated GDS layout.

Suggested captions:

- *Figure X. Routed CL-4 design viewed in OpenROAD, showing the physical implementation and routing geometry.*
- *Figure Y. CL-4 GDS layout opened in KLayout using the GF180MCU layer palette.*

A layout screenshot is visual evidence only. It does not independently prove DRC, LVS, timing or antenna closure.

## 17. Notes and qualifications for the report author

1. Keep this standalone OpenROAD result set separate from Tiny Tapeout/LibreLane build results.
2. State the GF180MCU platform/library and the 1 ms (1 kHz) clock constraint when discussing STA.
3. Do not interpret the very large setup slack as a logic delay. It is slack under a 1,000,000 ns clock period.
4. Report setup and hold separately. The smallest displayed register-to-register hold slack is 0.173 ns in the min FF report.
5. Preserve the max-capacitance and max-slew values, but describe them as accepted warnings according to the project owner's signoff decision.
6. Do not state that detailed routing had zero violations based only on the global-routing report. A detailed-route log/report is needed for that specific claim.
7. Do not claim LVS passed without an LVS report.
8. The IR-drop/power values are estimates from the uploaded analysis setup, not silicon measurements.
9. The verification workbook records functional verification evidence separately; simulation pass results do not replace physical signoff evidence.
10. The uploaded `CL4_Verification_Plan_Updated.xlsx` is a functional verification plan and execution tracker. If a separate physical verification checklist exists, use its exact acceptance criteria alongside this report before final submission.

## 18. Source report index

| Topic | Source evidence |
|---|---|
| Synthesis area and cell breakdown | `synth_stat.rpt`, `synth.log` |
| Floorplan geometry/utilization | `02_floorplan.log` |
| Tapcells/endcaps | `03_tap.log` |
| PDN insertion | `04_pdn.log` |
| Placement, utilization, pin assignment | `05_gpl.log` |
| Buffering/resizing/repair | `06_repair_design.log` |
| Legalization and HPWL | `07_dpl.log` |
| Clock tree and CTS skew | `08_cts.log`, `sta_*_skew.rpt` |
| Setup/hold repair | `09_rsz_timing.log` |
| Global routing and congestion | `10_grt.log` |
| Antenna | `11_antenna.log` |
| Multi-corner timing | `sta_*_setup.rpt`, `sta_*_hold.rpt`, `sta_*_drv.rpt`, `sta_*_unconstrained.rpt` |
| IR drop and estimated power | `16_irdrop.log` |
| Verification context | `CL4_Verification_Plan_Updated.xlsx` |

---

**End of physical verification results.**
