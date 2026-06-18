# Quick Start Tutorial

This tutorial walks you through your first session with PLC Test Suite - from connecting to the PLC to running your first simulation module.

**Time required:** 15-20 minutes

**Prerequisites:**
- PLC Test Suite installed ([Installation Guide](Installation-Guide))
- Allen-Bradley PLC with EtherNet/IP
- Network access to PLC
- PLC IP address known

## Overview

You'll learn to:
1. Connect to your PLC
2. Discover available tags
3. Monitor tag values in real-time
4. Write values to tags
5. Create and run a simulation module

## Step 1: Launch and Connect

### Launch the Application

**Windows:**
```bash
plc-test-suite
```

**Mac/Linux:**
```bash
plc-test-suite
```

Or if installed locally:
```bash
cd plc-test-suite
python -m plc_test_suite.main
```

**Expected:** GUI window opens with "PLC Test Suite - PlantPAx Simulation Tool" title.

### Connect to PLC

1. **Locate the PLC Connection section** at the top
   - Shows: PLC IP Address field, Connect button, Status indicator

2. **Enter your PLC IP address**
   - Example: `192.168.1.10`
   - Or whatever your PLC's IP is
4. [Optional] Enter PLC Heartbeat Tag to Track Connection in Controller
   - Example: `plcts_heartbeat`
   - This tag can be used to reset simulation bits if connection fails
3. **Click "Connect"**

**Success indicators:**
- Status changes to "🟢 Connected" in green
- Status bar shows "Connected to [IP]"
- Disconnect button becomes active

**If connection fails:**
- Verify IP address is correct
- Test with `ping [IP]` in terminal
- Check network cable/WiFi connection
- Ensure PLC is powered on and in Run mode

## Step 2: Explore Tag Browser

Now that you're connected, let's discover what tags are available.

### Load PLC Tags

1. **Click the "Tag Browser" tab**

2. **Click "🔄 Load Tags from PLC"**
   - Progress dialog appears
   - Takes 10-30 seconds depending on program size

3. **Wait for "Success" message**
   - Shows number of tags loaded
   - Tags appear in tree view

### Search for Tags

Let's find some tags to work with:

1. **Type in the Search box:** `valve`
   - Tree filters to show only matching tags
   - Counter shows filtered/total

2. **Clear search** (delete text)
   - All tags reappear

3. **Try searching for your equipment**
   - Example: `LT_` finds level transmitters
   - Example: `XV_` finds valves
   - Example: `PID` finds PID controllers

### Expand a UDT

1. **Find a tag with ► arrow** (indicates UDT structure)

2. **Click the ► arrow**
   - UDT expands showing members
   - Each member has its own data type

3. **Example with PlantPAx valve:**
   ```
   ► Valve_001 (P_Valve)
     ├─ Cfg
     │  └─ cfg_sim (BOOL)
     ├─ Cmd
     │  ├─ OpenRequest (BOOL)
     │  └─ CloseRequest (BOOL)
     └─ Sts
        ├─ Opened (BOOL)
        └─ Closed (BOOL)
   ```

### Copy a Tag

1. **Double-click any tag name**
   - Full path copied to clipboard
   - Green "✓ Copied" confirmation appears

2. **You'll use this to paste tags into other tabs**

**Keep Tag Browser open** - you'll reference it throughout the tutorial.

## Step 3: Monitor Tags

### Add Tags to Monitor

1. **Go to "Tag Monitor" tab**

2. **Paste a tag name** from Tag Browser
   - Click in "Tag Name" field
   - Ctrl+V (or Cmd+V on Mac)
   - Or type manually

3. **Click "Add Tag"**
   - Tag appears in table with current value

4. **Add a few more tags**
   - Good examples:
     - A valve command: `Valve_001.out_cv`
     - A sensor value: `LT_Tank_001.inp_PV`
     - A status bit: `Pump_001.Sts.Running`

### Refresh Values

1. **Click "Refresh Now"**
   - All tag values update

2. **Click "Enable Auto-Refresh (1s)"**
   - Tags refresh every second automatically
   - Watch values change in real-time

**Pro tip:** Keep Tag Monitor visible while testing to see PLC response.

## Step 4: Write to a Tag

Let's manually control something using Quick Write.

### Find a Safe Tag to Test

**Best choices:**
- Simulation enable bit: `.cfg_sim`
- Simulated input: `.inp_sim`
- A test/spare tag

**Avoid:**
- Production equipment commands
- Safety-related tags
- Tags controlling active processes

### Write a Boolean Value

1. **Go to "Quick Write" tab**

2. **Enter tag name** (or paste from Tag Browser)
   - Example: `Valve_001.cfg_sim`

3. **Enter value:** `True`

4. **Leave Data Type as:** "Auto-detect"

5. **Click "Write Tag"**

**Success:**
- Write Log shows: "✓ Successfully wrote True to Valve_001.cfg_sim"
- Status bar confirms write

