
# Traffic Light Controller with Pedestrian Request using Verilog HDL

<p align="center">
  <b>RTL Design | Finite State Machine | Pedestrian Request Handling | Functional Verification</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Verilog-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Architecture-FSM-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Simulation-Synopsys%20VCS-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Debugging-Synopsys%20Verdi-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Waveform-FSDB%20%7C%20VCD-red?style=for-the-badge" />
</p>

---

## 1. Project Overview

This project implements a traffic light controller using Verilog HDL and a six-state Finite State Machine (FSM). It controls North-South and East-West traffic signals with programmable timing and synchronized pedestrian requests. Functional verification is performed using Synopsys VCS and waveform analysis using Synopsys Verdi.

---

## 2. Design Specifications

| Parameter | Description |
|:---|:---|
| Design Name | Traffic Light Controller |
| Design Type | Sequential Logic |
| Architecture | Finite State Machine |
| Number of States | 6 |
| State Encoding | 3-bit Binary |
| Clock | Positive-edge triggered |
| Reset | Active-low synchronous reset |
| Traffic Inputs | `ped_ns`, `ped_ew` |
| Traffic Outputs | `light_ns`, `light_ew` |
| Pedestrian Outputs | `walk_ns`, `walk_ew` |
| Timer | 32-bit counter |
| HDL | Verilog |
| Simulator | Synopsys VCS |
| Waveform Viewer | Synopsys Verdi |
| Waveform Format | FSDB and VCD |

---

## 3. FSM Architecture

The traffic controller is implemented using a six-state Finite State Machine to manage traffic signals in both directions.

### 3.1 State Definition

| State | Encoding | Description |
|:---|:---:|:---|
| NS Green | 000 | North-South traffic allowed |
| NS Yellow | 001 | North-South warning |
| All Red 1 | 010 | Both directions stopped |
| EW Green | 011 | East-West traffic allowed |
| EW Yellow | 100 | East-West warning |
| All Red 2 | 101 | Both directions stopped |

### 3.2 State Transition Diagram

The controller follows the sequence below:

```text
       NS GREEN
           |
           v
       NS YELLOW
           |
           v
        ALL RED 1
           |
           v
       EW GREEN
           |
           v
       EW YELLOW
           |
           v
        ALL RED 2
           |
           |
           +----------> NS GREEN
```

The state transitions are controlled by programmable timers and pedestrian requests.

### 3.3 Traffic Signal Encoding

| Signal | Encoding | Description |
|:---|:---:|:---|
| Green | 001 | Traffic allowed |
| Yellow | 010 | Warning |
| Red | 100 | Traffic stopped |

The North-South and East-West traffic signals are controlled independently according to the current FSM state.

---

## 4. Timing Parameters

The controller uses a 32-bit timer counter to manage traffic signal durations.

| Parameter | Default Value |
|:---|---:|
| `ns_green_time` | 1000 |
| `ew_green_time` | 500 |
| `yellow_time` | 300 |
| `red_time` | 100 |
| `walk_time` | 700 |

All timing values are configurable through Verilog parameters.

The timer counter increments on every positive clock edge and resets when the selected timeout is reached.

---

## 5. Pedestrian Request Handling

The controller supports pedestrian requests from both North-South and East-West directions.

### 5.1 Input Synchronization

- Two-stage synchronizers are implemented for asynchronous pedestrian inputs.
- `ped_ns_sync1` and `ped_ns_sync2` synchronize North-South requests.
- `ped_ew_sync1` and `ped_ew_sync2` synchronize East-West requests.

### 5.2 Request Detection

- Pedestrian requests are detected using synchronized inputs.
- Request flags `ped_ns_pressed` and `ped_ew_pressed` store pending requests.
- Requests are cleared when the corresponding traffic phase transition is initiated.
- A pending request can trigger an early transition from the corresponding green state to yellow.

### 5.3 Pedestrian Request Operation

| Current State | Pedestrian Request | Action |
|:---|:---|:---|
| NS Green | East-West request | Transition to NS Yellow |
| EW Green | North-South request | Transition to EW Yellow |
| NS Green | No request | Normal timer operation |
| EW Green | No request | Normal timer operation |

---

## 6. Repository Structure

```text
traffic-light-controller/
│
├── traffic_light_controller.v
│   └── Traffic controller RTL implementation
│
├── traffic_light_controller_tb.v
│   └── Functional verification testbench
│
├── screenshots/
│   └── traffic_controller_waveform.jpeg
│
├── README.md
│
└── .gitignore
```

