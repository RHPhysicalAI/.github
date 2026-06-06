# Red Hat - Physical AI Ecosystem Engineering

We work with partners in robotics, drones, embodied AI, and industrial automation to bring their products to Red Hat OpenShift and the Red Hat AI platform. Our focus is enabling open source Physical AI technologies on Red Hat infrastructure - helping partners build, test, and scale their solutions on the platform their customers already run in production.

## What we do

We take foundational open source projects in the Physical AI space and make them run well on OpenShift. That means container builds, Helm charts, GPU enablement, distributed scaling, and integration with Red Hat AI services. We work upstream first and bring the results to our partners.

A key part of this is enabling **Software-in-the-Loop (SITL)** and **Hardware-in-the-Loop (HITL)** testing at scale on OpenShift. Teams can spin up fleets of simulated robots, drones, or vehicles, run their full autonomy stack against physics-accurate environments, and connect hardware controllers when they're ready - all managed as standard Kubernetes workloads.

Projects we're currently enabling:

- **[Gazebo Sim](https://gazebosim.org/)** - robotics simulation with GPU-accelerated rendering and live camera streaming
- **[ROS 2](https://ros.org/)** - the Robot Operating System, middleware for robotics applications
- **[Zenoh](https://zenoh.io/)** - zero-overhead pub/sub for real-time robotics communication
- **[PX4](https://px4.io/)** - open source flight control for drones and autonomous vehicles

## Repos

| Project | Description |
|---------|-------------|
| **[rhork](https://github.com/RHPhysicalAI/rhork)** | Distributed simulation platform - runs isolated Gazebo Sim instances on OpenShift with H.264 camera streaming via WebRTC, GPU support, and a real-time telemetry viewer |
| **[gz-camera-stream](https://github.com/RHPhysicalAI/gz-camera-stream)** | Gazebo Sim plugin that streams H.264 video from camera sensors to a media server via RTSP/WHIP for WebRTC delivery |

## How we work

Everything here is open source. We build on upstream projects, contribute back where we can, and publish the integration work so partners and the community can use it directly. If you're building Physical AI products and want to run them on OpenShift, we'd like to hear from you.
