# UKM Agro-Virtual: Simulasi Penanaman Lada Hitam Lestari VR

An immersive Virtual Reality (VR) educational application built in Unity to simulate sustainable black pepper farming and processing workflows. This project was developed as an academic initiative at the National University of Malaysia (UKM).

## 🚀 Project Overview
UKM Agro-Virtual translates traditional Malaysian agricultural practices into an interactive 3D virtual environment. The simulation teaches users the precise lifecycle stages of black pepper cultivation—from precise soil excavation and wrist-tilt seeding physics to watering thresholds and post-harvest manufacturing.

## 👨‍💻 My Role: Team Lead & Lead Interaction Developer
As the Team Lead, I coordinated our 6-man development team to align asset generation with system architectures. Technically, my primary ownership focused on authoring the core VR Gameplay & Interaction Scripts using the Unity XR Interaction Toolkit.

### Key Technical Contributions:
* **Physics-Based Seeding Mechanics:** Programmed mathematical calculation routines utilizing `Vector3.Angle` to continuously instantiate seed objects only when a user's controller transforms beyond a strict 40-degree wrist-tilt threshold.
* **Raycast Targeting Systems:** Implemented structural `Physics.Raycast` mechanics mapping the watering can't spatial coordinates to the localized `WaterablePlot` components, dynamically modifying individual soil moisture levels.
* **State Machine & Lifecycle Logic:** Architected the `PlantStageController` rule-checker system to process automated transitions across 4 separate 3D asset growth variations based on dynamic environment condition variables.
* **Coroutines & Event Handlers:** Coded custom timing coroutines running `Mathf.Sin()` math calculations to produce visual object scaling animation loops during processing cycles.

## 🛠️ Tech Stack & Architecture
* **Engine:** Unity (Version 6.4)
* **SDK:** Unity XR Interaction Toolkit (Version 3.5.1)
* **Target Hardware:** Meta Quest 2 Standalone & XR Device Simulator
* **Asset Pipelines:** Custom PBR texturing workflows integrated via Meshy AI.

## 📁 Core Project Infrastructure
* `/Assets/Scripts/PouringSeeds.cs` - Implements local spatial angle thresholds for interactive mechanics.
* `/Assets/Scripts/WaterStream.cs` - Manages target laser colliders for environmental changes.
* `/Assets/Scripts/PlantStageController.cs` - Handles state validation, failure checking, and asset switches.
* `/Assets/Scenes/Scene1_MainMenu.unity` - Custom UI canvas with independent data managers.

---
Developed by Team 15, National University of Malaysia (2026).
