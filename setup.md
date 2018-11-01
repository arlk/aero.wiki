# How to setup a new Intel drone:

1. Follow initial setup instructions from https://github.com/intel-aero/meta-intel-aero/wiki/02-Initial-Setup
1. Install Ubuntu: https://github.com/intel-aero/meta-intel-aero/wiki/90-(References)-OS-user-Installation
    - Do not install Ubuntu with a network, skip connecting to a network during installation.
    - For username use: aero1
    - For hostname pick a unique name (in lowercase) from the [list of characters from the Office TV show](http://theoffice.wikia.com/wiki/Category:Characters) (find names already in use as objects in Vicon Tracker).
1. After complete Ubuntu installation:
    - Ensure that you are on the correct kernel with `uname -r` (you should see `aero` in the output).
    - Edit `etc/default/grub` and change `GRUB_TIMEOUT=0`. Update with `sudo update-grub` and reboot.
    - Disable AP mode with:
    ```bash
    nmcli c down hotspot
    nmcli c modify hotspot connection.autoconnect no
    ```
    - Connect to ViconRouter.
1. Install ROS: https://github.com/intel-aero/meta-intel-aero/wiki/05-Autonomous-drone-programming-with-ROS
1. Update to the latest AeroFC firmware:
    - Download the latest aerofc firmware from https://github.com/PX4/Firmware/releases/latest to the onboard computer.
    - Flash it using `sudo aerofc-update.sh <aerofc-firmware>.px4`. If there are issues see [this](https://communities.intel.com/thread/129749).
    - Reboot.
1. Install some good editing tools (_hint_ use VIM).
1. Ensure that ROS can connect to the lab computer:
    ```bash
    rm ~/.ssh/known_hosts
    ssh -oHostKeyAlgorithms='ssh-rsa' dev@lab.local
    ssh-keygen # Leave passphrases blank
    sh-copy-id dev@lab.local
    ```
1. Create a catkin workspace:
    ```bash
    source ~/.bashrc
    sudo apt install catkin-tools
    mkdir -p ~/ws/src
    cd ~/ws
    catkin init
    ```
1. Load the ROS packages:
    ```bash
    cd ~/ws/src
    git clone https://github.com/arlk/aero.git
    git clone https://github.com/arlk/vicon_stream.git
    git clone https://github.com/USC-ACTLab/libmotioncapture.git
    cd libmotioncapture && git submodule update --init
    cd ~/ws
    catkin build
    ```
1. Add the following lines to the end of your `.bashrc` in your home directory:
    ```bash
    export ROS_DISTRO=kinetic
    export ROS_PACKAGE_PATH=/opt/ros/$ROS_DISTRO/share:/opt/ros/$ROS_DISTRO/stacks
    export ROS_IP=$(hostname).local
    export ROS_MASTER_URI=http://$(hostname).local:11311
    source /opt/ros/$ROS_DISTRO/setup.bash
    source $HOME/ws/setup/devel.bash
    ```
1. Using QGroundControl, connect to the vehicle and:
    - Calibrate the radio and sensors.
    - Change parameter EKF2_AID_MASK : fuse position and yaw
    - Change parameter EKF2_HGT_MODE : use vision
    - Change parameter EKF2_EV_DELAY : 10ms
    - Change parameter COM_OF_LOSS_T : 0.05s (it will not reflect the changes after you save it, but the parameters have been saved)
    - Change parameter RC_MAP_OFFB_SW : Channel 6 (_recommended_ use Dx8/9)
    - In Flight Modes: Change mode channel to 6, and enable Flight Mode 1: Manual, Flight Mode 4: Position, and the remaining as unassigned.
    - Reboot the FCU

## Tests

Run the following commands on two seperate terminals (_hint_ use TMUX) with the appropriate `name_of_object`:
```bash
roslaunch aero aero.launch veh:=name_of_object
rostopic echo /mavros/local_position/pose
```
While someone moves the drone, ensure that the values of X,Y and Z are changing accordingly.
