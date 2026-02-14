# TREX25/50 Energy Management

## Overview

This page documents energy management for TREX25 and TREX50 inverters. 

⚠️ **Status**: Implementation details are still being determined. The TREX25/50 models require different register configurations compared to TREX10.

## Known Differences

Economic Rule 1 is expected to be used for parameter management, but additional register settings beyond those used in TREX10 are required to enable proper charging and discharging functionality.


## Operating Mode: Off

When the integration mode is set to **Off**:

```
On state change the integration writes the following register:
Eco_rule_1_grid_charge_enable = 0
```

### Open Questions
- Are additional registers needed to fully disable energy management?


## Operating Mode: From_Grid (Charging)

⚠️ **Note**: Peak Shaving may need to be enabled for charging functionality

### State Machine

The From_Grid mode operates with two states: **Idle** and **Charging**

### Idle State

**Condition**: Current Price is above Threshold

**On state change** (from charging to idle):
```
On state change the integration writes the following register:
Eco_rule_1_grid_charge_enable = 0 (Disabled)
```

### Charging State

**Condition**: Current Price is below Threshold

**On state change** (from idle to charging):

```
On state change the integration writes the following registers:
Eco_rule_1_grid_charge_enable = 1 (Enabled)
Eco_rule_1_Voltage = Voltage Level (Max voltage of battery)
Eco_rule_1_Power = Power Level (Max grid power?)
Eco_rule_1_SOC = Battery Charge Max Level (Max %)
```

### Open Questions

The following aspects require further investigation:

1. **Peak Shaving Requirement**
   - Is Peak Shaving mode required for grid charging to work?
   - How does Peak Shaving interact with Economic Rule 1?

2. **Additional Register Settings**
   - What other registers must be configured?
   - Are there mode-specific registers beyond those in TREX10?

3. **Power Register Function**
   - Does `Eco_rule_1_Power` control max grid power or battery power?
   - Are separate registers needed for grid vs battery power limits?


## Operating Mode: To_Grid (Discharging)

⚠️ **Note**: Peak Shaving may need to be enabled for discharging functionality

### State Machine

The To_Grid mode operates with two states: **Idle** and **Discharging**

### Idle State

**Condition**: Current Price is below Threshold

**On state change** (from discharging to idle):
```
On state change the integration writes the following register:
Eco_rule_1_grid_charge_enable = 0 (Disabled)
```

### Discharging State

**Condition**: Current Price is above Threshold

**On state change** (from idle to discharging):

```
On state change the integration writes the following registers:
Eco_rule_1_grid_charge_enable = ? (Unknown setting)
Eco_rule_1_Voltage = Voltage Level (Min voltage of battery)
Eco_rule_1_Power = Power Level (Max discharge of battery?)
Eco_rule_1_SOC = Battery Discharge Min Level (Min %)?
```

### Open Questions

The following aspects require further investigation:

1. **Grid Charge Enable Setting**
   - What value should `Eco_rule_1_grid_charge_enable` be set to for discharging?
   - Is a different register needed to enable grid discharge?

2. **Peak Shaving Requirement**
   - Is Peak Shaving mode required for grid discharging to work?
   - How does it interact with discharge parameters?

3. **Additional Register Settings**
   - What other registers must be configured for discharge mode?
   - Are there discharge-specific registers not present in TREX10?

4. **Power and SOC Configuration**
   - Confirmation needed on Power register function
   - Confirmation needed on SOC parameter naming/function

## Known Registers (Preliminary)

| Register | Purpose | Value Type | Status |
|----------|---------|------------|--------|
| `Eco_rule_1_grid_charge_enable` | Enable/disable grid charging | 0/1 | Partially confirmed |
| `Eco_rule_1_Voltage` | Battery voltage limit | Voltage (V) | Assumed similar to TREX10 |
| `Eco_rule_1_Power` | Power limit | Power (kW) | Function unclear |
| `Eco_rule_1_SOC` | State of Charge limit | Percentage (%) | Assumed similar to TREX10 |

## Implementation Status

🚧 **In Progress**

Further testing and documentation are needed to determine:
- Complete register list for both charging and discharging
- Peak Shaving mode requirements and configuration
- Any model-specific differences between TREX25 and TREX50
- Proper state transition logic

## Related Pages

- [Energy Management Basics](Energy-Management-Basics)
- [TREX10 Energy Management](TREX10-Energy-Management)
- [TREX25/50 Power Management](TREX25-50-Power-Management)
