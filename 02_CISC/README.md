# Session 2. 8-bit CISC Processor (논리합성 · 공정 비교 · P&R Signoff)

[← 메인으로](../README.md)

> ⏱ clk 1.4 ns (≈ 714 MHz) · 🧪 32nm SAED (HVT / RVT / LVT) · 180nm TSMC (단일 Vth) · 🔁 P&R 3버전 (OFF / ON / SS)
> 🧰 VCS / Design Compiler / Formality / IC Compiler II / StarRC / PrimeTime (DMSA)

8-bit CISC 프로세서를 **RTL 분석 · 시뮬레이션 → DC 합성(32nm / 180nm 비교) → Formality · Netlist Simulation**까지 확인하고, SAED32에서 **ICC2 P&R → StarRC → PrimeTime DMSA → ECO**를 OFF · ON · SS 세 버전으로 진행했습니다. 세 버전 모두 **tt/ff reg→reg 0, hold clean, LVT 25.99% 이하** 조건을 만족했고(reg→out 제외), ss 코너의 setup 위반은 남았습니다.

**목차**
1. [RTL · Synthesis · 검증](#1-rtl--synthesis--검증) (Slide 3 ~ 15)
2. [P&R 설계 조건](#2-pr-설계-조건) (Slide 16 ~ 19)
3. [OFF 버전](#3-off-버전) (Slide 20 ~ 33)
4. [ON 버전](#4-on-버전) (Slide 34 ~ 45)
5. [SS 버전](#5-ss-버전) (Slide 46 ~ 66)
6. [결론](#6-결론) (Slide 67 ~ 73)

### 📌 Key Results

| 항목 | 결과 |
|---|---|
| 합성 Timing @ 1.4 ns | 32nm **+0.0003 ns MET** · 180nm **−0.639 ns VIOLATED** (clk) |
| 32nm → 180nm 비교 | Cell area 2,352.36 → 29,327.56 µm² (**× 12.5**) · Total power 1.223 → 100.37 mW (**× 82**) |
| Formality (RTL ↔ 합성 netlist) | 32nm **198 / 198**, 180nm **248 / 248** SUCCEEDED |
| PT Signoff (tt/ff) | 세 버전 모두 reg→reg setup **0**, hold **clean** (reg→out 제외) |
| PT Signoff (ss0p7 reg→reg) | ON(PBA) −1.87 ns / 120개 → SS(GBA) **−1.23 ns** / 125개 (미충족) |
| PT Signoff (ss0p95 reg→reg) | ON(PBA) −0.08 ns / 38개 → SS(GBA) **−0.07 ns** / 34개 (미충족) |
| LVT 비율 (셀 개수) | OFF 25.91% · ON 25.92% · SS 25.79% (조건 25.99% 이하) |
| OFF 최종 블록 | SHFILL 517개 filler 삽입, ICC2 DRC · LVS · legality · PG clean |

---

### Slide 1 · 표지

![Slide 1](images/slide01.png)

**CISC 프로세서 논리합성 및 공정별 비교 분석** — 32nm SAED · 180nm TSMC · Synopsys VCS / Design Compiler

---

### Slide 2 · 목차

![Slide 2](images/slide02.png)

| 단계 | 내용 (원본 쪽 번호) |
|---|---|
| RTL 설계 | cisc.v 분석(03), Testbench 해석(04) |
| Simulation | VCS 시뮬레이션 파형 분석(05) |
| Synthesis | Setup 32nm(06) / 180nm(07), Flow TCL 32nm(08) / 180nm(09) |
| 결과 분석 | Synthesis 결과 32nm(10) / 180nm(11), 공정 비교(14) |
| 검증 · Debug | Formality(12), RTL vs Netlist Simulation(13), Critical Issue Tracking(15) |

---

## 1. RTL · Synthesis · 검증

### Slide 3 · cisc.v 분석

![Slide 3](images/slide03.png)

8-bit CISC 프로세서 — 4-모듈 계층 구조 · 32×8 메모리 · 8종 명령어 (`IR[7:5]` op · `IR[4:0]` addr)

- **모듈**: `clk_gen`(clk → p_clk / n_clk), `top_mc`(MC: ACC, ALU, IR, MDR, PC, FSM, MUX, BUF), `bidir`(양방향 버퍼, `bidir_core2`), `memory`
- **메모리**: `0x00–0x0D` 프로그램(ROM), `0x1A–0x1F` 변수 6종(R/W)
- **FSM 4 T-state**: Fetch → Decode → Exec 1 → Exec 2 (reset state `3'b100`)
- **이중 클럭 구동**: MC는 상승 에지, memory는 하강 에지에서 동작해 한 클럭 주기 안에 주소 → 데이터 응답이 완결
- **내장 프로그램**: 피보나치 수열 계산 — xn ← xn + xn₁ 10회 반복 후 HALT, 최종값 144

| Opcode | 명령 | 동작 |
|---|---|---|
| 000 | HALT | 실행 정지 |
| 001 | SKZ | Zero flag=1이면 다음 명령 skip |
| 010 | ADD | acc ← acc + M[addr] |
| 011 | AND | acc ← acc & M[addr] |
| 100 | XOR | acc ← acc ^ M[addr] |
| 101 | LOAD | acc ← M[addr] |
| 110 | STORE | M[addr] ← acc |
| 111 | JUMP | PC ← addr |

---

### Slide 4 · Testbench 해석

![Slide 4](images/slide04.png)

`tb_cisc` — 100 MHz 클럭 · 1 µs 시뮬레이션 + `con_log` 단위 검증 TB

```verilog
always #5 clk = ~clk;
initial begin
  VDD = 1'b1; VSS = 1'b0; clk = 0;
  reset = 1;
  #15;
  reset = 0;
  #1000;
end
```

1. **클럭 생성**: 주기 10 ns, 100 MHz
2. **리셋**: 15 ns 유지 후 해제, 이후 1,000 ns 자유 실행
3. **관측 포트 4종**: `mem_data_in / out`, `mem_data1 / 2`
4. **단위 검증 TB**: `con_log_tb`에서 op · pstate 조합을 직접 인가해 제어신호(rd / wr / ld_*)를 FSM 단독으로 검증

---

### Slide 5 · VCS 시뮬레이션 파형 분석

![Slide 5](images/slide05.png)

`tb_cisc` 1,000 ns 실행. reset 해제 후 4 T-state 사이클이 반복되며, op 순환(LOAD · ADD · STORE …)과 rd/wr · ld_* 제어 펄스가 프로그램 루프와 일치합니다.

- acc: 55 → 89 → **144** — 피보나치 최종값 도달
- n=10에서 XOR 결과 0 → zero flag ↑ → SKZ가 JUMP를 skip
- 이후 HALT 루프 진입 — PC 고정, 연산 종료 상태 유지

---

### Slide 6 · Setup (32nm SAED)

![Slide 6](images/slide06.png)

`common_setup.tcl` + `cisc.con`

- 타겟 `.db` **21개** (HVT · RVT · LVT × 7, ulvl · dlvl 레벨시프터 + pg 파워게이팅 포함)
- TT · 125 °C, 0.78 V / 1.05 V 코너 (NLDM)
- 1P9M · 라우팅 M1–M4 · TLUplus Cmax / Cmin (Star-RCXT)

| 설계 제약 | 값 |
|---|---|
| Clock period | 1.4 ns (≈ 714 MHz) |
| Clock latency | source 0.1 · network 0.15 ns |
| Uncertainty | setup 0.04 · hold 0.02 ns |
| Transition (max) | 0.14 ns |
| Output delay | max 0.5 · min −0.02 ns @ `mem_*` |
| Output load | `MUX41X1_HVT/A1` × 6 |
| Fanout / Cap | max 40 / 5 |
| Multi-Vth | LVT ≤ 28 % (hard) |
| dont_use | `*/FADD*` |

---

### Slide 7 · Setup (180nm TSMC)

![Slide 7](images/slide07.png)

`common_setup.tcl` + `cisc_180.con`

- 타겟 `.db` **6개** — 단일 Vth · 6코너 (tc · bc · lt · wc · ml · wcl), `tcb018g3d3` (TSMC 0.18 µm G 표준셀)
- 6LM · 라우팅 M1–M6 · TLUplus typical 단일 코너 (max = min)

| 설계 제약 | 값 |
|---|---|
| Clock period | 1.4 ns (≈ 714 MHz) |
| Clock latency | source 0.1 · network 0.15 ns |
| Uncertainty | setup 0.04 · hold 0.02 ns |
| Input delay | reset: max 0.4 · min 0.02 ns |
| Output delay | max 0.5 · min −0.02 ns @ `mem_*` |
| Driving cell | `BUFFD2` (clk 제외 전체 입력) |
| Output load | 0.035244 pF @ `mem_*` |
| Multicycle | `mem_*`: setup 2 · hold 1 |
| Fanout / Cap | max 40 / 5 |

---

### Slide 8 · Flow TCL (32nm)

![Slide 8](images/slide08.png)

RTL 로드 → 사전 점검 → 제약 적용 → 경로 그룹핑 → 합성 2-pass → 리포트 → 결과 출력

```tcl
set_app_var compile_ultra_ungroup_dw false
set_auto_disable_drc_nets -on_clock_network true

group_path -name INPUTS -from [all_inputs]
group_path -name OUTPUTS -to [all_outputs] -weight 2
group_path -name COMBO -from [all_inputs] -to [all_outputs]
group_path -name clk -weight 8 -critical_range 0.14
set_cost_priority -delay

compile_ultra -retime -no_autoungroup -timing_high_effort_script
compile_ultra -incremental -no_autoungroup
```

---

### Slide 9 · Flow TCL (180nm)

![Slide 9](images/slide09.png)

동일 RTL `cisc.v`에 180nm 라이브러리 · 제약을 적용했습니다. clk 그룹은 weight 7 · critical_range 0.2, OUTPUTS는 weight 0.1(32nm: 2)이며 incremental 패스에도 high-effort를 적용했습니다.

```tcl
set_auto_disable_drc_nets -on_clock_network true
set_app_var compile_register_replication_across_hierarchy true

group_path -name clk -critical_range 0.2 -weight 7
group_path -name INPUTS -from [all_inputs] -weight 1
group_path -name OUTPUTS -to [all_outputs] -weight 0.1
group_path -name COMBO -from [all_inputs] -to [all_outputs] \
      -weight 1

compile_ultra -retime -no_autoungroup -timing_high_effort_script
compile_ultra -incremental -no_autoungroup \
        -timing_high_effort_script
```

---

### Slide 10 · Synthesis 결과 (32nm SAED)

![Slide 10](images/slide10.png)

7회 반복 합성

| Run | 적용 변경 | Worst slack | Viol · Cost | Area (µm²) | Power (µW) |
|---|---|---|---|---|---|
| R1 | Baseline — group_path 적용 전 | −0.293 | 19 · −20.6 | 2,995.98 | 968.1 |
| R2 | fix_multiple_port_nets 시도 → 버퍼 제거 | −0.058 | 24 · −37.6 | 2,707.14 | 1,679.8 |
| R3 | group_path 적용 · compile_ultra_ungroup_dw false | −0.011 | 16 · −16.3 | 2,747.55 | 1,737.5 |
| R4 | set_auto_disable_drc_nets (clk network) | −0.115 | 20 · −38.0 | 2,815.15 | 1,285.2 |
| R5 | set_max_delay 시도 → 제거 (백엔드 금지) | +0.0002 | 11 · −17.5 | 2,870.81 | 1,635.2 |
| R6 | set_cost_priority -delay | +0.0002 | 9 · −9.4 | 2,858.10 | 1,514.4 |
| **R7** | **최종 구성** | **+0.0003** | **1 · −0.5** | **2,352.36** | **1,223.1** |

최종(Run 7): Worst slack **+0.0003 ns MET**(전 그룹) · Cell area 2,352.36 µm²(R1 대비 −21.5 %) · Total power 1,223.06 µW · Vth H/S/L 35.9 / 42.1 / 22.0 % (LVT ≤28% MET)

---

### Slide 11 · Synthesis 결과 (180nm TSMC)

![Slide 11](images/slide11.png)

6회 반복 합성 — clk 그룹 슬랙 미충족 지속 · constraint 위반 0

| Run | 적용 변경 | Worst slack | Viol · Cost | Area (µm²) | Power (mW) |
|---|---|---|---|---|---|
| R1 | 초반 — Baseline | +0.260 | 0 · — | 16,251.38 | 47.23 |
| R2 | set_max_delay 시도 → 바로 제거 | −0.630 | 0 · — | 29,358.61 | 106.91 |
| R3 | fix_multiple_port_nets 시도 → 버퍼 제거 | −0.642 | 0 · — | 28,856.22 | 99.96 |
| R4 | compile_ultra_ungroup_dw false 추가 | −0.632 | 0 · — | 28,966.29 | 97.42 |
| R5 | set_auto_disable_drc_nets (clk network) 추가 | −0.871 | 0 · — | 27,272.85 | 91.54 |
| **R6** | **최종 구성** | **−0.639** | **0 · —** | **29,327.56** | **100.37** |

최종(Run 6): clk slack **−0.639 ns VIOLATED** · in · out slack +0.007 · +0.357 ns MET

---

### Slide 12 · Formality 등가성 검증

![Slide 12](images/slide12.png)

| netlist | 결과 | Port | DFF | BBPin |
|---|---|---|---|---|
| 32nm | SUCCEEDED 198 / 198 equivalent | 32 | 106 | 60 |
| 180nm | SUCCEEDED 248 / 248 equivalent | 32 | 103 | 113 |

두 경우 모두 Failing 0입니다.

---

### Slide 13 · RTL vs Netlist Simulation 비교

![Slide 13](images/slide13.png)

동일한 `tb_cisc`로 비교했습니다.

- 동일 구간 진행 일치 — acc 55 → 89 → **144** 도달 후 HALT, 게이트 레벨에서도 기능 결과 동일
- Gate-Level Cell Delay에 의해 초기 전이 지연 발생

---

### Slide 14 · 32nm vs 180nm 공정 비교

![Slide 14](images/slide14.png)

| 항목 | 32nm SAED | 180nm TSMC |
|---|---|---|
| Clock 스펙 | 1.4 ns (≈ 714 MHz) | 동일 — 1.4 ns |
| Worst slack (최종) | +0.0003 ns MET | −0.639 ns VIOLATED (clk) |
| 슬랙 환산 달성 주기 | 1.4 ns | ≈ 2.04 ns (≈ 490 MHz) |
| Cell area | 2,352.36 µm² | 29,327.56 µm² (× 12.5) |
| Total power | 1.223 mW | 100.37 mW (× 82) |
| 라이브러리 | 3-Vth 21개 · LVT ≤ 28 % | 단일 Vth · 6코너 |
| 라우팅 / 기생 | M1–M4 (1P9M) · Cmax/Cmin | M1–M6 (6LM) · typical 단일 |
| 반복 합성 | 7회 — 수렴 (위반 19 → 1) | 6회 — clk 미수렴 |

**결론** — 공정 미세화(180 → 32 nm)로 동일 기능 · 동일 스펙에서 타이밍 확보와 면적 1/12 · 전력 1/82 절감. 180nm은 1.4 ns 목표에 물리적 한계.

---

### Slide 15 · 해결 과정 (Critical Issue Tracking)

![Slide 15](images/slide15.png)

32nm 수렴 과정에서 검색으로 찾은 timing exception 두 건이 역효과를 냈습니다.

1. **증상**: 반복 합성에도 clk 그룹 slack 음수 지속 (R4 기준 −0.115 ns)
2. **시도**: 인터넷 검색으로 찾은 두 명령을 함께 적용
3. **역효과**: 오히려 클럭 타이밍이 잡히지 않음
4. **해결**: 두 명령 모두 제거 → 직후 런(R5)에서 clk +0.0002 ns MET, 이후 R6 · R7까지 전 그룹 충족 유지

```tcl
# 제거된 timing exception 2건
set_ideal_network [get_ports reset]
set_max_delay … [all_outputs]
```

| 명령 | 의미 |
|---|---|
| `set_ideal_network` | 대상 net을 ideal 처리 — 지연 · 전이 무시, 버퍼 삽입과 DRC 수정에서 제외. 연결된 로직을 따라 전파됨 |
| `set_max_delay` | 클럭과 무관한 절대 지연 exception — 클럭 기반 setup 체크를 override. 백엔드 handoff에는 금지 |

---

## 2. P&R 설계 조건

### Slide 16 · CISC P&R Signoff 결과 보고

![Slide 16](images/slide16.png)

ICC2 · StarRC · PrimeTime DMSA — **OFF · ON · SS 세 버전의 진행 과정과 오류 해결** (SAED32 · clk 1.4 ns · 6 scenarios · LVT ≤ 25.99%)

---

### Slide 17 · P&R 목차

![Slide 17](images/slide17.png)

| 00 | 01 | 02 | 03 | 04 |
|---|---|---|---|---|
| 설계 조건과 세 버전 | OFF 버전: ss 제외 tt/ff 4개 시나리오 · filler 완성본 | ON 버전: 6개 시나리오 모두 active · PBA signoff | SS 버전: ss만 active + CCD · 오류와 해결 중심 | 결론 |

---

### Slide 18 · 세 버전 모두 같은 조건

![Slide 18](images/slide18.png)

| 항목 | 조건 |
|---|---|
| LVT 비율 | 셀 개수 기준 25.99% 이하 (`vth.tcl`로 확인) |
| 추출 (StarRC) | ss0p7v125c Cmax · ff1p16vn40c Cmin 2코너 |
| Signoff (PT DMSA) | 시나리오별 setup / hold 검증 |
| Timing 판정 | tt/ff reg→reg setup 0, hold clean (reg→out 제외) |
| ICC2 report | DRC · LVS · legality · PG 모두 clean |

clk 1.4 ns · clk′ = inverter 반주기 (0.7 ns) · SAED32 HVT / RVT / LVT

---

### Slide 19 · 차이는 켜 둔 시나리오와 CCD

![Slide 19](images/slide19.png)

| 버전 | active 시나리오 | CCD | 최종 블록 |
|---|---|---|---|
| OFF | tt/ff 4개 (ss 제외) | off | `route_eco_final_filler` |
| ON | 6개 모두 | off | `route_on_skew` |
| SS | ss0p7 · ss0p95 2개 | on | `ss2_route_eco3` |

흐름: ICC2 P&R → StarRC → PT DMSA → ECO → ICC2 재적용 · check

---

## 3. OFF 버전

### Slide 20 · PART 01 · OFF 버전

![Slide 20](images/slide20.png)

ss 시나리오를 끄고 tt/ff 4개로 진행, useful skew와 Vt 교체로 마무리했습니다.
`off_placement.nlib` · powerplan → placement → clock_opt → `route_eco_final_filler`

---

### Slide 21 · tt/ff 4개만 active, CCD는 X

![Slide 21](images/slide21.png)

- **active**: ff0p85 · ff1p16 (hold), tt0p78 · tt1p05 (setup)
- **inactive**: ss0p7 · ss0p95
- `report_scenarios`로 시나리오별 상태 확인, place_opt / clock_opt / route_opt의 `enable_ccd`는 모두 false

---

### Slide 22 · L자형 die 위에 ring과 mesh 진행

![Slide 22](images/slide22.png)

| 명령어 | 값 |
|---|---|
| report_utilization | 0.9388 |
| check_pg_connectivity | floating 0 |
| check_pg_drc | No errors |
| check_pg_missing_vias | VDD / VSS 0 |

- `initialize_floorplan -control_type die` — L자형 boundary와 core offset 10 지정
- `place_pins -ports …` — I/O 핀을 M3/M4에만 배치
- `compile_pg` · `create_pg_vias` — ring · mesh 생성 후 M4~M1을 via로 연결

---

### Slide 23 · PG 연결과 via 모두 0

![Slide 23](images/slide23.png)

`check_pg_connectivity`, `report_utilization`(0.9388), `check_pg_drc`(No errors), `check_pg_missing_vias`(0) 리포트입니다.

---

### Slide 24 · LVT 24.76%, congestion 0.07%로 배치

![Slide 24](images/slide24.png)

- `set_multi_vth_constraint` — place_opt가 LVT를 25% 안에서만 쓰게 제한
- `place_opt` — 배치와 timing 최적화를 한 번에 수행
- Vt 구성(836셀): HVT 285 (34.09%) · LVT 207 (24.76%) · RVT 344 (41.15%)

---

### Slide 25 · tt0p78 −0.042만 남고 hold는 0

![Slide 25](images/slide25.png)

| 항목 | 값 |
|---|---|
| tt0p78 setup | −0.042 / 25개 |
| tt1p05 setup | +0.019 |
| ff hold | 0 |
| max trans / cap | 0 |
| utilization | 0.9352 |

---

### Slide 26 · clock tree 4단, skew 0.06~0.10

![Slide 26](images/slide26.png)

| 항목 | 값 |
|---|---|
| sink | 134 |
| level | 4 |
| repeater | 7 |
| skew | 0.06~0.10 |

`clock_opt` — CTS와 clock 배선, 이후 timing 보정

---

### Slide 27 · 남은 위반은 OUTPUTS(reg→out)

![Slide 27](images/slide27.png)

`report_constraints -all_violators -scenarios [all_scenarios]` 결과, endpoint가 전부 output port(`mem_data_in` · `mem_data2`)인 reg→out 경로라 체크 대상이 아니라고 판단했습니다. tt0p78 WNS / TNS는 이 경로 때문에 불가피하게 남습니다.

---

### Slide 28 · CTS 이후 물리 check 모두 clean

![Slide 28](images/slide28.png)

| 명령어 | 값 |
|---|---|
| check_legality | succeeded |
| check_routes | DRC 0 · open 0 |
| report_utilization | 0.9500 |
| check_pg_connectivity | floating 0 (powerplan과 동일) |
| check_pg_drc | No errors (powerplan과 동일) |
| check_pg_missing_vias | 0 (powerplan과 동일) |
| check_lvs | short · open · floating 0 |

---

### Slide 29 · Vt 교체만으로 부족해 clock skew를 썼다

![Slide 29](images/slide29.png)

| 문제 | 원인 | 해결 |
|---|---|---|
| tt0p78 reg→reg 위반이 남음 | clk→clk′ 반주기(0.7 ns) mem 경로 | 캡처 flop CLK에 `NBUFFX2_RVT` 추가 (useful skew) |
| flop 24개의 clock이 늦음 | 클럭 버퍼 구동력 부족 | NBUFFX4 → NBUFFX8로 키움 |
| GBA 결과가 과하게 비관적 | 경로 무관 최악 slew 적용 | PBA(path) route_opt로 재계산, HVT→RVT 6개 |
| LVT 25% 제한에 걸림 | multi_vth 제약 25% | 조건 한도 25.99%까지 허용, RVT→LVT 3개 |

```tcl
insert_buffer <flop>/CLK NBUFFX2_RVT    ;# 캡처 clock을 늦춰 setup 여유 확보
time.pba_optimization_mode path         ;# 실제 경로 기준으로 timing 재계산
```

---

### Slide 30 · 단계별 ECO 변경 내역

![Slide 30](images/slide30.png)

| 단계 | 블록 | Vt 교체 | 크기 키움 | 버퍼 추가 |
|---|---|---|---|---|
| pt_eco_B / pwr_pba / pwr_lvt | pt_eco2 · pt_eco3 | size_cell 12 / 19 / 24 | – | – |
| pt_eco_skew | pt_eco3 | – | – | 클럭 10 |
| ① PT ECO | route_eco6 | 8 + flop 3 | – | 클럭 5 |
| ② DMSA 자동 ECO | – | 1 | – | – |
| ③ PBA route_opt | route_eco_pba | HVT→RVT 6 | – | – |
| ④ ICC2 수작업 | route_eco_clk~3 | HVT→RVT 2 | 3 + 클럭 X8 | 클럭 1 |
| ⑤ LVT 25.99% 허용 | route_eco_lvt25_99 | RVT→LVT 3 | – | – |
| ⑥ 최종 PT ECO | route_eco_final | 7 | – | – |
| ⑦ filler | route_eco_final_filler | – | – | SHFILL 517 |

결과: LVT 213 (25.00%) → **221 (25.91%)** · 셀 852 → 853 (flag_reg 클럭 버퍼)

---

### Slide 31 · filler까지 채운 route_eco_final_filler

![Slide 31](images/slide31.png)

cell area (netlist) **2497.98**, physical 포함 **2629.37**. physical 포함 면적이 core 전체(2629.37)와 같아, SHFILL 517개가 빈 site를 모두 채웠습니다.

```tcl
create_stdcell_fillers -lib_cells SHFILL*_RVT   ;# N-well · rail 연속성 확보
connect_pg_net -automatic                       ;# filler의 PG 핀을 VDD/VSS에 연결
```

---

### Slide 32 · ECO 후에도 ICC2 report clean

![Slide 32](images/slide32.png)

| 명령어 | 값 |
|---|---|
| check_routes | DRC 0 · open 0 (cts와 동일) |
| connect_pg_net -automatic | VDD/VSS 1370/1370, 변경 0 |
| check_legality | succeeded (cts와 동일) |
| check_pg_drc | No errors (powerplan과 동일) |
| check_pg_missing_vias | 0 (powerplan과 동일) |
| check_lvs | short · open 0 (cts와 동일) |
| report_qor -summary | tt0p78 −0.049 / 17개 (reg→out), ff hold 0 (cts와 동일) |
| report_clock_qor | level 4 · repeater 7 (cts와 동일) |

---

### Slide 33 · tt/ff reg→reg 0, hold clean, LVT 25.91%

![Slide 33](images/slide33.png)

| 시나리오 | reg→reg setup | reg→out setup | hold |
|---|---|---|---|
| tt0p78v125c | 0 | −0.12 (16) | clean |
| tt1p05vn40c | 0 | −0.01 (4) | clean |
| ff0p85v125c | 0 | −0.02 (13) | clean |
| ff1p16vn40c | 0 | 0 | clean |

Vt 비율(`vth.tcl`): LVT 25.91% · RVT 41.15% · HVT 32.94%. `remote_execute -verbose {report_global_timing}`으로 시나리오별 reg→reg / reg→out을 나눠 확인했습니다.

---

## 4. ON 버전

### Slide 34 · PART 02 · ON 버전

![Slide 34](images/slide34.png)

6개 시나리오를 모두 켜고 진행, PBA signoff로 tt/ff를 마무리했습니다.
`on_placement.nlib` · powerplan → placement → clock_opt → `route_on_rvt` → `route_on_skew`

---

### Slide 35 · floorplan · PG는 OFF와 동일, 6개 모두 active

![Slide 35](images/slide35.png)

- **OFF와 같은 것**: die · pin · ring · mesh · via
- **OFF와 다른 것**: ss0p7 · ss0p95까지 active (CCD는 OFF와 같이 off)

---

### Slide 36 · LVT 24.76%, congestion 0%

![Slide 36](images/slide36.png)

Vt 구성(840셀): HVT 273 (32.50%) · LVT 208 (24.76%) · RVT 359 (42.74%). 6개 시나리오를 동시에 맞추느라 셀이 몰렸지만 overflow는 0으로 배선 여유가 충분합니다.

---

### Slide 37 · ss · tt 모두 −0.03 수준, hold는 0

![Slide 37](images/slide37.png)

| 시나리오 | WNS / NVE |
|---|---|
| ss0p7 | −0.033 / 27 |
| ss0p95 | −0.009 / 6 |
| tt0p78 | −0.034 / 26 |
| tt1p05 | +0.031 |
| ff hold | 0 |

---

### Slide 38 · clock tree 3단, repeater 8개

![Slide 38](images/slide38.png)

| 항목 | 값 |
|---|---|
| sink | 134 |
| level | 3 |
| repeater | 8 |
| latency | 0.06~0.11 |

OFF(4단 · 7개)보다 한 단 얕습니다.

---

### Slide 39 · mem_data2_reg −0.03과 OUTPUTS

![Slide 39](images/slide39.png)

**판단**: clk 그룹은 clk→clk′ 반주기 경로(`mem_data2_reg`)로 PT ECO에서 처리합니다. 나머지는 output port(reg→out)라 체크 대상이 아닙니다.

---

### Slide 40 · CTS 이후 물리 check 모두 clean

![Slide 40](images/slide40.png)

| 명령어 | 값 |
|---|---|
| check_legality | succeeded |
| check_routes | DRC 0 · open 0 |
| report_utilization | 0.9320 |
| check_pg_connectivity | floating 0 |
| check_pg_drc | No errors |
| check_pg_missing_vias | 0 |
| check_lvs | short · open · floating 0 |

---

### Slide 41 · tt/ff는 맞췄지만 ss는 끝까지 못 고침

![Slide 41](images/slide41.png)

| 문제 | 원인 | 해결 |
|---|---|---|
| GBA 결과가 비관적 | 경로와 무관한 최악 slew 적용 | PBA(path)로 재계산해 signoff |
| clk→clk′ mem 경로 −0.03 | 반주기 0.7 ns 경로 | PT ECO: RVT 교체 65 → skew 버퍼 1 |
| ss0p7 −1.87 · ss0p95 −0.08 | ss0p7 데이터 경로가 주기 1.4 ns를 크게 넘음 | 6개를 같이 맞추는 한 한계 → SS 버전을 따로 진행 |

```tcl
report_global_timing -pba_mode path    ;# 실제 경로 기준으로 시나리오별 위반 확인
write_changes -format icc2tcl          ;# PT 변경을 ICC2에서 source할 파일로 저장
```

---

### Slide 42 · 두 번의 PT ECO로 마무리

![Slide 42](images/slide42.png)

| ECO 파일 | 적용 블록 | size_cell | 버퍼 추가 |
|---|---|---|---|
| pt_eco_on_rvt.tcl | route_on_rvt | 65 | 0 |
| pt_eco_on_skew.tcl | route_on_skew | 4 | 1 (useful skew) |

- **rvt 단계**: 느린 HVT를 RVT로 바꿔 tt/ff 경로를 정리
- **skew 단계**: 남은 clk→clk′ 경로에 클럭 버퍼 1개로 여유 확보
- `vth.tcl`: LVT **25.92%**

---

### Slide 43 · ECO를 적용한 route_on_skew

![Slide 43](images/slide43.png)

PT에서 만든 ECO 파일을 ICC2에 source한 뒤 배치와 배선을 다시 정리했습니다.

```tcl
source pt_eco_on_skew.tcl                               ;# size_cell · 버퍼 반영
legalize_placement -incremental                         ;# 바뀐 셀의 겹침 정리
route_eco -reroute modified_nets_first_then_others      ;# 바뀐 net만 먼저 다시 배선
```

---

### Slide 44 · 남은 setup은 각 16개, 모두 reg→out

![Slide 44](images/slide44.png)

| 명령어 | 값 |
|---|---|
| check_routes | DRC 0 · open 0 (cts와 동일) |
| connect_pg_net -automatic | 841/841, 변경 0 |
| check_legality | succeeded (cts와 동일) |
| check_pg_drc | No errors (cts와 동일) |
| check_pg_missing_vias | 0 (cts와 동일) |
| check_lvs | 0 (cts와 동일) |
| report_qor -summary | ss0p7 · tt0p78 −0.10, ss0p95 −0.07 (각 16개, reg→out) · ff hold 0 |
| report_clock_qor | level 4 · repeater 8 |

---

### Slide 45 · tt/ff 0, hold clean, ss는 남았다

![Slide 45](images/slide45.png)

`report_global_timing -pba_mode path`

| 시나리오 | reg→reg setup | reg→out setup | hold |
|---|---|---|---|
| tt0p78v125c | 0 | −0.19 (16) | clean |
| tt1p05vn40c | 0 | −0.06 (16) | clean |
| ff0p85v125c | 0 | −0.07 (16) | clean |
| ff1p16vn40c | 0 | 0 | clean |
| ss0p95vn40c | −0.08 (38) · TNS −1.68 | −0.21 | clean |
| ss0p7v125c | −1.87 (120) · TNS −80.96 | −0.72 | clean |

LVT 25.92%. ss 위반을 줄이기 위해 ss만 켠 SS 버전을 새로 진행했습니다.

---

## 5. SS 버전

### Slide 46 · PART 03 · SS 버전

![Slide 46](images/slide46.png)

ss 시나리오만 켜고 CCD로 ss timing을 줄이는 데 집중했습니다.
`ss.nlib` · ss2_powerplan → ss2_place → ss2_cts → ss2_route2 → ss2_route_eco3

---

### Slide 47 · ON 결과에서 ss 위반이 남아 별도 버전으로 진행

![Slide 47](images/slide47.png)

| 구분 | 내용 |
|---|---|
| 배경 | ON은 tt/ff reg→reg 0을 맞췄지만, PT에서 ss0p7 −1.87(120개), ss0p95 −0.08(38개)이 남음 |
| 방법 | ss0p7 · ss0p95만 active로 두고 CCD를 켠 상태에서 floorplan부터 route까지 다시 진행 |
| 목표 | tt/ff는 PT signoff와 ECO로 조건 유지, ICC2 최적화는 ss timing 개선에 집중 |

---

### Slide 48 · ss 2개만 active, CCD on

![Slide 48](images/slide48.png)

| 시나리오 | active | setup | hold |
|---|---|---|---|
| func_ss_0p7_125 | true | true | false |
| func_ss_0p95_m40 | true | true | false |
| func_tt_0p78_125 | false | true | false |
| func_tt_1p05_125 | false | true | false |
| func_ff_0p85_125 | false | false | true |
| func_ff_1p16_m40 | false | false | true |

```tcl
set_app_options -name place_opt.flow.enable_ccd -value true   ;# clock_opt / route_opt 동일
set_scenario_status func_ss_0p7_125 -active true              ;# ss만 최적화 대상으로 지정
set_threshold_voltage_group_type -type low_vt saed32cell_lvt  ;# LVT 그룹을 알려줘야 25% 제한이 동작
```

---

### Slide 49 · 오류 1 · process 번호 오류로 ss를 엉뚱한 전압에서 계산

![Slide 49](images/slide49.png)

- **문제**: `report_pvt`에서 PVT-030 mismatch. ss0p7은 0.78 V, ff1p16은 1.05 V로 계산됨
- **원인**: 코너별 `set_process_number`를 잘못 넣어 라이브러리와 PVT가 맞지 않음
- **해결**: tt 1.0 · ss 0.99 · ff 1.01로 수정 → no mismatch, `design_setup_pvt`부터 다시 진행

```tcl
current_corner ss0p7v125c ; set_process_number 0.99
report_pvt    ;# 모든 코너가 "no PVT mismatches"인지 확인
```

---

### Slide 50 · 셀 배치 전 PG만 깔린 ss2_powerplan

![Slide 50](images/slide50.png)

| 명령어 | 값 |
|---|---|
| report_utilization | 0.8946 |
| check_pg_connectivity | wire · via floating 0 |
| check_pg_drc | No errors |
| check_pg_missing_vias | VDD / VSS 0 |

floating std cell 814는 정상입니다. 셀이 아직 배치 전이라 M1 rail에 붙지 않았고, place 이후 0이 됩니다.

---

### Slide 51 · 오류 2 · PG 순서와 via 누락 해결

![Slide 51](images/slide51.png)

| 오류 | 원인 | 해결 |
|---|---|---|
| PGR-037 core area 없음 | floorplan 전에 PG 생성 시도 | `initialize_floorplan` 먼저 실행 |
| PG floating wire | M4→M1 via 미생성 | `create_pg_vias`로 층간 연결 |

```tcl
create_pg_vias -nets {VDD VSS} -from_layers M4 -to_layers M1
check_pg_connectivity    ;# floating wire · via가 0인지 확인
```

---

### Slide 52 · 오류 3 · LVT 38.95% → 24.97%로 제한 해결

![Slide 52](images/slide52.png)

첫 `place_opt` 후 LVT 38.95% → "No multi-Vth libcells found", 25% 제약 무시 → Vt 그룹 지정 후 powerplan부터 재실행했습니다. 재실행 결과 LVT 210 / 841 (24.97%), congestion 0.19%입니다.

---

### Slide 53 · 12단 2.68 ns 경로, 주기는 1.4 ns

![Slide 53](images/slide53.png)

| 항목 | 값 |
|---|---|
| ss0p7 | −1.218 / 137 |
| ss0p95 | −0.120 / 31 |
| util | 0.9401 |

경로 자체가 주기의 2배라 이 단계부터 ss0p7은 0이 될 수 없는 구조였습니다.

---

### Slide 54 · SS 최종 check · DRC · LVS · legality · PG 모두 clean

![Slide 54](images/slide54.png)

| 명령어 | 값 |
|---|---|
| check_routes | DRC 0 · open 0 (cts의 open 4 해소) |
| check_legality | succeeded (cts와 동일) |
| check_pg_drc | No errors (floorplan과 동일) |
| check_pg_missing_vias | 0 (floorplan과 동일) |
| check_lvs | short · open · floating 0 (cts의 20/20 해소) |
| report_clock_qor | level 3 · repeater 3 · skew ss0p7 0.26 |
| report_qor -summary | tt0p78 −0.03 · ff/tt hold는 reg→out |

---

### Slide 55 · CCD로 ss0p7 위반 137 → 113개

![Slide 55](images/slide55.png)

| 시나리오 | place | cts |
|---|---|---|
| ss0p7 WNS | −1.218 | −1.153 |
| ss0p7 NVE | 137 | 113 |
| ss0p95 WNS | −0.120 | −0.098 |
| ss0p95 NVE | 31 | 25 |

`report_clock_qor`: level 3 · skew 0.25 / 0.12. CCD가 clock latency를 경로별로 조절한 효과입니다.

---

### Slide 56 · open 4 · LVS 20은 signal 배선 전이라 정상

![Slide 56](images/slide56.png)

| 명령어 | 값 |
|---|---|
| check_legality | succeeded |
| check_pg_drc | No errors (floorplan과 동일) |
| check_pg_connectivity | wire · via 0 (floorplan과 동일), std cell 814 → 0 |
| check_routes | DRC 0 · open net 4 |
| check_lvs | short 20 · open 20 |
| report_qor (Design Rules) | max trans · max cap 0 |

CTS 단계는 clock net만 배선된 상태이며, route 후 모두 0이 됩니다.

---

### Slide 57 · 오류 4 · 블록 이름 혼동을 save_block으로 정리

![Slide 57](images/slide57.png)

| 오류 | 원인 | 해결 |
|---|---|---|
| route_opt를 ss2_cts에 실행 | `save_block -as` 후에도 원래 블록이 열려 있음 | 메모리의 결과를 ss2_route2로 저장 |
| write_verilog CMD-007 | 출력 파일 이름 누락 | 파일 경로를 인자로 추가 |

```tcl
route_auto ; route_opt
save_block -as ss2_route2
write_verilog -exclude {pg_objects physical_only_cells} cisc_route_ss.v
```

route_opt 2회 후 ICC2: ss0p7 −1.18, ss0p95 −0.12, LVT 24.85%

---

### Slide 58 · 2코너 SPEF로 6개 시나리오를 검증

![Slide 58](images/slide58.png)

- **StarRC**: ss0p7v125c Cmax, ff1p16vn40c Cmin
- **PT DMSA**: 시나리오 6개를 worker 6개로 병렬 분석
- **ECO**: PT에서 고친 내용을 ICC2 tcl로 출력

```tcl
close_lib ; ./rm_setup/run_starrc_ss             ;# lib을 닫아야 StarRC가 NDM을 읽음, BLOCK은 star_cmd에서 지정
pt_shell -multi_scenario ; source ./dmsa_ss/example.tcl   ;# master 1개 + worker 6개
remote_execute -verbose {report_global_timing}   ;# -verbose가 있어야 worker 결과가 master에 출력됨
```

---

### Slide 59 · 오류 5 · fix_eco_timing 한 번에 LVT가 689개로 폭증

![Slide 59](images/slide59.png)

| 한도 | fix_eco_timing 직후 | 회수 후 |
|---|---|---|
| 221 (853 × 25.99%) | 689 (PT에 25% 제약조건 X) | 181 (21.2%) |

```tcl
remote_execute {set_dont_use [get_lib_cells */*_LVT]}        ;# ECO가 LVT를 새로 고르지 못하게 막음
fix_eco_timing -type setup -group clk -methods {size_cell}   ;# reg→reg(clk 그룹)만 sizing으로 수정
fix_eco_power -pattern_priority {_HVT _RVT _LVT}             ;# 여유 있는 셀을 HVT/RVT로 되돌려 LVT 회수
```

---

### Slide 60 · 오류 6 · fix_eco_power가 LVT를 회수하지 못했다

![Slide 60](images/slide60.png)

| 단계 | 원인 / 조치 | LVT |
|---|---|---|
| 회수 실패 | 위반 경로(ss · reg→out) 위의 셀은 건드리지 않음 | 281 ~ 283 |
| 조치 | ss를 focus에서 빼고 reg→out에 session 한정 false path | 181 |
| 새 문제: desync | 빠진 ss0p7만 netlist가 다르게 남음 | ss0p7 219 vs 293 |
| 해결 | ptsh로 저장 → 새 세션에서 6개 모두에 source | 6개 모두 181 |

```tcl
set_false_path -to [all_outputs]    ;# reg→out 셀도 회수 대상에 포함 (저장 안 됨)
write_changes -format ptsh          ;# 변경을 저장해 모든 시나리오에 동일 적용
```

LVT 비율은 셀 개수 기준이라 false path와 무관합니다.

---

### Slide 61 · 오류 7 · DMSA master에는 design이 없다

![Slide 61](images/slide61.png)

| 오류 | 원인 | 해결 |
|---|---|---|
| all_registers CMD-005 | master에서 design collection 불가 | 옵션을 빼거나 remote_execute로 실행 |
| write_changes CMD-005 | master에 명령이 없음 | 시나리오 1개 지정 + remote_execute, 절대 경로 |
| 결과가 안 보임 | worker 출력이 master로 안 옴 | `remote_execute -verbose` |
| CMCR-015 worker 실패 | 이전 pt_shell 프로세스가 남음 | quit 후 pkill로 내 프로세스만 정리 |

```tcl
current_scenario tt0p78v125c ; remote_execute {write_changes -format icc2tcl -output /…/pt_eco_ss.tcl}
```

한 시나리오에서만 저장해 ECO 파일이 1개만 생기도록 했습니다.

---

### Slide 62 · ICC2의 tt/ff 위반은 전부 reg→out이었다

![Slide 62](images/slide62.png)

| 확인 | 결과 |
|---|---|
| 6개 켜고 report_qor | ff hold −0.13, tt0p78 setup −0.03 |
| CRPR 켜고 다시 | 값 변화 없음 |
| 경로 확인 | Path Group OUTPUTS (`mem_data2` 등 output port) |
| clk 그룹 hold 최악 | +0.03 MET |
| PT signoff | tt/ff reg→reg 0, hold clean |

```tcl
report_timing -groups clk -delay_type min -scenarios [all_scenarios]   ;# reg→reg hold만 따로 확인
```

---

### Slide 63 · LVT 40개를 직접 골라 SS에 남은 LVT 분배

![Slide 63](images/slide63.png)

| 교체 대상 | LVT | ss0p7 WNS | ss0p95 WNS | hold |
|---|---|---|---|---|
| baseline ECO | 181 | −1.76 | −0.09 | clean |
| RVT/HVT 사이징만 (LVT 금지) | 181 | −1.78 | −0.09 | clean |
| ss0p95 경로 RVT→LVT 5개 | 186 | −1.78 | −0.08 | clean |
| ALU carry chain 10개 | 196 | −1.62 | −0.08 | +0.03 |
| flop 4 + ss 경로 셀 13 | 213 | −1.48 | −0.07 | +0.03 |
| mdr_out_reg 2 + 경로 셀 5 | 220 | −1.22 | −0.07 | +0.03 |

ICC2 기준 수치이며 hold는 clk 그룹 최악 slack입니다. ss0p95 36개 경로는 모두 R_171 → addr_mux(이미 LVT) 공통 구간 0.28 ns를 지나 반주기 0.7 ns 안에 들어가야 해서 더 줄이기 어려웠습니다.

---

### Slide 64 · 버퍼 없이 size_cell만으로 진행

![Slide 64](images/slide64.png)

| ECO | 적용 블록 | size_cell | 버퍼 | 내용 |
|---|---|---|---|---|
| pt_eco_ss.tcl | ss2_route_eco | 365 | 0 | timing 수정 + LVT 회수 |
| pt_eco_ss2.tcl | ss2_route_eco2 | 197 | 0 | RVT/HVT sizing + LVT 5 |
| ICC2 수작업 | ss2_route_eco3 | 33 | 0 | 전부 LVT 교체 |

LVT 181 → 220. 여러 경로가 지나는 느린 셀만 골라 LVT로 교체했습니다.

```tcl
size_cell top_mc1/alu1/add_x_1/U62 OAI21X2_LVT
```

---

### Slide 65 · ECO 3단계를 반영한 ss2_route_eco3

![Slide 65](images/slide65.png)

LVT **25.79%** (220 / 853). ss timing을 끝까지 맞추지 못해 filler는 넣지 않았습니다.

---

### Slide 66 · 조건을 지키며 ss0p7 −1.23, ss0p95 −0.07

![Slide 66](images/slide66.png)

GBA 기준

| 시나리오 | reg→reg setup | reg→out setup | hold |
|---|---|---|---|
| tt0p78v125c | 0 | −0.18 (16) | clean |
| tt1p05vn40c | 0 | −0.03 (10) | clean |
| ff0p85v125c | 0 | −0.03 (8) | clean |
| ff1p16vn40c | 0 | 0 | clean |
| ss0p95vn40c | −0.07 (34) · TNS −1.27 | −0.17 | clean |
| ss0p7v125c | −1.23 (125) · TNS −77.91 | −0.54 | clean |

LVT 220 / 853 = 25.79% · ON(PBA) 대비 ss0p7 −1.87 → −1.23

---

## 6. 결론

### Slide 67 · 숫자로 본 세 버전의 결과

![Slide 67](images/slide67.png)

1. 세 버전 모두 조건 충족
2. 설정 오류가 결과를 바꾼다
3. LVT는 골라 쓸 때 효과가 크다
4. 위반은 종류부터 가린다
5. ss0p7은 구조적 한계
6. ss-only + CCD의 효과

---

### Slide 68 · 설정 하나가 틀리면 결과 전체가 달라진다

![Slide 68](images/slide68.png)

| 설정 | 오류 상태 | 수정 |
|---|---|---|
| PVT · process 번호 | ss0p7 0.78 V (실제 코너 0.70 V), ff1p16 1.05 V (실제 코너 1.16 V) | process 1.0 · 0.99 · 1.01 → "no PVT mismatches" |
| Vt 그룹 지정 | 미지정 place_opt LVT 38.95%, 25% 제약 무시 | `set_threshold_voltage_group_type` 3줄 → 24.97% (210 / 841) |

PVT를 고치기 전에는 ICC2가 ss0p7을 실제보다 빠른 전압으로 보고 최적화했기 때문에, 고친 뒤 처음부터 다시 진행했습니다. 조건 한도는 25.99%입니다.

---

### Slide 69 · 같은 셀 교체라도 어디에 쓰느냐가 결과는 다르다

![Slide 69](images/slide69.png)

| 교체 | 셀 수 | 근거 (교체 전 지연) | 효과 |
|---|---|---|---|
| RVT/HVT sizing만 (LVT 금지) | 197 | – | ss0p95 TNS −1.59 → −1.53, 위반 36개 그대로 |
| ss0p95 경로 RVT→LVT | 5 | 경로당 RVT 1~2개뿐 | ss0p95 WNS −0.09 → −0.08 |
| ALU carry chain | 10 | OAI21 0.41 · AOI21 0.25 ns | ss0p7 WNS −1.76 → −1.62 |
| HVT flop + 경로 셀 | 17 | HVT clk→Q 0.88~0.94 ns | ss0p7 −1.62 → −1.48, ss0p95 −0.07 |
| mdr_out_reg + 경로 셀 | 7 | OAI21X2_HVT 0.50 ns | ss0p7 −1.48 → −1.22 |

단계별 ss0p7 WNS 개선폭 (ICC2, ns)

| 사이징만 197 | RVT→LVT 5 | carry chain 10 | flop · 경로 17 | HVT 경로 7 |
|---|---|---|---|---|
| −0.02 | 0.00 | 0.14 | 0.14 | 0.26 |

---

### Slide 70 · ss0p7 경로는 주기의 2배, ss0p95는 공통 구간이 막혔다

![Slide 70](images/slide70.png)

| ss0p7 최악 경로 vs 주기 | ns |
|---|---|
| 최종 경로 (LVT 220) | 2.65 |
| route 데이터 도착 | 3.17 |
| place 경로 길이 (12단) | 2.68 |
| clk 주기 | 1.40 |

LVT 39개를 써도 경로가 주기를 1.25 ns 넘음 → WNS −1.22가 sizing의 한계

**ss0p95 경로 0.84 ns vs 반주기 0.75 ns**: clock latency 0.10 + R_171 clk→Q 0.17 + addr_mux 0.11 + 나머지 logic 0.46

| ss0p95 근거 | 값 |
|---|---|
| 위반 경로 공통 시작 | R_171 → addr_mux (이미 LVT) |
| R_171 fanout | 5개, 전부 mux select(S0) |
| RVT 5개 LVT 교체 | WNS −0.09 → −0.08, 개수 36 그대로 |

---

### Slide 71 · 세 버전 모두 조건을 만족했다

![Slide 71](images/slide71.png)

| 항목 | OFF | ON | SS |
|---|---|---|---|
| 검증 시나리오 | tt/ff 4개 | 6개 | 6개 |
| LVT (vth.tcl) | 25.91% | 25.92% | 25.79% |
| tt/ff reg→reg | 0 | 0 | 0 |
| hold | clean | clean | clean |
| ss0p95 reg→reg | 대상 아님 | −0.08 / 38 | −0.07 / 34 |
| ss0p7 reg→reg | 대상 아님 | −1.87 / 120 | −1.23 / 125 |
| ICC2 report | clean · filler | clean | clean |
| 분석 모드 | GBA | PBA | GBA |

---

### Slide 72 · 세 버전 모두 조건 충족, ss는 한계 안에서 최대 개선

![Slide 72](images/slide72.png)

| 구분 | 결론 |
|---|---|
| 조건 충족 | LVT 25.79~25.92%, tt/ff reg→reg 0, hold clean, ICC2 DRC · LVS · PG 0 |
| 설정 오류 | process 번호 · Vt 그룹 수정 → PVT mismatch 해소, LVT 38.95% → 24.97% |
| LVT 예산 | 자동 689개 대신 직접 39개 → ss0p7 WNS −1.76 → −1.23, TNS +22.12 |
| 위반 분류 | ICC2 tt/ff 위반은 전부 OUTPUTS, reg→reg hold 최악 +0.03 |
| 구조적 한계 | ss0p7 경로 2.65~3.17 ns vs 주기 1.4 ns → sizing으로 0 불가 |

---

### Slide 73 · 배운 점

![Slide 73](images/slide73.png)

**설정이 먼저다** — Vt 그룹 지정 전/후 LVT(place) 38.95% → 24.97%
- process 번호 오류: ss0p7을 0.78 V(실제 0.70 V)로 계산
- 수정 후 `report_pvt` "no PVT mismatches" → 처음부터 재진행

**LVT는 예산이다** — 689 → 181 → 220 (자동 ECO / 회수 / 직접 39개 추가)
- 직접 고른 39개로 ss0p7 WNS −1.76 → −1.23, TNS +22.12
- LVT 금지 sizing 197개는 ss0p95 위반 36개 그대로

**위반의 종류를 먼저 본다** — 6개 시나리오 reg→reg hold 최악 +0.03 ns (MET)
- ICC2 ff1p16 hold −0.13(24개)은 전부 OUTPUTS(reg→out)
- CRPR을 켜도 −0.13 그대로 → 비관성이 아닌 경로 종류 문제

**구조적 한계는 인정한다** — ss0p7 최종 경로 2.65 ns vs clk 주기 1.4 ns
- LVT 220개까지 써도 ss0p7 WNS −1.23 (PT)
- ss0p95는 R_171→addr_mux 공통 0.28 ns가 이미 LVT, fanout 5개 모두 mux select

---

[← 메인으로](../README.md)
