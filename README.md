## About Me 👋

Hi, I'm **Asela Madhushanka**, an **Edge AI & Computer Vision Engineer** based in Dubai, UAE.

I build real-time vision systems that run on embedded hardware: multi-camera capture on NVIDIA Jetson,
CUDA-accelerated pipelines, and YOLO-based detection that runs where the cameras are, not in the cloud.
My background is in electronics, so I like owning the whole stack, from cameras, carrier boards and
sensors up to models and GPU code.

- 🔭 Currently working on **multi-camera GMSL3 vision systems on Jetson AGX Orin**
- ⚡ Recently built **[cuda-yolo-preprocess](https://github.com/AselaMViraj/cuda-yolo-preprocess)**, a fused CUDA kernel that's 3× faster than a naive GPU pipeline on Orin
- 🎯 Also built **[cuda-cascade-detector](https://github.com/AselaMViraj/cuda-cascade-detector)**, a two-stage CUDA cascade that finds small, fast objects without running the detector on the full frame
- 🎓 B.Sc. (Hons) Electronics & Electrical Engineering, University of Jaffna
- 💼 Open to **contract and freelance work** in computer vision, edge AI and GPU programming

## 🌐 Socials

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/asela-madhushanka)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:asela.m.viraj@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-222222?style=for-the-badge&logo=githubpages&logoColor=white)](https://aselamviraj.github.io)

## 💻 Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge)

**AI & Computer Vision**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge&logo=ultralytics&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)

**Edge, Embedded & IoT**

![NVIDIA Jetson](https://img.shields.io/badge/NVIDIA_Jetson-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)
![GStreamer](https://img.shields.io/badge/GStreamer-FF3131?style=for-the-badge&logo=gstreamer&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)
![AWS IoT](https://img.shields.io/badge/AWS_IoT_Core-232F3E?style=for-the-badge)
![PLC / SCADA](https://img.shields.io/badge/PLC_%2F_SCADA-555555?style=for-the-badge)

**Tools**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
![Solid Edge](https://img.shields.io/badge/Solid_Edge-FF6600?style=for-the-badge&logo=siemens&logoColor=white)

## 🚀 Featured Projects

| Project | What it is |
|---|---|
| [**cuda-yolo-preprocess**](https://github.com/AselaMViraj/cuda-yolo-preprocess) | Fused CUDA kernel for YOLO letterbox preprocessing (resize, pad, BGR→RGB, normalize, HWC→CHW) in one launch. Benchmarked on Jetson AGX Orin: 0.049 ms per 1080p frame with FP16 output, 3× faster than a naive GPU port. Verified against OpenCV. |
| [**cuda-cascade-detector**](https://github.com/AselaMViraj/cuda-cascade-detector) | Two-stage CUDA cascade for small, fast objects: GPU kernels find where something moved, then the detector only sees full-resolution crops of those spots. At least 12× fewer pixels sent to the network than full-frame inference at 1280, and bit-exact against a CPU reference. |
| **Multi-camera capture on AGX Orin** | Synchronized 6-camera GMSL3 global-shutter capture pipeline on Jetson AGX Orin for real-time tracking |
| **Stitch defect detection** | YOLOv8s model detecting stitching defects from a microscope endoscope camera, deployed on Mac Mini M4 |

## 📊 GitHub Stats

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=AselaMViraj&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=AselaMViraj&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>
