---
id: NS2
title: "Minecraft (Vivecraft MOD)"
windows: "true"
mac: "false"
linux: true
positive: 0
negative: 0
estimated_owners: "0 - 0"
peak_ccu: 0

image: https://i0.wp.com/www.vivecraft.org/wp-content/uploads/2016/07/wesYwME.png?w=650&ssl=1
opinions:

    - steamVR: 0
      monado: 0
      alvr: 0
      wivrn: 2
      GPUVendor: AMD
      distro: Fedora 41
      device: Meta Quest 2
      text: |
          Works fine IF you use the following OpenComposite git branch : https://gitlab.com/OrionMoonclaw/OpenOVR/-/tree/priorities t ofix input getting stuck (use Envision to easily switch branch)
          Menus are not scrollable but inventory works
          Xrizer currently has issues with hands
      date: 2025-02-24
      user: Deytron

    - steamVR: 2
      monado: 3
      alvr: 0
      wivrn: 0
      GPUVendor: AMD
      distro: NixOS
      device: Valve Index
      text: |
          SteamVR:
          Works perfectly, but make sure to add `steam-run` as the wrapped command under custom commands if you use Prismlauncher,
          if you use any other launcher, try to find that option in settings if it exists.
          Monado:
          1. Make sure to put whatever layout you want in: .minecraft/openvr/input/
          2. Make every file accept the action_manifest read-only (else vivecraft will overwrite it)
          Then, there are currently some issues with touch vs actually pushing buttons, so try to avoid mapping anything to touch.
          Also, I couldn't ever get the radial menu to work under Monado, so make sure to map anything important in there to a button.
          If building Monado from source, make sure these build parameters are active:
          `XRT_FEATURE_SERVICE = true`
          `XRT_OPENXR_INSTALL_ABSOLUTE_RUNTIME_PATH = true`
          `XRT_HAVE_STEAM = true`
          `CMAKE_EXPORT_COMPILE_COMMANDS = true`
          `XRT_HAVE_SYSTEM_CJSON = true`
      date: 2025-02-24
      user: sbot50

    - steamVR: 0
      monado: 0
      alvr: 1
      wivrn: 2
      GPUVendor: AMD
      distro: CachyOS
      device: Quest 3
      text: |
          works great with the Vivecraft branch on OpenComposite, otherwise there are some input-related issues
      date: 2025-02-24
      user: Kiy0shime

    - steamVR: 3
      monado: 0
      alvr: 3
      wivrn: 3
      GPUVendor: None
      distro: Arch Linux
      device: meta quest 3
      text: |
          with ALVr I get occasional glitches in the headset, especially with shaders.
          Note that this doesn't work if you have a multi GPU setup with SteamVR. I've narrowed that down to a SteamVR bug. wiVRn + open composite work fine for vivecraft with multi GPU setups
      date: 2025-12-03
      user: Nathan22211

    - steamVR: 0
      monado: 0
      alvr: 0
      wivrn: 1
      GPUVendor: AMD
      distro: Arch
      device: Quest 3
      text: |
          Works wonderfully. Even with very heavily modded profiles
          XRizer-Git
      date: 2025-12-25
      user: Helooprototo

    - steamVR: 0
      monado: 0
      alvr: 0
      wivrn: 2
      GPUVendor: AMD
      distro: 7.3.0-2-cachyos
      device: Meta Quest 3
      text: |
          Doesn't currently work on Wayland. However, you can edit the environment variables provided to your Minecraft launcher of choice and force XWayland to be used. If the launcher is packaged as Flatpak or uses an Electron runtime then you need to use a different method than the one listed below.
          Unset the `WAYLAND_DISPLAY` environment variable then set either `QT_QPA_PLATFORM=xcb` for QT applications, `GDK_BACKEND=x11` for GDK applications, `SDL_VIDEO_DRIVER=x11` for SDL3 applications or `SDL_VIDEODRIVER=x11` for older SDL applications.
          For Prism Launcher which uses QT I did the following: I duplicated it's desktop entry and gave it's name a generic suffix `(Prism Launcher X11)`. Then i changed the `Exec=` key from `Exec=prismlauncher %U` to `Exec=env -u WAYLAND_DISPLAY QT_QPA_PLATFORM=xcb prismlauncher %U` and just works.
          I've only ever used WiVRn but I have no doubt that other PCVR streamer setups work just fine. Other than that it just works.
          CPU: `AMD Ryzen 5 7600`
          GPU: `AMD Radeon RX 7700 XT`
          RAM: `Kingston FURY Beast 2x16 GiB DDR5-5200 MT/s CL36`
      date: 2026-11-11
      user: TommiTheFirst
---
