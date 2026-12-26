---
layout: post
title: 'Perflow'
---

Perflow is a music streaming web application inspired by Spotify. Listeners can discover and play music, while artists can upload their own tracks and present their work on a profile page.

{% include image.html url="https://github.com/BinaryStudioAcademy/bsa-2021-perflow" image="projects/perflow/thumbnail.gif" %}


### Features

- Registration as a listener or an artist
- Music upload and playback
- Artist profiles
- Playlists to browse and listen to
- Multiple interface languages

### Architecture

The frontend is built with **Angular** and **TypeScript**, using **RxJS** for data handling and **Sass** for styling. The backend is written in **C#** on **.NET 5**, with **MS SQL** storing profile data and music files as binary blobs.

### Tech Stack

- **Frontend:** Angular, TypeScript, RxJS, Sass, Semantic UI
- **Backend:** C#, .NET 5, Entity Framework Core, Dapper, MediatR
- **Communication:** SignalR, RabbitMQ, Ocelot API Gateway
- **Storage:** MS SQL, Azure Blob Storage
- **Other tools and services:** Docker, Firebase, ffmpeg
