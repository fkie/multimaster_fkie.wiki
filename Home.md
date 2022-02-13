# Welcome to the multimaster_fkie wiki!

The goal of this wiki is to give some guidance for people new to FKIE's multimaster.
This wiki is WIP.

## Installation

Two options:
* via apt
* from source

### Installation via `apt`

* melodic and older: `sudo apt install ros-melodic-multimaster-fkie` 
* noetic and newer: `sudo apt install ros-noetic-fkie-multimaster` (Note: Currently broken, issue [here](https://github.com/fkie/multimaster_fkie/issues/144))

### Installation from source

* see [here](https://github.com/fkie/multimaster_fkie#install)

# Usage

[todo] compile these sources:
* first configure network properly:
    * [MultipleMachines](https://wiki.ros.org/ROS/Tutorials/MultipleMachines) (Note: single master <=> fkie: multiple master)
    * [NetworkSetup](https://wiki.ros.org/ROS/NetworkSetup)
    * => install ssh-server on both and ssh/ping all ways through
* official [guide](https://link.springer.com/chapter/10.1007%2F978-3-319-26054-9_24) from 2016
* tech [report](https://digital.csic.es/bitstream/10261/133333/1/ROS-systems.pdf) from 2015 (section 3.2)
* guide from 2018: [here](http://www.huyaoyu.com/technical/2018/08/27/multimaster-ros-configuration-and-multimaster-fkie.html)
* set up time sync with [chrony](https://opensource.com/article/18/12/manage-ntp-chrony)



