<a id="top"></a>

<h1 align="center">
  ✨ &nbsp; PanOVOcc &nbsp; ✨
</h1>

<h3 align="center">
  <ins>Pan</ins>oramic Embodied <ins>O</ins>pen-<ins>V</ins>ocabulary <ins>Occ</ins>upancy Mapping<br>
  with Long-term Spatial Voxel Memory
</h3>

<p align="center">
  <em>See in 360°. Remember in 3D. Query with language.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Panoramic_RGB--D-4A90D9?style=for-the-badge" alt="Panoramic RGB-D">
  <img src="https://img.shields.io/badge/Training--Free-2EA44F?style=for-the-badge" alt="Training-Free">
  <img src="https://img.shields.io/badge/Open--Vocabulary-8A63D2?style=for-the-badge" alt="Open-Vocabulary">
  <img src="https://img.shields.io/badge/Persistent_Memory-E9A23B?style=for-the-badge" alt="Persistent Memory">
</p>

<p align="center">
  <a href="#overview"><b>🔭 Overview</b></a> &nbsp; · &nbsp;
  <a href="#framework"><b>🧩 Framework</b></a> &nbsp; · &nbsp;
  <a href="#benchmarks"><b>🗂️ Benchmarks</b></a> &nbsp; · &nbsp;
  <a href="#release-status"><b>🚀 Release Status</b></a>
</p>


<a id="overview"></a>

## 🔭 Overview

**PanOVOcc** is a **training-free** framework for persistent **open-vocabulary semantic occupancy mapping** from panoramic RGB-D sequences. It integrates panoramic SLAM, open-vocabulary perception, and long-term spatial voxel memory to continuously build a global, language-queryable map as an embodied agent explores.

<p align="center">
  <img src="assets/teaser.png" alt="Comparison of perspective-sequence mapping, single-panorama occupancy, and PanOVOcc" width="100%">
</p>

<p align="center">
  <em>Panoramic observations meet persistent global memory and open-vocabulary querying.</em>
</p>



<a name="video-demo"></a>

<h3 align="center">🎬 &nbsp; Video Demo</h3>

https://github.com/user-attachments/assets/e2c3655e-3c85-4348-9a84-f6427f6ab57f

<p align="center">
  <em>From panoramic observations to persistent semantic occupancy maps.</em>
</p>


<a id="framework"></a>

## 🧩 Framework

<p align="center">
  <img src="assets/pipeline.png" alt="PanOVOcc benchmarks and online mapping pipeline" width="100%">
</p>

<p align="center">
  <em>Overall framework of PanOVOcc.</em>
</p>




<a id="benchmarks"></a>

## 🗂️ Benchmarks

We introduce **Pan-Replica** and **Pan-Holo360D**, two indoor benchmarks pairing **continuous panoramic RGB-D sequences** with **scene-level semantic occupancy ground truth**, spanning synthetic and real-world environments.


🏠 **Pan-Replica** provides a controlled synthetic setting built from Replica, retaining the camera trajectories and scene-level occupancy ground truth of ReplicaOcc while rendering panoramic RGB-D observations.

🌍 **Pan-Holo360D** provides a real-world setting built from Holo360D, featuring larger spatial extents, interconnected rooms, realistic sensing variations, and newly constructed scene-level semantic occupancy annotations.



<a id="release-status"></a>

## 🚀 Release Status

> 🚧 Code and benchmarks will be made publicly available.

- [ ] 💻 Release the source code.
- [ ] 🏠 Release the benchmarks.

