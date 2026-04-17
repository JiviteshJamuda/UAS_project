# X3 Keyboard Quadcopter

This project launches Gazebo Sim with the built-in `x3` quadcopter model, adds the multicopter rotor and controller plugins, and maps keyboard input to flight commands.

## Run

```bash
chmod +x scripts/run_x3_keyboard_world.sh
./scripts/run_x3_keyboard_world.sh
```

You can also run it directly:

```bash
GZ_SIM_RESOURCE_PATH="$PWD/models${GZ_SIM_RESOURCE_PATH:+:$GZ_SIM_RESOURCE_PATH}" gz sim worlds/x3_keyboard_quadcopter.sdf
```

## Controls

- `W` forward
- `S` backward
- `A` strafe left
- `D` strafe right
- `R` climb
- `F` descend
- `Q` yaw left
- `E` yaw right
- `Space` or `X` hover / stop

Click inside the Gazebo 3D view first so the window receives keyboard focus.

## Notes

- The world publishes commands to `/X3/gazebo/command/twist`.
- Odometry is available from `/model/x3/odometry`.
