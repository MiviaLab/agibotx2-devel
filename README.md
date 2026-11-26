# AgiBot X2 — development containers

Build and setup files for the two development containers on the **AgiBot X2** humanoid robot
(development unit, Jetson Orin NX, JetPack 6.2) used in the MiviaLab:

| Container | Image | Who uses it | How to enter |
|---|---|---|---|
| `aimdk-dev` | `agi/aimdk-dev:dev` | developers / instructors | `ssh agi@10.0.10.201`, then `podman exec -it aimdk-dev bash` |
| `aimdk-studenti` | `agi/aimdk-studenti:dev` | students | `ssh -p 2222 studente@10.0.10.201` |

Both run ROS 2 Humble with the AimDK SDK, use the robot's GPU and share the robot's network, so
they can reach its ROS 2 topics and services. The student image is built **on top of** the
official one.

This repository is for administrators. The students' instructions, their copy of the SDK and
the Foxglove scripts are in the companion repository
[agibotx2-students](https://github.com/MiviaLab/agibotx2-students), which is mounted as the
students' home inside `aimdk-studenti`.

---

## Repository layout

```
agibotx2-devel/
├── README.md                     this file
├── base/                         official AgiBot development container
│   ├── Dockerfile                image agi/aimdk-dev:dev (ROS Humble deps, OpenCV 4.8, ruckig)
│   ├── run.sh                    creates container aimdk-dev (host ROS, CUDA, devices mounted)
│   └── README-dev.md             how to use aimdk-dev
└── studenti/                     student container
    ├── Dockerfile.studenti       image agi/aimdk-studenti:dev = base + SSH, sudo, user
    │                             "studente", PyTorch GPU, YOLO, Whisper, Piper TTS
    ├── entrypoint-studenti.sh    container main process: prepares and runs sshd
    ├── sshd-studenti.conf        SSH server configuration of the container
    ├── run-studenti.sh           creates container aimdk-studenti (adapted from base/run.sh)
    ├── setup-studenti.sh         installs / restores the whole student environment (sudo)
    └── README-setup.md           administrator guide for the student container
```

### `base/`

The official AgiBot image and launch script (AgiBot guide, ch. 4.4), with one change: `run.sh`
sets `TZ=Europe/Rome`. The image contains only the system dependencies: ROS (`/opt/ros`), CUDA,
cuDNN and TensorRT are mounted from the host at runtime. The container runs as `agi` (rootless
podman) and persists only `/home/agi/aimdk`. Details: [base/README-dev.md](base/README-dev.md).

### `studenti/`

A locked-down container for students:

- owned by the unprivileged host user `studenti` (UID 1101): container root is **not** `agi`;
- students log in via SSH (port 2222) as `studente`, with `sudo` valid only in the container;
- home `/home/studente` = `/home/agi/studenti/agibotx2-students` (the students' repository);
- firmware messages and robot URDF (for Foxglove) mounted read-only in `/opt/agibot`;
- starts automatically at boot and restarts after a crash.

Details, commands and maintenance: [studenti/README-setup.md](studenti/README-setup.md).

---

## Usage

On the robot, as `agi`. The files are expected in `~/aimdk-image/` (`base/` contents at the top
level, `studenti/` as a subfolder):

```bash
git clone https://github.com/MiviaLab/agibotx2-devel.git ~/agibotx2-devel
mkdir -p ~/aimdk-image/studenti
cp ~/agibotx2-devel/base/{Dockerfile,run.sh} ~/aimdk-image/
cp ~/agibotx2-devel/studenti/*.{sh,conf} ~/agibotx2-devel/studenti/Dockerfile.studenti ~/aimdk-image/studenti/
```

**1. Official image and developer container**

```bash
cd ~/aimdk-image && podman build -t agi/aimdk-dev:dev .   # long: compiles OpenCV
bash ~/aimdk-image/run.sh                                  # optional: creates aimdk-dev
```

**2. Student environment**

```bash
sudo bash ~/aimdk-image/studenti/setup-studenti.sh
```

It creates the `studenti` user, `/home/agi/studenti` (cloning `agibotx2-students` there if
missing), the student image and container, and autostart. Then, once, build the SDK inside the
student container: `cd ~/aimdk && colcon build`.

| Task | Command |
|---|---|
| restore after a firmware update | `sudo bash ~/aimdk-image/studenti/setup-studenti.sh` |
| change the students' password | `… setup-studenti.sh --password` |
| apply changes to `run-studenti.sh` | `… setup-studenti.sh --recreate` |
| apply changes to `Dockerfile.studenti` / entrypoint | `… setup-studenti.sh --rebuild` |
| update `aimdk_msgs` of the students' SDK | `… setup-studenti.sh --refresh-msgs` |

---

## Persistent data on the robot

Firmware updates wipe the system but keep `/home/agi`:

| Path | Content |
|---|---|
| `/home/agi/aimdk` | SDK of the developer container |
| `/home/agi/aimdk-image` | the files of this repository |
| `/home/agi/studenti/agibotx2-students` | students' home (repository + SDK copy + their work); owned by the container user, updated with `git pull` from inside the container |
| `/home/agi/agibotx2-students` | agi's working clone of the students' repository: edit, commit and push here |
| `/home/agi/studenti/firmware` | firmware `aimdk_msgs` and URDF, refreshed by `setup-studenti.sh` |
| `/home/agi/studenti/{config,secrets,sshd-keys,bin,build}` | DDS/env config, password hash, SSH host keys, installed scripts |

---

## Voice agent (soc2)

The robot has three computers: soc0 (10.0.1.40, motion control), soc1 (10.0.1.41, this Orin,
with the containers) and soc2 (10.0.1.42, interaction). On soc2 the AgiBot voice agent
(`aima-agent-app`, process `agent`) runs the voice assistant: it listens to the microphones for
the wake words (default `你好灵犀` / `灵犀灵犀`), does speech recognition and dialogue, and serves the
`PlayTts` and `PlayMediaFile` services. The raw microphone audio (`/aima/hal/audio/capture`)
comes from a separate process, `hal_audio`.

### Agent run mode

The mode is set with the `SetAgentPropertiesRequest` service, property `AGENT_PROPERTY_RUN_MODE`
(`key: 2`). The agent saves it in `/agibot/data/var/agent/agent_config.yaml` on soc2
(`run_mode`), so it survives reboots. The commands run on soc1 as `agi`, on the host or in
`aimdk-dev`, after this setup (the `export` is needed only on the host):

```bash
export FASTRTPS_DEFAULT_PROFILES_FILE=/home/agi/.aima/env/ros_dds_configuration.xml
source /opt/ros/humble/setup.bash && source ~/aimdk/install/setup.bash
SRV=/aimdk_5Fmsgs/srv/SetAgentPropertiesRequest; TYPE=aimdk_msgs/srv/SetAgentPropertiesRequest
```

#### Set `only_voice`

No dialogue: the agent only provides denoised audio.

```bash
ros2 service call $SRV $TYPE "{contents: {properties: [{key: {value: 2}, value: 'only_voice'}]}}"
```

#### Restore `normal` (factory default)

Full voice assistant.

```bash
ros2 service call $SRV $TYPE "{contents: {properties: [{key: {value: 2}, value: 'normal'}]}}"
```

#### Check the mode

A successful change prints `SetRunMode run_mode_:<old> to: <new>` in the agent log on soc2
(1 = normal, 2 = only_voice).

```bash
ssh agi@10.0.1.42 'grep -aE "SetAgentProperties key|Invalid run mode|SetRunMode" /agibot/data/log/latest/agent/agent.log | tail -3'
```

### Agent disabled at boot (current setting)

Even in `only_voice` the agent reacts to the wake word by interrupting the robot's motion.
It is therefore **not started at boot**: on soc2 the line `- agent` in the
`default_apps` list of `/agibot/software/entry/cfg/run_agibot.yaml` is commented out (backup:
`run_agibot.yaml.orig-before-agent-disable` in the same folder). The state machine does not start
it either. Without the agent the microphone (`hal_audio`) and the rest work; `PlayTts` and
`PlayMediaFile` do not.

All commands below run on soc2 (`ssh agi@10.0.1.42`).

#### Disable the agent at boot

Redo this after every firmware update, which restores the original file. It backs up the file,
comments out the line and stops the agent at once, without rebooting. The `grep` must show
`# - agent`.

```bash
F=/agibot/software/entry/cfg/run_agibot.yaml
sudo cp -a $F $F.orig-before-agent-disable
sudo sed -i 's|^    - agent$|    # - agent|' $F
grep -n -- "- agent" $F
aima em stop-app agent
```

#### Re-enable the agent at boot

Restore the original file, then reboot the robot.

```bash
F=/agibot/software/entry/cfg/run_agibot.yaml
sudo cp -a $F.orig-before-agent-disable $F
```

#### Start or stop the agent until the next reboot

```bash
aima em start-app agent
aima em stop-app agent
```
