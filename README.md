
# ISBAR VR – AI Powered Medical Handover Training

An immersive VR training prototype that enables healthcare students to practise structured medical handovers through natural voice conversations with an AI powered virtual doctor.

Developed as a collaborative academic project.

![Virtual Hospital](docs/images/hospital-interior.jpg)

## Overview

The application simulates a hospital environment where users interact with a virtual doctor through gaze based activation and spoken communication.

The AI doctor guides the conversation using the ISBAR framework and asks follow up questions when relevant patient information is missing.

- **I** – Identification
- **S** – Situation
- **B** – Background
- **A** – Assessment
- **R** – Recommendation

## Key Features

- Immersive 3D hospital environment
- Hands free gaze based interaction
- AI powered medical conversations
- Speech-to-text and text-to-speech integration
- Animated doctor avatar with lip synchronization
- Listening and thinking indicators
- World space speech bubbles
- ISBAR reference board
- Meta Quest 3 support

## Project Gallery

### Doctor Avatar

![Doctor Avatar](docs/images/doctor-in-hospital.jpg)

### First-Person Perspective

![First Person](docs/images/first-person-desktop.jpg)

### Hospital Environment

![Hospital Overview](docs/images/hospital-overview.jpg)

### ISBAR Reference Board

![ISBAR Reference](docs/images/isbar-reference-board.jpg)

All images are captured from the actual Unity project. The first-person view is a desktop preview rather than headset footage.

## System Architecture

![System Architecture](docs/images/system-architecture.svg)

The interaction pipeline combines gaze based activation, speech recognition, transcription filtering, language model processing, speech synthesis, and avatar animation.

## Technology Stack

| Component | Technology |
|---|---|
| Game Engine | Unity 6 |
| Programming | C# |
| VR Hardware | Meta Quest 3 |
| XR Framework | XR Interaction Toolkit |
| Rendering | Universal Render Pipeline |
| 3D Asset Preparation | Blender |
| Avatar | Ready Player Me |
| Speech Recognition | Groq Whisper Large V3 |
| Language Model | Llama 3.3 70B |
| Speech Synthesis | Speechify Simba |
| Deployment | Android, ARM64, IL2CPP |

## My Contributions

- Unity project setup and development.
- Hospital environment design and implementation.
- 3D asset preparation using Blender and integration into Unity.
- Doctor avatar integration, animation and lip synchronization.
- Gaze based VR interaction development.
- Conversational AI pipeline integration and debugging.
- VR interaction and usability improvements.
- Meta Quest 3 configuration, deployment and testing.

## Limitations

The application is an academic training prototype, not a clinically validated assessment tool. Voice interaction requires internet connectivity and external AI services.

## Repository Information

This repository serves as a personal portfolio showcase. The original collaborative source code, API credentials and restricted third party assets are not included.

## Acknowledgements

Developed collaboratively with fellow students at Otto von Guericke University Magdeburg

[GitHub Profile](https://github.com/HemanthN26)
