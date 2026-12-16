# VR Cube Test

Minimal Godot 4 OpenXR project that shows a single floating cyan cube.

## Local setup (recommended right now)

1. Download Godot 4.3+ (or 4.4 / 4.5 / 4.6)
2. Open this project
3. Install Android Build Template: `Project → Install Android Build Template...`
4. Get the [Godot OpenXR Vendors](https://github.com/GodotVR/godot_openxr_vendors) plugin and drop it into `addons/`
5. In Export → Android Quest preset, set XR Mode = OpenXR and enable the Meta features you need
6. Build / one-click deploy to your Quest

## What this currently has

- XROrigin3D + XRCamera3D
- One MeshInstance3D cube (cyan, slightly emissive) sitting 1.5m in front of you at head height
- OpenXR enabled in project settings
- Basic Android export preset aimed at Quest
- GitHub Actions workflow skeleton (will need more work for a fully automated signed APK)

## Next steps for a real APK from Actions

- Add the OpenXR Vendors plugin to the repo
- Generate a debug keystore and store it as a secret
- Flesh out the workflow with the correct export path and Godot version matching your templates

This is intentionally bare-bones so you can actually see a cube in VR fast.
