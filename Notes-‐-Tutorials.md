# ROS
## Project file structure ([source](https://www.yahboom.net/public/upload/upload-html/1640334504/7.2%20Introduction%20of%20project%20files.html))
`build`, `devel` (and `install`) folders are automatically created by the `catkin_make` (`catkin_make install`) command.
### Function package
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
## From [virginia](https://less-lab-uva.github.io/CS4501-Fall2022/labs/lab2/)
In ROS, a [node](https://wiki.ros.org/Nodes) is a process that performs a computation. A robot system will usually
be composed of many nodes. ==> makes application modular.
### Topics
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
- keep as short as possible, since it interrupts the execution flow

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
#### Moving to Quadrotors
[geometry_msgs](https://docs.ros.org/en/jade/api/geometry_msgs/html/index-msg.html) also contains vectors for acc etc.!

## ROS 1 Noetic [Tut from YouTube](https://www.youtube.com/playlist?list=PLLSegLrePWgIbIrA4iehUQ-impvIXdd9Q)

(_Note: also uses VS Code_: `code .`)

The `source ...` command should be used in every terminal where I want to use ROS commands!

`chmod +x ...` makes file executable (uses it after `touch ...`).

### ROS Nodes

`roscore` plain will start master and multiple master nodes cannot run at the same time!

E.g., `rosrun rospy_tutorials talker` or `rosrun rospy_tutorials listener` to run node. (format should be: `rosrun
<package_of_node> <node>`)
Will return with error if ROS master is not running (because it needs to register at startup, so that master can do
name resolution for other nodes).

Helpful for visualization: `rqt_graph` (arrows <=> data flow).
There semantic should be: ellipsis are nodes, rectangles data sent (e.g, per topic)

### ROS workspace (see also 'ROS Handout.pdf')

e.g., catkin workspace (using catkin buildsystem)

One package would be one subpart of my application. Package may depend on other packages (nodes inside the package
are going to communicate with nodes from those packages).

Dependencies should be seen in `package.xml` after creating the package, will appear as `<build_depend>` etc.

Built package can be found under e.g., `catkin_ws/build`.

Since we will use Python, which is directly interpreted, we will be able to directly start the Python node without
building with `catkin_make` again.

### Python scripts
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

### ROS commands

`rosnode list` showw current nodes running (e.g., `/rosout` provided by ROS for [probably] output)

When same node started again (same name), it wil kill the old one at work in the current terminal.

### ROS Topic
#### ROS publisher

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

#### ROS subscriber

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

#### Combine publisher and subscriber in a closed loop system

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

### ROS services
#### Combining service and topic in same node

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
## ROS import from other package
See [this link](https://roboticsbackend.com/ros-import-python-module-from-another-package/).

## ROS multiple machines
[Source](https://atlas-itn.eu/wp-content/uploads/2021/10/ROS_multiple_machine_final.pdf).
### ROS multiple mahcines basic rules
- All the machines must be on the same network.
- All the workstation have to “see” the same master
- Pay attention to network configuration, since many problem are often related to this part!

![image](https://github.com/srothh/ppmrob/assets/128387629/73927708-191a-4839-a96e-3aaeb6404e5f)

### ROS multiple machines example [!!NOT YET TESTED!!]
We have 3 workstations:
- The master will be running on `adam` (192.168.203.1).
- `emily` (192.168.203.2) and `mike` (192.168.203.3) will be running other nodes.

1. Setup hostnames (optional)
  - Add IP addresses and hostnames of all the other machines in the network, in `/etc/hosts` file. Remember to set static IP addresses 
(as given above).
  > This step is otpional, but it lets you type the hostname instead of the IP address each time.
2. Check connection between machines
  - There must be complete, bi-directional connectivity between all pairs of machines -> Ping the workstations to check connectivity.
    - make sure you don’t have a firewall blocking your communications on the network: If there is a firewall, or other obstruction, between a pair of machines that you want to use with ROS, you need to create a virtual network to connect them. We recommend [openvpn](http://openvpn.net/).
  -  `netcat -l <port > 1024>` and `netcat <hostname> <the same port>` successfully connects 
3. ROS Commands
(Also, don’t forget to configure the ROS environment before everything else, i.e. source the desired catkin workspace.)
  - `adam`: `roscore`
  - clients: `export ROS_MASTER_URI=http://adam:11311`
    - remember to perform on each terminal you open OR add the following lines into `~/.bashrc`(change to hostname and/or IP address of `adam` and IP address of this machine):

          export ROS_MASTER_URI=http://X.X.X.X:11311
          export ROS_IP=Y.Y.Y.Y 

**Though the process may seem complete now, there are certain issues that need to be fixed.** The clocks of the computers may not be synchronized and it may cause the system to have latency while communicating data. Check the latency of a client laptop using the following command: `sudo ntpdate <IP address of ROS server>`.  
This command will show the latency and if it is not under 0.5 second, follow steps outlined [here](https://roboticsknowledgebase.com/wiki/networking/ros-distributed/) under paragraph of same text.
  - Tip: Try not to run any graphics such as Rviz or RQt on the clients while communicating as they consume a lot of bandwidth and may cause the system to slow down. All the computers can be controlled from the server laptop for any commands that need to run on them by performing ‘ssh’ into the client laptop from the server laptop.

## ROS example of mocked simple action server
```
#!/usr/bin/env python3

import rospy
import actionlib  # import the actionlib library used for implementing simple actions
import control.msg  # The action specification generates several messages for sending goals, receiving feedback, etc... This line imports the generated messages.
import common.config.defaults as defaults


class CommandAction(object):
    # create messages that are used to publish feedback/result
    _feedback = control.msg.PlanningCommandFeedback()
    _result = control.msg.PlanningCommandResult()

    def __init__(self, name):
        self._action_name = name
        """
        Here, the SimpleActionServer is created, we pass it a name (used as a namespace), an action type, and optionally an execute callback. Since we've specified an execute callback in this example, a thread will be spun for us which allows us to take long running actions in a callback received when a new goal comes in.
        """
        self._as = actionlib.SimpleActionServer(
            self._action_name,
            control.msg.PlanningCommandAction,
            execute_cb=self.execute_cb,  # that we'll run everytime a new goal is received
            auto_start=False,  # always, unless you know what you're doing
        )
        self._as.start()

    def execute_cb(self, goal):
        # helper variables
        r = rospy.Rate(0.25)
        success = True
        # append the seeds for the fibonacci sequence - in tut
        self._feedback.progress = []
        self._feedback.progress.append(True)
        # publish info to the console for the user
        rospy.loginfo(
            "%s: Executing command %s with progress %s"
            % (self._action_name, goal.command, self._feedback.progress[0])
        )
        # The internals of the action are created above.
        # start executing the action
        for i in range(1, 5):  # in tut: (1, goal.order)
            # check that preempt has not been requested by the client
            if self._as.is_preempt_requested():
                """
                An important component of an action server is the ability to allow an action client to request that the goal under execution be canceled. When a client requests that the current goal be preempted, the action server should cancel the goal, perform any necessary cleanup, and call the `set_preempted` function, which signals that the action has been preempted by user request. Here, we'll check if we've been preempted every second. We could, alternatively, receive a callback when a preempt request is received.
                """
                rospy.loginfo("%s: Preempted" % self._action_name)
                self._as.set_preempted()
                success = False
                break
            self._feedback.progress.append(True)
            # publish the feedback on the feedback channel provided by the action server
            self._as.publish_feedback(self._feedback)
            # this step is not necessary, the progress is created at 1 Hz for demonstration purposes
            r.sleep()
        if success:
            self._result.command_executed = True
            rospy.loginfo("%s: Succeeded" % self._action_name)
            # the action server notifies the action client that the goal is complete
            self._as.set_succeeded(self._result)


if __name__ == "__main__":
    rospy.init_node(defaults.Control.COMMAND_ACTION_NAMESPACE)
    server = CommandAction(rospy.get_name())
    rospy.spin()
```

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

# [`py_trees`](https://docs.ros.org/en/noetic/api/py_trees/html/)
## Behaviours
<=> the leaf nodes.  
Usually representative of either a *check* (am I hungry?), or an *action* (buy some chocolate cookies).  
Behaviours in `py_trees` are created by subclassing the [`Behaviour`](https://docs.ros.org/en/noetic/api/py_trees/html/modules.html#py_trees.behaviour.Behaviour) class. A skeleton:

    import py_trees
    import random
    class Foo(py_trees.Behaviour):
        def __init__(self, name):
            """
            Minimal one-time initialisation. A good rule of thumb is
            to only include the initialisation relevant for being able
            to insert this behaviour in a tree for offline rendering to
            dot graphs. Other one-time initialisation requirements should be met via
            the setup() method. I.e.:
            - No HW connections, e.g. usb lidars
            - No middleware connections to other SW, e.g. ROS pubs/subs/services
            - No need to fire up other needlessly heavy resources, e.g. heavy threads 
            in the background
            
            """
            super(Foo, self).__init__(name)

        def setup(self, timeout):
            """
            When is this called?
            This function should be either manually called by your program
            or indirectly called by a parent behaviour when it's own setup
            method has been called.
            If you have vital initialisation here, a useful design pattern
            is to put a guard in your initialise() function to barf the
            first time your behaviour is ticked if setup has not been
            called/succeeded.

            What to do here?
            Delayed one-time initialisation that would otherwise interfere
            with offline rendering of this behaviour in a tree to dot graph.
            Good examples include:
            - Hardware or driver initialisation
            - Middleware initialisation (e.g. ROS pubs/subs/services)
            `setup` handles all other one-time initialisations of resources that are 
            required for execution.
            """
            self.logger.debug("  %s [Foo::setup()]" % self.name)

        def initialise(self):
            """
            When is this called?
            The first time your behaviour is ticked and anytime the
            status is not RUNNING thereafter - i.e., kicks in only when the behaviour 
            is not already running.

            What to do here?
            Any initialisation you need before putting your behaviour
            to work.  
            Configures and resets the behaviour ready for (repeated) execution.
            If you have vital initialisation in `setup()` ==> put a guard in here
            to barf the first time your behaviour is ticked if setup has not been called/succeeded!
            """
            self.logger.debug("  %s [Foo::initialise()]" % self.name)

        def update(self):
            """
            When is this called?
            Every time your behaviour is ticked.

            What to do here?
            - Triggering, checking, monitoring. Anything...but do not block!
                - Never blocks, at most it just monitors the progress and holds up any 
                decision making required by a tree that is ticking the behaviour by 
                setting it’s status to RUNNING.
            - Set a feedback message
                - A behavior has a naturally built in feedback message that can be cleared in the `initialise()` or `terminate()` methods and 
                updated in the `update()` method. Alter a feedback message when significant events occur - e.g., victim found?
            - must return a py_trees.Status.[RUNNING, SUCCESS, FAILURE]
            Is responsible for deciding the behaviour status 
            (see https://docs.ros.org/en/noetic/api/py_trees/html/behaviours.html#status-section).   
            """
            self.logger.debug("  %s [Foo::update()]" % self.name)
            ready_to_make_a_decision = random.choice([True, False])
            decision = random.choice([True, False])
            if not ready_to_make_a_decision:
                return py_trees.Status.RUNNING
            elif decision:
                self.feedback_message = "We are not bar!"
                return py_trees.Status.SUCCESS
            else:
                self.feedback_message = "Uh oh"
                return py_trees.Status.FAILURE

        def terminate(self, new_status):
            """
            When is this called?
            Whenever your behaviour switches to a non-running state.
                - SUCCESS || FAILURE : your behaviour's work cycle has finished
                - INVALID : a higher priority branch has interrupted, or shutting down
            """
            self.logger.debug("  %s [Foo::terminate()][%s->%s]" % (self.name, self.status, new_status))

Other skeleton:
```
class Leaf(py_trees.Behaviour):
    """
    Connects to a subprocess to initiate a goal, and monitors the progress of that goal at each tick until the goal is completed, at which time the behaviour itself returns with success or failure (depending on success or failure of the goal itself).
    Key point - this behaviour itself should not be doing any work!
    Keep the scope of a single behaviour tight and focused, deploy larger concepts as subtrees.
    """

    def __init__(self, name="Leaf"):
        super(Leaf, self).__init__(name)
        self.logger.debug(
            "  %s [%s::__init__()]" % (self.name, self.__class__.__name__)
        )

    def setup(self, timeout=15):
        self.logger.debug("  %s [%s::setup()]" % (self.name, self.__class__.__name__))
        return True

    def initialise(self):
        self.logger.debug(
            "  %s [%s::initialise()]" % (self.name, self.__class__.__name__)
        )

    def update(self):
        self.logger.debug("  %s [%s::update()]" % (self.name, self.__class__.__name__))
        """  
        Preempted - Processing of the goal was canceled by either another goal, or a cancel request sent to the action server
        Aborted - The goal was terminated by the action server without an external request from the action client to cancel
        """
        return py_trees.common.Status.SUCCESS

    def terminate(self, new_status):
        self.logger.debug(
            "  %s [%s::terminate()][%s->%s]"
            % (self.name, self.__class__.__name__, self.status, new_status)
        )
```
### Lifecycle
  
The parent `tick()` method is responsible for determining when to call `initialise()`, `stop()` and `terminate()` methods.  
The parent `tick()` method always calls `update()`.  

#### Status

The enum also includes `INVALID` (b4 1-st entry, ...).

#### Feedback Message

A behaviour has a naturally built in feedback message that can be cleared in the `initialise()` or `terminate()` methods and updated in the `update()` method.

*Alter a feedback message when significant events occur.*

The feedback message is designed to assist in notifying humans when a significant event happens or for deciding when to log the state of a tree. If you notify or log every tick, then you end up with alot of noise sorting through an abundance of data in which nothing much is happening to find the one point where something significant occurred that led to surprising or catostrophic behaviour.

## Composites

[Composites](https://docs.ros.org/en/noetic/api/py_trees/html/modules.html#py-trees-composites-module) are the **factories** and **decision makers** of a behaviour tree. They are responsible for shaping the branches. *You should never need to subclass or create new composites.*   
![composites](https://github.com/srothh/ppmrob/assets/128387629/22ce9a8a-ca9a-46d1-a101-37fe2cdef561)

Composite behaviours typically manage children and apply some logic to the way they execute and return a result, but generally don’t do anything themselves. Perform the checks or actions you need to do in the non-composite behaviours.

### [Sequence](https://docs.ros.org/en/noetic/api/py_trees/html/modules.html#py_trees.composites.Sequence)

As known. The sequence halts once it sees a child is `RUNNING` and then returns the result. It does not get stuck in the running behaviour.

### [Selector](https://docs.ros.org/en/noetic/api/py_trees/html/modules.html#py_trees.composites.Selector)
A selector executes each of its child behaviours in turn until one of them succeeds, at which point it itself returns `RUNNING` or `SUCCESS`, or it runs out of children at which point it itself returns `FAILURE`. We usually refer to selecting children as a means of choosing between priorities. Each child and its subtree represent a decreasingly lower priority path.

### Chooser

Once a child is selected, it cannot be interrupted by higher priority siblings. As soon as the chosen child itself has finished it frees the chooser for an alternative selection. i.e. priorities only come into effect if the chooser wasn’t running in the previous tick.

### Parallel

Ticks every child every time the parallel is run (a poor man’s form of paralellism).

## Decorators

Manage a single child and provide common modifications to their underlying child behaviour.  
![Example_decorator](https://github.com/srothh/ppmrob/assets/128387629/c531a2f9-8de4-46a6-b290-8b7be234d9f3)

### [Decorators](https://docs.ros.org/en/noetic/api/py_trees/html/decorators.html) (Hats) 

    py_trees.decorators.Condition()
    py_trees.decorators.Inverter()
    py_trees.decorators.OneShot()
    py_trees.decorators.TimeOut()
    py_trees.decorators.FailureIsRunning()
    py_trees.decorators.FailureIsSuccess()
    py_trees.decorators.RunningIsFailure()
    py_trees.decorators.RunningIsSuccess()
    py_trees.decorators.SuccessIsFailure()
    py_trees.decorators.SuccessIsRunning()


## Blackboards

No sharing between tree instances.  
No locking for reading/writing.  
Global scope, i.e. any behaviour can access any variable.  
No external communications (e.g. to a database).

You can instantiate the blackboard from anywhere in your program. Even disconnected calls will get access to the same data store.

    def check_foo():
        blackboard = Blackboard()
        assert(blackboard.foo, "bar")
    if __name__ == '__main__':
        blackboard = Blackboard()
        blackboard.foo = "bar"
        check_foo()

If the key value you are interested in is only known at runtime, then you can set/get from the blackboard without the convenient variable style access:

    blackboard = Blackboard()
    result = blackboard.set("foo", "bar")
    foo = blackboard.get("foo")

The blackboard can also be converted and printed (with highlighting) as a string: `print(Blackboard())`

## Trees

While a graph of connected behaviours and composites form a tree in their own right (i.e. it can be initialised and ticked), it is usually convenient to wrap your tree in another class to take care of alot of the housework and provide some extra bells and whistles that make your tree flourish.

### [The Behaviour Tree](https://docs.ros.org/en/noetic/api/py_trees/html/trees.html#the-behaviour-tree)

reference implementation, features:
- Pre and post tick handlers to execute code automatically before and after a tick
- Visitor access to the parts of the tree that were traversed in a tick
- Subtree pruning and insertion operations
- Continuous tick-tock support

#### Skeleton

The most basic feature of the behaviour tree is it’s automatic tick-tock. You can `tick_tock()` for a specific number of iterations, or indefinitely and use the `interrupt()` method to stop it.

    #!/usr/bin/env python
    import py_trees
    if __name__ == '__main__':
        root = py_trees.composites.Selector("Selector")
        high = py_trees.behaviours.Success(name="High Priority")
        med = py_trees.behaviours.Success(name="Med Priority")
        low = py_trees.behaviours.Success(name="Low Priority")
        root.add_children([high, med, low])
        behaviour_tree = py_trees.trees.BehaviourTree(root)
        behaviour_tree.setup(15)
        try:
            behaviour_tree.tick_tock(
                sleep_ms=500,
                number_of_iterations=py_trees.trees.CONTINUOUS_TICK_TOCK,
                pre_tick_handler=None,
                post_tick_handler=None
            )
        except KeyboardInterrupt:
            behaviour_tree.interrupt()

#### Pre/Post Tick Handlers

Pre and post tick handlers can be used to perform some activity on or with the tree immediately before and after ticking. This is mostly useful with the continuous `tick_tock()` mechanism.
- extracting data from the blackboard

The [py-trees-demo-tree-stewardship](https://docs.ros.org/en/noetic/api/py_trees/html/demos.html#py-trees-demo-tree-stewardship-program) program demonstrates a very simple pre-tick handler that just prints a line to stdout notifying the user of the current run.

#### Visitors 

Visitors are entities that can be passed to a tree implementation (e.g. `BehaviourTree`) and used to either visit each and every behaviour in the tree, or visit behaviours as the tree is traversed in an executing tick. At each behaviour, the visitor runs its own method on the behaviour to do as it wishes - logging, introspecting, etc.

The py-trees-demo-tree-stewardship program demonstrates the two reference visitor implementations:
- `DebugVisitor` prints debug logging messages to stdout and
- `SnapshotVisitor` collects runtime data to be used by visualisations

        behaviour_tree = py_trees.trees.BehaviourTree(root)
        behaviour_tree.visitors.append(py_trees.visitors.DebugVisitor())
        snapshot_visitor = py_trees.visitors.SnapshotVisitor()
        behaviour_tree.visitors.append(snapshot_visitor)

These visitors are automatically run inside the tree’s tick method.  

    behaviour_tree.tick()
    ascii_tree = py_trees.display.ascii_tree(
        behaviour_tree.root,
        snapshot_information=snapshot_visitor)
    )
    print(ascii_tree)

## Visualisation

### Ascii Trees

You can get a very simple ascii representation of the tree on stdout with [`print_ascii_tree()`](https://docs.ros.org/en/noetic/api/py_trees/html/modules.html#py_trees.display.print_ascii_tree)

Example:

    root = py_trees.composites.Sequence("Sequence")
    for action in ["Action 1", "Action 2", "Action 3"]:
        b = py_trees.behaviours.Count(
                name=action,
                fail_until=0,
                running_until=1,
                success_until=10)
        root.add_child(b)
    py_trees.display.print_ascii_tree(root)

prints:  
![ascii representation example](https://github.com/srothh/ppmrob/assets/128387629/8ea1f977-d06b-4e66-9801-f04cb1bbcb58)


*To additionally display status and feedbback message from every behaviour in the tree, simply set the `show_status` flag to `True`.*

### Ascii Trees (Runtime)

When a tree is ticking, it is important to be able to catch the status and feedback message from each behaviour that has been traversed. You can do this by using the `SnapshotVisitor` in conjunction with the `ascii_tree()` function.

Example:
Use the `SnapshotVisitor` and `BehaviourTree` to generate snapshot information at each tick and feed that to a post tick handler that will print the traversed ascii tree complete with status and feedback messages.

    def post_tick_handler(snapshot_visitor, behaviour_tree):
        print(py_trees.display.ascii_tree(behaviour_tree.root,
              snapshot_information=snapshot_visitor))

    root = py_trees.composites.Sequence("Sequence")
    for action in ["Action 1", "Action 2", "Action 3"]:
        b = py_trees.behaviours.Count(
                name=action,
                fail_until=0,
                running_until=1,
                success_until=10)
        root.add_child(b)
    behaviour_tree = py_trees.trees.BehaviourTree(root)
    snapshot_visitor = py_trees.visitors.SnapshotVisitor()
    behaviour_tree.add_post_tick_handler(
        functools.partial(post_tick_handler,
                        snapshot_visitor))
    behaviour_tree.visitors.append(snapshot_visitor)

prints:  
![example ascii representation runtime](https://github.com/srothh/ppmrob/assets/128387629/0e5507eb-e281-4493-86dd-6e50e2a18e89)

## Tips

### Behaviours
- Keep the scope of a single behaviour tight and focused, deploy larger concepts as subtrees

### Trees
- Make sure your pre/post tick handlers and visitors are all very light.
- A good tick-tock rate for higher level decision making is around 500ms.

## Glossary

### tick

When a behaviour ticks, it is executing a small, non-blocking chunk of code that checks a variable or triggers/monitors/returns the result of an external action.

When a behaviour tree ticks, it traverses the behaviours (starting at the root of the tree), ticking each behaviour, catching its result and then using that result to make decisions on the direction the tree traversal will take. This is the decision part of the tree. Once the traversal ends back at the root, the tick is over (in this space you can pause to avoid eating the cpu, send some statistics out to a monitoring program, manipulate the underlying blackboard (data), …).

Always keep in mind that your behaviours’ executions must be light. There is no parallelising here and your tick time needs to remain small. The tree should be solely about decision making, not doing any actual blocking work. Any blocking work should be happening somewhere else with a behaviour simply in charge of starting/monitoring and catching the result of that work.

## Demos

### [py-trees-demo-action-behaviour](https://docs.ros.org/en/noetic/api/py_trees/html/demos.html#module-py_trees.demos.action)

Connects to a subprocess to initiate a goal, and monitors the progress of that goal at each tick until the goal is completed, at which time the behaviour itself returns with success or failure (depending on success or failure of the goal itself).  
This is typical of a behaviour that is connected to an external process responsible for driving hardware, conducting a plan, or a long running processing pipeline (e.g. planning/vision).  

## Programs

### py-trees-render

Point this program at a method which creates a root to render to dot/svg/png. Examples:

    $ py-trees-render py_trees.demos.stewardship.create_tree
    $ py-trees-render --name=foo py_trees.demos.stewardship.create_tree
    $ py-trees-render --kwargs='{"level":"all"}' py_trees.demos.dot_graphs.create_tree

## [Module API](https://docs.ros.org/en/noetic/api/py_trees/html/modules.html#module-api)

# Python
## Convention
Prefix single underscore to non-public instance variables, e.g., `self._rate = rate`

# PyTreesRos

ROS Py Trees extends the Py Trees package with wrappers, patterns and debugging tools for use in ROS.


# Features

## Behaviours

`py_trees_ros.actions.ActionClient([name, …])`	A generic action client interface.  
`py_trees_ros.battery.ToBlackboard(name[, …])`	Subscribes to the battery message and writes battery data to the blackboard.  
`py_trees_ros.subscribers.CheckData([name, …])`	Check a subscriber to see if it has received data.  
`py_trees_ros.subscribers.EventToBlackboard([…])`	Listen for events (`std_msgs.msg.Empty`) on a subscriber and writes the result to the blackboard.  
`py_trees_ros.subscribers.ToBlackboard([…])`	Saves the latest message to the blackboard and immediately returns success.  
`py_trees_ros.subscribers.WaitForData([name, …])`	Waits for a subscriber’s callback to be triggered.

## Blackboards

The `Blackboard Exchange` wraps a Blackboard with a ROS API to provide easy introspection of a blackboard from outside the tree.

You get this for free in the `ROS Behaviour Tree` manager and the py-trees-blackboard-watcher command line utility provides a convenient means of interacting with the watching services.

## Trees

The `ROS Behaviour Tree` extends the core `Behaviour Tree` class with a few ROS style adornments. The major features currently include:
- Publishers for ascii/dot tree visualisations and the blackboard
- A publisher which dumps the entire tree at every change for the rqt plugin
- Bagging of the tree for offline visualisation and debugging

## Visualisation
One of the following:
- ascii tree publishers (which lack formatting):

        rostopic echo /tree/ascii/tree
        rostopic echo /tree/ascii/snapshot
- tree-watcher frontend (which adds ascii formatting):

        py-trees-tree-watcher --tree
        py-trees-tree-watcher --snapshot
        py-trees-tree-watcher --namespace my_tree --snapshot

-  `rqt_py_trees` plugin which tunes in to the `~log/tree` topic

# Tutorials

## Dependencies

`sudo apt install ros-noetic-rqt-py-trees ros-noetic-rqt-reconfigure`

## Tutorial 1 - Data Gathering

### About

In this, the first of the tutorials, we start out by using a behaviour to collect battery data from a ros subscriber and cache the result on the blackboard for other behaviours to utilise.

In short, it takes the asynchronicity out of the subscriber callbacks and when it comes to sharing the data, it is far simpler to access the blackboard than to manage multiple subscribers spread across the entire behaviour tree.

Usually you will end up with a collection of data gatherers at the front end of your behaviour tree which will always run and will happen before any decision branching can occur in the tree.

### Tree
![tutorial1_tree](https://github.com/srothh/ppmrob/assets/128387629/47220fb4-7b63-4633-a1f9-05dedd179c7b)

    def create_root():
        """
        Create a basic tree and start a 'Topics2BB' work sequence that
        takes the asynchronicity out of subscription.

        Returns:
            :class:`~py_trees.behaviour.Behaviour`: the root of the tree
        """
        root = py_trees.composites.Parallel("Tutorial")

        topics2bb = py_trees.composites.Sequence("Topics2BB")
        battery2bb = py_trees_ros.battery.ToBlackboard(name="Battery2BB",
                                                    topic_name="/battery/state",
                                                    threshold=30.0
                                                    )
        priorities = py_trees.composites.Selector("Priorities")
        idle = py_trees.behaviours.Running(name="Idle")

        root.add_child(topics2bb)
        topics2bb.add_child(battery2bb)
        root.add_child(priorities)
        priorities.add_child(idle)
        return root

You’ll also notice the dummy branch for priority jobs (complete with idle behaviour that is always `RUNNING`). This configuration is typical of the [data gathering](https://docs.ros.org/en/noetic/api/py_trees_ros/html/terminology.html#term-data-gathering) pattern.

### Behaviours

The tree makes use of the `py_trees_ros.battery.ToBlackboard` behaviour.

    class ToBlackboard(subscribers.ToBlackboard):
        """
        Subscribes to the battery message and writes battery data to the blackboard.
        Also adds a warning flag to the blackboard if the battery
        is low - note that it does some buffering against ping-pong problems so the warning
        doesn't trigger on/off rapidly when close to the threshold.

        When ticking, updates with :attr:`~py_trees.common.Status.RUNNING` if it got no data,
        :attr:`~py_trees.common.Status.SUCCESS` otherwise.

        Blackboard Variables:
            * battery (:class:`sensor_msgs.msg.BatteryState`)[w]: the raw battery message
            * battery_low_warning (:obj:`bool`)[w]: False if battery is ok, True if critically low

        Args:
            name (:obj:`str`): name of the behaviour
            topic_name (:obj:`str`) : name of the battery state topic
            threshold (:obj:`float`) : percentage level threshold for flagging as low (0-100)
        """
        def __init__(self, name, topic_name="/battery/state", threshold=30.0):
            super(ToBlackboard, self).__init__(name=name,
                                            topic_name=topic_name,
                                            topic_type=sensor_msgs.BatteryState,
                                            blackboard_variables={"battery": None},
                                            clearing_policy=py_trees.common.ClearingPolicy.NEVER
                                            )
            self.blackboard = py_trees.blackboard.Blackboard()
            self.blackboard.battery = sensor_msgs.BatteryState()
            self.blackboard.battery.percentage = 0.0
            self.blackboard.battery.power_supply_status = sensor_msgs.BatteryState.POWER_SUPPLY_STATUS_UNKNOWN
            self.blackboard.battery_low_warning = False   # decision making
            self.threshold = threshold

        def update(self):
            """
            Call the parent to write the raw data to the blackboard and then check against the
            threshold to determine if the low warning flag should also be updated.
            """
            self.logger.debug("%s.update()" % self.__class__.__name__)
            status = super(ToBlackboard, self).update()
            if status != py_trees.common.Status.RUNNING:
                # we got something
                if self.blackboard.battery.percentage > self.threshold + 5.0:
                    self.blackboard.battery_low_warning = False
                elif self.blackboard.battery.percentage < self.threshold:
                        self.blackboard.battery_low_warning = True
                        rospy.logwarn_throttle(60, "%s: battery level is low!" % self.name)
                # else don't do anything in between - i.e. avoid the ping pong problems

                self.feedback_message = "Battery level is low" if self.blackboard.battery_low_warning else "Battery level is ok"
            return status

This behaviour will cause the entire tree will tick over with `SUCCESS` so long as there is data incoming. If there is no data incoming, it will simply block and prevent the rest of the tree from acting.

Run `roslaunch py_trees_ros tutorial_one.launch --screen` and see with `rostopic echo /tree/blackboard`


## Tutorial 2 - Adding a Battery Check

### About

Here we add the first decision. What to do if the battery is low? For this, we’ll get the robot to flash it’s led strip.

### Tree
![tut2_tree](https://github.com/srothh/ppmrob/assets/128387629/80d05e1e-fcd0-4991-829f-f0b156ffb89d)

The white coloured ellipse shown here is a decorated behaviour (in this case a `Selector` with the `success_is_failure()` decorator (looking forward to better visualisations for this in the future)).

    def create_root():
        # behaviours
        root = py_trees.composites.Parallel("Tutorial")
        topics2bb = py_trees.composites.Sequence("Topics2BB")
        battery2bb = py_trees_ros.battery.ToBlackboard(name="Battery2BB",
                                                    topic_name="/battery/state",
                                                    threshold=30.0
                                                    )
        priorities = py_trees.composites.Selector("Priorities")
        battery_check = py_trees.meta.success_is_failure(py_trees.composites.Selector)(name="Battery Emergency")
        is_battery_ok = py_trees.blackboard.CheckBlackboardVariable(
            name="Battery Ok?",
            variable_name='battery_low_warning',
            expected_value=False
        )
        flash_led_strip = py_trees_ros.tutorials.behaviours.FlashLedStrip(
            name="FlashLEDs",
            colour="red")
        idle = py_trees.behaviours.Running(name="Idle")

        # tree
        root.add_children([topics2bb, priorities])
        topics2bb.add_child(battery2bb)
        priorities.add_children([battery_check, idle])
        battery_check.add_children([is_battery_ok, flash_led_strip])
        return root

Here we’ve added a high priority branch for dealing with a low battery that causes the hardware strip to flash.

An important point here is to make sure that the flashing behaviour gets invalidated as soon as the battery becomes ok again. This will trigger the flashing behaviour’s terminate method (see below) to send off a command to clear the request. To do this we’ve made use of a higher priority ‘Is Battery Ok?’ check underneath the selector, but also had to decorate the selector with `success_is_failure()` to make sure the priority branch is chosen appropriately.

*When designing, it’s very useful to get a visual on what you are doing, even before you actually execute or implement anything more than a tree of skeleton behaviours. For this tutorial, you can render with:* `py-trees-render py_trees_ros.tutorials.two.create_root`

### Behaviours

    class FlashLedStrip(py_trees.behaviour.Behaviour):
        """
        This behavoiur simply shoots a command off to the LEDStrip to flash
        a certain colour and returns :attr:`~py_trees.common.Status.RUNNING`.
        Note that this behaviour will never return with
        :attr:`~py_trees.common.Status.SUCCESS` but will send a clearing
        command to the LEDStrip if it is cancelled or interrupted by a higher
        priority behaviour.

        Args:
            name (:obj:`str`): name of the behaviour
            topic_name (:obj:`str`) : name of the battery state topic
            colour (:obj:`str`) : colour to flash ['red', 'green', blue']
        """
        def __init__(self, name, topic_name="/led_strip/command", colour="red"):
            super(FlashLedStrip, self).__init__(name=name)
            self.topic_name = topic_name
            self.colour = colour

        def setup(self, timeout):
            """
            Args:
                timeout (:obj:`float`): time to wait (0.0 is blocking forever)

            Returns:
                :obj:`bool`: whether it timed out trying to setup
            """
            self.publisher = rospy.Publisher(self.topic_name, std_msgs.String, queue_size=10, latch=True)
            self.feedback_message = "setup"
            return True

        def update(self):
            """
            Annoy the led strip to keep firing every time it ticks over (the led strip will clear itself
            if no command is forthcoming within a certain period of time). This behaviour will only finish if it
            is terminated or interrupted from above.
            """
            self.logger.debug("%s.update()" % self.__class__.__name__)
            self.publisher.publish(std_msgs.String(self.colour))
            self.feedback_message = "flashing {0}".format(self.colour)
            return py_trees.common.Status.RUNNING

        def terminate(self, new_status):
            """
            Shoot off a clearing command to the led strip.

            Args:
                new_status (:class:`~py_trees.common.Status`): the behaviour is transitioning to this new status
            """
            self.publisher.publish(std_msgs.String(""))

A new feature here is the way it uses the terminate method to put a ‘fullstop’ to the commands sent when ticking. Note also that it is permanently in the RUNNING state while ticking. Behaviours do not have to return `SUCCESS` or `FAILURE`, they can be just as involved in the decision making via the way they behave when cancelled or interrupted.

## Tutorial 3 - Blackboards!

### About

Tutorial three is a repeat of Tutorial 2 - Adding a Battery Check. The purpose of this tutorial however is to introduce the publishers and services provided to allow introspection of the blackboard from ROS. Publishers and services are provided by the `Blackboard Exchange` embedded in the `ROS Behaviour Tree` and interaction via the `py-trees-blackboard-watcher` command line utility.

### Running

    $ roslaunch py_trees_ros tutorial_three.launch --screen
In another shell:

    # check the entire board
    $ py-trees-blackboard-watcher
    # determine what you may stream
    $ py-trees-blackboard-watcher --list-variables
    # pull a simple variable
    $ py-trees-blackboard-watcher battery_low_warning
    # drill down to get a variable
    $ py-trees-blackboard-watcher battery/percentage

## Tutorial 4 - Introspecting the Tree

### About

Again, this is a repeat of Tutorial 2 - Adding a Battery Check. The `ROS Behaviour Tree` used in these tutorials provide several ROS connections for tree introspection.

### Running

    $ roslaunch py_trees_ros tutorial_four.launch --screen
Shell Introspection (in our case replace namespace `tree` with `planner`):

    # identify the tree publishers
    $ rostopic list | grep tree
    # a static ascii view of the tree (lacks formatting)
    $ rostopic echo /tree/ascii/tree
    # a static ascii view of the tree (with formatting)
    $ py-trees-tree-watcher --tree
    # a dynamic view of the tree (lacks formatting), with current state and feedback messages
    $ rostopic echo /tree/ascii/snaphots
    # a dynamic view of the tree (with formatting)
    $ py-trees-tree-watcher --snapshot
    # at what behaviour did decision making turn around and why? often useful for other programs to know
    $ rostopic echo /tree/tip

### RQT Visualisation

There is one more topic that provides the complete set of data for a tree state, that is `~/log/tree`. This is not very human readable (typically very large), but can be used for other tools such as `rqt-py-trees`.
- Coloured States : GREEN for `SUCCESS`, RED for `FAILURE`, BLUE for `RUNNING` and GREY for unvisited.
- Tooltips : hover over a behaviour to catch name, type, status and feedback message information
- Timeline : rewind as you wish, note the bars indicating where important events occured
- Fit : disable auto-resizing by unchecking the ‘Fit’ button to handle large trees which become unreadable in a small window

## Tutorial 5 - Action Clients

### About

new items arriving:
- A gui for manually triggering events
- A gui (same one) for visualising the led strip status
- A lower priority work branch triggered from the gui
- A first action client behaviour
- A kind of pre-emption, via behaviour tree decision logic

### Tree
![tut5_tree](https://github.com/srothh/ppmrob/assets/128387629/45df1ba7-988b-4705-bb19-44bd12c63e8f)

    def create_root():
        # behaviours
        root = py_trees.composites.Parallel("Tutorial")
        topics2bb = py_trees.composites.Sequence("Topics2BB")
        scan2bb = py_trees_ros.subscribers.EventToBlackboard(
            name="Scan2BB",
            topic_name="/dashboard/scan",
            variable_name="event_scan_button"
        )
        battery2bb = py_trees_ros.battery.ToBlackboard(name="Battery2BB",
                                                    topic_name="/battery/state",
                                                    threshold=30.0
                                                    )
        priorities = py_trees.composites.Selector("Priorities")
        battery_check = py_trees.meta.success_is_failure(py_trees.composites.Selector)(name="Battery Emergency")
        is_battery_ok = py_trees.blackboard.CheckBlackboardVariable(
            name="Battery Ok?",
            variable_name='battery_low_warning',
            expected_value=False
        )
        flash_led_strip = py_trees_ros.tutorials.behaviours.FlashLedStrip(
            name="Flash Red",
            colour="red")

        scan = py_trees.composites.Sequence(name="Scan")
        is_scan_requested = py_trees.blackboard.CheckBlackboardVariable(
            name="Scan?",
            variable_name='event_scan_button',
            expected_value=True
        )
        scan_preempt = py_trees.composites.Selector(name="Preempt?")
        is_scan_requested_two = py_trees.meta.success_is_running(py_trees.blackboard.CheckBlackboardVariable)(
            name="Scan?",
            variable_name='event_scan_button',
            expected_value=True
        )
        scanning = py_trees.composites.Parallel(name="Scanning", policy=py_trees.common.ParallelPolicy.SUCCESS_ON_ONE)
        scan_rotate = py_trees_ros.actions.ActionClient(
            name="Rotate",
            action_namespace="/rotate",
            action_spec=py_trees_msgs.RotateAction,
            action_goal=py_trees_msgs.RotateGoal(),
            override_feedback_message_on_running="rotating"
        )
        scan_flash_blue = py_trees_ros.tutorials.behaviours.FlashLedStrip(name="Flash Blue", colour="blue")
        scan_celebrate = py_trees.composites.Parallel(name="Celebrate", policy=py_trees.common.ParallelPolicy.SUCCESS_ON_ONE)
        scan_flash_green = py_trees_ros.tutorials.behaviours.FlashLedStrip(name="Flash Green", colour="green")
        scan_pause = py_trees.timers.Timer("Pause", duration=3.0)
        idle = py_trees.behaviours.Running(name="Idle")

        # tree
        root.add_children([topics2bb, priorities])
        topics2bb.add_children([scan2bb, battery2bb])
        priorities.add_children([battery_check, scan, idle])
        battery_check.add_children([is_battery_ok, flash_led_strip])
        scan.add_children([is_scan_requested, scan_preempt, scan_celebrate])
        scan_preempt.add_children([is_scan_requested_two, scanning])
        scanning.add_children([scan_rotate, scan_flash_blue])
        scan_celebrate.add_children([scan_flash_green, scan_pause])

#### Guards
![guard_example_from_tut](https://github.com/srothh/ppmrob/assets/128387629/91255306-58ec-402f-80b1-d3ef2601841a)

The entire scan branch is protected by a [guard](https://docs.ros.org/en/noetic/api/py_trees_ros/html/terminology.html#term-guard) (note that the blackbox in the above diagram is exactly that, a black box representing the lower part of the tree). Once the scan event is received, this branch gets to work until it either finishes, or is pre-empted by the higher priority low battery branch.
- A ***guard*** is a behaviour at the start of a work sequence that checks for a particular condition (e.g. is battery low?). If the check succeeds, then the door is opened to the rest of the work sequence.


#### A Kind of Preemption
![preemption_example_from_tut](https://github.com/srothh/ppmrob/assets/128387629/dce007aa-5e51-4b59-a161-650254bd743b)

The second part of the tree enables a kind of pre-emption on the scanning action. If a new request comes in, it will trigger the secondary scan event check, invalidating whatever scanning action was currently running. This will clear the led command and cancel the rotate action. On the next tick, the scan event check will fail (it was consumed on the last tick) and the scanning will restart.
> This is not true pre-emption since it cancels the rotate action and restarts it. It is however, exactly the pattern that is required in many instances. For true pre-emption you could bundle both scan check and rotation action in the same behaviour or dynamically insert action goals on the fly from the parent class.

#### Handling Failure

If the rotate action should fail, then the whole branch will also fail. Subsequently dropping the robot back to its idle state. A failure event could be generated by simply watching either the ‘Scanning’ parallel or the `tip()` of the tree and reacting to it’s state change.

### Behaviours

py_trees_ros/tutorials/five.py#action_client_instantiation:

    scan_rotate = py_trees_ros.actions.ActionClient(
            name="Rotate",
            action_namespace="/rotate",
            action_spec=py_trees_msgs.RotateAction,
            action_goal=py_trees_msgs.RotateGoal(),
            override_feedback_message_on_running="rotating"
    )

py_trees_ros/actions.py#ActionClient:

    class ActionClient(py_trees.behaviour.Behaviour):
        """
        A generic action client interface. This simply sends a pre-configured
        goal to the action client.

        Cases where you might want to subclass and extend this behaviour:

        * Update the goal data in :meth:`~py_trees_ros.actions.ActionClient.initialise()`

        * e.g. use blackboard data to determine the new characteristics of your goal
        * Trigger true pre-emption by sending a new goal in :meth:`~py_trees_ros.actions.ActionClient.update()`

        Args:
            name (:obj:`str`): name of the behaviour
            action_spec (:obj:`any`): spec type for the action (e.g. move_base_msgs.msg.MoveBaseAction)
            action_goal (:obj:`any`): preconfigured action goal (e.g. move_base_msgs.msg.MoveBaseGoal())
            action_namespace (:obj:`str`): where you can find the action topics
            override_feedback_message_on_running (:obj:`str`): override the feedback message from the server

        Feedback messages are often accompanied with detailed messages that continuously change - since these
        are not significant and we don't want to log every change due to these messages, you can provide an override
        here that simply signifies the action is running.

        @todo: a more comprehensive way of filtering/parsing feedback messages to customise a running state so
        that it can identify and react to 'significant' events while running.
        """
        def __init__(self, name="Action Client", action_spec=None, action_goal=None, action_namespace="/action",
                    override_feedback_message_on_running="moving"):
            super(ActionClient, self).__init__(name)
            self.action_client = None
            self.sent_goal = False
            self.action_spec = action_spec
            self.action_goal = action_goal
            self.action_namespace = action_namespace
            self.override_feedback_message_on_running = override_feedback_message_on_running

        def setup(self, timeout):
            """
            Args:
                timeout (:obj:`float`): time to wait (0.0 is blocking forever)

            Returns:
                :obj:`bool`: whether it timed out trying to setup
            """
            self.logger.debug("%s.setup()" % self.__class__.__name__)
            self.action_client = actionlib.SimpleActionClient(
                self.action_namespace,
                self.action_spec
            )
            if not self.action_client.wait_for_server(rospy.Duration(timeout)):
                self.logger.error("{0}.setup() could not connect to the action server at '{1}'".format(self.__class__.__name__, self.action_namespace))
                self.action_client = None
                return False
            return True

        def initialise(self):
            """
            Reset the internal variables.
            """
            self.logger.debug("{0}.initialise()".format(self.__class__.__name__))
            self.sent_goal = False

        def update(self):
            """
            Check only to see whether the underlying action server has
            succeeded, is running, or has cancelled/aborted for some reason and
            map these to the usual behaviour return states.
            """
            self.logger.debug("{0}.update()".format(self.__class__.__name__))
            if not self.action_client:
                self.feedback_message = "no action client, did you call setup() on your tree?"
                return py_trees.Status.INVALID
            # pity there is no 'is_connected' api like there is for c++
            if not self.sent_goal:
                self.action_client.send_goal(self.action_goal)
                self.sent_goal = True
                self.feedback_message = "sent goal to the action server"
                return py_trees.Status.RUNNING
            self.feedback_message = self.action_client.get_goal_status_text()
            if self.action_client.get_state() in [actionlib_msgs.GoalStatus.ABORTED,
                                                actionlib_msgs.GoalStatus.PREEMPTED]:
                return py_trees.Status.FAILURE
            result = self.action_client.get_result()
            if result:
                return py_trees.Status.SUCCESS
            else:
                self.feedback_message = self.override_feedback_message_on_running
                return py_trees.Status.RUNNING

        def terminate(self, new_status):
            """
            If running and the current goal has not already succeeded, cancel it.

            Args:

The `ActionClient` is a generic template that can be used as a drop-in for very simply monitoring the aborted/cancelled/running/success state of an underlying controller with a pre-configured goal.

### Running
After `roslaunch py_trees_ros tutorial_five.launch --screen` can play:
- Press the scan button to start a scan
- Press the scan button again while mid-scanning to pre-empt
- Set battery low in reconfigure whilst mid-scanning to priority switch

## Tutorial 6 - Context Switching

### About

This tutorial inserts a context switching behaviour to run in tandem with the scan rotation. It will reconfigure the rotation speed (to be slower) and enable a hypothetical safety sensor pipeline immediately prior to running the rotate action and subsequently reset the context to what it was before commencing upon termination (success/failure or interruption from above) of the scan.

https://docs.ros.org/en/noetic/api/py_trees_ros/html/tutorials.html#id13

## FAQ

### Do I need to Continuously Tick-Tock?
Not at all - you can set your own pace. This can be useful if you wish to tick only when an external trigger is received (a common trick to minimise cpu usage in games):

    ...
    rate = rospy.Rate(10)
    while True:
        if some_external_trigger:
            tree.tick_once()
            rate.sleep()

## Programs

[**py-trees-blackboard-watcher**](https://docs.ros.org/en/noetic/api/py_trees_ros/html/programs.html#py-trees-blackboard-watcher)
E.g.:

    $ py-trees-blackboard-watcher --list-variables
    $ py-trees-blackboard-watcher access_point odom/pose/pose/position

## [Module API](https://docs.ros.org/en/noetic/api/py_trees_ros/html/modules.html)



