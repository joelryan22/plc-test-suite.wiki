# Tag Monitor Tab

![Tag Monitor Screenshot](images/tag-monitor.png)

The Tag Monitor tab provides real-time monitoring of multiple PLC tags simultaneously.

## Purpose

Use Tag Monitor to:
- Watch tag values change in real-time during testing
- Verify PLC logic is executing correctly
- Monitor multiple related tags at once
- Debug issues by observing actual PLC state

## Interface Overview

### Add Tag Section
- **Tag Name Input**: Enter the full PLC tag name (e.g., `Valve_001.out_cv`)
- **Add Tag Button**: Adds the tag to the monitoring list

### Tag Table
Displays all monitored tags with columns:
- **Tag Name**: Full tag path
- **Value**: Current value (updates on refresh)
- **Actions**: Remove button for each tag

### Refresh Controls
- **Refresh Now**: Manually refresh all tag values once
- **Enable Auto-Refresh**: Automatically refresh every 1 second
  - Button changes to "Disable Auto-Refresh" when active
  - Status bar shows "Auto-refresh enabled"

## How to Use

### Adding Tags

1. Type or paste tag name in **Tag Name** field
2. Click **Add Tag**
3. Tag appears in table with current value

**Tips:**
- Use Tag Browser tab to discover and copy tag names
- Include program scope if needed: `Program:MainProgram.TagName`
- You can add the same tag multiple times if desired (though not recommended)

### Removing Tags

Click the **Remove** button in the Actions column for any tag you want to stop monitoring.

### Manual Refresh

Click **Refresh Now** to read all tag values once. Useful when:
- You just added new tags
- Auto-refresh is disabled
- You want to see current state without waiting

### Auto-Refresh

**To Enable:**
1. Click **Enable Auto-Refresh (1s)**
2. Button text changes to "Disable Auto-Refresh"
3. Tags refresh automatically every second

**To Disable:**
1. Click **Disable Auto-Refresh**
2. Refreshing stops
3. Button text reverts

**Note:** Auto-refresh continues until you disable it or disconnect from PLC.

## Common Use Cases

### Testing Valve Operations
Monitor all valve-related tags:
```
Valve_001.out_cv        - Command value (0-100%)
Valve_001.inp_simZSO    - Open limit switch
Valve_001.inp_simZSC    - Closed limit switch
Valve_001.Sts.Opened    - Status: fully opened
Valve_001.Sts.Closed    - Status: fully closed
```

### Watching PID Loop
Monitor PID components:
```
PID_001.SetPV       - Setpoint
PID_001.inp_PV      - Process variable (actual)
PID_001.out_cv      - Control variable (output)
PID_001.Sts.Error   - Current error
```

### Debugging Interlocks
Watch conditions and results:
```
Tank_Level_High      - High level switch
Pump_Running         - Pump status
Valve_Permit         - Interlock permit
Alarm_Active         - Alarm state
```

## Tips & Tricks

**Performance:**
- Monitoring many tags (50+) may slow refresh rate
- Consider using multiple monitoring sessions for different areas
- Disable auto-refresh when not actively watching

**Tag Names:**
- Copy tags from Tag Browser to avoid typos
- Use consistent naming for easier troubleshooting
- Add comments in your notebook about what you're monitoring

**Workflow Integration:**
- Keep Tag Monitor open while running simulations
- Use alongside Quick Write for manual testing
- Combine with Simulation Modules for complex scenarios

**Error Handling:**
- Tags that fail to read show "ERROR" in red
- Common causes: wrong tag name, wrong scope, tag doesn't exist
- Use Tag Browser to verify tag exists

## Keyboard Shortcuts

- **Enter** in Tag Name field: Same as clicking Add Tag
- **Delete/Backspace** on selected tag: Removes tag (if Remove button has focus)

## Limitations

- Auto-refresh rate is fixed at 1 second (not configurable)
- Tag values are read in batch - if one fails, others may show stale data
- Very large UDT structures may be slow to read
- Arrays must be read individually (e.g., `Array[0]`, `Array[1]`)

## Related Features

- **Tag Browser**: Discover available tags
- **Quick Write**: Write values to monitored tags
- **Simulation Modules**: Create automated testing scenarios

## Example Monitoring Session

**Scenario:** Testing tank fill operation

1. Add these tags to monitor:
   - `FillValve.out_cv`
   - `LT_Tank_001.inp_PV`
   - `FT_Flow_001.inp_PV`
   - `Tank_Full_Alarm`

2. Enable Auto-Refresh

3. In Quick Write tab, write `True` to `FillValve.PCmd_Open`

4. Watch in Tag Monitor:
   - `FillValve.out_cv` increases
   - `FT_Flow_001.inp_PV` shows flow
   - `LT_Tank_001.inp_PV` rises
   - `Tank_Full_Alarm` activates at threshold

5. Write `False` to `FillValve.PCmd_Open`

6. Verify all values return to expected states

---

**Next:** [Quick Write Tab](Quick-Write-Tab) | **Previous:** [Home](Home)
