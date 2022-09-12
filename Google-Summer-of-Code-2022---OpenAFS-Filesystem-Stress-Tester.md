# Google Summer of Code 2022 - OpenAFS Filesystem Stress Tester
### _Contributor:_ Arnav Jhingran
### _Mentor:_ Michael Meffle

## General Information
While tailored towards the needs and use cases of the OpenAFS project, the [OpenAFS Filesystem Stress Tester](https://github.com/openafs-contrib/openafs-filesystem-stress-test-framework) (FST) is a general purpose filesystem stress tester written in **C** that allows users to measure the performance of their file system under different load environments. 

## Testing Features
The full feature set is outlined in [the README file](https://github.com/openafs-contrib/openafs-filesystem-stress-test-framework#readme)
but in summary: the tester is **fully configurable** and allows for full control over the frequency of _IO operations_, _metadata operations_, _scope_, and the _time duration_ for a given stress test, among other features. 

The tester can be setup simply by running ```make init``` and deployed through ```make run```

## Performance Visualization
A necessity of this stress tester was visualizing trends in performance overtime to evaluate system performance. Whenever a file operation occurs, relevant data i.e time of operation or data throughput is recorded and stored. 

Currently time taken to rename, delete, create, and append are measured and the Mb/s throughput of a sequential and random-access read are measured. 

Following the completion of the test, the user can run ```make viewplots``` in order to obtain a scatter plot visualization of the collected data. 

_Example Visuals (from a local test)_

![rename-metrics](https://user-images.githubusercontent.com/35789959/189549277-36877309-3639-49c9-824c-cefbc74ffa73.png)
[append-metrics.pdf](https://github.com/openafs-contrib/openafs-filesystem-stress-test-framework/files/9544310/append-metrics.pdf)

![append-metrics](https://user-images.githubusercontent.com/35789959/189549393-c034e6f1-9d0b-4413-a1c9-04139e707843.png)

![cached_read-metrics-rand](https://user-images.githubusercontent.com/35789959/189549399-fefeb021-af89-4c5b-b1ba-540b44e0084e.png)

## AFS Deployment
Currently deploying on AFS is simply done through manually loading the tester onto any VM running an AFS client.
### Future work
While outside of the scope of this project, the final step will be to deploy the tester through Ansible to allow for seamless testing. Possible integration into the RoboTesting suite will be looked into as well. 


