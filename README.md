# AIMS Competition Robot

Line-following UGOT robot that ignores large cubes (blue, white, pink, green), stops at small cubes (purple, red, orange), picks them up, and drops them in the compartment on top. The run ends when it sees a red dot on the floor.

## Contents

- `competition_combined.ipynb` — the full program
- `best.pt` — trained YOLOv11 cube-detection model (must stay in the same folder as the notebook)

## Requirements

- Python 3.9+ with Jupyter (or VS Code / JupyterLab)
- A UGOT robot on the **same Wi-Fi network** as your computer
- Packages are installed by the first notebook cell: `ugot`, `opencv-python`, `ultralytics`

## How to run

1. Open `competition_combined.ipynb` in Jupyter.
2. Run **cell 1** (pip install) — first time only.
3. In **cell 2**, set `ROBOT_IP` to your robot's IP address (shown on the robot's screen).
4. Run cell 2 (definitions), then **cell 3** to start the robot.
5. Press **q** in the debug window to stop at any time. Set `SHOW_DEBUG = False` to run without windows.

## Tuning

All tunable values are in the `Config` class in cell 2, marked `# TUNE`:

| Setting | What it does |
|---|---|
| `min_box_height_frac`, `close_bottom_frac` | When a small cube counts as "close enough" to stop and grab |
| `conf_threshold` | Minimum YOLO confidence to act on a detection |
| `drive_chassis_height` | Must be high enough to drive over the large cubes |
| `pickup_chassis_height` | Height the arm grab poses were tuned at |
| `kp`, `kd`, `max_speed`, `min_speed` | Line-following steering and speed |

## Troubleshooting

- **"Failed to grab frame"** — wrong IP, robot asleep, or not on the same network.
- **Robot stops too early / late at cubes** — raise / lower `min_box_height_frac`.
- **Grabs air or knocks the cube** — the stop point doesn't match the arm reach; adjust the stop thresholds or the joint angles in `do_pickup()`.
- **Red cube ends the run** — the end-marker guard needs YOLO to see the red cube; lower `conf_threshold` slightly.
