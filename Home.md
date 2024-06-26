# Welcome to the robots wiki!


# Docker images I use
- https://hub.docker.com/r/jenniferbuehler/ros-indigo-full-catkin
- https://hub.docker.com/_/ros/

# Tutorials

## On ROS
- https://www.youtube.com/@raymond-andrade


# How I set up the docker images

Basically I followed the instructions on the ros-indigo docker readme page:

```
$ sudo docker network create ros-net
512e086bcccb2e5995fc4dfcff6da5c4d3ce20ef3f99c9dd421380b7a6739b66
``

To run the container:

```
sudo docker run -d -it --rm --name master --net ros-net --mount type=bind,source="/path/",target=/home jenniferbuehler/ros-indigo-full-catkin roscore
```
