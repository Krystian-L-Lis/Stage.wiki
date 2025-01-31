# Introduction
## System Overview
Let's imagine a hotel with multiple rooms, each equipped with its own heating terminal, temperature sensors, and radiators, all connected to a central heating system. The heating needs of these rooms can vary significantly. Some rooms require heating only on demand, others maintain a set temperature consistently, and some use a combination of both. Additionally, certain rooms may operate under entirely different heating methods based on their unique requirements or constraints. Each room independently sends heating requests to the central system to regulate its temperature. For simplicity, we'll assume that only one room can be heated at a time.
## Heating Entity

The state diagram below illustrates how the `HeatingEntity` interacts with both the `SafetyEntity` and `RoomEntity`, showing the transitions between states and their interconnections.

**State diagram: `HeatingEntity`**
[![Heating Entity](https://github.com/Krystian-L-Lis/Stage/wiki/Images/Diagrams/Heating.png)](https://github.com/Krystian-L-Lis/Stage/wiki/Images/Diagrams/Heating.png)
*Click to open in a new window for better resolution.*

The `HeatingEntity` state machine is structured into three key scopes that govern its operational behaviour:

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

These scopes are not hierarchical states, but rather logical groupings of states that share common transition conditions. This means that states inside a scope are not sub-states of the external state, but rather independent states that happen to follow the same transition rules. For example, in the `DisabledScope`, all states inside this scope transition to the `Disabled` state under the same condition, in this case `HMIButtonPressed`. This structure allows for:

- Clearer organization of transition logic.
- Avoiding redundant transition conditions across multiple states.
- More maintainable and modular state management.

To visualize this concept:
```
DisabledScope:
   - State Enabled → `HMIButtonPressed` condition → State Disabled
   - State Heating → `HMIButtonPressed` condition → State Disabled
   - State Heatup → `HMIButtonPressed` condition → State Disabled
```

The states Enabled, Heating and Heatup can exist as an independent states from Disabled state.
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

4. Click **`Safety Ok`** to simulate the Emergency Stop button state. Green (`TRUE`) indicates that the EStops are OK.
5. The system may display a status text that explains the current state and the requirements for transition. It may also change colour depending on the system state.
6. When **`Safety Ok`** is `TRUE`, the Reset button should appear. Click it to reset the safety and trigger the Safety Restart event.
7. **Heating system settings:** Operators can change these values to adjust temperature and pressure thresholds.
8. **Burner Overload, Burner, Pump Overload, Pump** – These indicators show whether the corresponding inputs are `TRUE` or `FALSE`. For simulation purposes, they are clickable to manually trigger faults such as an overload.
9. **Heating system universal button:** In fault state, it functions as a reset button; in disabled state, it enables the system; in a Safety Stop state, the button is inactive. In any other state, it disables the system.
10. **Simulation parameters:** The tick value (in milliseconds) determines how often the simulation values are updated. The tick can also be toggled off to disable the simulation.
11. Each room has its own control frame, displaying various information and settings related to the given room.
12. **Fault reset button:** Used to reset the room to an idle state if it is in a fault state. It only appears when a fault occurs.
13. **Enable/Disable button:** Allows the user to enable or disable the room manually.
14. **Room timeout setting:** Specifies the maximum time allowed for the heating state to complete its process.
15. **Heating indicator:** Displays whether the room is currently being heated by the system.
16. **Demand-based heating setting:** These options are available if the room entity includes an on-demand heating component.
17. **Low-temperature heating setting:** These options are available if the room entity includes a low-temperature component.
18. **Room information display:** Shows demand timeout, current temperature, and any additional room-specific information.

### Code overview

The example project follows a modular structure, separating different functionalities into their respective components. Below is an overview of how the code is organized and what each section is responsible for.

```
- _UI
  |- UI_Demand (VISU)
  |- UI_Heating (VISU)
  |- UI_Room (VISU)
  |- UI_Safety (VISU)
  |- UI_Sim (VISU)
  |- UI_Temp (VISU)

- Heating
  |- Ctx
  |  |- Io
  |  |  |- Heating_Ctx_Io_In (STRUCT)
  |  |  |- Heating_Ctx_Io_Out (STRUCT)
  |  |- Heating_Ctx_Hmi (FB)
  |  |- Heating_Ctx_Io (STRUCT)
  |  |- Heating_Ctx_Priv (FB)
  |  |- Heating_Ctx_States (FB)
  |- Receivers
  |  |- Heating_OnRequest (FB)
  |- State
  |  |- Heating_State (FB)
  |  |- Heating_State_Disabled (FB)
  |  |- Heating_State_Enabled (FB)
  |  |- Heating_State_Fault (FB)
  |  |- Heating_State_HeatingRoom (FB)
  |  |- Heating_State_Heatup (FB)
  |  |- Heating_State_Safety (FB)
  |- Heating (FB)
  |- Heating_Ctx (FB)

- MAIN
  |- SIM
  |  |- SimulationGlobalParameters (STRUCT)
  |  |- Tick (FUN)
  |  |- ValveSim (FB)
  |- COL (GVL)
  |- CST (GVL)
  |- MAIN (PRG)
  |- MAIN (VISU)
  |- SIM (GVL)

- Room
  |- Ctx
  |  |- Room_Ctx_Hmi (FB)
  |  |- Room_Ctx_Io (STRUCT)
  |  |- Room_Ctx_Priv (FB)
  |  |- Room_Ctx_States (FB)
  |- Receivers
  |  |- Room_OnSystemEvent (FB)
  |- State
  |  |- DemandHeating
  |  |  |- Room_State_DemandHeating (FB)
  |  |  |- Room_State_DemandHeating_Hmi (FB)
  |  |- LowTemperature
  |  |  |- Room_State_LowTemperature (FB)
  |  |  |- Room_State_LowTemperature_Hmi (FB)
  |  |- Room_State (FB)
  |  |- Room_State_Disabled (FB)
  |  |- Room_State_Enabled (FB)
  |  |- Room_State_Fault (FB)
  |  |- Room_State_Idle (FB)
  |- UI
  |  |- Room_UiLogic (FB)
  |- IArgToRoom (FUN)
  |- I_Room (Interface)
  |- StandardRoom (FB)
  |- ReceptionRoom (FB)
  |- Room_Ctx (FB)

- Safety
  |- Safety (FB)
  |- Safety_Hmi (FB)
```

The `MAIN` folder contains **all entry points** to the program, including:

- **`MAIN (PRG)`** – The primary execution logic.
- **`MAIN (VISU)`** – The primary HMI visualization.
- **Global variables: CST, COL, SIM** – Shared resources such as colours, constants, and simulation parameters.

The MAIN program is responsible for defining all entities and executing the runtime. The entire system operates through the following lines:

**Code:**
```structured-text
PROGRAM MAIN
VAR
	safety				: Safety<CST.MAX_ESTOP>;
	heating				: Heating<CST.MAX_ROOM>;	
	stdRoom				: ARRAY[1..3] OF StandardRoom;
	reception			: ReceptionRoom;

	dbgInfo				: DebugInfo;
	
	rtTick				: R_TRIG;
END_VAR
rtTick(CLK :=  Tick(sim.param.nTick), Q => sim.bTick);
sim.bTick := sim.bTick AND sim.param.bToggleSim;

Runtime();
```

The first two lines in the implementation section are only required for simulation and can be omitted in a real hardware deployment. Ideally, the code running on the actual hardware should consist solely of the `Runtime()` call.

Adding a new room is extremely simple. Just declare another instance of a room entity in the declaration section. The system automatically handles all necessary connections, requiring no additional configuration.

**Example:**
```structured-text
	// ...
	reception			: ReceptionRoom;
	
	specialRoom			: StandardRoom; // New room instance added.
	
	dbgInfo				: DebugInfo;
	// ...
```

No further modifications are needed. Once declared, the system will automatically integrate the new room into the heating request process.



### Adding new room type

---

<p align="center">
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/State">&lt; Previous</a> | 
  <a href="https://github.com/Krystian-L-Lis/Stage/wiki/Home">Home</a> | 
  Next >
</p>
