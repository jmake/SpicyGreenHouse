[![pages-build-deployment](https://github.com/jmake/SpicyGreenHouse/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/jmake/SpicyGreenHouse/actions/workflows/pages/pages-build-deployment)


## Instructions for Claude

Do exactly what the user says, when the user says it, in English, with no extras.

# Tasks

1. Container and rack scene in USD.
2. Robot imported and moving.
3. Plant objects with growth.
4. Sensors and camera pipeline.
5. Task logic.
6. Process state variables.
7. Dashboard (shows 3, 5 and 6, and controls 5).
8. Robot workflow (uses 2, 3, 5 and 6).

## 3. Plant objects with growth

1. One USD object per plant, placed at its slot in the rack or tray.
2. Per-plant state: age, height, canopy radius, ripeness, health.
3. A growth curve maps age to size and ripeness.
4. Each simulation step updates the object's scale and color from its state.
5. A time-acceleration factor runs full growth cycles quickly.
6. Harvest removes or resets the plant. Transplant adds a new one.

## 5. Task logic

1. Task types: inspect, harvest, transplant, refill, dose.
2. A priority queue holds pending tasks.
3. Triggers:
   - Harvest: ripeness threshold reached.
   - Refill: tank level below threshold.
   - Dose: EC or pH out of range.
   - Inspect: schedule.
4. Each task follows a state machine: pending, assigned, executing, done or failed.
5. The logic reads plant state (3) and process state (6), then sends commands to the robot.

## 7. Dashboard

1. Task logic module (5): priority queue, triggers, and the task state machine.
2. Streamlit imports that module directly. The state lives in memory (`st.session_state`).
3. Dashboard pages:
   1. Task queue (5): pending tasks with priority.
   2. Robot status (2, 5): current task and its state.
   3. Plants table (3): age, ripeness, health.
   4. Process values (6): tank level, EC, pH, temperature.
   5. History log (5): completed and failed tasks, kept in a Python list.
4. Control buttons (5): pause, retry a failed task, add a manual task. They call the module's functions directly.
5. Auto-refresh: every second.

## Hydroponics parameters

1. Crop
2. Hydroponic system
3. Container type and size
4. Number of racks, levels, and plant slots
5. Number of nutrient tanks

## 8. Robot workflow

1. Germination: the robot moves seeded trays from the seeding station to the germination area. Task: tray handling (new).
2. Seedling stage: the robot inspects seedlings. Ready seedlings (age, leaf count) trigger a transplant task. Task: inspect.
3. Transplant: the robot picks a seedling in its net cup and places it in an empty NFT channel slot. The plant object starts its growth curve (3). Task: transplant.
4. Grow-out: the robot inspects plants on schedule (health, size, ripeness). Task: inspect.
5. Nutrient solution: the task logic reads pH, EC and ppm (6). Out-of-range values trigger a dose task. Task: dose.
6. Refilling: tank level below threshold (6) triggers a refill. Task: refill.
7. Harvest: ripeness threshold or maturity age (3) triggers a harvest. The robot picks the plant, places it in the sleeve or crate, and the slot is reset. Task: harvest.
8. Cleaning and restart: when most plants in a channel are harvested, the robot cleans the channel, which then returns to transplant. Task: clean (new).

## Robot workflow diagram

```mermaid
flowchart LR
  A[Germination<br/>Tray handling] --> B[Seedlings<br/>Inspect]
  B --> C[Transplant<br/>Transplant]
  C --> D[Grow-out<br/>Inspect]
  D --> E[Harvest<br/>Harvest]
  E --> F[Clean channel<br/>Clean]
  F --> C
  G[Dose<br/>pH or EC off]
  H[Refill<br/>Tank level low]
```

## Workflow parameters

1. Hydroponics parameters: crop, system, container, racks, tanks (see Hydroponics parameters)
2. Positions
3. Quantities
4. Timings
5. Thresholds
6. Robot actions
