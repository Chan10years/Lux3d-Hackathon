English | [中文](./README_ZH.md)

# Yijie: Suoyuan Xinbiao (异界：溯源信标)

## Gameplay preview

https://github.com/user-attachments/assets/a1b54e43-8b15-4fde-90b7-d6f1c2cbc551

39 seconds of in-game sketching, 3D weapon forging, and combat across two PCs on the same LAN. [Download the full 1080p showcase (MP4, 42 MB)](https://github.com/Chan10years/Lux3d-Hackathon/releases/download/showcase-2026.11.29/yijie-gameplay-showcase.mp4)

**[Gameplay Video (MP4, 277 MB)](https://github.com/Chan10years/Lux3d-Hackathon/releases/download/v2026.11.24-lan-demo/yijie-suoyuan-xinbiao-gameplay.mp4)**

**[Download the Windows LAN build](https://github.com/Chan10years/Lux3d-Hackathon/releases/tag/v2026.11.24-lan-demo)** · Extract the three volumes together, then run `Start-Game.cmd`.

An Unreal Engine 5.8 LAN action-game prototype built for the Manycore Aholo Global 3D AI Hackathon. Players contest a beacon and can forge a weapon from an in-game sketch and prompt. The team released a playable Windows build and recorded gameplay across two PCs on the same LAN.

**Core workflow.** Sketch and prompt → Seedream concept image → Lux3D GLB → runtime import with glTFRuntime → weapon preview and equip. Unreal replicates equipment descriptors and each client fetches the model over HTTP.

**My Role & Scope.** As team lead, I designed and diagrammed the weapon-generation workflow, led team integration and release preparation, and contributed to LAN verification. C++ and Blueprint prototyping used AI assistance. Seedream and Lux3D provide generation, and the MIT-licensed glTFRuntime plugin handles GLB decoding.

## Current Limitations

- The documented multiplayer demonstration covers two Windows PCs on one LAN. Wider network and hardware compatibility remain unverified.
- Live forging requires network access and user-supplied Seedream and Lux3D keys. The bundled starting weapons support LAN play without keys.
- The public source snapshot omits game content assets and the generation-service runtime. Use the packaged build for the playable demo.

## Run the Windows Demo

1. Download the three ZIP64 volumes (`.zip.001`, `.zip.002`, `.zip.003`) and `Extract-Game.bat` into the same folder. [Release assets](https://github.com/Chan10years/Lux3d-Hackathon/releases/tag/v2026.11.24-lan-demo)
2. Run `Extract-Game.bat`, then open the extracted folder and run `Start-Game.cmd`.
3. On two Windows PCs connected to the same LAN, host a room on one PC and enter its six-digit room code on the other.

## Code Map

- **Forge and equipment.** The forge subsystem submits and polls generation jobs. The weapon code loads the GLB, and the equipment component replicates the model reference. [Forge subsystem](./unreal/Source/Try_GLB_Put_Into/WeaponForgeSubsystem.cpp) · [Weapon loading](./unreal/Source/Try_GLB_Put_Into/WeaponGrip.cpp) · [Equipment sync](./unreal/Source/Try_GLB_Put_Into/WeaponSyncComponent.cpp)
- **Multiplayer.** Unreal manages listen-server sessions and match travel. The FastAPI/SQLite room index is a separate service. [Session subsystem](./unreal/Source/Try_GLB_Put_Into/NetSessionSubsystem.cpp) · [Room service setup](./backend/README.md) · [Room API](./backend/docs/API.md)
- **Build and dependencies.** The Unreal project targets Windows x64, UE 5.8, and the Visual Studio C++ toolchain. The source notes cover asset requirements and recorded checks. [Unreal project](./unreal/Try_GLB_Put_Into.uproject) · [Source snapshot notes](./docs/SOURCE_ONLY.md) · [Third-party notices](./THIRD_PARTY_NOTICES.md) · [glTFRuntime MIT license](./unreal/Plugins/glTFRuntime/LICENSE)

The shorter gameplay file shows the drawing UI at 01:03, the sketch beside the generated model at 01:24, and LAN combat at 01:34. [Gameplay showcase (MP4, 42 MB)](https://github.com/Chan10years/Lux3d-Hackathon/releases/download/showcase-2026.11.29/yijie-gameplay-showcase.mp4) · [Trailer (MP4)](https://github.com/Chan10years/Lux3d-Hackathon/releases/download/showcase-2026.11.29/yijie-trailer.mp4) · [Architecture diagram](./docs/technical-architecture.png)
