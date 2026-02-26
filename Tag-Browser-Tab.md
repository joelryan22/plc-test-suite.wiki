# Tag Browser Tab

![Tag Browser Screenshot](images/tag-browser.png)

The Tag Browser tab discovers and displays all available PLC tags, including the ability to expand UDT structures.

## Purpose

Use Tag Browser to:
- Discover what tags exist in the PLC
- Find correct tag names and spellings
- Explore UDT (User Defined Type) structures
- Copy tag names for use in other tabs
- Verify tag data types before writing

## Interface Overview

### Top Controls
- **🔄 Load Tags from PLC**: Fetches all controller-scoped tags
- **Search**: Filter tags by name (real-time)
- **Tag Counter**: Shows visible/total tag count

### Tag Tree
- **Expandable hierarchy**: Click ► to expand UDTs
- **Columns**:
  - Tag Name: Full tag path
  - Data Type: BOOL, DINT, REAL, or UDT name
- **Color coding**: Alternating row colors for readability
- **Sorting**: Click column headers to sort

### Bottom Controls
- **📋 Copy Selected Tag**: Copies highlighted tag to clipboard

## How to Use

### Loading Tags

1. **Ensure PLC is connected**
2. Click **🔄 Load Tags from PLC**
3. **Progress dialog** shows loading status
4. Wait for completion (can take 10-30 seconds for large programs)
5. **Success message** shows tag count

**What gets loaded:**
- All controller-scoped tags
- Tag data types
- Array dimensions
- UDT templates

**What doesn't get loaded:**
- Program-scoped tags (load separately if needed)
- Tag values (use Tag Monitor for values)

### Searching for Tags

1. Type in **Search** box
2. Tree filters in real-time
3. Only matching tags remain visible
4. Counter shows filtered/total

**Search tips:**
- Search is case-insensitive
- Partial matches work: "valve" finds "FillValve", "DrainValve", etc.
- Clear search box to show all tags again

### Copying Tag Names

**Method 1: Double-click**
- Double-click any tag name
- Full path copied to clipboard
- Green confirmation message appears

**Method 2: Copy button**
- Click to select a tag
- Click **📋 Copy Selected Tag**
- Full path copied to clipboard

**Then:**
- Paste into Tag Monitor, Quick Write, or Module Editor
- Ctrl+V (or Cmd+V on Mac) to paste

### Expanding UDTs

**Expandable items:**
- Tags with ► arrow are UDTs
- Click ► to expand
- Shows all members with their types

**Example:**
```
► Motor_001 (P_Motor)
  ├─ Cfg (P_Motor_Cfg)
  │  ├─ MaxSpeed (REAL)
  │  └─ MinSpeed (REAL)
  ├─ Sts (P_Motor_Sts)
  │  ├─ Running (BOOL)
  │  └─ Faulted (BOOL)
  └─ Cmd (P_Motor_Cmd)
     ├─ Start (BOOL)
     └─ Stop (BOOL)
```

**Nested UDTs:**
- Can expand multiple levels
- Click ► on any member that's also a UDT
- Full path shown (e.g., `Motor_001.Sts.Running`)

**Copying members:**
- Double-click any member to copy full path
- Example: `Motor_001.Sts.Running` copied to clipboard

### Protected Structures

Some UDTs can't be expanded:

**Add-On Instructions (AOIs):**
- Internal AOI structures are protected
- Shows: "Protected structure (AOI or system tag)"
- This is normal - not an error
- You can still use the tag, just can't browse inside

**System Tags:**
- Some built-in tags are protected
- Same "Protected structure" message

**To use these tags:**
- Copy the base tag name
- Look up member names in documentation
- Manually type full path: `AOI_Tag.MemberName`

## Common Use Cases

### Finding PlantPAx Tags

**Search for specific equipment:**
```
Search: "valve"
Results: Valve_001, FillValve, DrainValve, etc.
```

**Explore PlantPAx structure:**
```
Valve_001 (P_Valve)
├─ Cfg
│  ├─ cfg_sim (BOOL)          ← Simulation enable
│  └─ TravelTime (REAL)
├─ Cmd
│  ├─ OpenRequest (BOOL)
│  └─ CloseRequest (BOOL)
├─ Inp
│  ├─ inp_sim (BOOL)          ← Simulation input enable
│  ├─ inp_simZSO (BOOL)       ← Sim open limit
│  └─ inp_simZSC (BOOL)       ← Sim close limit
└─ Sts
   ├─ Opened (BOOL)
   └─ Closed (BOOL)
```

### Building Simulation Modules

1. Load tags from PLC
2. Search for equipment to simulate
3. Expand UDTs to find simulation tags
4. Double-click to copy paths
5. Paste into Simulation Module editor

**Workflow:**
```
Search: "LT_Tank"
Expand: LT_Tank_001
Find: inp_sim (REAL)
Copy: LT_Tank_001.inp_sim
Paste into: Simulation Module output tags
```

