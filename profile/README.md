# Red Hat - Physical AI Ecosystem Engineering

We build open source tools for robotics simulation, sensor streaming, and physical AI development on Kubernetes and OpenShift.

## Projects

### [rhork](https://github.com/RHPhysicalAI/rhork)
Distributed robotics simulation platform. Runs isolated Gazebo Sim instances on OpenShift with live H.264 camera streaming to the browser via WebRTC. Supports GPU-accelerated rendering (NVIDIA, AMD, CPU), per-simulation stream namespacing, and a real-time telemetry viewer. Deploy with Helm - shared media infrastructure plus N independent simulation instances.

### [gz-camera-stream](https://github.com/RHPhysicalAI/gz-camera-stream)
Gazebo Sim world plugin that streams H.264 video from camera sensors to a media server via RTSP or WHIP. Captures frames in the render loop, encodes with libx264, and pushes to MediaMTX for WebRTC/HLS delivery. Demand-driven encoding - cameras are idle until a viewer connects.

## Tech stack

Gazebo Sim 11 (Kilimanjaro) - OpenShift / Kubernetes - Helm - WebRTC (WHEP/WHIP) - MediaMTX - FFmpeg/libx264 - Mesa/ROCm/NVIDIA
