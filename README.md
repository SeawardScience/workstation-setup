# Seaward Science workstation setup

How to take a fresh computer from a blank Ubuntu 26.04 install to building Seaward Science ROS 2 packages.

This guide is written while setting up a real machine. A step is ticked in the progress table only after it has worked on that machine. Anything unticked is a draft taken from the official documentation and our own repositories.

| Step | Works on the new computer |
| --- | --- |
| [1. Install ROS 2 Lyrical](#1-install-ros-2-lyrical) | ☑ |
| [2. Set up Qt Creator](#2-set-up-qt-creator) | ☑ |
| [3. Set up GitKraken](#3-set-up-gitkraken) | ☑ |
| [4. Open the workspace in Qt Creator](#4-open-the-workspace-in-qt-creator) | ☑ |
| [5. Build and run from Qt Creator](#5-build-and-run-from-qt-creator) | ☑ |
| [6. Install basic tools](#6-install-basic-tools) | ☐ |
| [7. Set up Git and GitHub](#7-set-up-git-and-github) | ☐ |
| [8. Allow access to serial devices](#8-allow-access-to-serial-devices) | ☐ |
| [9. Create a workspace and build a driver](#9-create-a-workspace-and-build-a-driver) | ☐ |

**Machine used for this guide:** _make, model, CPU, GPU, RAM_

## Before you start

You need a computer with Ubuntu 26.04 LTS installed. The desktop image is at [ubuntu.com/download/desktop](https://ubuntu.com/download/desktop). To check the version:

```bash
lsb_release -a
```

The release should be `26.04` and the codename `resolute`.

## 1. Install ROS 2 Lyrical

Lyrical Luth is the ROS 2 release with prebuilt packages for Ubuntu 26.04. These steps follow the [official instructions](https://docs.ros.org/en/lyrical/Get-Started/Installation/Ubuntu-Install-Debs.html).

Check that the locale supports UTF-8:

```bash
locale
```

If `LANG` does not end in `UTF-8`, set it:

```bash
sudo apt update
sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```

Add the ROS 2 package repository:

```bash
sudo apt update
sudo apt install software-properties-common curl
sudo add-apt-repository universe
export ROS_APT_SOURCE_VERSION=$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest | awk -F/ '{print $NF}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo ${UBUNTU_CODENAME:-${VERSION_CODENAME}})_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
```

Install ROS 2:

```bash
sudo apt update
sudo apt upgrade
sudo apt install ros-lyrical-desktop
```

Use the desktop install, not the smaller `ros-lyrical-ros-base`, which has no GUI tools.

Install the development tools:

```bash
sudo apt install ros-dev-tools
```

> **Required:** The official instructions list `ros-dev-tools` as optional. For Seaward Science development it is required, so do not skip it.

Load ROS 2 in every new terminal:

```bash
echo 'source /opt/ros/lyrical/setup.bash' >> ~/.bashrc
source ~/.bashrc
```

Set up `rosdep`, which installs the dependencies of our packages:

```bash
sudo rosdep init
rosdep update
```

Check the result by running each of these in its own terminal:

```bash
ros2 run demo_nodes_cpp talker
```

```bash
ros2 run demo_nodes_py listener
```

The listener should print the messages that the talker sends.

## 2. Set up Qt Creator

Qt Creator is the IDE we use, with the [ROS plugin](https://github.com/ros-industrial/ros_qtc_plugin) from ROS-Industrial. Install both from the plugin's own release page, which is Option 1 (Debian Package) in its instructions.

> **Do not install Ubuntu's `qtcreator` package.** Each plugin release works with only one major version of Qt Creator, and Ubuntu's version is older than the current plugin needs.

Download the matching Qt Creator and plugin packages:

```bash
sudo apt install curl wget
wget --directory-prefix=/tmp/qtcros $(curl -s https://api.github.com/repos/ros-industrial/ros_qtc_plugin/releases/latest | grep -E 'browser_download_url.*(qtcreator-plugin-ros.*_'$(dpkg --print-architecture)'|qtcreator-opensource-linux-('$(dpkg --print-architecture)'|'$(arch)')-*).*deb' | cut -d'"' -f 4)
```

Install them:

```bash
sudo apt install /tmp/qtcros/*{.deb,.ddeb}
```

Start Qt Creator:

```bash
/opt/qt-creator/bin/qtcreator
```

To check that the plugin loaded, select **Create Project...** on the Welcome screen. **ROS Workspace** should be listed under **Other Project**.

## 3. Set up GitKraken

[GitKraken Desktop](https://www.gitkraken.com/) is the Git client we use. Install it from the Ubuntu store:

1. Open **App Center** and search for `gitkraken`.
2. Select the one published by the verified `gitkraken` account, then select **Install**.

To install the same package from a terminal instead:

```bash
sudo snap install gitkraken --classic
```

Start GitKraken from the applications menu and sign in, then connect it to GitHub:

1. Choose to clone a repository, then select **Clone from GitHub.com**.
2. Select **Connect to GitHub**. Your browser opens a GitHub page titled **Authorize Gitkraken**.
3. Under **Organization access**, check that **SeawardScience** has a green check mark. If it has a **Grant** or **Request** button instead, select it. **Request** means an organization owner has to approve access. Do the same for any other organization whose repositories you need.
4. Select **Authorize gitkraken**, and let the browser open GitKraken if it asks.

GitKraken should now say **GitHub connected!**

The free Community plan works with public repositories only. Private repositories need a paid plan.

### Clone a repository

This clones [template_pkg](https://github.com/SeawardScience/template_pkg), our starting point for new ROS 2 packages.

Repositories go in the `src` folder of a workspace, not directly in `~/ros`. Create the workspace first:

```bash
mkdir -p ~/ros/template_ws/src
```

1. In GitKraken, on the same screen, type `template_pkg` under **Repository to clone** and select the one listed under **SeawardScience**.
2. Select **Browse** and choose the `~/ros/template_ws/src` folder. The **Full path** line should end in `ros/template_ws/src/template_pkg`.
3. Leave **Shallow Clone** and **Sparse Checkout** unchecked.
4. Select **Clone the repo!**

## 4. Open the workspace in Qt Creator

1. On the Qt Creator **Welcome** screen, select **Create Project...**
2. Select **Other Project**, then **ROS Workspace**, then **Choose...**
3. Fill in the project details, then select **Next**:

   | Field | Value |
   | --- | --- |
   | Name | `template_ws` |
   | Distribution | `/opt/ros/lyrical` |
   | Build System | `Colcon` |
   | Workspace Path | `~/ros/template_ws` (use **Browse...**) |

4. On the **Summary** page, leave **Add to version control** on **\<None\>**. The workspace folder is not a Git repository. Only the package inside `src` is.
5. Select **Finish**.

The `template_pkg` and `template_pkg_interfaces` packages should appear in the project tree. If the tree shows only `template_ws.workspace`, the repository is in the wrong place. The ROS plugin lists only what is inside the workspace's `src` folder.

## 5. Build and run from Qt Creator

Build first, because the program you run is created by the build:

1. Select the hammer button at the bottom left.
2. Wait for the build to finish. **Compile Output** at the bottom of the window shows the result.

Then tell Qt Creator what to run:

1. Select **Projects** in the left sidebar, then the **Run Settings** tab.
2. Check that **Active run configuration** is **Custom Executable**. If it is not, select **Add...** and choose it.
3. Next to **Executable**, select **Browse...** and choose:

   ```text
   ~/ros/template_ws/install/template_pkg/lib/template_pkg/minimal_publisher
   ```

4. Leave the other settings as they are, and select **Edit** in the left sidebar to go back to the code.
5. Select the monitor icon above the green arrow at the bottom left. Choose **Debug** under **Build** and **Custom Executable** under **Run**.
6. Select the green arrow to run the program. Its output appears in **Application Output**.

**Application Output** should show a new line every half second:

```text
[INFO] [...] [minimal_publisher]: Publishing: 'Hello, world! 0'
[INFO] [...] [minimal_publisher]: Publishing: 'Hello, world! 1'
```

Qt Creator shows these lines in red because ROS 2 writes its log messages to the error stream. Red does not mean that something failed. Look at the level at the start of the line, such as `[INFO]` or `[ERROR]`.

To stop the program, select the red square in **Application Output**.

For other packages, the program is at `install/<package>/lib/<package>/<program>` inside the workspace.

## 6. Install basic tools

```bash
sudo apt install build-essential cmake gdb git openssh-server
```

## 7. Set up Git and GitHub

Use the name and email address that should appear on your commits:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Some of our workspaces, such as `ccom_radar_ws`, fetch their submodules over SSH, so you need an SSH key:

```bash
ssh-keygen -t ed25519
cat ~/.ssh/id_ed25519.pub
```

Add the printed public key at [github.com/settings/keys](https://github.com/settings/keys), then test it:

```bash
ssh -T git@github.com
```

GitHub should greet you by username.

## 8. Allow access to serial devices

Drivers for serial hardware, such as `imenco_pt`, need permission to open the port:

```bash
sudo usermod -aG dialout $USER
```

Log out and back in, then check that `groups` lists `dialout`.

## 9. Create a workspace and build a driver

This uses [pio36_driver](https://github.com/SeawardScience/pio36_driver) as the test, with its message packages from [roship_interfaces](https://github.com/k2oceanic/roship_interfaces).

```bash
mkdir -p ~/ros/pio36_ws/src
cd ~/ros/pio36_ws/src
git clone git@github.com:SeawardScience/pio36_driver.git
git clone git@github.com:k2oceanic/roship_interfaces.git
cd ~/ros/pio36_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --packages-up-to pio36_driver
source install/setup.bash
```

If the computer runs out of memory while building, build one package at a time:

```bash
MAKEFLAGS='-j2' colcon build --executor sequential --packages-up-to pio36_driver
```

Check the result:

```bash
ros2 pkg executables pio36_driver
```

## Problems and fixes

| Step | What went wrong | What fixed it |
| --- | --- | --- |
|  |  |  |
