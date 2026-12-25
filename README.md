# Octavio Russo

**Computer Science at UCF · Software Engineering · AI Systems · Cybersecurity**

I like building systems end to end: deciding what they should do, designing how the pieces fit,
and testing that they hold up. Seeking a paid **Summer 2027 internship** in software, backend,
AI or cybersecurity. Orlando, FL; open to remote and relocation.

[Portfolio](https://octogonn.github.io/) · [LinkedIn](https://www.linkedin.com/in/octavio-r/) · [Email](mailto:oc866988@ucf.edu)

---

## BernardOS · flagship project, actively in development

A local-first personal AI operating system, designed around persistent memory, specialized
assistants and coordinated workflows. It is an application-level AI orchestration platform, not
a kernel-level operating system.

I created it and lead its architecture, requirements, engineering decisions and acceptance
reviews, using an AI-assisted engineering workflow. Started December 2026. The source is private
while I prepare a public showcase.

---

## SENSE · weapon detection, team project

A six-person student project that detects weapons in video and alerts a live dashboard
(February to April 2026). My contributions:

- The first incident API in **FastAPI**: create, list, retrieve and update
- **Pydantic** schemas that validate incidents, status changes and risk levels
- The **Server-Sent Events** endpoint that streams alerts to the dashboard
- The first image upload endpoint, limited to declared JPEG and PNG types

```mermaid
flowchart TD
  Camera --> Detector[YOLO detector] --> Risk[Risk engine] --> API[Incident API]
  API --> DB[(PostgreSQL)]
  API --> SSE[Alert stream] --> UI[React dashboard]
  classDef mine fill:#a9532a,stroke:#f0b27a,stroke-width:3px,color:#ffffff
  class API,SSE mine
```
<sub>Copper: parts I wrote the first version of. The code has since been extended.</sub>

[View the repository](https://github.com/jasonnugget/Sense)

---

## Toolkit

Python · Java · C · FastAPI · Pydantic · REST APIs · Server-Sent Events · Git · Linux

## Beyond the code

I am a Specialist (E-4) and squad leader in the U.S. Army Reserve (74D CBRN Specialist) and support
fleet operations at the UCF Police Department. English and Spanish. Interests: technology, cinema,
fitness, hockey and Brazilian jiu-jitsu.
