# Digital electronics · FPGA parking system

This VHDL project combines two sensor inputs, a vehicle counter and seven-segment display logic. The [project folder](parking_system/) includes source files, simulation testbenches and Nexys A7-50T pin constraints.

![Parking system wiring diagram](parking_system/zapojeni.png)

## Explore the design

| Module | What to look for |
| --- | --- |
| [Top level](parking_system/top_level.vhdl) | Connections between modules and selection of display outputs |
| [Sensor](parking_system/sensor.vhdl) | Sensor interface logic |
| [Counter](parking_system/counter.vhdl) | Rising-edge detection and count updates |
| [Display](parking_system/display.vhdl) | Seven-segment output signals |

## Counter behaviour

A rising edge on S1 increments the count. A rising edge on S2 decrements it. If both arrive in the same clock cycle, S1 takes priority.

The current logic wraps from 15 to 0 and from 0 to 15. For a car park with 15 spaces, a useful next experiment is to hold the count at each limit and flag any additional event.

## Simulation

Start with the [top-level testbench](parking_system/tb_top_level.vhdl). Check single events, simultaneous edges and both boundary conditions. The behaviour above comes from reading the RTL. Board measurements remain to be documented.
