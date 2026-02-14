# TREX10 Energy Management

## Overview

This page documents the specific register settings and state transitions for energy management on TREX10 inverters.

## Prerequisites

⚠️ **Critical Requirement**: The Operating Mode register must be set to **"Economic Mode"** by the user.

When Operating Mode is set to "General Mode", the integration cannot perform active power or energy management.

## Operating Mode: Off

When the integration mode is set to **Off**:

```
On state change the integration writes the following register:
Eco_rule_1_enable = disabled
```

No active energy management occurs in this mode.

## Operating Mode: From_Grid (Charging)

### State Machine

The From_Grid mode operates with two states: **Idle** and **Charging**

### Idle State

**Condition**: Current Price is above Threshold (deemed too expensive)

**On state change** (from charging to idle):
```
On state change the integration writes the following register:
Eco_rule_1_enable = disabled
```

### Charging State

**Condition**: Current Price is below Threshold

**On state change** (from idle to charging):

```
On state change the integration writes the following registers:
Eco_rule_1_Enable = charge
Eco_rule_1_Voltage = Voltage Level (Max battery voltage level)
Eco_rule_1_Power = Power Level (Max grid charge level)
Eco_rule_1_SOC = Battery Charge Max Level (Max %)
Eco_rule_Start Date = Today
Eco_rule_Stop Date = Today
```

### Register Descriptions

| Register | Purpose | Value Type |
|----------|---------|------------|
| `Eco_rule_1_Enable` | Enable/disable charging mode | `charge` or `disabled` |
| `Eco_rule_1_Voltage` | Maximum battery voltage limit | Voltage (V) |
| `Eco_rule_1_Power` | Maximum grid charging power | Power (kW) |
| `Eco_rule_1_SOC` | Target State of Charge limit | Percentage (%) |
| `Eco_rule_Start Date` | Rule activation date | Date (today) |
| `Eco_rule_Stop Date` | Rule deactivation date | Date (today) |

## Operating Mode: To_Grid (Discharging)

### State Machine

The To_Grid mode operates with two states: **Idle** and **Discharging**

### Idle State

**Condition**: Current Price is below Threshold

**On state change** (from discharging to idle):
```
Eco_rule_1_enable = disabled
```

### Discharging State

**Condition**: Current Price is above Threshold

**On state change** (from idle to discharging):

```
On state change the integration writes the following registers:
Eco_rule_1_Enable = discharge
Eco_rule_1_Voltage = Voltage Level (Min battery voltage level)
Eco_rule_1_Power = Power Level (Max battery discharge level)
Eco_rule_1_SOC = Battery Discharge Min Level (Min %)
Eco_rule_Start Date = Today
Eco_rule_Stop Date = Today
```

### Register Descriptions

| Register | Purpose | Value Type |
|----------|---------|------------|
| `Eco_rule_1_Enable` | Enable/disable discharging mode | `discharge` or `disabled` |
| `Eco_rule_1_Voltage` | Minimum battery voltage limit | Voltage (V) |
| `Eco_rule_1_Power` | Maximum battery discharge power | Power (kW) |
| `Eco_rule_1_SOC` | Minimum State of Charge limit | Percentage (%) |
| `Eco_rule_Start Date` | Rule activation date | Date (today) |
| `Eco_rule_Stop Date` | Rule deactivation date | Date (today) |

## State Transition Summary

```
From_Grid Mode:
Price > Threshold → Idle (rule disabled)
Price < Threshold → Charging (rule enabled with charge parameters)

To_Grid Mode:
Price < Threshold → Idle (rule disabled)
Price > Threshold → Discharging (rule enabled with discharge parameters)
```

## Related Pages

- [Energy Management Basics](Energy-Management-Basics)
- [TREX10 Power Management](TREX10-Power-Management)
- [TREX25/50 Energy Management](TREX25-50-Energy-Management)
