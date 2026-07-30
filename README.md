# UKM Agro-Virtual: Simulasi Penanaman Lada Hitam Lestari Application

An immersive VR educational simulation (Sustainable Black Pepper Planting Simulation) built in Unity for Meta Quest. It teaches the full cycle of sustainable black pepper cultivation, from soil preparation and seeding through watering, growth, and processing after the harvest, inside a virtual UKM agricultural research plot.

My role: **VR Developer & Project Leader**. I led our team of six, coordinating documentation, asset design, and development, and built the core interaction systems including the seeding, watering, and plant growth logic using the Unity XR Interaction Toolkit.

## 🛠️ Technologies Used

* **Unity (6.4)**: game engine used to build all scenes, gameplay logic, and VR interaction
* **C#**: interaction and gameplay scripting
* **XR Interaction Toolkit (3.5.1)**: VR controller input, ray interaction, and grab mechanics
* **Meshy AI (6)**: generated custom PBR textures for 3D models 
* **Meta Quest 2**: target VR headset, with XR Device Simulator support for testing without one

## ✨ Features

* Three connected scenes: Main Menu, Pepper Farm, and Processing Area
* Physics based seeding: tilt the seed bag past 40 degrees to pour seeds, detected using real time controller rotation
* Raycast based watering system with a floating water level UI, including failure states for overwatering or letting a plant dry out
* Plant grows automatically through 4 stages as care requirements are met
* Full postharvest pipeline: harvest, dry, and package into sealed "UKM Premium Black Pepper" bags
* Bahasa Malaysia UI throughout, guided by an in game narrator character, Pak Radin
* Runs on the XR Device Simulator with keyboard and mouse, or directly on a physical Meta Quest 2 headset

## 🔧 The Process

**Research/Design:**
* Sourced and evaluated existing Unity asset packs and an open source farming logic reference project as a starting foundation, instead of building every system from zero
* Reskinned and repurposed generic asset packs, originally Western style farms and jungle environments, into a Malaysian kampung themed agricultural research plot, complete with UKM branded signage and the university flag
* Generated custom 3D textures and props with Meshy AI to reflect the Malaysian and UKM identity, since the source asset packs did not include them
* Designed a fully custom main menu and instructional dialog system in Bahasa Malaysia, including the in game narrator character Pak Radin, none of which existed in the reference material

**Development:**
* Built the seeding mechanic (`PouringSeeds.cs`): calculates real time controller tilt angle, and spawns falling seed objects once the bag passes the tilt threshold
* Built the watering system (`WaterStream.cs`): uses raycasting to detect when the watering can is aimed at a valid soil plot, and increases that plot's water level while aimed correctly
* Built the plant growth state machine (`PlantStageController.cs` and `PlantScript.cs`): checks water and seed conditions each frame, advances the plant automatically through 4 growth stages, or resets it if care requirements are not met
* Built the postharvest sequence: timed coroutines animate the drying process, swap the basket contents from green to black peppercorns, then trigger a packaging step that produces the final sealed product
* Coordinated the team of six throughout development, managing documentation and asset design alongside the coding

**Testing:**
* Cross checked the application on both the XR Device Simulator in the Unity Editor and a physical Meta Quest 2 headset, to confirm the experience worked correctly on both

## 📈 What I Learned

**Technical growth:**
* First real experience writing physics driven interaction logic instead of relying only on prebuilt XRI Toolkit components, including angle detection for the seeding mechanic and raycasting for the watering system
* Learned to design a state machine to manage sequential gameplay logic, tracking conditions like water level and seed status to trigger plant growth or failure states automatically
* Picked up coroutines for timing based effects, like the pulsing drying animation, and for managing scene transitions
* Learned the full Android build pipeline for Meta Quest, going beyond just testing in the Unity Editor to actually deploying and running on physical VR hardware

**Design growth:**
* Learned to art direct rather than build everything from scratch, adapting third party asset packs and using Meshy AI to fill in the specific textures and props needed for the Malaysian setting
* Practiced designing for VR interaction specifically, like ray based selection and tilt based gestures, which behave very differently from flat 2D UI
* Built a localized experience in Bahasa Malaysia, including a narrator character, which meant thinking about accessibility and cultural fit, not just visuals

**Leadership growth:**
* Learned to balance being a hands on developer with coordinating a team of six, keeping documentation, asset creation, and coding moving together instead of in silos
* Got practice dividing technical ownership clearly, owning the core interaction scripts personally while guiding the team's overall direction

**QA growth:**
* Learned to test the same experience on two very different setups, the XR Device Simulator and a physical Meta Quest 2, to catch anything that only showed up on real hardware
* Built the habit of deliberately testing failure conditions, like overwatering or underwatering a plant, instead of only checking that the happy path worked

## 🚧 How It Can Be Improved

* [ ] Add an English toggle alongside Bahasa Malaysia for wider accessibility
* [ ] Expand beyond a single crop to other plants relevant to Malaysian agriculture
* [ ] Build a more guided in headset tutorial beyond the initial instruction panel
* [ ] Add a shared or classroom mode so multiple students can use it together

## ▶️ How to Use

1. Install Unity Hub from unity.com/download
2. In Unity Hub, install Unity Editor 6.4 with the Android Build Support module
3. Clone or download this repository
4. In Unity Hub, choose Open, then Add project from disk, and select the project folder
5. Wait for Unity to import all assets (around 5 to 10 minutes on first load)
6. Open `Assets/Scenes/Scene1_MainMenu.unity` in the Project window

**On PC, with the XR Device Simulator (no headset needed):**
1. Go to Edit, then Project Settings, then XR Plugin Management, and enable XR Device Simulator under the PC tab
2. Press Play in the Unity Editor
3. Controls: mouse to look around, WASD to move, Tab or Shift+Tab to switch active controller, G to grip and grab objects, left click for UI selection

**On a physical Meta Quest 2:**
1. Connect the headset to your PC with a USB C cable and enable Developer Mode in the Meta Quest mobile app
2. In Unity, go to File, then Build Settings, then Android, and switch platform
3. Under XR Plugin Management, then Android, enable the Oculus plugin
4. Click Build and Run. Unity will compile, install the APK, and launch the app on the headset automatically

## 📚 Credits & References

This project builds on several third party resources, reskinned and repurposed for the Malaysian and UKM context:
* Farmhouse and jungle environment assets: Unity Asset Store
* Farming logic reference: [CS4240-Group6/ProjectNurture](https://github.com/CS4240-Group6/ProjectNurture) on GitHub, adapted for the pepper growing mechanics
* Low poly farm environment: Low Poly Farm Pack Lite, Unity Asset Store
* Custom 3D textures for the peppercorn, drying basket, packaging, and signage: generated using Meshy AI
* Custom UI and dialog panels: designed in Canva, imported as Unity sprites

**Team:** Muhamad Zamrin Abd Kadim, Muhammad Muqri Izaruddin (myself), Fhaqifh Akhilie Shaifulnizam, Akmal Faheem Amran, Nurul Ain Mardhiyah Ahmad Radzuan, and Abel Ngew Boon Seng

## 🎥 Demonstration Video


https://github.com/user-attachments/assets/85331534-fae5-4219-a23f-8770a694fa0f





