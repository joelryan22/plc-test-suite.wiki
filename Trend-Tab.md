# Trend Tab

The Trend tab plots your simulation's values over time, so you can *see* how a test
behaves instead of just watching numbers change. It works in tandem with the
[Simulation Modules Tab](Simulation-Modules-Tab): while a module runs, the values it
reads and computes each cycle are recorded and drawn live.

## Purpose

Use the Trend tab to:
- Watch simulated process values (levels, flows, pressures) evolve in real time
- Compare several aliases on one chart with distinct colors
- Keep a trend on screen after a run stops, for review
- Save a trend to a file and reload it later

## Interface Overview

### Left Panel: Channels
- **Channel list**: one row per trendable alias, each with a **checkbox** (show/hide on
  the plot) and a **color swatch** (click to choose the line color)
- **Save Trend…**: write the current trend to a `.csv` file
- **Load Trend…**: reload a previously saved trend into the plot
- **Clear**: remove the current trend (when stopped)
- **Status**: shows Recording / Stopped / sample count

### Right Panel: Plot
- Time (seconds since start) on the X axis, value on the Y axis
- A legend identifies each channel by alias
- The plot fills the remainder of the screen

## What Can Be Trended

Every alias defined in the running module is available:
- **Input aliases** — values read from the PLC each cycle
- **Output aliases** — the values your script computes and writes
- **User-input aliases** — live control values (toggles become 0/1)

Only numeric values are plotted; booleans are shown as 0 or 1.

When you use **Run all modules** (see [Simulation Modules Tab](Simulation-Modules-Tab#run-all-vs-run-selected))
and more than one module runs, channels are prefixed with the module name
(`ModuleName: alias`) so identically-named aliases from different modules stay separate. A
single running module keeps bare alias names.

## Using the Trend Tab

### 1. Choose channels
Open the Trend tab. The channel list reflects the aliases configured on the Simulation
Modules tab. Tick the ones you want to see and click each color swatch to pick a color.
(You can change selections and colors at any time, even after a run.)

### 2. Run the simulation
Start the module from the [Simulation Modules Tab](Simulation-Modules-Tab). The trend
begins recording immediately — a sample is logged **every time the simulation reads its
tags** (i.e. once per loop interval). Lines draw live as data arrives.

### 3. Stop and review
When the simulation stops — whether by the **Stop** button or a script
[`stop()`](Simulation-Modules-Tab#stopping-from-a-script) call — recording halts but the
**trend stays on screen** for review. Toggling channels on/off still works while stopped.

### 4. Restarting overwrites
Starting the module again **clears the previous trend** and begins a fresh one. Save first
if you want to keep it.

## Saving and Loading

### Save
Click **Save Trend…** and choose a `.csv` location. The file contains a timestamp column
plus one column per channel, and opens directly in Excel. A small comment header records
each channel's color so the trend can be reloaded exactly:

```
# plc-test-suite trend v1
# series: tank_level=#E06C75; flow_rate=#61AFEF
time,tank_level,flow_rate
0.000,0.0,0.0
1.001,2.0,120.0
```

### Load
Click **Load Trend…** and pick a saved `.csv`. The channels, colors, and data are restored
to the plot. Loading is disabled while a simulation is running (stop first).

## Tips

- **No PLC needed to review**: a stopped or loaded trend is fully viewable offline.
- **Long runs**: data is kept in memory for the duration of a run — fine for typical test
  sessions (a 1-second interval over an hour is only 3,600 samples).
- **Colors carry meaning**: pick consistent colors per signal type (e.g. levels blue,
  flows green) to make trends easy to read at a glance.

## Troubleshooting

**No channels listed**
- Add input/output tags or user inputs on the Simulation Modules tab first; the Trend tab
  reads its channel list from the current module.

**A line isn't showing**
- Make sure its checkbox is ticked.
- Only numeric aliases are plotted — text values are skipped.

**Trend disappeared after restarting**
- Restarting a run overwrites the previous trend by design. Use **Save Trend…** before
  restarting to keep it.

---

**Next:** [Tag Browser Tab](Tag-Browser-Tab) | **Previous:** [Simulation Modules Tab](Simulation-Modules-Tab)
