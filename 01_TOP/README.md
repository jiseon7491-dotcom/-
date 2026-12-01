# Session 1. TOP 모듈 RTL 합성 프로젝트 · ICC2 Backend

[← 메인으로](../README.md)

> ⏱ 1 GHz (SDC period 1 ns) · 🧪 32nm SAED (HVT / RVT / LVT) / 180nm TSMC (합성 비교) · 📐 Backend: SAED32, 72 × 72 µm, M1–M4
> 🧰 VCS / Design Compiler / Formality / IC Compiler II (lm_shell 포함)

4bit 입력의 최댓값 · 최솟값과 그 차이(error)를 출력하는 TOP 모듈을 **RTL 분석 · 시뮬레이션 → 32nm / 180nm 합성 · 공정 비교 → ICC2 Backend**까지 정리했습니다. Backend에서는 Route DRC 7개의 원인을 LEF 파일 오류로 판단해 NDM을 재생성하고 max cap 제약을 10으로 바꿔, **Route DRC 0 · Max cap 위반 0**을 달성했습니다.

**목차**
1. [RTL 설계 · 검증](#1-rtl-설계--검증) (Slide 3 ~ 5)
2. [합성 환경 · 스크립트](#2-합성-환경--스크립트) (Slide 6 ~ 10)
3. [합성 결과 · 공정 비교](#3-합성-결과--공정-비교) (Slide 11 ~ 15)
4. [ICC2 Backend](#4-icc2-backend) (Slide 16 ~ 36)

### 📌 Key Results

| 항목 | 결과 |
|---|---|
| 합성 report_timing | 32nm **-0.102726 → +0.003387** · 180nm **-0.308360 → +0.003264** (180nm 최종 표기는 0.018451 / 0.003264) |
| 32nm vs 180nm (area · power) | area **1272 vs 17493** · power **545.232788 µW vs 56.597313 mW** |
| RTL vs Netlist Sim | **100% 일치** (PVT 적용 여부와 관계없이 동일 기능) |
| ICC2 Route DRC / LVS | DRC **7 → 0** · short / open **0** |
| ICC2 Timing (route) | Setup **0.00** / Hold **+0.04** · ECO 불필요 |
| Area · Max cap (NDM 수정 전 ECO 후 → 후) | Area **2079 → 1388** · Max cap 위반 **134 → 0** |
| LVT 비율 (route) | **4.74%** (26개) |

---

### Slide 1 · 표지

![Slide 1](images/slide01.png)

**TOP 모듈 RTL 합성 프로젝트** — RTL 설계부터 Synthesis, Formality 검증 및 공정별 특성 비교 분석

---

### Slide 2 · Table of Contents

![Slide 2](images/slide02.png)

| No. | 내용 |
|---|---|
| 1 | 코드 해석 (TOP.v RTL 분석) |
| 2 | Testbench 해석 (검증 의도와 케이스 설계) |
| 3 | VCS 시뮬레이션 파형 분석 |
| 4 | Reference Directory 분석 (TCL 분석 포함) |
| 5 | TOP design 진행을 위한 Setup 내용 |
| 6 | Flow TCL 설명 |
| 7 | Synthesis 결과 분석 (Timing / DRC / Power) |
| 8 | RTL vs Netlist Simulation 결과 비교 |
| 9 | 32nm SAED vs 180nm TSMC 공정 비교 |
| 10 | 프로젝트 진행 중 곤란했던 부분과 해결 과정 |

---

## 1. RTL 설계 · 검증

### Slide 3 · 코드 해석 — TOP.v 전체 구조

![Slide 3](images/slide03.png)

4개의 4bit 입력에서 최댓값, 최솟값을 구하고 그 차이를 error로 출력하는 데이터 처리 stage 파이프라인 설계입니다.

| 구분 | 내용 |
|---|---|
| 데이터 처리 Stage 파이프라인 구조 | Critical Path 지연 최소화, 처리량 극대화 |
| 모듈의 우선순위 비교 방식 | `maximum`, `minimum`, `error_detector` 3개의 서브모듈 인스턴스화 → 재사용성, 개별 검증, formality 안정 |
| Error의 절대값 차이 계산 | `error_detector`에서 max − min을 그대로 빼지 않고, 큰 값에서 작은 값을 빼서 항상 양수 결과 |

---

### Slide 4 · Testbench — 검증 의도와 케이스 설계

![Slide 4](images/slide04.png)

Verilog RTL Simulation, 100MHz Clock(Period 10ns), Active High Reset을 적용해 Maximum / Minimum / Error 기능과 파이프라인 동작 · 출력 지연을 확인합니다.

| Case | 검증 내용 | 예상 결과 |
|---|---|---|
| 1 | 초기화 — 시스템 안정화, 시뮬레이션 시작 지점 | — |
| 2 | 기본 동작 — 일반 입력 패턴으로 우선순위 비교 로직 확인 | max=7, min=1, error=6 |
| 3 | 경계값 — 최대 / 최소 경계값 입력에 대한 에러 플래그 동작 | max=15, min=0, error=15 |
| 4 | 동일값 처리 — 모든 입력이 같을 때 | max=9, min=9, error=0 |
| 5 | 절대값 처리 — max가 min보다 작은 비정상 상황으로 양방향 비교 로직 강제 활성화 | error=11 |

```verilog
initial
clk = 1'b0;
always #5 clk=~clk;

// Case 1
reset=1'b1;
imax1=4'b0; imax2=4'b0; imax3=4'b0; imax4=4'b0;
imin1=4'b0; imin2=4'b0; imin3=4'b0; imin4=4'b0;
// Case 2
#10;
imax1=4'd3; imax2=4'd7; imax3=4'd5; imax4=4'd2;
imin1=4'd8; imin2=4'd4; imin3=4'd6; imin4=4'd1;
// Case 3
#20;
imax1 = 4'd15; imax2 = 4'd10; imax3 = 4'd5; imax4 = 4'd0;
imin1 = 4'd15; imin2 = 4'd10; imin3 = 4'd5; imin4 = 4'd0;
// Case 4
#20;
imax1 = 4'd9; imax2 = 4'd9; imax3 = 4'd9; imax4 = 4'd9;
imin1 = 4'd9; imin2 = 4'd9; imin3 = 4'd9; imin4 = 4'd9;
// Case 5
#20;
imax1 = 4'd0; imax2 = 4'd0; imax3 = 4'd0; imax4 = 4'd1;
imin1 = 4'd15; imin2 = 4'd14; imin3 = 4'd13; imin4 = 4'd12;
```

---

### Slide 5 · VCS 시뮬레이션 파형 분석

![Slide 5](images/slide05.png)

| 구간 | 설명 | 출력 (max / min / error) |
|---|---|---|
| 0 ~ 20ns | Active High Reset으로 모든 파이프라인 레지스터 초기화 | 0 / 0 / 0 |
| 20 ~ 40ns | 입력 데이터가 저장되는 구간, 출력에는 미반영 | 0 / 0 / 0 |
| 40 ~ 60ns | 기본 동작 검증 입력의 결과가 파이프라인 지연 후 출력 | 7 / 1 / 6 |
| 60 ~ 80ns | 경계값 검증 입력의 결과 출력 | f / 0 / f |
| 80 ~ 100ns | 동일값 처리 — max와 min이 같으므로 error=0 | 9 / 9 / 0 |
| 100 ~ 120ns | 비동기 Reset 인가로 출력 · 내부 레지스터 즉시 초기화 | 0 / 0 / 0 |

---

## 2. 합성 환경 · 스크립트

### Slide 6 · Reference Directory 분석

![Slide 6](images/slide06.png)

| 구분 | 파일 | 역할 |
|---|---|---|
| RTL (Front-End 설계 자산) | `TOP.v` | 기능 로직이 구현된 최상위 RTL |
| | `tb_TOP.v` | 합성 전 VCS 기능 검증용 테스트벤치 |
| 타이밍 제약 | `TOP.sdc` 또는 `TOP.con` | 클록 주기와 입출력 지연 정의 |
| Setup (공정 라이브러리 환경) | `common_setup.tcl` | 프로젝트 공통 환경 설정, 라이브러리 경로 |
| | `dc_setup.tcl` | Design Compiler 전용 라이브러리 매핑 |
| 합성 자동화 Flow | `dc.tcl` | RTL 읽기 → Constraint → Compile → Netlist 출력 |
| Formality (형식 검증) | `fm.tcl`, `fm_run.tcl` | RTL과 합성 Netlist의 논리적 동등성 검증 |
| | `common_setup.tcl` | FM 환경용 공통 설정 |
| Output | `netlist.v` | cell 연결 정보가 저장된 Verilog |
| | `*.ddc` | Design Compiler 합성 결과 데이터베이스 |
| | `*.icc2` | P&R용 설계 정보 데이터베이스 |
| | `*.svf` | Formality 가이드 파일 |
| | `all_vio.rpt` | 타이밍 위반 · 설계 제약 위반 리포트 |

---

### Slide 7 · Setup — 32nm SAED (tt0p78V125)

![Slide 7](images/slide07.png)

```text
# common_setup.tcl
DESIGN_NAME             TOP
DESIGN_REF_DATA_PATH    "/home/AI25/all_lab_student/rtl/TOP"
INPUT_FORMAT            verilog
TECH_FILE               saed32nm_1p9m_mw.tf
MAP_FILE                saed32nm_tf_itf_tluplus.map
TLUPLUS_MAX_FIL         saed32nm_1p9m_Cmax.tluplus
TLUPLUS_MIN_FILE        saed32nm_1p9m_Cmin.tluplus
Metal Layer             M1 ~ M4

# dc_setup.tcl
RTL_SOURCE              TOP.v
REPORTS_DIR             reports/
RESULTS_DIR             results/
target_library          "$TARGET_LIBRARY_FILES"
link_library            "* $target_library"
set_dont_use [get_lib_cells */FADD*]
```

- `ADDITIONAL_SEARCH_PATH`: `stdcell_hvt/db_nldm`, `stdcell_rvt/db_nldm`, `stdcell_lvt/db_nldm`, `milkyway`, `star_rcxt`
- `LIBRARY_FILES`: HVT, RVT, LVT + multivoltage 셀
- Topo 모드: Milkyway lib 생성, TLUplus 적용

**핵심** ① 3종 Vth 모두 등록 → 합성 시 자동 선택 ② Multi-voltage 셀 → 확장성 확보 ③ Topographical Mode + TLUplus → RC를 반영한 합성 ④ `*/FADD*` 사용 금지 → 합성 결과 단순화 · 디버깅 용이

---

### Slide 8 · Setup — 180nm TSMC (1.8V / 25℃)

![Slide 8](images/slide08.png)

```text
# common_setup.tcl
DESIGN_NAME             TOP_tsmc
DESIGN_REF_DATA_PATH    "/home/AI25/all_lab_student/rtl/TOP"
INPUT_FORMAT            verilog
Library                 tcb018g3d3 (단일 Vth)
PVT Corners             TC / BC / WC / LT / ML / WCL
TECH_FILE               tsmc018_6lm.tf
TLUPLUS                 typical (MAX = MIN)
Routing Layer           M1 ~ M6
##set_dont_use [get_lib_cells */FADD*]
```

| 항목 | 32nm SAED | 180nm TSMC |
|---|---|---|
| Vth 종류 | HVT / RVT / LVT | 단일 Vth |
| .db 파일 수 | 33개 → 21개 | 6개 (PVT corner) |
| TLUplus | Cmax / Cmin | typical 단일 |
| Metal Layer | M1 ~ M4 | M1 ~ M6 |
| Supply Voltage | 0.78V | 1.8V |

---

### Slide 9 · Flow TCL — 32nm 합성 스크립트

![Slide 9](images/slide09.png)

| `TOP.sdc` 항목 | 설정 |
|---|---|
| create_clock | period 1ns (Over-constraint) |
| clock_uncertainty | setup 0.05 / hold 0.03 |
| input_delay | imax 0.16 / imin 0.18 |
| output_delay | error 0.61 / error[1] 1.89 |
| driving_cell | IBUFFX4_HVT |
| set_load | MUX21 / MUX41 / NAND2 기반 |
| multicycle_path | error 3cyc / max, min 2cyc |
| design_rule | fanout 12 / cap 2 / trans 0.12 |
| multi_vth_constraint | LVT 20% 제한 |
| dont_use | `*/FADD*` (Full Adder 금지) |

| `dc.tcl` 순서 | 내용 |
|---|---|
| `set_svf` | TOP.svf (Formality) |
| `read_verilog` + `link` | RTL 읽기 → check_design |
| `set_min_library` | setup 0.78V / hold 1.05V |
| `source TOP.sdc` | 제약조건 적용 |
| `fix_multiple_port_nets` | `-all -buffer_constants` (버퍼) |
| 합성 옵션 설정 | timing_high_effort 등 |
| `compile_ultra` (1차) | `-spg -no_autoungroup -no_boundary_optimization -retime` |
| `optimize_netlist -area` | 면적 최적화 |
| `compile_ultra` (2차) | `-incremental -only_design_rule` (DRC) |
| `report_*` | timing / vio / constraint |
| `write_file` | .ddc / .v / .sdc / ICC2 |

**핵심 전략** ① Over-constraint: SDC period 1ns → 1.17ns 동작 시 0.17ns margin 확보 ② Multicycle Path: 파이프라인 latency 반영 ③ Min/Max Library: setup(0.78V) / hold(1.05V) corner 분리 분석 ④ 2단계 합성: 1차 타이밍 중심(`-retime`) → 2차 DRC 정리(`-only_design_rule`)

---

### Slide 10 · Flow TCL — 180nm 합성 스크립트

![Slide 10](images/slide10.png)

- **동일 유지**: Clock period 1ns + latency / uncertainty, I/O delay(input 0.16 ~ 0.18 / output 0.61 ~ 1.89), Design rule(fanout 12 / cap 0.002 / trans 0.12)
- **추가**: `group_path -weight 5`(출력 경로 우선 최적화), `set_critical_range 0.02`(0.02ns 이내 critical 분류)

| 항목 | 32nm SAED | 180nm TSMC |
|---|---|---|
| Driver cell | IBUFFX4_HVT | BUFFD2 (TSMC) |
| Load 명령 | load_of × N (동적 계산) | 0.437 / 0.468 (고정값) |
| Multicycle (error) | setup 3 / hold 2 | setup 4 / hold 3 |
| Multicycle (max / min) | setup 2 / hold 1 | setup 3 / hold 2 |
| Vth 제약 | set_multi_vth (LVT 20%) | 삭제 (단일 Vth) |

---

## 3. 합성 결과 · 공정 비교

### Slide 11 · Synthesis 결과 — 32nm SAED

![Slide 11](images/slide11.png)

| 단계 | report_timing | capacitance | area | power (µW) | Hold Slack | Setup Slack |
|---|---:|---:|---:|---:|---|---|
| 초기 분석 | -0.102726 | -64.817253 | 22.412643 | 6.610115 | X | X |
| 초기 compile | -0.692088 | -60.727314 | 1578.234278 | 488.421814 | X | X |
| Constraint 수정 | -0.087647 | X | X | X | X | X |
| Multicycle Path 적용 | 0.006262 | -24.408754 | X | X | X | X |
| Compile Ultra + Retime | 0.001744 | -11.434505 | X | X | X | X |
| DRC 최적화 | 0.004496 | -9.407145 | 1807 | X | X | X |
| PVT 미적용 검증 | 0.003387 | -9.407145 | 1272 | 545.232788 | 0.068246 (tt0p78v125c) | 0.003387 (tt0p78v125c) |
| **PVT 적용 검증** | **0.003387** | **-9.304943** | **1272** | **545.232788** | **0.138849 (tt1p05v125c)** | **0.003387 (tt0p78v125c)** |

---

### Slide 12 · Synthesis 결과 — 180nm TSMC

![Slide 12](images/slide12.png)

report_timing 열의 두 값은 슬라이드 표기 순서 그대로입니다.

| 단계 | report_timing | capacitance | transition | area | power (mW) |
|---|---|---:|---:|---:|---:|
| 수정 X compile | -0.308360 | -8.325255 | -37.300327 | 11518 | 35.053795 |
| group_path 추가 | 0.117052 / 0.004672 | -9.239983 | -23.362080 | 11300 | 33.799747 |
| DRC 최적화 | 0.104052 / 0.003672 | -6.783311 | -21.505777 | 12449 | 39.425571 |
| **제약조건 cap값 단위 수정** | **0.018451 / 0.003264** | **-11.201607** | **-12.103968** | **17493** | **56.597313** |

---

### Slide 13 · RTL vs Netlist Simulation

![Slide 13](images/slide13.png)

Netlist 결과가 **RTL과 100% 일치**했습니다.

- Formality로 검증 후 진행
- RTL Simulation과 동일한 출력 파형 확인
- PVT 조건 적용 여부(① 미적용 / ② 적용)와 관계없이 동일한 기능 동작
- Gate-Level Cell Delay에 의해 초기 전이 지연 발생
- 최종 출력 결과는 RTL과 동일

---

### Slide 14 · 32nm SAED vs 180nm TSMC 공정 비교

![Slide 14](images/slide14.png)

| 항목 | 32nm SAED | 180nm TSMC | 비교 |
|---|---:|---:|---|
| report_timing | +0.003387 | +0.003264 | 통과 |
| capacitance | -9.304943 | -11.201607 | 180nm ↑ |
| transition | X | -12.103968 | 180nm ↑ |
| area | 1.272 | 17493 | 180nm ↑ |
| power | 0.545 mW | 56.5 mW | 180nm ↑ |

**결론**
1. Setup 단계의 라이브러리 차이(HVT / RVT / LVT vs 단일 Vth)가 합성 옵션과 결과까지 연속적으로 영향
2. 동일한 1GHz Constraint 환경에서 두 공정 모두 Timing Closure 달성 → 설계의 타이밍 안정성 검증
3. 32nm 공정이 180nm 대비 면적 · 전력 효율에서 압도적인 성능 향상

---

### Slide 15 · 합성 단계 — 곤란했던 부분과 해결 과정

![Slide 15](images/slide15.png)

| 문제 | 해결 |
|---|---|
| SDC 작성의 이중 기준 — create_clock은 1ns인데 I/O delay는 1.17ns 기준으로 계산 | Over-constraint 합성 전략 이해, timing margin 자동 확보 |
| 180nm 공정 변환 호환성 — 32nm SDC 그대로 합성 시 오류 (IBUFFX4_HVT, MUX21X1_RVT 등 없음) | 셀 이름 매핑, Multicycle 1 cycle씩 증가, `set_multi_vth_constraint` 삭제 |

**학습 성과** ① 코드 수정보다 Constraints 수정 ② 시뮬레이션과 합성 환경의 클록 분리 ③ PVT 일관성이 timing / DRC 정확도의 핵심 ④ 디버깅 과정의 체계적 기록 필요성

---

## 4. ICC2 Backend

### Slide 16 · ICC2 Backend Flow 표지

![Slide 16](images/slide16.png)

**Design TOP** · SAED32 · 72 × 72 µm · M1–M4 · clk 1 GHz

Route DRC **0** · Setup **0.00** / Hold **+0.04** · ECO **X**

---

### Slide 17 · Backend 목차

![Slide 17](images/slide17.png)

아래 번호는 PDF의 Slide 번호 기준입니다.

| No. | 내용 | Slide |
|---|---|---|
| 01 | 문제 발견 — OR / NOR 셀에 DRC 집중 | 18 |
| 02 | 원인과 해결 — LEF 오류 · max cap 10 | 19 |
| 03 | Setup · Floorplan — Die 72 × 72, offset 8 | 20 |
| 04 | Powerplan — Ring · Rail · Mesh | 21 |
| 05 | Placement — Classic flow, VT 제약 | 22 ~ 24 |
| 06 | CTS — max cap 10, 클럭 트리, 검증 | 25 ~ 27 |
| 07 | Route — DRC 0 · LVS 0 | 28 ~ 30 |
| 08 | ECO — NDM 수정 전 / 후 비교 | 31 |
| 09 | Filler — 큰 필러부터 삽입 | 32 ~ 33 |
| 10 | Output — LEF · Netlist · SDC | 34 |
| 11 | 최종 비교 — NDM 수정 전 vs 후 | 35 |
| 12 | 결론 — 어려웠던 과정과 해결 과정 | 36 |

---

### Slide 18 · 문제 발견 (NDM 수정 전)

![Slide 18](images/slide18.png)

> ⚠️ Route DRC **7개**, 대표 위치가 모두 OR / NOR 셀

| 위반 유형 | 대표 셀 |
|---|---|
| Diff net spacing | OR2X1_RVT |
| Needs fat contact | OR2X1_HVT |
| Off-grid | NOR2X0_RVT |

배선이 아니라 셀 자체 형상 문제 → **LEF 파일 오류**로 판단했습니다.

---

### Slide 19 · 원인과 해결

![Slide 19](images/slide19.png)

| 원인 | 해결 | 결과 |
|---|---|---|
| ① LEF 파일 오류 — 처음 받은 LEF의 OR / NOR 셀 형상 오류 | 수정된 LEF로 NDM 재생성 | Route DRC **7 → 0** |
| ② max cap 2 fF — 제약이 너무 작아 버퍼 과다 삽입 | max cap 10 적용 | Area **2083 → 1388**, Setup 0.00, Max cap 위반 0 |

NDM 생성 순서 (`lm_shell`)

```text
create_workspace → read_lef → read_db → read_parasitic_tech → group_libs
→ write_workspace → check_workspace → commit_workspace
```

---

### Slide 20 · Setup · Floorplan

![Slide 20](images/slide20.png)

- **Setup**: SAED32 RVT / LVT / HVT, `func_tt_125`(setup), `func_tt_40`(hold, leakage), derate late 1.05 / early 0.92
- **Floorplan**: Die 72 × 72 µm, core offset 8 µm, Pin M3 / M4(VDD · VSS 제외), Utilization 0.41

> 💡 **offset 8 이유** — die와 core 사이에 PG ring 공간 확보. ring 2줄(폭 2 + 간격 1)이 2 ~ 7 µm를 사용하고 core와 1 µm 간격 → core는 8부터 시작 (5는 ring 공간 부족)

---

### Slide 21 · Powerplan — Ring · Rail · Mesh

![Slide 21](images/slide21.png)

| 구분 | 설정 |
|---|---|
| Ring | M3 가로 / M4 세로, 폭 2, 간격 1 |
| Rail | M1 |
| Mesh | M4 pitch 12, M3 pitch 10.032 |
| Via | M4 → M1 stack |

`check_pg_drc` **No errors found**, wire · via floating 0. floating std cells 491은 배치 전이라 셀이 아직 PG에 연결되지 않은 정상 상태이며, place 후 0이 됩니다.

---

### Slide 22 · Placement — Classic flow

![Slide 22](images/slide22.png)

- CCD off (`place_opt`, `clock_opt`)
- VT group: LVT / SVT / HVT, **LVT 20% 미만** (cell count 기준)
- 배치 전 점검 → `place_opt` → 결과 확인

`check_design -checks pre_placement_stage` 결과 error 0. warning은 reset 미제약(TCK-001), input delay 없는 포트(TCK-012)로 원래부터 있던 항목입니다.

---

### Slide 23 · Placement 결과 — Timing · Congestion

![Slide 23](images/slide23.png)

| 항목 | place_opt 후 |
|---|---|
| Setup | -0.00 (7개) |
| Hold | -0.00 (4개) |
| Area | 2092.88 |
| DRC net | 100 (아직 max cap 2 적용 상태) |
| Congestion overflow | 4 (0.11%) |

---

### Slide 24 · Placement 결과 — Legality · VT · PG

![Slide 24](images/slide24.png)

| 점검 | 결과 |
|---|---|
| `check_legality` | 위반 0 |
| `report_utilization` | 0.41 → 0.68 |
| `report_threshold_voltage_groups` | LVT 11.92% |
| `check_pg_connectivity` | 셀 889개, floating 0 |

---

### Slide 25 · CTS — max cap 10

![Slide 25](images/slide25.png)

| 항목 | 설정 |
|---|---|
| Target latency | 0.09 |
| Target skew | 0.015 |
| CTS 셀 | RVT NBUFFX · INVX |
| NDR | 2W2S (M3–M4) |
| max cap | 10 |

> 💡 **왜 max cap 10?** 칩이 작아 clock net 부하가 작음 → 버퍼가 거의 안 들어가 latency ≈ 0 → cap 제한으로 부하를 나누며 버퍼 삽입 → **버퍼 17개, latency 0.15**

---

### Slide 26 · CTS 결과

![Slide 26](images/slide26.png)

| 점검 | 결과 |
|---|---|
| `report_qor -summary` | Setup 0.00 · Hold +0.04, Area 2093 → 1390, DRC net 100 → 0 |
| `report_clock_qor` | 4 level · 17 buf · skew 0.01 |
| `report_clock_timing` | skew 0.03 (derate 포함) |
| `check_legality` | 위반 0 |

---

### Slide 27 · CTS 검증 — NDR 설정 vs 실제 배선

![Slide 27](images/slide27.png)

```text
Design Base; Net Type: sink;     Rule: default rule; Min Layer: M1; Max Layer: M4
Design Base; Net Type: internal; Rule: CLK_NDR; Min Layer: M3; Max Layer: M4
Design Base; Net Type: root;     Rule: CLK_NDR; Min Layer: M3; Max Layer: M4
```

| Net | 확인 결과 |
|---|---|
| root (clk) | CLK_NDR, 폭 0.112 → **적용** |
| internal 7개 | default, 폭 0.056, M2 사용 → **미적용** |
| sink | default → 설정대로 |

**원인 분석** — CLK_NDR 정의는 정상(폭 · 간격 2배)이지만 CTS 전부터 있던 clk에만 rule이 적용되고, CTS가 새로 만든 internal net에는 rule이 붙지 않았습니다.

---

### Slide 28 · Route — 설정과 PG terminal

![Slide 28](images/slide28.png)

- Antenna rule 적용 (diode 삽입은 사용 안 함)
- Redundant via: medium — via 하나가 끊겨도 연결 유지 (결과 99.71%)
- `route_auto -max_detail_route_iterations 30` — 반복 상한으로 런타임 제한, 작은 디자인이라 30회 안에 DRC 수렴
- `route_opt` 1회 → `route_detail` incremental
- PG terminal: M4 ring 위에 VDD / VSS terminal 생성 → `check_lvs` open 0

---

### Slide 29 · Route 결과 — DRC · LVS · Timing

![Slide 29](images/slide29.png)

| 점검 | 결과 |
|---|---|
| `check_routes` | DRC 0 · antenna 0 |
| `check_lvs` | short 0 · open 0 |
| `report_qor -summary` | Setup 0.00 / Hold +0.04, Area 1388.39 |
| `report_congestion` | overflow 3 (0.08%) |

---

### Slide 30 · Route 결과 — DRV · VT · Clock

![Slide 30](images/slide30.png)

| 항목 | 결과 |
|---|---|
| Max cap / tran 위반 | 0 |
| LVT | 26개 (**4.74%**) |
| Clock latency | 0.15 / 0.08 |
| Clock skew | 0.01 |

---

### Slide 31 · ECO — NDM 수정 후에는 불필요

![Slide 31](images/slide31.png)

| 항목 | NDM 수정 전 | NDM 수정 후 |
|---|---|---|
| Setup (route 후) | -0.14 / 위반 12 | 0.00 / 위반 0 |
| ECO 내용 | input delay 수정, VT swap 39개, 버퍼 2개 제거 | 없음 (불필요) |
| LVT 비율 | 19.4% → 17.9% | 4.74% |
| Max cap 위반 | 136 → 134 | 0 |
| Route DRC | 7 | 0 |
| Area | 2083 → 2079 | 1388 |

수정 전 VT swap: RVT→LVT 9 · HVT→RVT 8 · LVT→RVT 22 (LVT 20% 제한 맞춤). ECO 후에도 DRC 7, max cap 134가 남았습니다.

---

### Slide 32 · Filler

![Slide 32](images/slide32.png)

1. 큰 셀부터 삽입 — `SHFILL128 → 64 → 3 → 2 → 1` (RVT). 큰 빈 공간을 먼저, 남은 틈은 작은 필러로 → 개수 감소, 빈틈 없음
2. `connect_pg_net -automatic` — 필러의 PG 핀을 VDD / VSS에 연결
3. `remove_stdcell_fillers_with_violation` — 배선 / PG와 DRC를 만드는 필러만 삭제

Area **1388.39 → 3086.32** (필러 포함, 셀 2761개)

---

### Slide 33 · Filler 결과

![Slide 33](images/slide33.png)

| 점검 | 결과 |
|---|---|
| `check_routes` | DRC 0 |
| `check_lvs` | short · open 0 |
| `check_legality` | 위반 0 |
| `check_pg_drc` | No errors |
| `check_pg_connectivity` | floating 0 |
| `report_qor -summary` | 3086.32 |

---

### Slide 34 · Output — Signoff 단계 전달 파일

![Slide 34](images/slide34.png)

| 항목 | 내용 |
|---|---|
| LEF | tech LEF + RVT / LVT / HVT stdcell LEF |
| Netlist | TOP.v |
| Floorplan / DEF | write_floorplan · DEF (셀 2761, net 583) |
| SDC | func_tt_125 / func_tt_40 |

- SDC에는 derate가 빠짐 → PT에서 다시 설정
- SI를 켠 뒤에는 블록을 저장하지 않음

---

### Slide 35 · 최종 비교 — NDM 수정 전 vs 후

![Slide 35](images/slide35.png)

| 항목 | NDM 수정 전 (ECO 후) | NDM 수정 후 |
|---|---|---|
| Route DRC | 7 | **0** |
| Setup / Hold | 0.00 / +0.03 | **0.00 / +0.04** |
| Max cap 위반 | 134 | **0** |
| LVT 비율 | 17.9% | **4.74%** |
| Area | 2079 | **1388** |
| ECO | 필요 (VT swap 39 + 버퍼 2) | **불필요** |

LEF 수정으로 DRC를, max cap 10으로 버퍼 과다 문제를 해결 → route 단계에서 모든 항목 통과

---

### Slide 36 · 결론 — 어려웠던 점과 해결 과정

![Slide 36](images/slide36.png)

| | DRC 7개가 반복해도 안 줄어듦 | 타이밍 · max cap 위반이 계속 남음 |
|---|---|---|
| 문제 | route_detail, ECO를 반복해도 DRC 7개 그대로 | max cap 2fF로 버퍼 과다 → setup 위반, VT swap 39개, ECO 후에도 max cap 134 |
| 해결 | GUI Error Browser로 위치 확인 → 모두 OR / NOR 셀 → LEF 오류로 판단 → 수정된 LEF로 NDM 재생성 | 결과를 고치는 대신 제약 조건 점검 → CTS 전에 max cap 10 적용 |
| 결과 | **Route DRC 7 → 0** | **Area 2079 → 1388** |
| 배운 점 | 숫자만 보지 말고 GUI로 위치와 패턴 확인 | ECO보다 원인이 되는 제약부터 확인 |

---

[← 메인으로](../README.md)
