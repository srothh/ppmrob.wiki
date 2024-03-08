# ROS - Project file structure ([source](https://www.yahboom.net/public/upload/upload-html/1640334504/7.2%20Introduction%20of%20project%20files.html))
`build`, `devel` and `install` folders are automatically created by the `catkin_make` (or `catkin_make install`) command.
## Function package
File structure:

    |-- CMakeLists.txt  # (Required) The compilation rules of the current package.
    |—— package.xml     # (Required) The description of the package. Usually,we will add some ros library support file.
    |—— include folder  # Store c++ header files
    |—— config folder   # Store parameter configuration files
    |—— launch folder   # Store launch file(.launch or.xml)
    |—— meshes folder   # Store 3D models of robots or simulation scenes(.sda, .stl, .dae,etc)
    |—— urdf folder     # Storage model description of the robot(.urdf or .xacro)
    |—— rviz folder     # rviz file
    |—— src folder      # c++ code
    |—— scripts folder  # Executable scripts; such as shell scripts (.sh), Python scripts (.py)
    |—— srv folder      # customize service
    |—— msg folder      # customize topic
    |—— action folder   # customize action


# About Docker (from [virginia](https://less-lab-uva.github.io/CS4501-Fall2022/labs/lab1/))

Docker allows us to create an isolated Ubuntu enviroment that is runnable _from inside another operating system_.  
More specifically, Docker allows us to create [images](https://docs.docker.com/glossary/#image), a blueprint that
tells Docker exactly how we need the Ubuntu system configured. Useful to guarantee that each person's environment is
exactly the same.  
Docker then lets us use these to build [containers](https://docs.docker.com/glossary/#container) that we can
run, starting the Ubuntu system. You can think of this as a small virtual machine running inside of your machine.  
Docker itself is a program that bridges the gap between the container and your machine.

## Veryfing the Docker installation

Once you have Docker installed, you will need to ensure that it is started. You can configure Docker Desktop to
start when your computer starts for convenience. However, if you do not want it to run all the time, you will need
to remember to start it each time you want to run Docker.

Verify installation with: `docker run hello-world`, which should output: `Hello from Docker!
This message shows that your installation appears to be working correctly. ...`

## Setup the Docker image

Open a new terminal on your host machine and enter the following commands to download the Docker image instructions
(the `Dockerfile`): `git clone <the_lab_repo_not_relevant_for_me>`.

Build the container: `docker-compose up --build -d` looks in the `docker-compose.yml` file that specifies both how
to build the image using the `Dockerfile` and how to run the image to get a working container. ... You will run the
`docker-compose up --build -d` command each time you want to start the container to work on labs.

During this initial set up, Docker is building the container from the image we provided in the Docker file. While
doing so, it caches the result at each step so that even if you were to edit part of the Dockerfile later, it would
not redo parts that had not changed.

This is now running in the background on your computer managed by Docker. You can view the status in Docker Desktop,
under `Containers`.

It is safe to run this command multiple times - running it while the container is already running will output
something like `... is up-to-date` and not affect the running container.

## Stopping the Docker container

If you need to stop the container for any reason you can do so through Docker Desktop or run `docker-compose stop`.
Should display `Stopping ... ... done`

## Accessing terminal

You can also use `docker-compose` to access a terminal for the container directly from your host machine. In a
terminal on your host machine (Terminal 1) enter the following commands to connect to your Docker container and open
a terminal:

	cd <your_location>
	docker-compose exec ros bash

## Test your Docker Container:

We need to start [`roscore`](http://wiki.ros.org/roscore) before we can run any ROS programs. Should output

	... 
	PARAMETERS 
	... 
	NODES 
	... 
	... new master

## Our First Code in ROS

### Structuring and Building ROS Code

To start, we first need to compile the rocket’s ROS code. ROS code is organized into workspaces. A ROS workspace is a
folder where you modify, build, and install ROS code.

### Roslaunch

Having to run many different software components is common in robotics, but doing it manually by setting terminals as we
have done is not practical, especially when deploying a system requires hundreds of processes to be run in specific
ways. Another way that ROS helps to address system complexity is by making it easier to deploy multiple software
components through launch files. Another benefit of a ROS launch file is that it automatically checks if a `roscore` is
running, and if not, it starts one.

#### Editing files

Let’s create a launch file to run all the software components of our rocket. First, we will edit the
base `rocket.launch` file provided to you. To do this, open the `CS4501-Labs/lab1_ws/src` directory in your
preferred IDE. Docker conveniently allows your Ubuntu machine and your host machine to both access the files
directly. This means that you can either edit the files directly in Ubuntu, or we recommend using a full-fledged IDE
such as Visual Studio Code or PyCharm on your host machine.

Next, navigate to the rocketship/launch/ directory and open the rocket.launch file. You will find an empty launch file
with xml code as shown below:

	<?xml version="1.0"?>
	<launch>
	   <!-- Add your code here -->
	</launch>

Let’s add each of the different software components into the launch file. ROS calls each software component a node. Add
the following lines between `<launch>` and `</launch>`.

	<node pkg="rocketship" type="rocket_engine.py" name="RocketEngineNode"></node>
	<node pkg="rocketship" type="main_controller" name="MainControllerNode" output="screen"></node>
	<node pkg="rocketship" type="countdown" name="CountDownNode"></node>

Take a second to explore what is inside the launch file. By using a launch file, ROS knows to start `roscore`
automatically and how to start three software modules (nodes) `rocket_engine`, `main_controller`, and `countdown`.  
Each of the nodes belongs to the rocketship package (pkg). We want the `main_controller` to output to screen (the
terminal). Save the file and go back to your terminal.

## RQT Graph

However, when you get to work on larger systems, it sometimes helps to visualize the software modules and their
communication altogether.

While running nodes do `rqt_graph`.

## RQT Plot

For identifying data patterns or trends, sometimes if helps to visualize the data through plots. To do this, we will use
the `rqt_plot` tool that is part of `rqt`.

While nodes running, start `rqt` in separate Docker container.

# About ROS from [virginia](https://less-lab-uva.github.io/CS4501-Fall2022/labs/lab2/)

In ROS, a [node](https://wiki.ros.org/Nodes) is a process that performs a computation. A robot system will usually
be composed of many nodes. ==> makes application modular.

## Topics

[Topics](https://wiki.ros.org/Topics) are [named](https://wiki.ros.org/Names) communication buses over which nodes
exchange [messages](https://wiki.ros.org/Messages). Topics have
anonymous publish/subscribe semantics. This means that:

- nodes are not aware of what other nodes they are communicating with,
- nodes that are interested in certain data subscribe to the relevant topic for receiving that data,
- nodes that generate data that may be of interest to other nodes publish that data on the corresponding topic,
- nodes are not aware of when such communication may occur – it is asynchronous,
- nodes can subscribe and publish data on multiple topics.

Notice that multiple nodes can publish to the same topic, and all subscriber nodes recieve any messages sent through the
topic.

Remember, ROS makes reusing code easy, so if you need to do a common task like processing data from some input device or
sensor, someone has already probably done it, embedded into a node, and made it available for others to reuse. A general
google search for “ROS <needed> node” returns useful results. Let’s download this node and see if we can use it.
Search the internet for “ROS <needed> node GitHub”.

- extra tip: When including other git repositories in your own, consider using
  [`git submodule`](https://git-scm.com/book/en/v2/Git-Tools-Submodules) or
  [`git subtree`](https://www.atlassian.com/git/tutorials/git-subtree). These help you keep the other repositories you
  include up-to-date and separate from your code.

Next, let’s figure out how this node works. In absence of documentation, figuring out how a node works can often be done
by inspecting the code and searching for particular calls to publishing and subscribing to topics, and also dynamically
by following these steps:

1. Running the node
2. Listing the available topics
3. Publishing, or echoing topics specific to that node.

_Note on convention_: you will notice that the keyboard node’s topic starts with the keyword `/keyboard/`. This is
because the keyboard node prepends its name to the beginning of the topic. This is something that may help future
developers know a bit more about a topic (like the node that is publishing to a channel) but it goes against the
anonymity promise that ROS intends to instill.

Give the node execution privileges after creating it with `touch`:
`chmod u+x <...>.py`

ROS handles asynchronous communication with “**_callback functions_**”. These are functions that we implement in the
subscriber node, but are called automatically by ROS anytime a message is received in a subscribed topic (i.e. we never
call them directly). We can then use variables to pass the information received by our callback into our main loop,
which will determine which key was pressed and respond accordingly.

That is, every time this subscriber receives a message, it will automatically invoke the callback function and pass the
received message to that function through its parameter.

standard ROS messages from the [std_msgs](https://docs.ros.org/en/lunar/api/std_msgs/html/index-msg.html) package

### Rate

In robotics, sensor data and other messages are often created or consumed at a set rate. For example, cameras will
create images at a set frame rate, control commands are sent to the actuators at a fixed rate, and communication between
two robots will have a specific frequency.

Let’s start with a simple example. Let’s say you want to read data from a sensor at 5Hz exactly. That means the entire
execution loop needs to take precisely 200ms. The time to execute the code to process the data in the loop, however,
varies from milliseconds to tens of milliseconds. Thus, to maintain exactly a 5Hz operating frequency, we would need to
calculate in every loop iteration for how long to put the process to sleep.  
ROS makes setting a rate effortless. You
create a ROS `Rate` with a given frequency in your code and use the `sleep()` functionality to force a wait until the
next
iteration. ROS Rate is different from a “simple” sleep functionality because it will dynamically choose the correct
amount of time to sleep to respect the given frequency. Additionally, the ROS rate `sleep()` command allocates time for
the callbacks created to be handled while the main loop sleeps. The complex task of dynamically setting the nodes rates
and scheduling time for our callbacks to be handled is taken care of using the following lines:

```
# set the rate to 5Hz
rate = rospy.Rate(5)
while not rospy.is_shutdown():
  ...
    # Main loop
    ...
    rate.sleep()
```

### Moving to Quadrotors

[geometry_msgs](https://docs.ros.org/en/jade/api/geometry_msgs/html/index-msg.html) also contains vectors for acc etc.!

# ROS 1 Noetic [Tut from YouTube](https://www.youtube.com/playlist?list=PLLSegLrePWgIbIrA4iehUQ-impvIXdd9Q)

(_Note: also uses VS Code_: `code .`)

The `source ...` command should be used in every terminal where I want to use ROS commands!

`chmod +x ...` makes file executable (uses it after `touch ...`).

## ROS Nodes

`roscore` plain will start master and multiple master nodes cannot run at the same time!

E.g., `rosrun rospy_tutorials talker` or `rosrun rospy_tutorials listener` to run node. (format should be: `rosrun
<package_of_node> <node>`)
Will return with error if ROS master is not running (because it needs to register at startup, so that master can do
name resolution for other nodes).

Helpful for visualization: `rqt_graph` (arrows <=> data flow).
There semantic should be: ellipsis are nodes, rectangles data sent (e.g, per topic)

## ROS workspace (see also 'ROS Handout.pdf')

e.g., catkin workspace (using catkin buildsystem)

One package would be one subpart of my application. Package may depend on other packages (nodes inside the package
are going to communicate with nodes from those packages).

Dependencies should be seen in `package.xml` after creating the package, will appear as `<build_depend>` etc.

Built package can be found under e.g., `catkin_ws/build`.

Since we will use Python, which is directly interpreted, we will be able to directly start the Python node without
building with `catkin_make` again.

## Python scripts

`#!/usr/bin/env python3` as first line since we use ROS noetic

```python
#!/usr/bin/env python3

import rospy  # the library should be added as package dependency for the package on which working here

if __name__ == '__main__':
    rospy.init_node("test_node")
    rospy.loginfo("Hello from this node")
    rospy.logwarn("Logging warning")
    rospy.logerr("Error")
    rospy.sleep(1.0)
```

We need to configure VS code to get autocompletion. 3 extensions recommended:

1. Python (from MS)
2. CMake
3. ROS (from MS)

After starting the master node (after sourcing global ROS installation and your current workspace) you can simply
run it per python or using `rosrun <my_package> <my_node>.py`.

```python
#!/usr/bin/env python3

import rospy  # the library should be added as package dependency for the package on which working here

if __name__ == '__main__':
    rospy.init_node("test_node")
    rate = rospy.Rate(10)  # 10 Hz
    while not rospy.is_shutdown():  # create infinite loop as long as the node is alive
        rospy.loginfo("Loop")
        rate.sleep()
```

## ROS commands

`rosnode list` showw current nodes running (e.g., `/rosout` provided by ROS for [probably] output)

When same node started again (same name), it wil kill the old one at work in the current terminal.

## ROS Topic

`rostopic list`

`rostopic info <topic_name>`

`rostopic echo <topic_name>`

`rosmsg show std_msgs/String`

### ROS publisher

```python
#!/usr/bin/env python3
import rospy
from geometry_msgs.msg import Twist

if __name__ == '__main__':
    rospy.init_node("publisher")
    # infor about msg for next step can be gotten by: 
    # 1. rostopic info <topic_name>
    # 2. copy Type field value
    # 3. rosmsg show <copied_value>
    pub = rospy.Publisher("/turtle1/cmd_vel", Twist, queue_size=10)  # name from example
rate = rospy.Rate(2)
while not rospy.is_shutdown():
    msg = Twist()
    msg.linear.x = 2.0  # turtle facing right goes forward, left down (0,0,0)
    msg.angular.z = 1.0  # we don't need to fill everything, missing fields are filled with defaults
    pub.publish(msg)
    rate.sleep()
```

Also add the new dependency to `package.xml`:

```
...
<build_depend>geometry_msgs</build_depend>
<build_export_depend>geometry_msgs</build_export_depend>
<exec_depend>geometry_msgs</exec_depend>
```

### ROS subscriber

Can be seen using `rostopic info <topic_name>`.

```python
#!/usr/bin/env python3
import rospy  # the library should be added as package dependency for the package on which working here
from turtlesim.msg import Pose  # also add to `package.xml` as done in publisher example


def pose_callback(msg: Pose):
    rospy.loginfo("(" + str(msg.x) + ", " + str(msg.y) + ")")


if __name__ == '__main__':
    rospy.init_node("turtle_pose_subscriber")  # start node (doesn't have to be the same as the file name)
    sub = rospy.Subscriber("/turtle1/pose", Pose, callback=pose_callback)  # can have multiple subscribers
    rospy.spin()  # block to process with multiple callbacks, kill with Ctrl+C
```

### Combine publisher and subscriber in a closed loop system

Will create `turtle_controller.py` node to subscribe to both nodes so far.

```python
import rospy  # the library should be added as package dependency for the package on which working here
from turtlesim.msg import Pose  # also add to `package.xml` as done in publisher example
from geometry_msgs.msg import Twist


def pose_callback(pose: Pose):
    cmd = Twist()
    if pose.x > 9.0 or pose.x < 2.0 or pose.y > 9.0 or pose.y < 2.0:
        # danger zone ==> turn around, until out of danger zone
        cmd.linear.x = 1.0  # some empirical values from the author
        cmd.angular.z = 1.4
    else:  # make it rush straight
        cmd.linear.x = 5.0
        cmd.angular.z = 0.0
    pub.publish(cmd)


if __name__ == '__main__':
    rospy.init_node("turtle_controller")  # start node (doesn't have to be the same as the file name)
    pub = rospy.Publisher("/turtle1/cmd_vel", Twist, queue_size=10)
    sub = rospy.Subscriber("/turtle1/pose", Pose, callback=pose_callback)  # can have multiple subscribers
    rospy.spin()
```
![closed_loop_control](https://github.com/srothh/ppmrob/assets/128387629/8d755a7e-9ba5-4ad4-86a3-f30b11839bcd)

## ROS services

`rosservice list`

`rosservice info <service_name>`

`rosservice call <name> "<data>"`, e.g., `rosservice call /turtle1/set_pen "{r: 200, g" 0, b: 0, width: 4. 'off': 0}"`

`rossrv show <type>` shows data in message

### Combining service and topic in same node

```python
import rospy  # the library should be added as package dependency for the package on which working here
from turtlesim.msg import Pose  # also add to `package.xml` as done in publisher example
from geometry_msgs.msg import Twist
from turtlesim.srv import SetPen

previous_x = 0


def call_set_pen_service(r, g, b, width, off):  # parameters read per commands above
    try:
        set_pen = rospy.ServiceProxy("/turtle1/set_pen", SetPen)
        response = set_pen(r, g, b, width, off)
        rospy.loginfo(response)
    except rospy.ServiceException as e:
        rospy.logwarn(e)


def pose_callback(pose: Pose):
    cmd = Twist()
    if pose.x > 9.0 or pose.x < 2.0 or pose.y > 9.0 or pose.y < 2.0:
        # danger zone ==> turn around, until out of danger zone
        cmd.linear.x = 1.0  # some empirical values from the author
        cmd.angular.z = 1.4
    else:  # make it rush straight
        cmd.linear.x = 5.0
        cmd.angular.z = 0.0
    pub.publish(cmd)
    global previous_x  # service is not meant to be called on each interation ==> introduce this variable
    if pose.x >= 5.5 > previous_x:
        call_set_pen_service(255, 0, 0, 3, 0)
    elif pose.x < 5.5 <= previous_x:
        call_set_pen_service(0, 255, 0, 3, 0)
    previous_x = pose.x


if __name__ == '__main__':
    rospy.init_node("turtle_controller")  # start node (doesn't have to be the same as the file name)
    rospy.wait_for_service("/turtle1/set_pen")
    # call_set_pen_service(255, 0, 0, 3, 0) # try the service callback
    pub = rospy.Publisher("/turtle1/cmd_vel", Twist, queue_size=10)
    sub = rospy.Subscriber("/turtle1/pose", Pose, callback=pose_callback)  # can have multiple subscribers
    rospy.spin()
```