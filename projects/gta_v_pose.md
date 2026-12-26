---
layout: post
title: 'GTA V Pose'
---

GTA5 Pose is a pose mapping application for GTA 5 models, written in JavaScript. Users upload a pose image, MediaPipe detects the body and hand landmarks, and the model's bones are transformed to match them. The result is rendered with Three.js.

{% include image.html image="projects/gta_v_pose/thumbnail.gif" %}

### Features

- Pose estimation from uploaded images
- Automatic mapping of body and hand landmarks to the model
- Manual selection and rotation of the model's bones and muscles
- Limb posing with an inverse kinematics (IK) solver

### Architecture

Each uploaded image is processed by the MediaPipe pose estimator, and the detected landmarks drive the bone transformations of the GTA 5 model. Rotations are implemented using quaternions.

### Tech Stack

- **Core:** JavaScript, Vite
- **Pose estimation:** MediaPipe (`holistic`, `camera_utils`, `control_utils`, `drawing_utils`)
- **3D rendering:** Three.js
- **UI and file access:** `lil-gui`, `browser-fs-access`

