# X3 Keyboard Quadcopter

This project launches Gazebo Sim with the built-in `x3` quadcopter model, drives the quad directly through the rotor motor model, and maps keyboard input to calculated per-rotor speed commands.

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
- `Space` hover
- `X` stabilize with hover speed

Click inside the Gazebo 3D view first so the window receives keyboard focus.

## Rotor speeds

The world now publishes `gz.msgs.Actuators` commands directly to `/X3/gazebo/command/motor_speed`.

The rotor speeds were computed from the X3 model parameters:

- total mass = `1.52 kg`
- gravity = `9.8 m/s^2`
- motor force constant = `8.54858e-06 N / (rad/s)^2`
- hover thrust per rotor = `(1.52 * 9.8) / 4 = 3.724 N`
- hover speed = `sqrt(3.724 / 8.54858e-06) = 660.0 rad/s`

Rotor numbering in the command array is:

- `0` front-right
- `1` rear-left
- `2` front-left
- `3` rear-right

Commanded rotor angular velocities in `rad/s`:

- hover: `[660.0, 660.0, 660.0, 660.0]`
- forward: `[645.5, 674.2, 645.5, 674.2]`
- backward: `[674.2, 645.5, 674.2, 645.5]`
- left: `[666.3, 653.7, 653.7, 666.3]`
- right: `[653.7, 666.3, 666.3, 653.7]`
- climb: `[692.9, 692.9, 692.9, 692.9]`
- descend: `[625.4, 625.4, 625.4, 625.4]`
- yaw left: `[710.8, 715.7, 605.0, 599.2]`
- yaw right: `[605.0, 599.2, 710.8, 715.7]`
- stabilize (`X`): `[660.0, 660.0, 660.0, 660.0]`

## Notes

- The world publishes commands to `/X3/gazebo/command/motor_speed`.
- These are open-loop rotor commands, so each key press sets a motor-speed mix and the drone keeps responding to that mix until another key is pressed.
- Press `Space` or `X` to return to the calculated hover mix after any maneuver.
- Odometry is available from `/model/x3/odometry`.
