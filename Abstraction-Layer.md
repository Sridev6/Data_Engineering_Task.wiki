The Abstraction Layer consists of 2 objects :

<a name="executor"></a>
#### Executor

The Executor is an abstraction that connects to a configuration file. It's a custom built object that creates a task object (see next section) based on the configuration file (see task abstraction diagram). A task configuration file is assigned to the executor based on the arguments that is run from docker console. 

<a name="task"></a>
#### Task

The core of the abstraction layer is a custom built Task object that can be used to run any module given the configuration. Following are some of the useful attributes of a task object,

* **Status** - Every task is provided with a state (IDLE, RUNNING, DENIED, SUCCESS, FAILURE) such that at any point in time we know the status of our job. 
* **Configuration** - A configuration is a JSON file that direct the module to be read and certain useful parameters to run the task.
