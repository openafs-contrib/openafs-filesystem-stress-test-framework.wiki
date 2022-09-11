# Google Summer of Code 2022 - OpenAFS Filesystem Stress Tester
### _Contributor:_ Arnav Jhingran
### _Mentor:_ Michael Meffle

## Information
While tailored towards the needs and use cases of the OpenAFS project, the [OpenAFS Filesystem Stress Tester](https://github.com/openafs-contrib/openafs-filesystem-stress-test-framework) (FST) is a general purpose filesystem stress tester that allows users to measure the performance of their file system while under different load environments. 

## Testing Features
The full feature set is outlined in [the README file](https://github.com/openafs-contrib/openafs-filesystem-stress-test-framework#readme)
but in summary: the tester is **fully configurable** and allows for full control over the frequency of _IO operations_, _metadata operations_, _size_, and _time duration _for a given stress test. 

## Performance Visualization
A necessity of this stress tester was visualizing trends in performance overtime to evaluate system performance. Whenever a file operation occurs, relevant data i.e time of operation or data throughput is recorded and stored. 
Following the completion of the test, ```make viewplots```
