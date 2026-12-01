# Agimus demos on KUKA robots in RMP laboratory

A docker image is prepared for running the demos. Demo commands are executed
**inside running docker container**. Usually two-computer setup is needed: the
main **demo computer** is running a high-level tasks of a particular demo
(image processing, planning, and MPC loop at 100 Hz), and the **auxiliary (RT)
computer** is running the 1kHz controller loop. 

## Starting / running docker containers

On the auxiliary (RT) computer:  

```shell
  cd agimus-dev-config/rt
  # the first/clean run only; create and start the container (if the container
  # exists, it is stopped and deleted first)
  ./x0  
  # or
  ./x1  # starts and enters already created container
```

On the demo computer:

```shell
  cd agimus-dev-config/demo
  ./x0  # the first/clean run only; creates and starts the container
  # or
  ./x1  # starts and enters already created container
```


## Starting KUKA Java Sunrise program on the robot

TBA


## Tasks

All tasks are executed using the script `~/run` inside the running docker
container(s). 


#### Common options

- `-1`, `-2` - selects a particular workplace (robot and tool)
- `-x:...` - additional option(s) for a particular task
- `-use-aux` - the demo uses the auxiliary computer (started separately);
    without this, everything is run on a single computer, but 1kHz loop is
    usually not working properly due to high CPU load 
- `-hw` - run on the hardware robot; without this option a simulation is 
    started (which does not work for some demos) 
- `-rviz` - start rviz
- `-d` - debug mode of launch files
- `-D`, `-DD` - debug mode of nodes


#### Options for cardboard detection

- argument `-x:<template_id>`
- templates for cutting : `1`, `2`, `3`, etc.
- templates for insertion: `B_1`, `B_2`, etc. 


### Predefined home position

- run on the single (demo or aux) computer only
- task `home0` (robot is straight up) to `home3` (robot is bent down)
- workplace selection: `-1` or `-2`
- **before running the cardboard demos, robot should be in `home2` position**.

`./run -home2 -hw -1`


### Aux: 1kHz controller loop 

- on the aux computer
- workplace selection: `-1` or `-2`

- `./run aux -hw -1`


### Task 14: Cardboard and parts detection

- on the demo computer only
- workplace selection: `-1` or `-2`
- cardboard template selection: `-x:<template_id>`

`./run 14 -hw -1 -x:1`


### Task 15: Cardboard cutting

- on the demo computer, an aux computer should be used: `-use-aux`
- workplace selection: `-2`
- cardboard template selection: `-x:<template_id>`

`./run 15 -hw -use-aux -2 -x:1`


### Task 16: Plastic parts insertion into cardboard
 
- on the demo computer, an aux computer should be used: `-use-aux`
- workplace selection: `-1`
- cardboard template selection: `-x:<template_id>`

`./run 16 -hw -use-aux -1 -x:B_1`