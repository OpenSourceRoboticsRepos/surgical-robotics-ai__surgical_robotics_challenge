# CLAUDE.md

## What this is

The **Surgical Robotics Challenge (SRC)** simulation environment (Munawar et al., "Open Simulation Environment for
Learning and Practice of Robot-Assisted Surgical Suturing", RA-L 2022). It is a set of scene descriptions (AMBF
Description Format, ADF YAML + meshes) for the AMBF simulator — da Vinci PSMs (LND 400006 / 420006), ECM with
stereo cameras, suturing phantoms (simple, 3-D Med straight/complex) and pegboards, needle and thread — plus a
Python package (`scripts/surgical_robotics_challenge`) that wraps the simulated robots with a CRTK-like API, provides
PSM/ECM kinematics, teleoperation bridges (dVRK MTM, Geomagic, Razer Hydra, Meta Quest) and the challenge's
task evaluation (Task 1 needle pose estimation, Task 2 single throw, Task 3 four throws).

HEAD (2026) targets **AMBF 3.0** (WPI-AIM/ambf, branch `ambf-3.0`) on **ROS 2** (Jazzy recommended); ROS-specific
calls go through AMBF's `ros_abstraction_layer` (`ral`), so the scripts are the same for ROS 1 and ROS 2.

## Build / install (native)

1. ROS 2 Jazzy; 2. build `ambf-3.0` with colcon and source `install/setup.bash`;
3. `python3 -m pip install -e scripts` (needs PyKDL, numpy, scipy).

## Run

- Simulator: `./run_env_SIMPLE_LND_420006.sh` (or the other `run_env_*.sh`), i.e.
  `ambf_simulator --launch_file launch.yaml -l <indices> -p 200 -t1 --override_max_comm_freq 100 --override_min_comm_freq 100`.
  Indices refer to the `multibody configs` list in `launch.yaml`.
- Control examples: `scripts/surgical_robotics_challenge/examples/` (method API, CRTK-ROS API, GUI sliders, ik_test).
- CRTK ROS interface: `scripts/surgical_robotics_challenge/launch_crtk_interface.py`.
- Evaluation: `evaluation/evaluation.py -t <team> -e <1|2|3>`; `evaluation/evaluation_verification.py` is a
  reference "team" that publishes the true needle pose (Task 1) or drags the needle through the holes (Tasks 2/3).

## Architecture

- `ADF/` scene files; `launch.yaml` lists world, colours, input devices, and multibody files.
- `simulation_manager.py` wraps `ambf_client.Client`; `psm_arm.py`, `ecm_arm.py`, `scene.py` build on it;
  `units_conversion.py` converts between simulation units and SI.
- `kinematics/psmKinematics.py` (DH-based FK/IK, tool definitions loaded from dVRK-style JSON), `ecmFK.py`.
- `evaluation/evaluation.py` subscribes to `/ambf/env/Needle/State`, hole poses and
  `/surgical_robotics_challenge/completion_report/<team>/taskN/`, and scores insertion events.

## Docker (replication)

- `Dockerfile` (root): `ros:jazzy-ros-base`, AMBF 3.0 pinned (`AMBF_COMMIT=0d88fee`, 2026-06-19) built with colcon
  (`MAKEFLAGS=-j3`, one worker), this package installed editable, non-root user `demo`.
- `docker/run_demo.sh` (default CMD): kinematics FK/IK self-test, headless `ambf_simulator` under Xvfb (Mesa
  llvmpipe), PSM/ECM control check (`docker/arm_check.py`), and evaluation of Tasks 1-3 against the verification
  script. Prints `[demo] RESULT: PASS|FAIL`.

```
docker build --progress=plain -t osrr/surgical-robotics-ai__surgical_robotics_challenge:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -e ROS_DOMAIN_ID=90 --name osrr_src \
    osrr/surgical-robotics-ai__surgical_robotics_challenge:demo
```
