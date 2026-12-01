# Session 3. RISC16 프로세서 (논리합성 · 공정 비교 · P&R Signoff)

[← 메인으로](../README.md)

> ⏱ CLK 2.0 ns (500 MHz), SRAM_CLK = ~CLK · 🧪 SAED 32nm / TSMC 130nm / TSMC 180nm + SAED 32nm SRAM1RW64x8 × 2
> 🧰 VCS / Verdi · Design Compiler · Formality · Library Manager(lm_shell) · IC Compiler II · StarRC · PrimeTime(DMSA) · IC Validator

SRAM 매크로 2개를 포함한 단일 사이클 16-bit RISC 프로세서를 **RTL 시뮬레이션 → 3개 공정 논리합성 비교 → Formality**로 검증하고, SAED 32nm SS 코너 기준으로 다시 합성해 **ICC2 P&R → StarRC · PrimeTime ECO → ICV DRC → Formality · Netlist 시뮬레이션**까지 진행했습니다. 최종 eco4에서 CLK Setup · Hold 위반은 0이며, SRAM half-cycle 경로(TO_SRAM) 6개와 ICV의 M1.W.2.1 · VIA3.B.1은 waiver로 남았습니다.

**목차**
1. [RTL Design & Simulation](#1-rtl-design--simulation) (Slide 3 ~ 6)
2. [Synthesis: 3개 공정](#2-synthesis-3개-공정) (Slide 7 ~ 15)
3. [Verification · 공정 비교 · Debug](#3-verification--공정-비교--debug) (Slide 16 ~ 21)
4. [P&R](#4-pr) (Slide 22 ~ 40)
5. [StarRC · PrimeTime ECO](#5-starrc--primetime-eco) (Slide 41 ~ 47)
6. [ICV DRC & 최종 결과](#6-icv-drc--최종-결과) (Slide 48 ~ 58)

### 📌 Key Results

| 항목 | 결과 |
|---|---|
| 합성 (SAED 32nm, tt0p78v125c) | clk / SRAM_CLK **+0.000523 / +0.000523** · DRC 전부 MET · LVT 20.19% |
| 공정 비교 (동일 RTL · 2.0 ns) | 32nm · 130nm **MET**, 180nm **미달** (clk −1.360390) |
| 최종 Timing (eco4) | CLK Setup **0** · Hold **0** (+0.055) · max_tran / fanout / cap **0** · TO_SRAM 6개 −0.24 (**waiver**) |
| LVT (eco4) | **431 / 1839 (23.4%)**, 조건 25% 이하 |
| ICV DRC | 첫 검사 M2.S.3.2 337개 등 → 최종 **waiver 2종만** (M1.W.2.1 11, VIA3.B.1 96) |
| ICC2 최종 체크 | DRC · LVS · PG **0**, legality 위반 0 |
| Formality | 합성 단계 3개 공정 **SUCCEEDED** · DC netlist ↔ eco4 **178 passing** |

---

### Slide 1 · 표지

![Slide 1](images/slide01.png)

**RTL-to-GDS 검증 프로젝트 보고서** — RISC16 프로세서 논리합성 및 공정별 비교 분석. RTL 설계 · 시뮬레이션 검증 · 논리합성 · Formality 등가성 검증을 SAED 32nm, TSMC 180nm, TSMC 130nm에서 다룹니다.

---

### Slide 2 · 목차

![Slide 2](images/slide02.png)

| 번호 | 내용 |
|---|---|
| 01 ~ 02 | RTL 설계 · Simulation |
| 03 ~ 04 | Synthesis · 결과 분석 (32 / 180 / 130nm) |
| 05 | 검증 · Debug (Formality, RTL vs Netlist) |
| 06 | 공정별 비교 |
| 07 | Warning / Error 원인 및 해결 |

동일 RTL · 동일 2.0 ns 제약으로 3개 공정을 비교합니다. P&R Signoff 파트의 목차는 Slide 23에 있습니다.

---

## 1. RTL Design & Simulation

### Slide 3 · RTL 구조

![Slide 3](images/slide03.png)

Top 1개 · 하위 모듈 7개 · SRAM 매크로 2개의 단일 사이클 구조입니다. 16bit data width, GPR 8개, ALU 연산 8종, Instruction 15개.

| 모듈 | 역할 |
|---|---|
| Risc_16_bit | TOP, 제어부 / 실행부 통합 |
| Control_Unit | opcode 디코딩 → 제어신호 10종 |
| Datapath_Unit | 명령어 실행 경로, PC / MUX 포함 |
| Instruction_Memory | 16bit × 15 ROM, pc[4:1] 주소 |
| GPRs | 16bit × 8, 2-read / 1-write |
| alu_control | {ALUOp, Opcode} → ALU_Cnt[2:0] |
| ALU | 8종 연산 + zero flag |
| Data_Memory | SRAM1RW64x8 × 2 → 16bit 워드 |

Instruction format: `[15:12]` opcode, `[11:9]` rs1, `[8:6]` rs2 / rd(I-type), `[5:3]` rd(R-type), `[5:0]` immediate(sign-ext), `[11:0]` jump addr(<< 1)

---

### Slide 4 · Data 흐름도

![Slide 4](images/slide04.png)

PC → Instruction Memory → Decode → Register File → ALU → Data Memory → Write Back

```text
pc2     = pc_current + 2
PC_2beq = (beq & zero)  ? pc2 + imm<<1 : pc2
PC_2bne = (bne & ~zero) ? pc2 + imm<<1 : PC_2beq
pc_next = jump ? {pc2[15:13], instr[11:0], 1'b0} : PC_2bne
```

| 명령어 | opcode | 데이터 경로 |
|---|---|---|
| LW | 0000 | IM → RF → ALU(+imm) → DM → WB |
| SW | 0001 | IM → RF → ALU(+imm) → DM 쓰기 |
| R-type | 0010 – 1001 | IM → RF → ALU → WB |
| BEQ / BNE | 1011 / 1100 | IM → RF → ALU(sub) → PC 분기 |
| J | 1101 | IM → PC (주소 결합) |

테스트 프로그램은 `pc_current = 16'h0014`(instr `16'h9050`)에서 done / pass가 확정되어, BEQ · BNE · J 경로는 진입 전에 종료됩니다.

---

### Slide 5 · Testbench

![Slide 5](images/slide05.png)

- Clock `always #1 clk = ~clk` (2 ns), `rst_n` 0 → #10 → 1
- SRAM preload: `mem[0]=0005`, `mem[1]=0003`, 나머지 0
- Self-checking: opcode 시퀀스 11단계 `{0,0,2,1,3,4,5,6,7,8,9}` 비교(`err_cnt`), X / Z 감시(`xz_cnt`), #2000 watchdog
- Pass 기준: done = 1, pass = 1, `err_cnt = 0`, `xz_cnt = 0`

```sh
vcs -kdb -debug_access+all -lca -full64 +vcs+vcdpluson          # compile
./simv -l simv.log +tb_log_level=1                              # run
verdi -dbdir simv.daidir -ssf ./test/novas.fsdb                 # verdi
vcs +define+GATE_SIM -o simv_gate                               # gate
```

---

### Slide 6 · RTL 시뮬레이션 결과

![Slide 6](images/slide06.png)

**PASS** — done = 1, pass = 1, `err_cnt = 0`, `xz_cnt = 0`. `pc_current`가 0 → 2 → … → 14로 순차 증가하며 instr 11개를 fetch합니다. 이 파형을 Golden 기준으로 사용합니다.

---

## 2. Synthesis: 3개 공정

### Slide 7 · Setup (32nm SAED)

![Slide 7](images/slide07.png)

| 항목 | 설정 |
|---|---|
| Target Library | 22개 .db (HVT 7 · RVT 7 · LVT 7 · SRAM 1) |
| Corner | std cell tt0p78v125c · SRAM tt1p05v125c |
| Clock | CLK 2.0 ns, SRAM_CLK = generated(`-invert -divide_by 1`) → SRAM CE |
| Uncertainty | setup 0.080 / hold 0.040 |
| I/O | clock · input transition 0.050, output delay 0.2, load 0.01 |
| Design Rule | max_transition 0.100, max_fanout 8 |
| 제약 | LVT ≤ 25% (hard), `set_dont_use` FADD* |

---

### Slide 8 · Flow TCL (32nm)

![Slide 8](images/slide08.png)

```tcl
compile_ultra -retime -no_autoungroup -timing_high_effort_script
compile_ultra -incremental -no_autoungroup
set_app_var compile_ultra_ungroup_dw false
set_auto_disable_drc_nets -on_clock_network true
compile_ultra -incremental -no_boundary_optimization
compile_ultra -incremental -only_design_rule
size_cell DU/U12 saed32lvt_tt0p78v125c/AO21X2_LVT
```

Timing 우선 최적화와 DRC 전용 compile을 분리하고, 남은 위반은 셀 단위로 수동 조정했습니다.

---

### Slide 9 · Setup (180nm TSMC)

![Slide 9](images/slide09.png)

- 7개 .db: `tcb018g3d3` 6개(tc · bc · lt · wc · ml · wcl) + SAED 32nm SRAM 1개
- `tsmc018_6lm.tf`, `star.map_6M`, TLUPlus typical(max / min 동일), M1 ~ M6
- 클럭 · timing 제약은 32nm와 동일
- 미적용: `set_max_transition`, `set_multi_vth_constraint`, `set_dont_use`

---

### Slide 10 · Flow TCL (180nm)

![Slide 10](images/slide10.png)

32nm Flow에 두 명령을 추가해 compile_ultra를 5회 실행했습니다. `size_cell` 수동 보정은 사용하지 않았습니다.

```tcl
set_cost_priority -delay                                  ;# 추가
compile_ultra -incremental -area_high_effort_script       ;# 추가
```

clk Worst Slack −1.671 ns → 전략 변경 후 −1.360 ns로 위반 폭을 줄였지만 2.0 ns 목표에는 미달했습니다.

---

### Slide 11 · Setup (130nm TSMC)

![Slide 11](images/slide11.png)

- 5개 .db: `scx2_tsmc_cl013g` 4개(ff 1.32 V 0 °C / −40 °C, ss 1.08 V 125 °C, tt 1.20 V 25 °C) + SRAM 1개
- TECH_FILE · MAP_FILE 모두 `tsmc13fsg_6lm.tf`, TLUPlus · Routing / Power 미설정
- 180nm과 constraint 파일 공용 (32nm 전용 제약 3종은 주석 처리)

---

### Slide 12 · Flow TCL (130nm)

![Slide 12](images/slide12.png)

180nm Flow에서 `-area_high_effort_script`를 제외한 compile_ultra 4회 구성입니다. compile 직후마다 timing / power / area / constraints를 측정했고, 면적 회수 단계 전에 clk / SRAM_CLK가 MET되어 해당 단계를 적용하지 않았습니다.

---

### Slide 13 · 결과 (32nm)

![Slide 13](images/slide13.png)

| # | 추가 · 변경 | clk | SRAM_CLK | Area | Power (uW) | LVT |
|---|---|---:|---:|---:|---:|---:|
| 1 | 제약만 적용 (compile 전) | -0.000672 | -0.001740 | 12,085.39 | 1,673.89 | 24.67% |
| 2 | compile_ultra 1회 | 0.003244 | -0.000033 | 12,010.92 | 1,688.14 | 24.38% |
| 3 | incremental 추가 | 0.001791 | -0.010865 | 12,681.61 | 2,251.77 | 21.51% |
| 4 | retime / timing_high_effort | 0.001023 | -0.000004 | 13,108.32 | 2,152.10 | 21.03% |
| 5 | app_var / drc_nets를 앞에 배치 | 0.000361 | 0.001026 | 13,182.27 | 2,279.47 | 23.08% |
| 6 | 두 명령 재배치 + incremental | 0.000742 | 0.000138 | 13,093.07 | 2,091.19 | 20.43% |
| 7 | size_cell DU/U12 → AO21X2_LVT | **0.000523** | **0.000523** | 13,105.01 | 2,107.01 | **20.19%** |

7단계에서 DRC 전 항목 MET를 달성했습니다.

---

### Slide 14 · 결과 (180nm)

![Slide 14](images/slide14.png)

| # | 추가 · 변경 | clk | SRAM_CLK | Area | Power (mW) | DRC violators |
|---|---|---:|---:|---:|---:|---|
| 1 | 제약만 적용 (compile 전) | 0.888096 | 0.941557 | 9,003.13 | 0.995 | tran -459.000, cap -0.001424 |
| 2 | compile_ultra 1회 | -0.872854 | -0.981202 | 58,948.32 | 50.677 | tran -28.171, fanout -59.000 |
| 3 | 32nm tcl 전체 이식 | -1.670967 | -1.498353 | 77,466.09 | 80.029 | tran -39.672, fanout -77.000 |
| 4 | set_max_transition 주석 처리 | -1.394787 | 미측정 | 66,871.12 | 82.534 | fanout -52.000 |
| 5 | area_high_effort_script 추가 | **-1.360390** | 미측정 | 69,642.72 | 84.190 | fanout -41.000 |

슬라이드는 채널 길이 증가에 따른 게이트 지연을 원인으로 들어, 최적화 한계가 아닌 공정 특성 차이로 판단했습니다.

---

### Slide 15 · 결과 (130nm)

![Slide 15](images/slide15.png)

| # | 실행 | clk | SRAM_CLK | Area | Power (mW) | Constraints |
|---|---|---:|---:|---:|---:|---|
| 1 | retime / timing_high_effort | 0.000281 | 0.000017 | 22,492.37 | 4.722 | 전부 MET |
| 2 | incremental | 0.005708 | 0.000956 | 22,188.53 | 4.798 | min_capacitance -0.001424 |
| 3 | app_var · drc_nets · cost_priority | 0.002791 | 0.000476 | 22,275.10 | 4.740 | 전부 MET |
| 4 | only_design_rule | **0.002195** | **0.000119** | 22,392.22 | 4.733 | 전부 MET |

첫 compile부터 timing을 만족했습니다. 4회 전체의 변동 폭은 Area ± 1.4%, Power ± 1.6%로 정리되어 있습니다.

---

## 3. Verification · 공정 비교 · Debug

### Slide 16 · Formality ① (32nm · 180nm)

![Slide 16](images/slide16.png)

| | 32nm | 180nm |
|---|---:|---:|
| Compare / Passing | 168 / 168 | 133 / 133 |
| Failing | 0 | 0 |
| BBPin / Port / DFF | 76 / 2 / 90 | 50 / 2 / 81 |
| Unmatched · Unread | 0(0) · 64(0) | 0(0) · 64(0) |

---

### Slide 17 · Formality ② (130nm · 종합)

![Slide 17](images/slide17.png)

130nm은 166 compare points(BBPin 76 · Port 2 · DFF 88) 모두 Passing입니다. **3개 공정 모두 Verification SUCCEEDED, Failing 0, Unmatched 0**.

---

### Slide 18 · RTL vs Netlist Simulation

![Slide 18](images/slide18.png)

opcode 시퀀스, 종료 조건, `err_cnt = 0`, `xz_cnt = 0`이 RTL과 같습니다. Netlist에서는 pass / done이 `pass_BAR` / `done_BAR` net으로 존재하고 `pc_current` · `instr`가 Z로 표시되는데, 합성 시 계층 · net 이름이 재구성되며 생긴 관측상의 차이로 정리했습니다.

---

### Slide 19 · 공정별 Setup · Constraint 차이

![Slide 19](images/slide19.png)

| 항목 | 32nm SAED | 180nm TSMC | 130nm TSMC |
|---|---|---|---|
| 표준셀 | saed32 (.db 21) | tcb018g3d3 (6) | scx2_cl013g (4) |
| Vth | HVT · RVT · LVT | 단일 | 단일 |
| TLUPlus | Cmax / Cmin | typical 공용 | 미설정 |
| Routing Layer | M1 ~ M4 | M1 ~ M6 | 미설정 |
| max_transition | 0.100 | 미적용 | 미적용 |
| multi_vth / dont_use | LVT 25% / FADD* | 미적용 | 미적용 |

RTL, 클럭 조건, SRAM 매크로, max_fanout 8은 3개 공정에 동일하게 적용했습니다.

---

### Slide 20 · 공정별 최종 결과

![Slide 20](images/slide20.png)

| 항목 | 32nm | 180nm | 130nm |
|---|---:|---:|---:|
| 판정 | MET | 미달 | MET |
| clk Worst Slack | +0.000523 | -1.360390 | +0.002195 |
| SRAM_CLK | +0.000523 | 미측정 | +0.000119 |
| Area (32nm 대비) | 13,105.01 (×1.00) | 69,642.72 (×5.31) | 22,392.22 (×1.71) |
| Power (32nm 대비) | 2.107 mW (×1.00) | 84.190 mW (×39.96) | 4.733 mW (×2.25) |
| Compare / Failing | 168 / 0 | 133 / 0 | 166 / 0 |

슬라이드 결론: 32nm → 130nm → 180nm 순으로 면적 · 전력이 증가하고 타이밍 여유는 감소합니다.

---

### Slide 21 · Warning / Error 해결

![Slide 21](images/slide21.png)

| 메시지 | 원인 | 조치 |
|---|---|---|
| UIO-3 (SRAM 라이브러리 미발견) | 파일명 대신 모듈 이름 기입, search path 누락 | 실제 파일명 `saed32sram_tt1p05v125c.db`와 경로 지정 |
| LBR-1 · LINK-5 (unresolved reference) | `read_verilog`로 top 파일만 읽음 | `RTL_SOURCE_FILES` 9개를 `analyze` / `elaborate` |

```tcl
analyze -format verilog -define SYNTHESIS $RTL_SOURCE_FILES
elaborate Risc_16_bit
current_design Risc_16_bit
link
```

---

## 4. P&R

### Slide 22 · P&R Signoff 표지

![Slide 22](images/slide22.png)

DC → ICC2 → StarRC → PrimeTime ECO → ICV → Formality

---

### Slide 23 · P&R 목차

![Slide 23](images/slide23.png)

스펙과 Flow, DC 재합성, Floorplan · Powerplan, Place · CTS, Route · Filler, PT ECO, ICV DRC 해결, RTL 변경 · 시뮬레이션, 최종 결과 · FM

---

### Slide 24 · 설계 목표와 Signoff 조건

![Slide 24](images/slide24.png)

| 항목 | 조건 |
|---|---|
| Clock | CLK 2.0 ns, SRAM_CLK = ~CLK (SRAM 경로는 half-cycle) |
| Corner | ss0p95 125 / −40, tt1p05 125 / −40, ff1p16 125 / −40 |
| Derate | late 1.05 / early 0.95 |
| Uncertainty | post-route setup 0.04 / hold 0.02 |
| Timing | Setup · Hold · max_tran · max_fanout 0 (TO_SRAM은 근거 제시) |
| LVT | 로직 셀 기준 25% 이하 (1839개 → 459개 이하) |
| ICV DRC | 0 (VIA3.B.1 SRAM 내부, M1.W.2.1 lib / SRAM 형상은 waiver) |

---

### Slide 25 · Flow와 단계별 nlib

![Slide 25](images/slide25.png)

DC(`risc_netlist.v`) → `fp` → `pp` → `place` → `cts` → `route` → `eco … eco4`. 단계별 block · netlist · SPEF 이름을 통일하고, PT에서는 sizing만, 연결 변경은 ICC2에서 합니다.

---

### Slide 26 · DC를 다시 합성한 이유

![Slide 26](images/slide26.png)

이전(CISC) 작업에서는 SS 코너 위반이 P&R 후반에 드러났기 때문에, 이번에는 합성부터 SS(`ss0p95v125c`) 기준 제약을 적용했습니다. 첫 결과는 max_transition 3개(최대 −0.0053), max_fanout 1개(n452, 9/8)입니다.

---

### Slide 27 · DC 위반 해결: size_cell

![Slide 27](images/slide27.png)

| Net / 위반 | 드라이버 | 변경 후 | 이유 |
|---|---|---|---|
| alu_unit/n294 (tran −0.0053) | alu_unit/U193 | NAND4X1_RVT | 구동력 증가 |
| DP_OP_19…/n454 (tran −0.0013) | DP_OP_19…/U198 | AND2X2_HVT | 구동력 증가, 누설 유지 |
| reg_write_dest[1] (tran −0.0001) | DU/U126 | AO22X2_LVT | 지연 감소 |

---

### Slide 28 · NDM 생성과 초기 설정

![Slide 28](images/slide28.png)

`commit_workspace`로 SRAM frame NDM을 생성하고, `report_scenarios`(6개 시나리오) · `report_pvt`(mismatch 없음) · `report_timing_derate`(1.05 / 0.95)를 확인했습니다.

---

### Slide 29 · 배치 전 타이밍

![Slide 29](images/slide29.png)

ss −40에서 WNS **−0.23**, 위반 66개로 Place 최적화 대상입니다. 예시 HVT 체인 경로 slack은 −0.14입니다.

---

### Slide 30 · Floorplan

![Slide 30](images/slide30.png)

SRAM 2개를 좌우에 두고 가운데를 로직 영역으로 사용했습니다. Utilization **0.4594**, `check_pin_placement` 위반 0.

---

### Slide 31 · Powerplan

![Slide 31](images/slide31.png)

| 체크 | 슬라이드 표기 결과 |
|---|---|
| check_pg_connectivity | floating 0 |
| check_pg_drc | No errors |
| check_pg_missing_vias | 0 |
| report_utilization | 0.4594 |

---

### Slide 32 · Place 결과

![Slide 32](images/slide32.png)

LVT **427개 (22.60%)**, Utilization 0.5198, congestion overflow 15 (0.08%).

---

### Slide 33 · Place 타이밍: TO_SRAM 위반

![Slide 33](images/slide33.png)

`report_qor` WNS −0.243. ideal clock 상태에서도 TO_SRAM이 −0.21이라 배선이 아닌 구조 문제로 판단했습니다.

---

### Slide 34 · CTS Clock tree

![Slide 34](images/slide34.png)

| Sinks | Levels | Repeater | Latency | Skew |
|---:|---:|---:|---|---|
| 142 | 11 | 14 | 0.51 / 0.56 | 0.07 / 0.08 |

---

### Slide 35 · CTS 타이밍

![Slide 35](images/slide35.png)

CLK 위반은 −0.01 수준으로 줄었고, TO_SRAM(−0.12 ~ −0.18)이 계속 남았습니다.

---

### Slide 36 · CTS 체크

![Slide 36](images/slide36.png)

`check_legality` 성공, `check_pg_drc` 오류 없음, missing via 0. `check_routes` DRC 49는 clock net만 배선된 상태이고, `check_lvs`는 신호 net 미배선으로 Route에서 해결합니다. LVT 396 (22.15%).

---

### Slide 37 · Route 결과

![Slide 37](images/slide37.png)

`route_auto` → `route_opt` → `route_detail -incremental`. Error Browser DRC **0**, WNS −0.173.

---

### Slide 38 · Route 남은 위반과 체크

![Slide 38](images/slide38.png)

DRC 0, LVS short 0, missing via 0, LVT 396 (22.14%). 남은 위반은 CLK −0.08(PT ECO 대상)과 TO_SRAM −0.17(원인 분석 대상)입니다.

---

### Slide 39 · Filler 삽입

![Slide 39](images/slide39.png)

```tcl
create_stdcell_fillers -lib_cells SHFILL*_HVT
connect_pg_net -automatic
remove_stdcell_fillers_with_violation
legalize_placement -incremental
route_detail -incremental true
```

filler 명령은 block당 한 번만 실행하고, 셀 이동 · sizing 전에는 filler를 제거합니다. TO_SRAM 6개만 남았습니다.

---

### Slide 40 · Filler 체크

![Slide 40](images/slide40.png)

`check_legality` 성공, `check_routes` DRC 0, `check_pg_drc` 오류 없음, PG floating 항목 0.

---

## 5. StarRC · PrimeTime ECO

### Slide 41 · StarRC → PT DMSA

![Slide 41](images/slide41.png)

| SPEF | PT 시나리오 | 라이브러리 코너 | 용도 |
|---|---|---|---|
| eco4.spef.Cmax_125 | func_WST | ss0p95v125c | Setup |
| eco4.spef.Cmax_n40 | func_WSTTI | ss0p95vn40c | Setup (최악) |
| eco4.spef.Cmin_n40 | func_BST | ff1p16vn40c | Hold |
| eco4.spef.Cmin_125 | func_BSTTI | ff1p16v125c | Hold |

- 신호 net 1688개 annotate 확인
- netlist 이름 오타(`rout.v`)로 인한 PT 링크 오류 → run 파일 수정
- SPEF와 netlist 단계 불일치로 BST −32 ns → 단계 이름 통일 후 정상

---

### Slide 42 · 문제 1: TO_SRAM은 구조 문제

![Slide 42](images/slide42.png)

| 단계 | Place | CTS | Route | Filler | 최종 PT |
|---|---:|---:|---:|---:|---:|
| TO_SRAM WNS (ns) | -0.21 | -0.18 | -0.17 | -0.23 | -0.24 |

- 대상: SRAM A 핀 6개 (u_sram_high / low A[0:2])
- half-cycle 허용 1.0 ns, 로직 지연 약 1.15 ns
- LVT 721개로 바꿔도 −0.16 (LVT 스펙 초과), skew 조정은 FROM_SRAM slack 0.14가 한계
- 결론: RTL 수정 필요, waiver로 제출

---

### Slide 43 · 문제 2: PT ECO 시행착오

![Slide 43](images/slide43.png)

| 시도 | 결과 | 판단 |
|---|---|---|
| TO_SRAM에 set_false_path 후 ECO | TO_SRAM −0.30 악화 | 폐기 |
| LVT 제한 없이 fix_eco_timing | LVT 721개, −0.16 | 폐기 |
| margin 적용 상태로 power ECO | TO_SRAM −0.27 악화 | 미적용 |
| PT에서 insert_buffer | SPEF 연결 깨짐, BST −3.5 ~ −10 ns | ICC2에서 처리 |
| path_margin + LVT 단계적 허용 | CLK 0, LVT 410 | **채택** |

---

### Slide 44 · 최종 PT ECO 방법

![Slide 44](images/slide44.png)

| 순서 | 명령 | 목적 |
|---|---|---|
| 1 | `set_dont_touch [guide buffers]` | SRAM 가이드 버퍼(NBUFFX2_RVT) 보호 |
| 2 | `set_path_margin -setup -0.3 -to SRAM/A` | TO_SRAM이 ECO 우선순위를 뺏지 않게 함 |
| 3 | `set_dont_use *_LVT` → `fix_eco_timing` | RVT / HVT로 먼저 수정 |
| 4 | LVT 허용 → `fix_eco_timing` | 남은 위반만 LVT로 수정 |
| 5 | `reset_path_margin` | 실제 값 확인 |
| 6 | `fix_eco_drc -type max_transition` | transition 정리 |
| 7 | `write_changes` (func_WST) | ICC2 적용용 size_cell 스크립트 출력 |

---

### Slide 45 · ECO 내역

![Slide 45](images/slide45.png)

| 순서 | 도구 | 방법 | 결과 |
|---|---|---|---|
| eco (v4) | PT | route 후 최초 size_cell | CLK 0, LVT 410 |
| eco2 (v5) | PT | SDC 수정 후 size_cell 19개 | max_fanout 남음 |
| eco2 | ICC2 | add_buffer `fo_buf`(NBUFFX4_RVT), load 9개 분리 | fanout 0, CLK −0.09 |
| eco3 | ICC2 | net 재연결 4핀 | CLK 개선 |
| eco4 (v7) | PT | size_cell 24개 (RVT 9개, LVT 15개) | CLK 0, LVT 431 |

---

### Slide 46 · v7 size_cell 24개

![Slide 46](images/slide46.png)

| # | Instance → 변경 후 셀 | # | Instance → 변경 후 셀 |
|---|---|---|---|
| 1 | U234 → NOR2X2_RVT | 13 | ZBUF_312_inst_701 → NBUFFX8_LVT |
| 2 | U542 → NAND4X1_RVT | 14 | U196 → AND2X1_LVT |
| 3 | ZBUF_2_inst_1809 → NBUFFX2_RVT | 15 | ctmTdsLR_1_1648 → MUX21X2_LVT |
| 4 | U433 → INVX1_RVT | 16 | U289 → INVX1_LVT |
| 5 | ctmTdsLR_1_2521 → INVX2_RVT | 17 | U375 → OA21X1_LVT |
| 6 | U312 → XOR2X2_RVT | 18 | ctmTdsLR_1_1565 → XNOR2X1_LVT |
| 7 | ctmTdsLR_6_1675 → INVX4_RVT | 19 | U317 → OR2X1_LVT |
| 8 | U314 → INVX2_RVT | 20 | U181 → NOR2X0_LVT |
| 9 | fo_buf → NBUFFX16_LVT | 21 | ZBUF_2_inst_1474 → NBUFFX8_LVT |
| 10 | ctmTdsLR_1_2715 → XNOR2X2_LVT | 22 | ctmTdsLR_5_1674 → NAND2X0_LVT |
| 11 | ctmTdsLR_1_911 → AND3X1_LVT | 23 | U206 → XNOR2X1_LVT |
| 12 | ctmTdsLR_1_2471 → AND3X1_LVT | 24 | ctmTdsLR_1_1414 → INVX2_LVT |

대부분 DP_OP_19(ALU) 경로의 CLK 위반 수정용입니다.

---

### Slide 47 · 문제 3: fanout 버퍼 추가 후

![Slide 47](images/slide47.png)

| 문제 | 해결 |
|---|---|
| PT에서 fanout 수정 불가 | ICC2 `add_buffer`로 fo_buf 추가 |
| fo_buf가 row 밖에 배치 | `place_eco_cells -cells` |
| PG 미연결로 LVS short | `connect_pg_net -automatic` |
| CLK −0.09 (LVT + 버퍼 2단) | `disconnect_net` / `connect_net`으로 load 4핀 재연결 |
| 재연결 후 남은 CLK 위반 | v7 size_cell 24개 적용 |

---

## 6. ICV DRC & 최종 결과

### Slide 48 · 첫 ICV 결과

![Slide 48](images/slide48.png)

| Rule | M1.S.9 | M1.W.2.1 | M2.S.3.2 | M3.S.2 | VIA3.B.1 |
|---|---:|---:|---:|---:|---:|
| 첫 검사 errors | 3 | 16 | 337 | 3 | 96 |

fix_drc 내부 검사는 셀 GDS를 포함하지 않아 숫자가 달라지므로, `signoff_check_drc -check_all_runset_layers true`의 전체 검사 결과를 기준으로 수정하도록 `init_drc_error_db`를 설정했습니다.

---

### Slide 49 · 문제 4: M2.S.3.2 · M1.W.2.1

![Slide 49](images/slide49.png)

- M2: 0.3 µm PG strap 옆 신호선 간격 부족 → 해당 net에만 간격 규칙을 주고 재배선
- M1: Detailed 배선이 굵은 M1에 붙음 → 셀 이동 · flip

```tcl
create_routing_rule n36_sp -spacings {M2 0.15} ; set_routing_rule ; route_eco -reroute modified_nets_only
set_cell_location -coordinates {x y} -orientation R180
```

---

### Slide 50 · 문제 5: eco4 적용 후 short · DRC

![Slide 50](images/slide50.png)

| 현상 | 원인 | 해결 / 확인 |
|---|---|---|
| route_eco 후 DRC 9, LVS short 8 | legalize로 셀 이동(fo_buf 18.8 µm), 기존 배선과 겹침 | `route_detail -incremental true -initial_drc_from_input true` |
| ICV M1.S.9 4개, M2.S.3.2 2개 | 재배선으로 PG rail 근처 간격 부족 | `signoff_fix_drc` → `save_block` → 전체 재검사 |
| fo_buf 이동으로 타이밍 우려 | 18.8 µm 이동 | `report_timing`으로 CLK +0.06 확인 |

최종 `check_lvs` short 0, `check_routes` DRC 0.

---

### Slide 51 · 최종 ICV

![Slide 51](images/slide51.png)

| Rule | 개수 | 위치 |
|---|---:|---|
| M1.W.2.1 | 6 | SRAM 내부 (x 32.24 / 135.66) |
| M1.W.2.1 | 5 | NOR3 셀 내부, 신호 배선 없음 |
| VIA3.B.1 | 96 | SRAM bbox 내부 |

---

### Slide 52 · 최종 레이아웃 (eco4)

![Slide 52](images/slide52.png)

| CLK · Hold 위반 | TO_SRAM (waiver) | LVT | ICV (waiver만) |
|---:|---:|---:|---:|
| 0 | 6 | 431 (23.4%) | 107 |

---

### Slide 53 · 최종 타이밍

![Slide 53](images/slide53.png)

`report_qor`에서 Hold 위반 0, 남은 setup 위반은 TO_SRAM뿐이며 transition · capacitance 위반은 0입니다.

---

### Slide 54 · 최종 체크

![Slide 54](images/slide54.png)

DRC · LVS · PG 모두 0, legality 위반 0입니다 (ICC2 `check_routes` · `check_lvs` · PG 체크).

---

### Slide 55 · Formality: DC netlist ↔ eco4.v

![Slide 55](images/slide55.png)

```tcl
read_verilog -r risc_netlist.v    ;# reference
read_verilog -i eco4.v            ;# implementation
match
verify
```

**Verification SUCCEEDED** — 178 passing (BBPin 36 · Port 2 · DFF 140), failing 0, unmatched 0. CTS · 버퍼 · size_cell · 재연결 후에도 논리가 동일함을 확인했습니다.

---

### Slide 56 · Netlist 시뮬레이션 ① RTL · DC netlist

![Slide 56](images/slide56.png)

RTL과 DC netlist 모두 **PASS**, 168 ns에 종료합니다. DC netlist에서는 버스 Z 표시, `*_BAR` 포트, 분기 opcode 차이가 관측됩니다.

---

### Slide 57 · Netlist 시뮬레이션 ② eco4

![Slide 57](images/slide57.png)

| 항목 | RTL | DC netlist | eco4 (백엔드) |
|---|---|---|---|
| 결과 / 종료 | PASS / 168 ns | PASS / 168 ns | PASS / 118 ns (−5 cycle) |
| pc · instr 버스 | [15:0] 표시 | 미사용 비트 제거 → Z | Z ([4:1]만 남음) |
| 출력 포트 | pass, done | pass_BAR, done_BAR 추가 | pass_BAR |
| 분기 opcode | b (beq) | c (bne) | 9 → 2에서 종료 |
| X 구간 | 없음 | 없음 | zero_flag, SRAM A[5:0] |
| 원인 | 기준 | DC 최적화 (OPT-319 반전) | 이전 RTL 기반 (load_wait stall 없음) |

---

### Slide 58 · 결론

![Slide 58](images/slide58.png)

| 항목 | 결과 | 상태 |
|---|---|---|
| Setup (CLK) | 0 | PASS |
| Hold | 0 (+0.055) | PASS |
| max_tran / fanout / cap | 0 | PASS |
| LVT | 431 / 1839 (23.4%) | PASS |
| TO_SRAM | 6개, −0.24 | WAIVER |
| ICV | M1.W.2.1 11, VIA3.B.1 96 | WAIVER |
| FM | 178 passing | PASS |

**배운 점**
- SS 기준 합성으로 위반을 초기에 발견
- 위반이 언제 시작됐는지 보면 원인이 보임 (TO_SRAM은 Place부터)
- PT는 sizing, 연결 변경은 ICC2에서
- ICV는 전체 레이어 검사 → fix → 저장 → 재검사 순서
- TO_SRAM은 RTL 단계 파이프라인 수정이 필요

---

[← 메인으로](../README.md)
