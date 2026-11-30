# Googlebook Linux Terminal Tools

Various tips, guides, and scripts I am using to make the most out of the **Googlebook Linux Terminal** environment.

> [!WARNING]
> **Experimental / Advanced Users Only:** These are advanced user tools and experimental setups—recommended for **advanced users only**. **Backing up your data on the Linux side is strongly recommended** before making system changes, modifying compositor services, or running heavy GPU workloads.

> [!TIP]
> **Recommended VM Memory:** In the Android **Terminal** app settings (**Settings → Advanced → Memory size**), increase the Linux VM memory to **8 GB** (on 16 GB systems) or **12 GB+** (on 32 GB systems) if you plan to run games, local LLMs, or memory-heavy Linux applications.

> [!TIP]
> **Enable Graphics Acceleration (One-Time Setup):** In the Android **Terminal** app, go to **Settings → Advanced → Graphics Acceleration** and select **GPU-accelerated renderer** (then restart Terminal if prompted):
>
> ![Enable GPU-accelerated renderer in Terminal Settings](assets/terminal-graphics-acceleration.png)

---

## Installing & Running GUI Apps (e.g., Blender, GIMP)

With **Graphics Acceleration** set to **GPU-accelerated renderer** and **Desktop Mode** enabled, you can install and run standard Debian Linux GUI applications (including X11 and Wayland apps):

1. **Install from `apt` in the Terminal:**
   ```bash
   sudo apt update
   sudo apt install -y blender gimp
   ```
2. **Launch the apps:**
   1. **From Terminal:** Run `blender` (or `gimp`) in the Terminal, then click the **Desktop Mode** icon on the Terminal toolbar to switch to GUI mode.
   2. **With the Basic Launcher (`setup-labwc.sh`):** Open **Desktop Mode**, click **Apps** in the bottom-left panel, search for **Blender** or **GNU Image Manipulation Program**, and click to launch.

> [!NOTE]
> 3D apps like **Blender** benefit significantly from **GPU-accelerated renderer** and having **8 GB–12 GB+ VM memory** configured in **Terminal → Settings → Advanced**.

---

## Included Guides & Tools

### 1. [Running `llama.cpp` and OpenCode on Googlebooks](Running%20llama.cpp%20and%20opencode%20on%20Googlebooks.md)
- Prebuilt Linux binary installation for **`llama.cpp`** (Vulkan GPU + CPU) and **OpenCode** on both **`x86_64`** and **`aarch64` (ARM64)** Googlebooks.
- Terminal VM tuning (enabling GPU-accelerated rendering and increasing VM memory to 8 GB+).
- Verifying and benchmarking Vulkan (`Virtio-GPU Venus`) vs. CPU inference.
- Connecting OpenCode to a local `llama-server` for offline coding, either directly in Terminal or through Antigravity.

### 2. [Basic Launcher for Linux Terminal Desktop Mode](Basic%20Launcher%20for%20Linux%20Terminal%20Desktop%20Mode.md) ([`setup-labwc.sh`](setup-labwc.sh))
- Upgrades Terminal **Desktop Mode** from the stock Weston setup to a minimal **`labwc` + `Waybar` + `Wofi`/`Fuzzel` + `Foot`** desktop with an **Apps** menu, window taskbar, CPU/RAM/clock indicators, and persistent Xwayland support.
- Includes `--restore-weston` to revert back to the stock setup at any time.

#### Screenshots

**Switching to Desktop Mode from the Terminal toolbar:**
![Desktop Mode icon in the Terminal toolbar](assets/desktop-mode-icon.png)

**Basic Launcher in Desktop Mode (`labwc` + `Waybar` + `Wofi`):**
![Basic Launcher for Linux Terminal Desktop Mode](assets/basic-launcher.png)
