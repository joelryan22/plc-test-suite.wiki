# Quick Write Tab

![Quick Write Screenshot](images/quick-write.png)

The Quick Write tab enables you to write individual values to PLC tags with automatic type detection.

## Purpose

Use Quick Write to:
- Manually control PLC tags during testing
- Set initial conditions before running a test
- Override automatic control for troubleshooting
- Verify tag write permissions and access
- Test alarm conditions

## Interface Overview

### Write Controls
- **Tag Name**: Full PLC tag path to write
- **Value**: The value to write (number, True/False)
- **Data Type**: Auto-detect or manually specify
- **Write Tag Button**: Execute the write operation

### Data Type Options
- **Auto-detect**: Automatically determines type from value
- **BOOL**: Boolean (True/False)
- **INT**: 16-bit integer
- **DINT**: 32-bit integer (default for integers)
- **REAL**: Floating-point number

### Write Log
Displays history of write operations with:
- ✓ Success messages (green)
- ✗ Error messages (red)
- Timestamp and tag name
- Written value

## How to Use

### Basic Write Operation

1. Enter the **Tag Name** (e.g., `Valve_001.PCmd_Open`)
2. Enter the **Value** (e.g., `True` or `100.5`)
3. Leave **Data Type** as "Auto-detect" (or select specific type)
4. Click **Write Tag**
5. Check Write Log for confirmation

### Writing Different Data Types

**Boolean (True/False):**
```
Tag: Valve_001.PCmd_Open
Value: True
Type: Auto-detect or BOOL
```

**Integer:**
```
Tag: Counter_001
Value: 42
Type: Auto-detect or DINT
```

**Floating Point:**
```
Tag: LT_Tank_001.inp_sim
Value: 75.5
Type: Auto-detect or REAL
```

### Auto-Detect Rules

The tool automatically determines type based on value:
- `True` or `False` → BOOL
- Contains decimal point (e.g., `1.5`) → REAL
- No decimal point (e.g., `42`) → DINT

**When to Override:**
- Writing `0` or `1` to BOOL tags (specify BOOL)
- Ensuring specific integer size (INT vs DINT)
- Troubleshooting write errors

## Common Use Cases

### Starting a Pump
```
Tag: Pump_001.PCmd_Start
Value: True
Result: Pump receives start command
```

### Setting a Setpoint
```
Tag: PID_TempControl.SetPV
Value: 150.0
Result: Temperature setpoint set to 150°F
```

### Enabling Simulation Mode
```
Tag: Valve_001.cfg_sim
Value: True
Result: Valve enters simulation mode
```

### Writing Simulated Sensor Value
```
Tag: LT_Tank_001.inp_sim
Value: 75.5
Result: Simulated level reads 75.5%
```

### Resetting a Counter
```
Tag: ProductionCounter
Value: 0
Result: Counter reset to zero
```

### Injecting a Fault
```
Tag: TempSensor_001.Sts.BadHealth
Value: True
Result: Simulates sensor fault condition
```

## Tips & Tricks

**Finding Tag Names:**
- Use Tag Browser to discover and copy exact tag names
- Watch for Program scope: `Program:MainProgram.TagName`
- UDT members use dot notation: `Motor.Sts.Running`

**Value Format:**
- Boolean: `True`, `False`, `true`, `false` (case-insensitive)
- Integers: No quotes, no commas: `1000` not `"1,000"`
- Floats: Use decimal point: `50.0` not `50`

**Testing Workflow:**
1. Write initial values with Quick Write
2. Start simulation module
3. Monitor results in Tag Monitor
4. Use Quick Write to override/adjust during test

**Troubleshooting Writes:**
- If write fails, check:
  - Tag name spelling (case-sensitive)
  - Program scope if needed
  - Data type matches tag type
  - Tag is not read-only
  - PLC is in Run mode (some tags)

**Safety:**
- Quick Write bypasses interlocks - be careful!
- Verify you're writing to the correct tag
- Consider impact on running process
- Use simulation tags when possible (`.inp_sim`, `.cfg_sim`)

## Error Messages

**"Not Connected"**
→ Connect to PLC first in Connection section

**"Cannot convert 'xxx' to appropriate data type"**
→ Value format is invalid (e.g., letters in number field)

**"Failed to write to TagName"**
→ Tag doesn't exist, wrong type, or no write permission

**"Missing Information"**
→ Fill in both Tag Name and Value

## Advanced Usage

### Writing to Array Elements
```
Tag: DataArray[5]
Value: 42
```

### Writing to UDT Members
```
Tag: Motor_001.Cfg.MaxSpeed
Value: 1800.0
```

### Writing PlantPAx Commands
```
Tag: Valve_001.PCmd_Open
Value: True
```

### Overriding Auto Mode
```
Tag: PID_001.Cfg.ModeReq
Value: 1    (0=Auto, 1=Manual)
```

## Write Log Management

**Log Display:**
- Shows most recent writes at bottom
- Scrolls automatically to latest entry
- Color-coded: green for success, red for errors

**Clearing Log:**
- Log clears when you disconnect from PLC
- Close and reopen app to start fresh
- Log is not saved between sessions

## Comparison to Ladder Logic

**Quick Write** is like temporarily changing a value in RSLogix/Studio 5000's online edit mode, but:
- ✓ Faster - no need to navigate tree structure
- ✓ Repeatable - just press Write Tag again
- ✓ Logged - see history of what you wrote
- ✗ Temporary - not saved in PLC logic
- ✗ Manual - requires you to click each time

For automated testing, use **Simulation Modules** instead.

## Related Features

- **Tag Monitor**: Watch values after writing
- **Simulation Modules**: Automate repeated writes
- **Tag Browser**: Find correct tag names

## Example Testing Session

**Goal:** Test high-level alarm on tank

1. Enable simulation mode:
   ```
   Tag: LT_Tank_001.cfg_sim
   Value: True
   ```

2. Set level below alarm:
   ```
   Tag: LT_Tank_001.inp_sim
   Value: 50.0
   ```

3. Verify no alarm in Tag Monitor

4. Increase above alarm setpoint:
   ```
   Tag: LT_Tank_001.inp_sim
   Value: 95.0
   ```

5. Verify alarm activates

6. Reset level:
   ```
   Tag: LT_Tank_001.inp_sim
   Value: 50.0
   ```

7. Verify alarm clears

8. Disable simulation:
   ```
   Tag: LT_Tank_001.cfg_sim
   Value: False
   ```

---

**Next:** [Simulation Modules Tab](Simulation-Modules-Tab) | **Previous:** [Tag Monitor Tab](Tag-Monitor-Tab)
