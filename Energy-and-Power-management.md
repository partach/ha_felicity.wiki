# HA_Felicity: Energy and Power Flows

## Overview

This documentation covers the energy and power flow management system for Project HA_Felicity, which provides intelligent energy management for home battery and grid systems using TREX inverters.

## Table of Contents

1. [Energy Management Basics](Energy-Management-Basics)
2. [TREX10 Energy Management](TREX10-Energy-Management)
3. [TREX25/50 Energy Management](TREX25-50-Energy-Management)
4. [Power Management Basics](Power-Management-Basics)
5. [TREX10 Power Management](TREX10-Power-Management)
6. [TREX25/50 Power Management](TREX25-50-Power-Management)

## Quick Start

The HA_Felicity integration provides automated energy management with three operational modes:

- **Off**: No active energy management
- **From_Grid**: Charge battery from grid when prices are low
- **To_Grid**: Sell battery energy to grid when prices are high

The system uses dynamic pricing thresholds (1-10 scale) to optimize energy usage based on current electricity prices.