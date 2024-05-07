## Dev-environment
- Setting up ROS to run from scratch is not simple, because:
    - It is hard to run on Windows. Linux is recommended.
    - Specific ROS versions are tied to certain versions of Ubuntu. So if you install the wrong version of Ubuntu you will need to do a lot of work just to get it to run.
- Instead, for our project we use **Docker**, which allows you to run a **containerised Ubuntu** (like a VM but with native performance) that works nicely anywhere
- Your **host OS** (the computer that runs the Docker container) still needs to be **Linux** in order for you to access USB devices from the container, **which your task requires**.