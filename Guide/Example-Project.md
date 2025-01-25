# Introduction
## System Overview
Let's imagine a hotel with multiple rooms, each equipped with its own heating terminal, temperature sensors, and radiators, all connected to a central heating system. The heating needs of these rooms can vary significantly. Some rooms require heating only on demand, others maintain a set temperature consistently, and some use a combination of both. Additionally, certain rooms may operate under entirely different heating methods based on their unique requirements or constraints. Each room independently sends heating requests to the central system to regulate its temperature. For simplicity, we'll assume that only one room can be heated at a time.
## Heating Entity

The state diagram below illustrates how the `HeatingEntity` interacts with both the `SafetyEntity` and `RoomEntity`, showing the transitions between states and their interconnections.

**State diagram: `HeatingEntity`**
[![Heating Entity](https://github.com/Krystian-L-Lis/Stage/wiki/Images/Diagrams/Heating.png)](https://github.com/Krystian-L-Lis/Stage/wiki/Images/Diagrams/Heating.png)
*Click to open in a new window for better resolution.*

The `HeatingEntity` is structured into three key scopes that govern its operational behaviour:

1. **DisabledScope:**
    - Any state within this scope can transition to the `Disabled` state at any time.
    - The system enters this state when heating needs to be fully halted.
    - Upon re-enabling, a retransmit signal is sent to inform rooms that they can resend their heating requests, as the queue is reset when leaving this scope.
    
2. **FaultScope:**
    - If a fault condition is detected, any state within this scope transitions to the `Fault` state.
    - This scope handles critical failures such as overheating or pump overload.
    
3. **SafetyScope:**
    - Enforces system safety by allowing transitions to safety states in response to EStops.

Additionally:
- Continuous lines represent direct state transitions.
- Dashed lines indicate interactions such as signals, method calls, or external triggers.

### Main Operational States

Non-operational states represent conditions where the heating system is not actively performing its primary function but is instead in a halted or protective state.

- **Enabled:**
    - Determines if the boiler temperature is sufficient; if not, transitions to `Heatup`.
    - Checks a queue for pending requests and, if available, transitions to `Heating`.
    
- **Heatup:**
    - Engages the pump and burner to raise the boiler temperature to the required level.
    
- **Heating:**
    - Sends hot water directly to the requesting room.
    - The system returns to `Enabled` once the request is fulfilled, aborted, or times out without response.
### Non-Op States

Apart from the core heating cycle, the system includes states that address broader operational requirements and interactions.

- **Disabled:**
    - All heating operations are stopped.
    - Upon transitioning to `Enabled`, a retransmit signal is sent to notify rooms to resend requests, as the queue is reset.

- **Fault:**
    - Triggered by system failures (e.g., overpressure, pump overload).
    - Requires manual reset to resume operations.

- **Safety:**
    - Activated in response to emergencies (e.g., E-Stop).
    - Heating remains off until safety checks are cleared and reset.


## Room Entity

The `RoomEntity` is an **abstract entity**, designed to support various room configurations within the heating system. Different rooms may operate under unique modes, heating strategies, and control logic. The state diagram below illustrates the structure and interactions within the `RoomEntity`, highlighting state transitions and its connection with the `HeatingEntity`.

**State diagram: `RoomEntity`**  
[![Room Entity](https://github.com/Krystian-L-Lis/Stage/wiki/Images/Diagrams/Room.png)](https://github.com/Krystian-L-Lis/Stage/wiki/Images/Diagrams/Room.png)  
*Click to open in a new window for better resolution.*

The `RoomEntity` comprises two scopes: **DisabledScope** and **FaultScope**, which function similarly to those in the `HeatingEntity`.

### Core Operational States

The `RoomEntity` transitions through several key operational states:

- **Idle:**
    - The default state where the system waits for an event to trigger a state transition.
    
- **HeatingState_N:**
    - Represents different heating modes that emit a `RequestEvent` when heating is required or Heating asks for reemission.
    - Each state has distinct entry and exit conditions.
    - The room remains in this state until the heating system processes it from the request queue.

- **Disabled:**
    - Manually activated to stop all heating-related activities.

- **Fault:**
    - Triggered by critical failures and requires a manual reset.
    - Initiated through the heating system.


## SafetyEntity

The `SafetyEntity` is responsible for safe operation by monitoring EStops and managing system recovery.

**State diagram: `SafetyEntity`**  
[![Safety Entity](https://github.com/Krystian-L-Lis/Stage/wiki/Images/Diagrams/Safety.png)](https://github.com/Krystian-L-Lis/Stage/wiki/Images/Diagrams/Safety.png)  
*Click to open in a new window for better resolution.*

### Core Operational States

- **SafeRun:**
    - The system operates normally with the run output enabled.
    - Broadcasts the `SafetyRestartEvent` upon entry.
    - Transitions to `SafeStop` if an E-Stop is triggered.

- **SafeStop:**
    - All operations are halted, and the run output is disabled.
    - Broadcasts the `SafetyStopEvent` when entered.
    - Transition occurs when an HMI reset command is received.

- **Reset:**
    - Checks if E-Stops are still triggered.
    - If all E-Stops are cleared, the system transitions to `SafeRun`. Otherwise, it returns to `SafeStop`.

## PLC Project

### HMI Overview

**HMI**  
[![HMI: Safety Stop](https://github.com/Krystian-L-Lis/Stage/wiki/Images/HMI/HMI.png)](https://github.com/Krystian-L-Lis/Stage/wiki/Images/HMI/HMI.png)  
The HMI shown above has been created using **TwinCAT HMI PLC (TF1800/TF1810).**

1. Click **`Safety Ok`** to simulate the Emergency Stop button state. Green (`TRUE`) indicates that the EStops are OK.
2. The system may display a status text that explains the current state and the requirements for transition. It may also change colour depending on the system state.
3. When **`Safety Ok`** is `TRUE`, the Reset button should appear. Click it to reset the safety and trigger the Safety Restart event.
4. **Heating system settings:** Operators can change these values to adjust temperature and pressure thresholds.
5. **Burner Overload, Burner, Pump Overload, Pump** – These indicators show whether the corresponding inputs are `TRUE` or `FALSE`. For simulation purposes, they are clickable to manually trigger faults such as an overload.
6. **Heating system universal button:** In fault state, it functions as a reset button; in disabled state, it enables the system; in a Safety Stop state, the button is inactive. In any other state, it disables the system.
7. **Simulation parameters:** The tick value (in milliseconds) determines how often the simulation values are updated. The tick can also be toggled off to disable the simulation.
8. Each room has its own control frame, displaying various information and settings related to the given room.
9. **Fault reset button:** Used to reset the room to an idle state if it is in a fault state. It only appears when a fault occurs.
10. **Enable/Disable button:** Allows the user to enable or disable the room manually.
11. **Room timeout setting:** Specifies the maximum time allowed for the heating state to complete its process.
12. **Heating indicator:** Displays whether the room is currently being heated by the system.
13. **Demand-based heating setting:** These options are available if the room entity includes an on-demand heating component.
14. **Low-temperature heating setting:** These options are available if the room entity includes a low-temperature component.
15. **Room information display:** Shows demand timeout, current temperature, and any additional room-specific information.

### Program overview

### Adding new room type

---

<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/State">&lt; Previous</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a> | 
  Next >
</p>
