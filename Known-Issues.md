## Dev-environment
- Using Docker container in VScode can sometime lead to memory leak. This usually happens after switching the active git branch.
- Symptoms include repeated port forwarding, as evident in the Ports tab in VScode, which can be self-triggered or triggered when launching a ROS process. Memory usage will increase exponentially in the process, eventually leading to the computer freezing completely.
*** Recovery ***
- Currently, there's no known fixes that can solve this once and for all. But following the 


https://github.com/microsoft/vscode-docker/issues/2875