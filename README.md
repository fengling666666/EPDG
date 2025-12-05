# EPDG-Robio

## Hardware Settings

#### Robotic Arm

We use kinova-Gen2 as robotic arm, which refers to https://github.com/Kinovarobotics/kinova-ros

#### Dexterous Hand

We use leap hand as the end effector, which refers to https://github.com/leap-hand/LEAP_Hand_Sim

#### Perception

We use Azure Kinect Camera as the external sensor.

#### Teleoperation

We use Meta Quest3 as our teleoperation device, which refers to https://github.com/leap-hand/LEAP_Hand_Sim 

## How to run

Environment setting:
```bash
conda env create -f requirements.yaml
```

Launch the robotic system in real (including arm, hand and camera)
```bash
# launch kinova arm in ros
mkdir -p ~/arm_ws/src
cd ~/arm_ws
cp -r /path/to/kinova-ros ~/arm_ws/src/
cd ~/arm_ws
catkin_make
source devel/setup.bash
roslaunch kinova_bringup kinova_system.launch

# launch leaphand
sudo chmod 777 /dev/ttyUSB*

# launch azure kinect camera (check connection)
conda activate EPDG
k4aviewer 
```

Run the teleoperation command

```bash
conda activate EPDG

# If you want to record dataset step-by-step
python telekinesis/dataset_recording_step.py

# If you want to record dataset in a fixed rate (these two files will be uploaded soon)
python telekinesis/system_control.py
python telekinesis/dataset_recording_rate.py

# If you want to do teleoperation on any kind of robotics, just change the urdf file path
```

# Keyboard Control during recording
1. "r": start recording
2. "p": stop recording
3. "q": break
4. "s": save current demo
5. "m": start moving end effector
6. "n": stop moving end effector

# Citing