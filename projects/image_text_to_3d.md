---
layout: post
title: 'Image/Text to 3D Prototype'
---

Image/Text to 3D is a prototype web application that generates 3D models from an image or a text description. Generation is handled by Microsoft's TRELLIS model on a separate server, and the result is displayed with Three.js.

{% include image.html image="projects/image_text_to_3d/thumbnail.gif" %}

### Features

- Image-to-3D and text-to-3D generation
- GLB output shown in a Three.js viewer
- Interactive controls built with `lil-gui`
- Clear status tracking, including errors and timeouts

### Architecture

The browser communicates only with a local proxy, which keeps the server address and credentials away from the client. The proxy validates input, applies default generation settings, normalizes errors and forwards requests to the remote server.

Generation is asynchronous: the app submits a job, polls its status and downloads the finished `.glb` model.

### Security

The connection to the TRELLIS server is protected by two layers: mutual TLS and a bearer token.

### Tech Stack

- **Frontend:** JavaScript, Three.js, `lil-gui`
- **Model server:** TRELLIS, FastAPI, PyTorch, CUDA


