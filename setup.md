# How to setup a new Intel drone:

1. Install Ubuntu: https://github.com/intel-aero/meta-intel-aero/wiki/90-(References)-OS-user-Installation
    - Follow instructions from the [OS section](https://github.com/intel-aero/meta-intel-aero/wiki/90-(References)-OS-user-Installation#os). 
    - Do not install Ubuntu with a network, skip connecting to a network during installation.
    - For username use: aero1
    - For hostname pick a unique name (in lowercase) from the [list of characters from the Office TV show](http://theoffice.wikia.com/wiki/Category:Characters) (find names already in use as objects in Vicon Tracker).
1. After complete Ubuntu installation:
    - Install [aero-system](https://github.com/intel-aero/meta-intel-aero/wiki/90-(References)-OS-user-Installation#intel-aero-repository). Choose the kernel with `aero` in the name from the GRUB menu.
    - Ensure that you are on the correct kernel with `uname -r`.
    - Edit `etc/default/grub` and change `GRUB_TIMEOUT=0`. Update with `sudo update-grub` and reboot.
    - Disable AP mode with:
    ```bash
    nmcli c down hotspot
    nmcli c modify hotspot connection.autoconnect no
    ```
    - Connect to ViconRouter (Edit connections to enable "Automatically connect to this network when it is available" and "All users may connect to this network")
1. Update the BIOS:
    ```bash
    sudo aero-bios-update
    sudo reboot
    ```
1. Flash the FPGA:
    ```bash
    sudo jam -aprogram /etc/fpga/aero-rtf.jam
    ```
1. Update to the latest AeroFC firmware:
    - Download the latest aerofc firmware from https://github.com/PX4/Firmware/releases/latest to the onboard computer.
    - Flash it using `sudo aerofc-update.sh <aerofc-firmware>.px4`. If there are issues see [this](https://communities.intel.com/thread/129749).
    - Reboot.
1. Install [ROS](https://github.com/intel-aero/meta-intel-aero/wiki/05-Autonomous-drone-programming-with-ROS).
1. Ensure that ROS can connect to the lab computer:
    ```bash
    rm -f ~/.ssh/known_hosts
    ssh -oHostKeyAlgorithms='ssh-rsa' dev@lab.local
    ssh-keygen # Leave passphrases blank
    ssh-copy-id dev@lab.local
    ```
1. Install dotfiles:
    ```bash
    git clone -b intel --single-branch https://github.com/arlk/dotfiles.git ~/dotfiles
    (cd dotfiles && ./install.sh)
    ```
1. Logout and login.
1. Create a catkin workspace:
    ```bash
    sudo apt install python-catkin-tools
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
1. Using QGroundControl, connect to the vehicle and:
    - Calibrate the radio and sensors.
    - Change parameter EKF2_AID_MASK : fuse position and yaw
    - Change parameter EKF2_HGT_MODE : use vision
    - Change parameter EKF2_EV_DELAY : 10ms
    - Change parameter COM_OF_LOSS_T : 0.05s (it will not reflect the changes after you save it, but the parameters have been saved)
    - Change parameter RC_MAP_OFFB_SW : Channel 6 (_recommended_ use Dx8/9)
    - In Flight Modes: Change Mode Channel to 6, and enable Flight Mode 1: Manual, Flight Mode 4: Position, and the remaining as unassigned. Assign Channel 5 to the Kill Switch Channel.
    - Reboot the FCU

## Tests

Run the following commands on two seperate terminals (_hint_ use TMUX) with the appropriate `name_of_object`:
```bash
roslaunch aero aero.launch veh:=name_of_object
rostopic echo /mavros/local_position/pose
```
While someone moves the drone, ensure that the values of X,Y and Z are changing accordingly.
