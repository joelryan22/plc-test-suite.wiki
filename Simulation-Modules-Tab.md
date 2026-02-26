# Simulation Modules Tab

![Simulation Modules Screenshot](images/simulation-modules.png)

The Simulation Modules tab is the core feature of PLC Test Suite, enabling you to create sophisticated, reusable test scenarios using Python scripting.

## Purpose

Use Simulation Modules to:
- Automate complex test sequences
- Create realistic process simulations
- Test PLC logic before field installation
- Inject faults and verify alarm/interlock response
- Document test procedures in reusable modules
- Share test scenarios with team members

## Interface Overview

### Left Panel: Module Management
- **Module List**: All modules in current session
- **+ New Module**: Create blank module
- **💾 Save Module**: Save to `.simmod` file
- **📂 Load Module**: Load from file
- **🗑 Delete Module**: Remove module from list

### Right Panel: Module Editor

**Name/Description/Interval:**
- Module name and description
- Execution interval (seconds) for loop script

**Simulation Tags:**
- Tags that are set to `True` on start, `False` on stop
- Typically PlantPAx `.cfg_sim` tags

**Input Tags:**
- Tags read from PLC (not written)
- Each has alias for use in scripts

**Output Tags:**
- Tags written to PLC (not read)
- Each has alias for use in scripts

**Script Tabs:**
1. **Init Script**: Runs once at startup
2. **Loop Script**: Runs repeatedly at interval
3. **User Inputs**: Interactive controls

**Run Controls:**
- ▶ **Start Module**: Begin execution
- ⏹ **Stop Module**: End execution
- Status indicator (Running/Stopped)

**Execution Log:**
- Shows script output and errors
- Collapsible to save space
- Clear Log button

## Creating a Module

### Step 1: Basic Configuration

1. Click **+ New Module**
2. Enter descriptive name (e.g., "Tank Fill Test")
3. Add description explaining what it tests
4. Set interval (1.0 seconds is typical)

### Step 2: Add Simulation Tags

These tags are automatically enabled when you start the module.

**Example:**
```
plcts_sim_valves.0
Valve_001.cfg_sim
LT_Tank_001.cfg_sim
FT_Flow_001.cfg_sim
```

**Click "Remove Selected" to delete any tag.**

### Step 3: Add Input Tags

Tags you want to READ from the PLC in your scripts.

**Format:**
- **Tag**: Full PLC tag name
- **Alias**: Short variable name for scripts (no dots/spaces)

**Example:**
```
Tag: Valve_001.out_cv          Alias: valve_cmd
Tag: PID_001.SetPV             Alias: setpoint
Tag: Tank_Level.inp_PV         Alias: actual_level
```

**Click "Remove" button to delete any tag.**

### Step 4: Add Output Tags

Tags you want to WRITE to in your scripts.

**Format:**
- **Tag**: Full PLC tag name  
- **Alias**: Short variable name for scripts

**Example:**
```
Tag: LT_Tank_001.inp_sim       Alias: tank_level
Tag: FT_Flow_001.inp_sim       Alias: flow_rate
Tag: Valve_001.inp_simZSO      Alias: valve_open
```

**Click "Remove" button to delete any tag.**

### Step 5: Add User Inputs (Optional)

Interactive controls you can adjust while simulation runs.

**Types:**
- **float**: Decimal number with spinbox
- **int**: Whole number with spinbox
- **momentary**: Button (True while held)
- **toggle**: ON/OFF button (persistent state)

**To Add:**
1. Enter Alias (e.g., `manual_override`)
2. Select Type
3. Enter Label (e.g., "Manual Override")
4. Click "Add Input"

**To Edit:**
1. Select input in list
2. Click "Edit Selected"
3. Fields populate - modify and re-add

**To Delete:**
1. Select input in list
2. Click "Delete Selected"

### Step 6: Write Init Script

Runs ONCE when module starts. Use it to:
- Set initial values for output tags
- Initialize variables used in loop
- Read current input states

**Example:**
```python
# Set initial conditions
tank_level = 0.0
flow_rate = 0.0
filling = False

# Read current state
current_setpoint = setpoint
```

**Syntax highlighting helps catch errors.**

### Step 7: Write Loop Script

