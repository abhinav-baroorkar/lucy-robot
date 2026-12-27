# Lucy robot

Lucy is an open-source pet robot in development. The project aims to use ROS 2 for the robot software and a Qwen-based AI assistant. This repository is intended to house the robot's software.

## Project direction

Lucy is intended to use ROS 2 as the framework for its robot software and to connect to the AI agent. The Qwen model variant and integration approach are still to be decided. Mechanical design is developed separately from the software.

## Current status

This repository is at an early stage and currently contains this README and the license. It does not yet contain ROS 2 packages or a working connection to the AI agent, so there are no build or run instructions here yet.

The mechanical repository contains CAD fit studies and component packages, including the frame and mounts for camera, compute and LiDAR. Those studies are not a print release and still require physical fit and clearance checks.

## Related repositories

[lucy-mechanical](https://github.com/abhinav-baroorkar/lucy-mechanical) contains mechanical studies and components.

[ai_agent](https://github.com/abhinav-baroorkar/ai_agent) is the AI agent project; its connection to Lucy is planned, not yet implemented.

## License

This repository is licensed under the [Apache License 2.0](LICENSE).
