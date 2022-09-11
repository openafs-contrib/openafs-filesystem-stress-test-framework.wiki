# Google Summer of Code 2022 - OpenAFS Filesystem Stress Tester
### _Contributor:_ Arnav Jhingran
### _Mentor:_ Michael Meffle

## Information
While tailored towards the needs and use cases of the OpenAFS project, the [OpenAFS Filesystem Stress Tester](https://github.com/openafs-contrib/openafs-filesystem-stress-test-framework) (FST) is a general purpose filesystem stress tester written in **C** that allows users to measure the performance of their file system under different load environments. 

## Testing Features
The full feature set is outlined in [the README file](https://github.com/openafs-contrib/openafs-filesystem-stress-test-framework#readme)
but in summary: the tester is **fully configurable** and allows for full control over the frequency of _IO operations_, _metadata operations_, _scope_, and the _time duration_ for a given stress test, among other features. 

The tester can be setup simply by running ```make init``` and deployed through ```make run```

## Performance Visualization
A necessity of this stress tester was visualizing trends in performance overtime to evaluate system performance. Whenever a file operation occurs, relevant data i.e time of operation or data throughput is recorded and stored. 
Following the completion of the test, the user can run ```make viewplots``` in order to obtain a scatter plot visualization of the collected data. 

![rename-metrics](https://user-images.githubusercontent.com/35789959/189549277-36877309-3639-49c9-824c-cefbc74ffa73.png)