Runs REPEATEDLY at the interval you set. This is your main simulation logic.

**Example:**
```python
import random

# Simulate valve response to command
if valve_cmd > 10:
    valve_open = True
    flow_rate = valve_cmd * 2.0  # Scale command to flow
else:
    valve_open = False
    flow_rate = 0.0

# Accumulate level based on flow
if flow_rate > 0:
    tank_level += (flow_rate / 60) / 50  # flow/sec / tank_area
    
# Add realistic noise
tank_level += random.uniform(-0.1, 0.1)

# Prevent overflow
if tank_level > 100:
    tank_level = 100.0
elif tank_level < 0:
    tank_level = 0.0
```

**Available in scripts:**
- All input tag aliases (read-only values)
- All output tag aliases (read-write values)
- All user input aliases (read-only values)
- Standard Python: `import`, `if`, `for`, functions, etc.
- Math: `import random`, `import math`
- Variables persist between loop iterations

### Step 8: Save Module

1. Click **💾 Save Module**
2. Choose location and filename
3. File extension: `.simmod`
4. Share file with team or commit to Git

## Running a Module

### Starting

1. **Ensure PLC is connected** (green status indicator)
2. Select module from list
3. Click **▶ Start Module**

**What happens:**
1. All simulation tags written `True`
2. Init script executes once
3. Loop begins running at interval
4. User inputs become active

### While Running

**Monitor execution:**
- Check Execution Log for errors
- Watch output in Tag Monitor tab
- Observe PLC behavior

**Adjust user inputs:**
- Change spinbox values
- Press momentary buttons
- Toggle switches
- **Values update immediately in next loop cycle**

**Collapse log:**
- Click "▼ Execution Log" to collapse
- Gives more space for editor
- Click again to expand

### Stopping

1. Click **⏹ Stop Module**

**What happens:**
1. Loop stops executing
2. All simulation tags written `False`
3. PLC returns to normal operation
4. User inputs disabled

**Note:** Stopping does NOT reset output tag values. They remain at last written value.

## Module Management

### Loading Modules

1. Click **📂 Load Module**
2. Select `.simmod` file
3. Module added to list and auto-selected

### Saving Over Existing

1. Select module to save
2. Click **💾 Save Module**
3. Choose same filename to overwrite

### Deleting Modules

1. Select module in list
2. Click **🗑 Delete Module**
3. Confirm deletion
4. Module removed from session (file unchanged)

### Sharing Modules

- Commit `.simmod` files to version control
- Share files via email/network drive
- Document any special requirements in description field

## Scripting Guide

### Available Variables

**Input Tag Aliases:**
- Read from PLC each loop
- Values automatically updated
- DO NOT assign to these (read-only)

**Output Tag Aliases:**
- Written to PLC each loop
- You assign values in script
- Changes reflected in PLC

**User Input Aliases:**
- Read from UI controls
- Values updated in real-time
- DO NOT assign to these (read-only)

**Custom Variables:**
- Any variable you create persists between loops
- Use for counters, state tracking, etc.

### Python Features

**Imports:**
```python
import random
import math
import time
```

**Conditionals:**
```python
if valve_cmd > 50:
    flow = 200.0
elif valve_cmd > 10:
    flow = 100.0
else:
    flow = 0.0
```

**Loops:**
```python
for i in range(10):
    tank_level += 1.0
```

**Functions:**
```python
def calculate_flow(valve_position):
    return valve_position * 2.0

flow = calculate_flow(valve_cmd)
```

**State Tracking:**
```python
# Initialize in init script
if 'state' not in dir():
    state = 'idle'

# Use in loop script
if state == 'idle' and start_button:
    state = 'filling'
elif state == 'filling' and tank_level > 90:
    state = 'full'
```

### Common Patterns

**Process Lag:**
```python
# Slow approach to target
target = valve_cmd * 1.0
actual += (target - actual) * 0.2  # 20% per cycle
```

**Dead Time:**
```python
# 5-second delay buffer
if 'history' not in dir():
    history = [0.0] * 5

history.append(valve_cmd)
delayed_cmd = history.pop(0)
```

**Random Noise:**
```python
import random
sensor += random.uniform(-1.0, 1.0)
```

