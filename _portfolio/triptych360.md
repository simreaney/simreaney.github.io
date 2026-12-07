---
title: "Triptych360: 360° media across multiple screens"
excerpt: "A GPU-accelerated Python application that projects 360° images and video, LiDAR point clouds and Gaussian splats across two or three screens for immersive viewing."
collection: portfolio
---

**[Source on GitHub](https://github.com/simreaney/Triptych360)**

Triptych360 shows 360° field imagery on a wall of ordinary screens. It takes a 360° equirectangular image or video, or a 3D point-based model, and projects it in real time across two screens (front and right) or three (left, front and right), with the edges lined up so the views join up across the monitors.

The projection runs on the graphics card in GLSL shaders (using ModernGL and PySide6), so even high-frame-rate 360° video plays smoothly. It supports:

- 360° images (`.jpg`, `.png`) and videos (`.mp4`, `.mkv`, `.avi`, `.mov`);
- LiDAR point clouds (`.las`, `.laz`);
- Gaussian splats (`.ply`, `.splat`).

It is designed for exhibitions and teaching spaces. A single controller window steers all the screens with a mouse or a 3Dconnexion SpaceMouse. Kiosk mode removes the window borders and snaps each view to its monitor. If nobody touches the controls for five seconds, the view starts to pan slowly around the scene to attract an audience. The app remembers the last media file, the view and the screen layout for the next launch.

See also [360° imaging for geographical research](/portfolio/360/) and the [360° VR tours of field sites](/portfolio/vr-tours/).
