#Documentation of the GoDocker Runner

##Suggested Config
```
<job_conf>
    <plugins>
        <plugin id="godocker" type="runner" load="galaxy.jobs.runners.godocker:GodockerJobRunner">
            <!--  REST based runner , submits jobs to godocker -->
            <param id="godocker_master">GODOCKER_URL</param>
            <!-- Specify the instance of GoDocker -->
            <param id="user">USERNAME</param>
            <!-- GoDocker username -->
            <param id="key">APIKEY</param>
            <!-- GoDocker API key -->
            <param id="godocker_project">galaxy</param>
            <!-- Specify the project present in the GoDocker setup -->
        </plugin>
    </plugins>
   ...
    <destinations>
        ...
        <destination id="god" runner="godocker">
            <!-- The following are configurations for the container -->
            <param id="docker_enabled">true</param>
            <param id="docker_cpu">1</param>
            <param id="docker_memory">2</param>
            <param id="docker_default_container_id">centos:latest</param>
            <!-- Specify the image on which the jobs have to be executed -->
            <param id="godocker_volumes"></param>
            <!-- Mount the godocker volumes 
                 volumes must be separated by commas.
                 eg: <param id="godocker_volumes">home,galaxy</param>
            -->
            <param id="virtualenv">false</param>
            <!-- If a tool execution in container requires galaxy virtualenv, 
                 then enable it by setting the value to true.
                 Disable venv by setting the value to false.
            -->
        </destination>
    </destinations>
</job_conf>
```

##Program Flow

![](https://github.com/varunshankar/galaxy-godocker/blob/master/codeflow1.png)

![](https://github.com/varunshankar/galaxy-godocker/blob/master/codeflow2.png)

![](https://github.com/varunshankar/galaxy-godocker/blob/master/codeflow4.png)

![](https://github.com/varunshankar/galaxy-godocker/blob/master/codeflow5.png)

![](https://github.com/varunshankar/galaxy-godocker/blob/master/codeflow6.png)