# MuSHR Jazzy Docker

ROS 2 Jazzy port of the original `mushr_noetic` install pattern.
Containerized environment for the MuSHR car: ROS 2 Jazzy, range_libc,
librealsense, YDLidar SDK, Jetson.GPIO, and the scientific Python stack
all baked in. The workspace itself is **not** copied into the image; it is
bind-mounted at runtime so source edits on the host appear immediately
inside the container.

## Files

```
mushr_utils/install/
├── Dockerfile                         image definition; calls the install_scripts/
├── install_scripts/
│   ├── mushr_install_ros.bash         ros-jazzy-desktop, rosdep, custom keys
│   ├── mushr_install_deps.bash        apt extras, pip, range_libc, dev tools
│   └── mushr_install_hw_drivers.bash  librealsense, YDLidar SDK, Jetson.GPIO
├── docker-compose-cpu.yml             sim runtime (image-only)
├── docker-compose-robot.yml           robot runtime (image-only, nvidia + /dev)
├── docker-compose-build-cpu.yml       sim build
├── docker-compose-build-robot.yml     robot build
├── mushr_install.bash                 top-level installer + mushr_jazzy generator
└── README.md                          this file
```

## Install

### Prepare the Jetson

These steps assume a Jetson Orin flashed with JetPack 7.2 and Ubuntu 24.04.
Run them on the Jetson as your normal user with internet access.

Check the Jetson Linux release and whether the JetPack libraries are installed.

```bash
cat /etc/nv_tegra_release
dpkg -s nvidia-jetpack | grep '^Status:'
```

If you skipped the JetPack libraries in SDK Manager, install them now.

```bash
sudo apt update
sudo apt install -y nvidia-jetpack
```

On a fresh host without Docker Engine, install it with Compose v2 and Buildx
from Ubuntu's package repository.

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2 docker-buildx
sudo systemctl enable --now docker
```

If Docker is already installed, check `docker compose version`. For an
existing Ubuntu `docker.io` installation missing Compose, run
`sudo apt install -y docker-compose-v2`. The robot installer can set up
Compose if needed. For simulation, install it before running the installer.

If `docker info` reports permission denied, add your user to the Docker group.
Members of this group have root-level access. Log out and back in afterward.

```bash
sudo usermod -aG docker "$USER"
```

Verify Docker access and Compose before continuing.

```bash
docker info
docker compose version
```

### Install MuSHR

The public MuSHR repository can be cloned over HTTPS without a GitHub account.

```bash
sudo apt update
sudo apt install -y git vcstool
mkdir -p ~/colcon_ws/src
cd ~/colcon_ws/src
git clone --branch mushr-jazzy --single-branch https://github.com/tan7271/mushr_ros2.git mushr
cd ~/colcon_ws/src/mushr/mushr_utils/install
./mushr_install.bash
```

The installer will:
1. Run `vcs import` with `base-repos.yaml` from `~/colcon_ws/src/` to
   pull workspace dependencies (VESC, transport drivers, YDLidar, and localization).
2. Prompt for **robot vs sim** — `y` on the car (installs hardware
   drivers, registers nvidia runtime, writes udev rules, adds the user
   to `gpio` group).
3. Prompt for **build vs pull**. Choose `n` to pull the prebuilt image
   from Docker Hub and enter the repository owner's username or organization.
   The installer pulls `OWNER/mushr-jazzy:robot` for the car or
   `OWNER/mushr-jazzy:cpu` for simulation. If the pull fails, it builds
   locally. Choose `y` to build locally from the Dockerfile.
4. Drop `COLCON_IGNORE` into hardware-only packages on sim installs.
5. Write `mushr_jazzy` here and symlink it into `/usr/local/bin`.

### CSE 478 course code

For the assignments and final project, clone the staff repository on the
host before building. Your UW GitLab account needs access to the staff
repository and the Jetson's SSH public key registered with that account.
The standalone MuSHR stack can run teleop and the simulator without the
course packages.

```bash
cd ~/colcon_ws/src
git clone --branch IL-assignment --single-branch \
  git@gitlab.cs.washington.edu:cse478/staff/mushr478-ros2-staff.git mushr478
```

The older `nav-repos.yaml` points to a separate GitHub checkout. Use one
course checkout per workspace to avoid duplicate ROS package names.

### Build the workspace

Run `mushr_jazzy` on the host, then run these commands inside the container:

```bash
cd ~/colcon_ws
apt-get update
rosdep install --from-paths src --ignore-src -y
colcon build --symlink-install
source install/setup.bash
```

## Daily use

```bash
mushr_jazzy
```

Drops you into a bash shell inside the container with the workspace
mounted at `/root/colcon_ws`. The first time, build the workspace:

```bash
cd ~/colcon_ws
rosdep install --from-paths src --ignore-src -y
colcon build --symlink-install
source install/setup.bash
```

The image's `~/.bashrc` loads `/opt/ros/jazzy/setup.bash` when you enter
the container. Run `source ~/colcon_ws/install/setup.bash` to load the
packages you built.

A second terminal? Run `mushr_jazzy` again — the launcher detects the
running container and `docker exec`s into it.

The container is **persistent**: when you exit, it stops but isn't
removed. The next `mushr_jazzy` restarts the same container, so apt
packages installed by `rosdep install` stay around and you do **not**
need to rerun `rosdep install` every session. Run `mushr_jazzy rm`
if you ever want to wipe it and start fresh.

## `mushr_jazzy` subcommands

| Command | Action |
|---|---|
| `mushr_jazzy` or `mushr_jazzy run` | enter the container (creates it the first time, restarts/`exec`s thereafter) |
| `mushr_jazzy build` | rebuild the image with `--no-cache` |
| `mushr_jazzy rm` | remove the persisted container (next `run` creates a fresh one) |

## Architecture

- **Image** = read-only environment: ROS 2, range_libc, drivers, system
  deps. Pulled from Docker Hub or built locally by the installer.
- **Bind mount** = `~/colcon_ws` ↔ `/root/colcon_ws`. Source + build
  artifacts live on the host, persist across container exits.
- **Compose matrix** = (cpu, robot) × (run, build). CPU/robot differ in
  `runtime: nvidia`, `network_mode: host`, `/dev` and tegrastats mounts.
  The build variants also specify the Dockerfile context and arguments.
- **Hardware install gated on `REAL=1` build arg** — sim image stays slim.
- **Host-side udev/GPIO/nvidia-ctk** done by `mushr_install.bash` (needs
  root on host kernel; container can't set them).
- **`nvidia-l4t-*`, `cuda-*`, `tensorrt`** are NOT installed in the image.
  They live on the host (JetPack) and are exposed via `--runtime=nvidia`
  through the NVIDIA Container Toolkit.

## Updating

Source edits on the host appear immediately. For pure
Python/launch/config changes, no rebuild is needed
(`--symlink-install`). For C++ changes, rerun `colcon build` inside the
container. To pick up Dockerfile or system-dep changes:

```bash
mushr_jazzy build
```
