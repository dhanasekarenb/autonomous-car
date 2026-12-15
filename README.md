# Autonomous car: LiDAR obstacle avoidance with imitation learning

The AI part of an autonomous-car project: a ROS 2 package that drives a differential-drive car using a small neural network, built for NVIDIA Isaac Sim.

The idea: a rule-based "teacher" drives the car from its LiDAR readings. Its scans and velocity commands are recorded, a PyTorch MLP learns to copy it, and then the MLP drives instead.

## How it works

1. `preprocessor.py` cleans each `LaserScan` (replaces inf and NaN), min-pools it into 36 sectors and normalises the values to 0–1.
2. `rule_based_teacher.py` picks linear and angular velocity from the distances on the left, front and right.
3. `dataset_collector.py` records scan and `cmd_vel` pairs to a `.npz` file.
4. `train.py` trains `ObstacleAvoidanceMLP` (36 → 64 → 32 → 2 outputs: linear and angular velocity) with an MSE loss that weights steering more heavily.
5. `ai_controller_node.py` runs the model live. If an obstacle is closer than 0.30 m it stops and turns away, and if no scan arrives for 0.35 s it publishes zero velocity.

## Status

The dataset and model in this repo (`dataset/training_data.npz`, `models/obstacle_avoidance_mlp.pth`) come from `train.py`'s synthetic generator: 4,000 simulated scans labelled by the teacher's rules. The next step is to replace them with scans recorded in Isaac Sim through `dataset_collector.py`.

## Run without a simulator

```bash
python3 -m unittest discover -s test
python3 -m autonoms_car.train --epochs 30
ros2 launch autonoms_car mock_simulation.launch.py
```

## Run with Isaac Sim

```bash
ros2 launch autonoms_car teacher.launch.py
ros2 run autonoms_car dataset_collector --ros-args -p target_samples:=4000
python3 -m autonoms_car.train --data dataset/training_data.npz --output models/obstacle_avoidance_mlp.pth --epochs 35
ros2 launch autonoms_car ai_controller.launch.py
```

Build it in a ROS 2 workspace first (`colcon build --packages-select autonoms_car`). [GUIDEME.md](GUIDEME.md) covers the simulator setup, topics and troubleshooting.