---

## 7. Functional Verification

A Verilog testbench is developed to verify the functionality of the traffic controller.

The testbench generates a 10 ns clock period and applies different pedestrian request conditions.

### 7.1 Test Scenarios

| Test Case | Description |
|:---:|:---|
| TC1 | Reset initialization |
| TC2 | Normal traffic signal transitions |
| TC3 | North-South pedestrian request |
| TC4 | East-West pedestrian request |
| TC5 | Simultaneous pedestrian requests |

### 7.2 Testbench Features

- Clock generation using `always #5 clk = ~clk`.
- Active-low reset initialization.
- North-South pedestrian request generation.
- East-West pedestrian request generation.
- Simultaneous pedestrian request testing.
- `$monitor` for observing simulation outputs.
- FSDB and VCD waveform generation.

---

## 8. Simulation Using Synopsys VCS

### 8.1 Compilation

Compile the RTL design and testbench using:

```bash
vcs -full64 -debug_access+all \
traffic_light_controller.v \
traffic_light_controller_tb.v \
-o simv
```

### 8.2 Execute Simulation

```bash
./simv
```

### 8.3 Waveform Generation

The testbench generates FSDB and VCD waveform files using:

```verilog
$fsdbDumpfile("traffic_controller.fsdb");
$fsdbDumpvars(0, traffic_controller_tb);

$dumpfile("traffic_controller.vcd");
$dumpvars(0, traffic_controller_tb);
```

### 8.4 Open Waveform in Synopsys Verdi

```bash
verdi -ssf traffic_controller.fsdb &
```

---

## 9. Waveform Analysis

Synopsys Verdi is used to visualize and debug the traffic controller simulation.

### 9.1 Verdi Simulation Waveform

![Traffic Light Controller Waveform](screenshots/traffic_controller_waveform.jpeg)

### 9.2 Observed Signals

| Signal | Description |
|:---|:---|
| `clk` | Clock signal |
| `rst_n` | Active-low reset |
| `ped_ns` | North-South pedestrian request |
| `ped_ew` | East-West pedestrian request |
| `light_ns` | North-South traffic signal |
| `light_ew` | East-West traffic signal |
| `walk_ns` | North-South walk output |
| `walk_ew` | East-West walk output |

Waveform analysis helps verify:

- Clock and reset operation.
- Traffic signal sequencing.
- Timer-based state transitions.
- Pedestrian request synchronization.
- Pedestrian request detection.
- Traffic controller output behavior.

---

## 10. Tools and Technologies

| Tool / Technology | Purpose |
|:---|:---|
| Verilog HDL | RTL design implementation |
| FSM | Traffic controller architecture |
| Synopsys VCS | RTL compilation and simulation |
| Synopsys Verdi | Waveform visualization and debugging |
| FSDB | Simulation waveform database |
| VCD | Value Change Dump |
| Git | Version control |
| GitHub | Project hosting and documentation |

---

## 11. Key Learning Outcomes

- Sequential digital circuit design using Verilog.
- Finite State Machine implementation.
- Traffic signal sequencing.
- Programmable timer counter design.
- Asynchronous input synchronization.
- Pedestrian request detection and storage.
- Clock and reset implementation.
- RTL simulation and functional verification.
- Waveform analysis using Synopsys Verdi.
- FSDB and VCD waveform generation.

---

## 12. Future Enhancements

- Implement pedestrian walk signal activation.
- Add emergency vehicle priority.
- Support adaptive traffic signal timing.
- Add configurable pedestrian crossing duration.
- Develop a SystemVerilog verification environment.
- Perform RTL synthesis and timing analysis.
- Implement functional coverage and assertions.

---

## 13. Author

**SANTHOSH KUMAR N A**

RTL Design | Digital Design | VLSI Engineering

- GitHub: [@santhoshkumar-1412](https://github.com/santhoshkumar-1412) 
- LinkedIn: [@santhosh-kumar-n-a](https://linkedin.com/in/santhosh-kumar-n-a-26b72532b)
---

## GitHub Topics

verilog · traffic-light-controller · pedestrian-controller · finite-state-machine · fsm-design · rtl-design · digital-design · vlsi · synopsys-vcs · synopsys-verdi · rtl-verification · sequential-logic · asic-design

---

<p align="center">
  <b>Designed with Verilog HDL | Simulated with Synopsys VCS | Debugged with Synopsys Verdi</b>
</p>

<p align="center">
  ⭐ If you find this project useful, consider starring the repository!
</p>
