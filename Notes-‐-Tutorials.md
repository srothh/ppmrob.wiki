# ROS - Project file structure ([source](https://www.yahboom.net/public/upload/upload-html/1640334504/7.2%20Introduction%20of%20project%20files.html))
`build`, `devel` (and `install`) folders are automatically created by the `catkin_make` (`catkin_make install`) command.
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




