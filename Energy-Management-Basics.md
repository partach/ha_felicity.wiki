# Energy Management Basics

## Overview

The HA_Felicity integration implements a simple energy management algorithm that optimizes battery charging and discharging based on real-time electricity prices.

<img width="146" height="236" alt="image" src="https://github.com/user-attachments/assets/bd7b13f6-a4a9-4403-b503-17d011f73232" />

## Price-Based Control System

### Price Threshold System

The system obtains current electricity prices from the internet (via another Home Assistant integration) and divides them into 10 settings:

- **1-4**: Below average prices (good for charging)
- **5**: Average price
- **6-10**: Above average prices (good for discharging)

Users can select a Price Threshold (1-10) that determines when the system should buy from or sell to the grid.

### Operating Modes

The integration supports three modes for energy management:

#### 1. Off Mode
- **Description**: No active energy management
- **Behavior**: Integration does not use any economic rule settings
- **Use Case**: Manual control or when automation is not desired

#### 2. From_Grid Mode
- **Description**: Charging mode for low-price periods
- **Trigger**: When current price is below the user-set Price Threshold
- **Behavior**: 
  - Uses energy from grid to charge battery
  - Grid energy can be used for home load
  - Optimizes battery charging during cheap electricity periods

#### 3. To_Grid Mode
- **Description**: Discharging mode for high-price periods
- **Trigger**: When current price is above the user-set Price Threshold
- **Behavior**:
  - Sells energy from battery to grid
  - PV energy operates normally
  - Maximizes revenue during expensive electricity periods

![Energy Management Basics II](images/slide-03.jpg)

## Configuration Settings

The integration uses the following configurable parameters:

### Power Level
- Maximum charge/discharge power of the system
- Controls how fast energy flows to/from the battery

### Battery Charge Max Level
- **Mode**: Charge Mode
- **Function**: Stops charging when State of Charge (SOC) reaches this level
- **Protection**: Prevents overcharging the battery

### Battery Discharge Min Level
- **Mode**: Discharge Mode
- **Function**: Stops discharging when SOC reaches this level
- **Protection**: Prevents excessive battery discharge to grid

### Voltage Level
- **Charge Mode**: Charging stops when battery voltage reaches this level
- **Discharge Mode**: Discharging stops when battery voltage drops to this level
- **Purpose**: Voltage-based protection limits

### Price Threshold
- User-configurable threshold level (1-10 scale)
- Determines when to switch between charging and discharging modes

### Grid Mode
- Current operating mode selection (Off, From_Grid, To_Grid)
- Can be changed dynamically based on conditions

![Energy Management Basics III](images/slide-04.jpg)

## Economic Rule Set Integration

### Rule Set Management

The integration uses **Economic Rule Set 1** exclusively to control whether the inverter:
- Sells energy to the grid
- Allows grid energy consumption

### User Responsibilities

⚠️ **Important**: Users should not manually configure Economic Rule 1 as the integration controls it automatically.

### Required User Configuration

Users must explicitly set:

1. **ECO_rule_1 Time Range**
   - **Start Time**: 0:00 (midnight)
   - **Stop Time**: 23:59 (end of day)
   - **Recommended**: Cover full 24-hour period
   
2. **Operating Mode**
   - Must be set to enable economic rules functionality
   - Required for the integration to perform active power/energy management

## Next Steps

- [TREX10 Energy Management](TREX10-Energy-Management) - Implementation details for TREX10 inverters
- [TREX25/50 Energy Management](TREX25-50-Energy-Management) - Implementation details for TREX25/50 inverters