**Random Disturbances:**
```python
import random

if 'disturbance_timer' not in dir():
    disturbance_timer = 0

disturbance_timer -= 1
if disturbance_timer <= 0:
    disturbance_timer = random.randint(20, 50)
    # Inject disturbance
    pressure += random.uniform(-10, 10)
```

**Timers:**
```python
# In init script
timer = 0

# In loop script (assuming 1-second interval)
timer += 1
if timer > 30:  # 30 seconds elapsed
    do_something()
    timer = 0
```

## User Input Controls

### Float/Int Spinboxes

**Purpose:** Adjustable numeric values

**Use cases:**
- Flow rate override
- Setpoint adjustment
- Disturbance magnitude
- Scaling factors

**Example:**
```python
# User input: flow_override (float)
if manual_mode:
    flow = flow_override
else:
    flow = calculate_normal_flow()
```

### Momentary Buttons

**Purpose:** True only while held down

**Use cases:**
- Fault injection (sensor failure)
- Manual reset buttons
- Trigger one-time events

**Example:**
```python
# User input: inject_fault (momentary)
if inject_fault:
    sensor_value = 0.0  # Fault condition
    sensor_health = False
```

### Toggle Buttons

**Purpose:** Persistent ON/OFF state

**Use cases:**
- Auto/Manual mode selection
- Enable/disable features
- Bypass interlocks (for testing)

**Example:**
```python
# User input: manual_mode (toggle)
if manual_mode:
    # Manual control
    valve_cmd = manual_valve_position
else:
    # Auto control from PID
    valve_cmd = pid_output
```

## Execution Log

### Log Contents

**Success messages:**
```
[14:23:45] Starting module: Tank Fill Test
[14:23:45] Enabled simulation for 4 tag(s)
[14:23:45] Module running (interval: 1.0s)
```

**Script errors:**
```
[14:23:47] Script error in loop_script: NameError: name 'flow_rat' is not defined
```

**Write confirmations:**
```
[14:23:46] Wrote 75.5 to LT_Tank_001.inp_sim
```

### Collapsing Log

- Click "▼ Execution Log" button
- Log hides, button shows "▶ Execution Log (collapsed)"
- More space for editor and user inputs
- Click again to expand

### Clearing Log

- Click "Clear Log" button
- Removes all messages
- Useful when log gets long

## Troubleshooting

**"Script error: name 'xxx' is not defined"**
- Check alias spelling in script
- Verify alias exists in tags or user inputs
- Remember: aliases are case-sensitive

**"Failed to enable simulation tags"**
- Check tag names in Simulation Tags list
- Verify tags exist using Tag Browser
- Ensure PLC is connected

**Module starts but values don't change**
- Check Execution Log for script errors
- Verify loop script is actually writing to output aliases
- Use `print()` statements to debug:
  ```python
  print(f"valve_cmd = {valve_cmd}")
  ```

**User inputs not working**
- Ensure user input was saved with module
- Check alias spelling in loop script
- Verify input appears in "Live Controls" section

**Module runs but PLC doesn't respond**
- Check output tag names in Tag Browser
- Verify simulation mode is enabled (`.cfg_sim`)
- Use Tag Monitor to see if writes are working

## Best Practices

**Naming:**
- Use descriptive module names
- Add comments explaining non-obvious logic
- Use meaningful aliases: `tank_level` not `t1`

**Testing:**
- Start simple - verify basic behavior works
- Add complexity incrementally
- Test with real PLC before field deployment

**Organization:**
- One module per test scenario
- Group related modules by system/area
- Use consistent naming conventions

**Safety:**
- Always test on development PLC first
- Verify simulation mode is properly enabled/disabled
- Document any safety considerations in description

**Performance:**
- Keep intervals reasonable (0.5-2 seconds typical)
- Don't read/write excessive tags
- Optimize calculations if loop runs slowly

## Example Modules

See these example pages:
- [Tank Fill Simulation](Example-Tank-Fill)
- [PID Loop Simulation](Example-PID-Loop)
- [Fault Injection Testing](Example-Fault-Injection)
- [Valve Sequencing](Example-Valve-Sequencing)

---

**Next:** [Tag Browser Tab](Tag-Browser-Tab) | **Previous:** [Quick Write Tab](Quick-Write-Tab)