### Write a Numeric Value

1. **Enter a different tag**
   - Example: `LT_Tank_001.inp_sim`

2. **Enter value:** `75.5`

3. **Click "Write Tag"**

### Verify in Tag Monitor

1. **Switch to Tag Monitor tab**
2. **Add the tag you just wrote** (if not already there)
3. **Click "Refresh Now"**
4. **Verify value matches** what you wrote

**Concept check:** You just manually controlled the PLC from your computer!

## Step 5: Create Your First Simulation Module

Now for the powerful part - automation. Let's create a simple simulation that makes a tank level rise and fall based on a valve command.

### Create New Module

1. **Go to "Simulation Modules" tab**

2. **Click "+ New Module"** (left panel)
   - New module appears in list
   - Editor loads on right

3. **Enter module details:**
   - **Name:** `My First Simulation`
   - **Description:** `Tank level responds to valve command`
   - **Interval:** `1.0` seconds

### Add Simulation Tags

These tags are automatically enabled when you start the module.

1. **In "Simulation Tags" section:**
   - Enter: `Valve_001.cfg_sim`
   - Click "Add"
   - Enter: `LT_Tank_001.cfg_sim`
   - Click "Add"

**What this does:** When you start the module, both tags are written `True` (enabling simulation mode).

### Add Input Tags

These are values you READ from the PLC.

1. **In "Input Tags" section:**
   - **Tag:** `Valve_001.out_cv`
   - **Alias:** `valve_cmd`
   - Click "Add"

**What this does:** Each loop cycle, reads valve command from PLC and stores in variable `valve_cmd`.

### Add Output Tags

These are values you WRITE to the PLC.

1. **In "Output Tags" section:**
   - **Tag:** `LT_Tank_001.inp_sim`
   - **Alias:** `tank_level`
   - Click "Add"

**What this does:** Each loop cycle, writes variable `tank_level` to the PLC.

### Write Init Script

Click the "Init Script" tab and enter:

```python
# Set initial tank level
tank_level = 0.0
```

**What this does:** Runs once when module starts. Sets level to 0.

### Write Loop Script

Click the "Loop Script" tab and enter:

```python
# Simulate tank filling/draining based on valve
if valve_cmd > 50:
    # Valve open > 50% - fill tank
    tank_level += 2.0
elif valve_cmd < 50:
    # Valve open < 50% - drain tank
    tank_level -= 1.0

# Keep level in realistic range
if tank_level > 100:
    tank_level = 100.0
elif tank_level < 0:
    tank_level = 0.0
```

**What this does:** 
- Runs every 1 second
- Reads `valve_cmd` from PLC
- Adjusts `tank_level` up or down
- Writes `tank_level` back to PLC

