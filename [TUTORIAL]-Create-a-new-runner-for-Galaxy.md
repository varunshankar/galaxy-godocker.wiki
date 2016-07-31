##CREATE RUNNER FOR GALAXY
###A walk through the steps of creating a runner for Galaxy.

In this tutorial, we would build the runner in a block by block fashion (like the building blocks), so we would divide the runner into components based on their function.

Assuming you are familiar with setting up local install of galaxy and execution of galaxy. <br>
To learn more about the basics, refer : https://wiki.galaxyproject.org/Admin/GetGalaxy#Install_More_Tools <br>
To explore existing runners, refer: https://github.com/galaxyproject/galaxy/blob/dev/lib/galaxy/jobs/runner

###What is required to make a runner for Galaxy?
[galaxy.jobs.runners.\_\_init\_\_.py](https://github.com/galaxyproject/galaxy/blob/dev/lib/galaxy/jobs/runners/__init__.py) has the base runner implementation. To create a new runner, that base runner must be inherited and only certain functions need to be overridden with your logic.
 
These are the following functions which need to be implemented:
* \_\_init\_\_(app, nworkers, **kwargs) 
* queue_job(job_wrapper) 
* check_watched_item(job_state) 
* stop_job(job) 
* recover(job, job_wrapper) 

## The big picture
The above functions are invoked at various state of a job execution in Galaxy. These functions will act as a mediator between the Galaxy framework and the external executor framework. To know, when and how these functions are invoked, we will see about the implementation of parent class and process lifecycle of the runner. 

### Implementation of parent class (galaxy.jobs.runners.\_\_init\_\_.py) 

* ###Class Inheritance structure
![](https://github.com/varunshankar/galaxy-godocker/blob/master/inherit.png)

* ###The big picture!
![](https://github.com/varunshankar/galaxy-godocker/blob/master/runner_diag.png)

The whole process is divided into different stages for understanding purpose. <br>

### Runner Methods in detail

###1. \_\_init\_\_ method - STAGE 1

Input params: 
* app
* nworkers (Number of threads specified in job_conf)
* **kwargs (Variable length argument)

Output params: NA

The input params are read from job_conf.xml and passed to the runner by the Galaxy framework. <br>
Configuration of where to run jobs and external runner configuration is performed in the job_conf.xml file. <br>
More information about job_conf.xml is available [here](https://wiki.galaxyproject.org/Admin/Config/Jobs). <br>

Have a look at the sample job_conf.xml:
```
<job_conf>
    <plugins>
        <plugin id="local" type="runner" load="galaxy.jobs.runners.local:LocalJobRunner" workers="4"/>
        <plugin id="godocker" type="runner" load="galaxy.jobs.runners.godocker:GodockerJobRunner">
            <param id="user">gosc</param>
            <param id="key">HELLOWORLD</param>
        </plugin>
    </plugins>
    <handlers>
        <handler id="main"/>
    </handlers>
    <destinations default="god">
        <destination id="local" runner="local"/>
        <destination id="god" runner="godocker">
            <param id="docker_cpu">1</param>
            <param id="docker_memory">2</param>
        </destination>
    </destinations>
</job_conf>
```
The following steps are followed to manipulate the data in job_conf.xml

A: Define structure of data under plugin tag (plugin tag in job_conf.xml) as a dictionary.
```
runner_param_specs = dict(user=dict(map=str), key=dict(map=str))
```

B: Update the dictionary structure in kwargs.
```
kwargs['runner_param_specs'].update(runner_param_specs)
```

C: Now call the parent constructor to assign the values.
```
super(GodockerJobRunner, self).__init__(app, nworkers, **kwargs)
```

D: The assigned values can be accessed in runner in the following way.
```
print self.runner_params["user"] 
print self.runner_params["key"]
```
The output will be:
```
gosc
HELLOWORLD
```
E: Invoke the external API with the values obtained by the above method for initialization.

Finally the worker threads and monitor threads are invoked for galaxy to listen for incoming tool submissions.
```
self._init_monitor_thread()
self._init_worker_threads()
```

###2. queue_job method - STAGE 2

Input params: 
* job_wrapper (Object of [galaxy.jobs.JobWrapper](https://github.com/galaxyproject/galaxy/blob/dev/lib/galaxy/jobs/__init__.py#L743))

Output params: None

galaxy.jobs.JobWrapper is a Wrapper around 'model.Job' with convenience methods for running processes and state management.

* Functioning of queue_job method.
1. prepare_job() method is invoked to do some sanity checks that all runners' queue_job() methods are likely to want to do and also to build runner command line for that job. Initial state and configuration of the job are set and every data is associated with job_wrapper.

2. Sumbit job to the external runner and return the jobid.
Accessing jobs data (tool submitted in Galaxy webframework) is purely from job_wrapper.
eg: job_wrapper.
Let us look at an example, to access external runner's configuration present under destination tag of job_conf.xml.

```