### Finding Tag Data Types

**Before writing:**
1. Search for tag
2. Check Data Type column
3. Know what type to write

**Example:**
```
Tag: Counter_001
Type: DINT
→ Write integer values only
```

### Discovering Available Sensors

**Find all level transmitters:**
```
Search: "LT_"
Results: All tags starting with LT_
```

**Find all temperatures:**
```
Search: "TT_"
Results: All tags starting with TT_
```

## Performance Notes

**Initial Load:**
- First load takes 10-30 seconds
- Depends on program size
- Larger programs = longer load time

**Subsequent Searches:**
- Searching is instant
- Expanding UDTs is fast for most types
- Protected UDTs may have slight delay

**Best Practices:**
- Load tags once per session
- Use search to narrow results
- Don't re-load unless tags changed

## Tag Tree Details

### Tree Structure

**Controller-scoped tags** appear at root level:
```
Controller Tags
├─ Tag_001
├─ Tag_002
└─ MyUDT
   ├─ Member1
   └─ Member2
```

**Program-scoped tags** require prefix:
```
To access manually:
Program:MainProgram.Tag_001
```

### Data Types

**Primitive types:**
- BOOL: Boolean (True/False)
- SINT: Small integer (8-bit)
- INT: Integer (16-bit)
- DINT: Double integer (32-bit)
- LINT: Long integer (64-bit)
- REAL: Floating point (32-bit)
- LREAL: Long real (64-bit)
- STRING: Text string

**Complex types:**
- Custom UDT names (e.g., P_Motor, P_Valve)
- Rockwell Add-On Instructions
- PlantPAx faceplates

**Arrays:**
- Shown with dimension info in tooltip
- Access elements: `ArrayTag[0]`, `ArrayTag[1]`

## Limitations

**What Tag Browser Shows:**
- Controller-scoped tags only
- Tag names and types
- UDT structure (when accessible)

**What Tag Browser Doesn't Show:**
- Tag values (use Tag Monitor instead)
- Program-scoped tags (add manually if needed)
- Tag descriptions/comments
- Online/offline status
- Force status

**Protected Content:**
- AOI internal structures
- Some system tags
- Encrypted/sealed Add-Ons

## Tips & Tricks

**Efficient Searching:**
- Use prefixes: "XV_" for valves, "LT_" for levels
- Search partial names: "tank" finds "Tank_001", "MainTank", etc.
- Clear search to see everything again

**Navigating Large Lists:**
- Sort by clicking column headers
- Use search to narrow results
- Expand only what you need

**Working with Modules:**
1. Keep Tag Browser open in one window
2. Simulation Modules in another
3. Copy tags from Browser
4. Paste into Module editor

**Documentation:**
- Export tag list by selecting all and copying
- Paste into spreadsheet for documentation
- Take screenshots of key UDT structures

**Troubleshooting:**
- If tag not in browser, check Program scope
- If can't expand, it may be AOI (protected)
- Reload if tags were recently added to PLC

## Keyboard Shortcuts

- **Ctrl+F** (or Cmd+F): Focus search box
- **Enter**: Expand/collapse selected item
- **Up/Down arrows**: Navigate tree
- **Ctrl+C** (or Cmd+C): Copy selected tag

## Integration with Other Tabs

**From Tag Browser to Tag Monitor:**
1. Double-click tag in Browser
2. Go to Tag Monitor tab
3. Paste in Tag Name field
4. Click Add Tag

**From Tag Browser to Quick Write:**
1. Copy tag from Browser
2. Go to Quick Write tab
3. Paste in Tag Name field
4. Enter value and write

**From Tag Browser to Simulation Module:**
1. Copy tag from Browser
2. Go to Simulation Modules tab
3. Paste in Input/Output/Sim tag field
4. Add alias and click Add

## Example Session

**Goal:** Set up simulation for a tank system

1. **Load tags**: Click 🔄 Load Tags from PLC
2. **Find tank level**: Search "LT_Tank"
3. **Expand transmitter**: Click ► on LT_Tank_001
4. **Copy simulation tag**: Double-click `LT_Tank_001.inp_sim`
5. **Go to Simulation Modules** tab
6. **Add as output tag**:
   - Tag: (paste) `LT_Tank_001.inp_sim`
   - Alias: `tank_level`
7. **Return to Tag Browser**
8. **Find valve**: Search "XV_Fill"
9. **Expand valve**: Click ► on XV_FillValve
10. **Copy command**: Double-click `XV_FillValve.out_cv`
11. **Add as input tag**:
    - Tag: (paste) `XV_FillValve.out_cv`
    - Alias: `valve_cmd`
12. **Write simulation logic** using aliases

---

**Next:** [Python Scripting Guide](Python-Scripting-Guide) | **Previous:** [Simulation Modules Tab](Simulation-Modules-Tab)
