# TREX25/50 Power Management

## Overview

Power management on TREX25 and TREX50 inverters requires different register handling compared to TREX10.

⚠️ **Status**: Implementation details are still being determined. Initial testing suggests Economic Rule 1 Power register may not have the expected effect.

## Known Issues

### Economic Rule 1 Ineffectiveness

The standard `Eco_rule_1_Power` register approach used in TREX10 appears to have no effect on TREX25/50 models:

```
On state change the integration writes the following register:
Eco_rule_1_Power level ± 1kW per cycle → No observable effect?
```

### Proposed Alternative: Peak Shaving

Initial investigation suggests power management may need to use Peak Shaving registers instead:

```'
On state change the integration writes the following register:
Peak shaving power level ± 1kW per cycle?
```

However, this requires confirmation and testing.

## Proposed Implementation

### Decrease Power

**Trigger**: Any phase current exceeds Max Amperage threshold

**Proposed Actions** (requires testing):

**Option 1** - Economic Rule (may not work):
```
On state change the integration writes the following register:
Eco_rule_1_Power = Current_Power - 1 kW
```

**Option 2** - Peak Shaving (to be tested):
```
On state change the integration writes the following register:
Peak_shaving_power = Current_Power - 1 kW
```

**Option 3** - Both registers (to be tested):
```
On state change the integration writes the following register:
Eco_rule_1_Power = Current_Power - 1 kW
Peak_shaving_power = Current_Power - 1 kW
```

### Increase Power

**Trigger**: System has scaled back power, and current demand decreases

**Proposed Actions** (requires testing):

**Option 1** - Economic Rule (may not work):
```
On state change the integration writes the following register:
Eco_rule_1_Power = Current_Power + 1 kW
```

**Option 2** - Peak Shaving (to be tested):
```
On state change the integration writes the following register:
Peak_shaving_power = Current_Power + 1 kW
```

**Option 3** - Both registers (to be tested):
```
On state change the integration writes the following register:
Eco_rule_1_Power = Current_Power + 1 kW
Peak_shaving_power = Current_Power + 1 kW
```

**Limit**: Continue until level reaches user-configured desired level in integration

## Open Questions

### Register Functionality

1. **Economic Rule Power Register**
   - Does `Eco_rule_1_Power` have any effect on TREX25/50?
   - If not, what is its actual function on these models?
   - Is it model-specific or firmware-specific?

2. **Peak Shaving**
   - Is Peak Shaving the correct approach for power management?
   - What is the exact register name/address for peak shaving power?
   - Does Peak Shaving need to be enabled separately?
   - Can it work in conjunction with Economic Rules?

3. **Mode Dependencies**
   - Does power management register choice depend on:
     - Current energy management mode (From_Grid/To_Grid/Off)?
     - Peak Shaving enable state?
     - Operating Mode setting?

### Charging vs Discharging

Different registers may be needed for different operations:

**Questions**:
- Are separate registers used for charging and discharging power limits?
- Does the register choice change based on current power flow direction?
- Are there asymmetric power limits (different max charge vs discharge)?

### Register Discovery

**Required Actions**:
1. Map all available power-related registers on TREX25/50
2. Test each register's effect on actual power flow
3. Document dependencies between registers
4. Identify mode-specific register behavior

## Testing Plan

To determine the correct implementation:

### Phase 1: Register Identification
1. List all power-related registers in TREX25/50
2. Document register addresses and data types
3. Map register names to MODBUS addresses

### Phase 2: Functional Testing
1. Test `Eco_rule_1_Power` register changes:
   - During charging
   - During discharging
   - With different operating modes
2. Test Peak Shaving registers:
   - Identify correct register name/address
   - Test power limit changes
   - Verify effect on actual power flow
3. Test combined approaches:
   - Both registers updated simultaneously
   - Different combinations of register settings

### Phase 3: State Testing
1. Test with different energy management modes:
   - Off mode
   - From_Grid mode
   - To_Grid mode
2. Test with different operating modes
3. Test with Peak Shaving enabled/disabled

### Phase 4: Validation
1. Verify power reduction actually occurs
2. Verify power restoration works correctly
3. Verify phase current monitoring accuracy
4. Test edge cases and transitions

## Temporary Implementation

Until the correct registers are identified:

**Option A**: Disable power management for TREX25/50
- Safe but loses functionality
- Users must manually prevent overload

**Option B**: Attempt Economic Rule approach
- May have no effect
- Document ineffectiveness
- Prepare users for limited functionality

**Option C**: Hybrid approach
- Use Economic Rule + Peak Shaving
- Monitor for effectiveness
- Adjust based on results

## Related Pages

- [Power Management Basics](Power-Management-Basics)
- [TREX10 Power Management](TREX10-Power-Management)
- [TREX25/50 Energy Management](TREX25-50-Energy-Management)

## Contribution

If you have experience with TREX25/50 power management registers, please contribute:
- Register names and addresses
- Successful configurations
- Test results
- Implementation examples

This documentation will be updated as testing progresses.