**Editor tip:** As you type, the editor autocompletes your aliases (like `valve_cmd`
and `tank_level`), flags syntax errors in the gutter, and shows help when you hover
over a function. See [Script Editor](Simulation-Modules-Tab#script-editor).

### Save Module

1. **Click "💾 Save Module"** (left panel)
2. **Choose location and filename**
   - Example: `My_First_Simulation.simmod`
3. **Click Save**

**Your module is now saved** and can be loaded/shared later.

## Step 6: Run the Simulation

### Start the Module

1. **Ensure PLC is still connected** (green status)

2. **Click "▶ Start Module"**

**What happens:**
- Status changes to "● Running" in green
- Execution Log shows:
  ```
  [14:23:45] Starting module: My First Simulation
  [14:23:45] Enabled simulation for 2 tag(s)
  [14:23:45] Module running (interval: 1.0s)
  ```

### Watch It Work

1. **Open Tag Monitor in another window** (if possible)
   - Or switch tabs to check
   - Add tags: `Valve_001.out_cv` and `LT_Tank_001.inp_sim`

2. **In PLC or HMI, adjust the valve command**
   - Or use Quick Write to set `Valve_001.PCmd_Open` to `True`

3. **Watch in Tag Monitor:**
   - `Valve_001.out_cv` goes high (>50%)
   - `LT_Tank_001.inp_sim` starts increasing
   - It increases by 2.0 every second!

4. **Close the valve** (set command <50%)
   - Level starts decreasing
   - Decreases by 1.0 every second

**Success!** You've automated PLC simulation.

### Stop the Module

1. **Click "⏹ Stop Module"**

**What happens:**
- Loop stops running
- Status changes to "Stopped" in gray
- Simulation tags disabled (set to `False`)
- PLC returns to normal operation

## Step 7: Add Interactivity (Bonus)

Let's make it more interactive with user inputs.

### Add a User Input

1. **Click "User Inputs" tab** in the editor

2. **In "Add New User Input" section:**
   - **Alias:** `fill_rate`
   - **Type:** `float`
   - **Label:** `Tank Fill Rate`
   - Click "Add Input"

**User input appears** in both the list and "Live Controls" panel with a spinbox.

### Update Loop Script

Modify your loop script to use the user input:

```python
# Simulate tank filling/draining based on valve
if valve_cmd > 50:
    # Valve open > 50% - fill tank at adjustable rate
    tank_level += fill_rate
elif valve_cmd < 50:
    # Valve open < 50% - drain tank
    tank_level -= 1.0

# Keep level in realistic range
if tank_level > 100:
    tank_level = 100.0
elif tank_level < 0:
    tank_level = 0.0
```

### Save and Restart

1. **Save module** (💾)
2. **Stop if running** (⏹)
3. **Start module** (▶)

### Adjust While Running

1. **In "Live Controls" panel:**
   - Change "Tank Fill Rate" spinbox
   - Try values like `0.5`, `2.0`, `5.0`

2. **Watch in Tag Monitor:**
   - Fill rate changes immediately!
   - Tank level increases faster/slower

**This is powerful:** Adjust simulation parameters in real-time without stopping or editing code.

## What You've Learned

✅ Connect to PLC  
✅ Browse and search tags  
✅ Monitor tag values  
✅ Write values manually  
✅ Create simulation modules  
✅ Add input/output tags  
✅ Write Python simulation logic  
✅ Run automated simulations  
✅ Add interactive controls  

## Next Steps

### Expand Your Simulation

Try adding:
- **More realistic behavior:**
  ```python
  import random
  tank_level += random.uniform(-0.5, 0.5)  # Add noise
  ```

- **Process lag:**
  ```python
  # Slowly approach target
  target_level = valve_cmd * 1.0
  tank_level += (target_level - tank_level) * 0.2
  ```

- **Alarms:**
  ```python
  if tank_level > 90:
      high_alarm = True
  else:
      high_alarm = False
  ```

- **Auto-stop when a condition is met:**
  ```python
  # Ends the simulation gracefully (disables sim tags, resets the UI)
  if tank_level >= 100:
      stop("tank full")
  ```
  Use `stop("reason")` rather than `exit()` — see
  [Stopping from a Script](Simulation-Modules-Tab#stopping-from-a-script).

### Try Different Scenarios

**PID Simulation:**
- Read PID setpoint and output
- Simulate pressure/temperature responding to valve
- Add random disturbances

**Fault Injection:**
- Add momentary button user input
- When pressed, set sensor to fault value
- Test alarm and interlock logic

**Sequence Testing:**
- Simulate multiple equipment pieces
- Test startup/shutdown sequences
- Verify interlocks work correctly

### Explore Other Features

- **Tag Browser:** Expand more UDTs, explore PlantPAx structures
- **Save/Load Modules:** Build a library of test scenarios
- **Share with Team:** Commit `.simmod` files to Git

## Common Issues

**Module won't start:**
- Check PLC is connected (green status)
- Verify tag names in Tag Browser
- Look for errors in Execution Log

**Tags not updating:**
- Check simulation tags are enabled (`.cfg_sim`)
- Verify output tags are being assigned in script
- Use Tag Monitor to confirm PLC is receiving writes

**Script errors:**
- Check Execution Log for error messages
- Verify all aliases match exactly
- Remember Python is case-sensitive and indent-sensitive

**Values seem wrong:**
- Add `print()` statements to debug:
  ```python
  print(f"valve_cmd = {valve_cmd}")
  print(f"tank_level = {tank_level}")
  ```
- Check Execution Log for output

## Tips for Success

**Start Simple:**
- Begin with basic logic
- Test each piece before adding complexity
- Add features incrementally

**Use Tag Browser:**
- Always verify tag names before using
- Copy/paste to avoid typos
- Explore UDT structures to understand organization

**Monitor While Testing:**
- Keep Tag Monitor open
- Watch your outputs update
- Verify PLC is responding as expected

**Document Your Work:**
- Use descriptive module names
- Add comments in scripts
- Fill in description field explaining what module tests

**Save Often:**
- Save modules after changes
- Commit to Git if using version control
- Back up important test scenarios

**Monitor Heartbeat from PLC:**
- Monitor your heartbeat tag in the PLC and reset values if connection fails
- This avoids writing a `true` value to a tag during simulation and it not returning to false if the controller is taken offline

## Getting Help

**Stuck on something?**
- Check [Simulation Modules Tab](Simulation-Modules-Tab) wiki for details
- Review [Common Issues](Common-Issues) troubleshooting guide
- Search [GitHub Issues](https://github.com/yourusername/plc-test-suite/issues)
- Create new issue if you found a bug

**Want to learn more?**
- Read the full [User Interface Guide](Home#user-interface-guide)
- Check out [Example Modules](Home#examples)
- Explore [Python Scripting Guide](Python-Scripting-Guide)

---

**Congratulations!** You've completed the Quick Start Tutorial. You're now ready to create sophisticated test scenarios for your PlantPAx systems.

---

**Previous:** [Installation Guide](Installation-Guide) | **Back to:** [Home](Home)
