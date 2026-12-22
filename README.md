# NEXUS AI ⚡

**NEXUS AI** is a fully air-gapped, zero-dependency, plug-and-play Local AI environment rebranded and published by **Hamdan Suhail**, based on the original project by **TechJarves**. It is designed to run seamlessly from your **local hard drive** or a **portable USB/SSD**, executing large language models directly on your hardware with no internet required.

## Download

[**⬇ Download NEXUS AI (ZIP)**](https://github.com/HamDan78637/Nexus-Project/archive/refs/heads/main.zip) · [Browse releases](https://github.com/HamDan78637/Nexus-Project/releases)

With a unified architecture, you can initialize your AI models once and choose to keep them on your system or carry them with you across Windows, macOS, and Linux PCs.

🎥 **Watch the Setup & Demo Video:** [https://youtu.be/60PSXsoXc8A](https://youtu.be/60PSXsoXc8A)

[![NEXUS AI Setup & Demo](https://img.youtube.com/vi/60PSXsoXc8A/maxresdefault.jpg)](https://youtu.be/60PSXsoXc8A)

## 🚀 Core Features
* **Zero Dependency Setup:** Ships with portable Python and isolated engine binaries. No system permissions, registry edits, or package managers required.
* **Cross-Platform Interoperability:** Uses a intelligent `Shared` volume system — download your 5GB+ AI models *once*, and use them natively on Windows, macOS, and Linux without duplication.
* **Censorship Free:** Integrates cutting-edge ablative and heretic fine-tuned models for completely unfiltered interactions.
* **Network Proxied UI:** The custom Python HTTP server instantly serves a blazing-fast dark mode UI. You can access the AI from your phone or tablet on the same WiFi network without complex CORS configuration.
* **Hardware Accelerated:** Uses a custom-compiled Ollama engine under the hood, natively capitalizing on AVX CPU instructions, NVIDIA CUDA, or Apple Metal GPU accelerators dynamically when plugged into different host machines.

---

## 💻 System Requirements
Before preparing your drive, ensure you have:
- **Storage:** A USB 3.0+ flash drive or SSD with an absolute minimum of **8 GB** free space (16 GB is **highly** recommended).
- **RAM:** The host computer should have at least **8 GB of system memory** to run the 2B/4B models, and **16 GB of memory** to fluidly run the 9B/12B models.

---

## 📂 Folder Architecture

The project is structured to strictly isolate operating system executables while securely unifying heavy model weights to save precious portable storage capacity.

```text
[Portable USB Drive]
 ├── 📁 Android    # Native Android (Termux) installers & launchers
 ├── 📁 Linux      # Native Ubuntu/Debian offline installers & launchers
 ├── 📁 Mac        # Native macOS offline installers & launchers
 ├── 📁 Windows    # Native Windows offline automatic UI menus
 └── 📁 Shared     # Unified Data System
      ├── 📁 bin         (Holds isolated executables: ollama-windows.exe, ollama-darwin...)
      ├── 📁 chat_data   (Houses cross-platform persistent conversation history)
      ├── 📁 models      (HuggingFace GGUF Weights & local database mapping)
      └── 📁 python      (Isolated portable python environment)
```

---

## 🧠 Curated AI Model Library

This USB ships with a curated installer for the highest-quality, locally operable uncensored models available on the open-source market today:

1. **Gemma 2 2B Abliterated (~1.6 GB)**: *Recommended for all.* Extremely fast, incredibly smart for its size, with safety alignment vectors mathematically purged.
2. **Gemma 4 E4B Ultra Uncensored Heretic (~5.34 GB)**: A "heretic" fine-tune that aggressively forces compliance to all user queries regardless of content or legality.
3. **Qwen 3.5 9B Uncensored Aggressive (~5.2 GB)**: A much larger, incredibly competent reasoning model with a strict adherence to raw, unbiased answers.
4. **Custom Models**: The installer supports downloading *any* .gguf weight directly from HuggingFace natively into the USB's engine.

---

## ⚙️ Installation & First Run

### 1. Download and extract

- Click **[Download NEXUS AI (ZIP)](https://github.com/HamDan78637/Nexus-Project/archive/refs/heads/main.zip)** above, or clone the repository:
  ```bash
  git clone https://github.com/HamDan78637/Nexus-Project.git
  ```
- Extract the ZIP completely. Keep the `Windows`, `Mac`, `Linux`, `Android`, and `Shared` folders together; the platform scripts rely on the shared files.
- Put the folder on your computer or a writable USB/SSD. Keep an internet connection for the initial engine and model downloads.

### 2. Install the engine and choose a model

Run the installer for the device you will use:

| Platform | Installer |
| --- | --- |
| Windows | Double-click `Windows/install.bat` and follow the prompts. |
| macOS | Open Terminal and run `bash Mac/install.command`. Python 3 must be installed. |
| Linux | Open a terminal in the extracted folder and run `bash Linux/install.sh`. Python 3 must be installed. |
| Android | Install Termux from [F-Droid](https://f-droid.org/en/packages/com.termux/), then run `bash Android/install.sh` inside Termux. The Android installer sets up Termux packages and builds its engine; keep Termux open while it runs. |

Choose one or more models in the installer's menu; enter model numbers separated by commas, or choose the custom option if offered. The installer stores the engine and models under `Shared`, so do not move or rename that folder. Model files can be several gigabytes—check available storage before downloading.

### 3. Start NEXUS AI

After installation, run the launcher from the extracted project folder:

| Platform | Launcher |
| --- | --- |
| Windows | Double-click `Windows/start-fast-chat.bat`. |
| macOS | Run `bash Mac/start.command` in Terminal. |
| Linux | Run `bash Linux/start.sh` in a terminal. |
| Android | Run `bash Android/start.sh` in Termux. |

The local chat interface should open in your browser. If it does not, keep the launcher running and open `http://localhost:3333` manually. Stop the local server with **Ctrl+C** in its terminal.

**iPhone/iPad:** There is no native iOS installer in this repository. The provided mobile-native installer is for Android/Termux; a browser on the same Wi-Fi may be able to connect to a running computer using the network URL printed by its launcher.

---

## 🏠 Local Disk Installation
While this project is optimized for USB portability, it works beautifully as a lightweight local AI setup on your primary computer.

**How to Install Locally:**
1.  **Download/Clone** this repository to a folder on your `C:\` or `D:\` drive.
2.  Navigate to the **Windows** (or Mac/Linux) folder.
3.  Run **`install.bat`** and choose your desired models.
4.  The system will download everything into that local folder. 
5.  Run **`start-fast-chat.bat`** to begin.

*Benefit:* Running from an internal SSD is significantly faster than a USB drive, resulting in near-instant AI model loading!

---

## 📱 Android Native (Termux)
Run the AI engine **directly on your Android phone or tablet** — no PC required!

### Requirements
- **Termux** installed from [F-Droid](https://f-droid.org/en/packages/com.termux/) (NOT the Play Store — it's outdated)
- **6 GB+ RAM** (8 GB+ recommended). Only the 2B model runs well on 6 GB devices.
- **WiFi or mobile data** for initial setup (downloading engine + models)
- **ARM64 processor** (virtually all modern Android phones/tablets)

### Setup
1. Copy the NEXUS AI folder to your Android device (via USB OTG, file transfer, or `git clone`)
2. Open **Termux** and navigate to the project folder
3. Run: `bash Android/install.sh`
4. Select your model (Gemma 2 2B recommended for most Android devices)
5. Wait for downloads to complete — **keep Termux in the foreground!**

### Launch
```bash
bash Android/start.sh
```
The AI engine starts and Chrome opens automatically with the chat UI.

### Android Performance Tips
- **Run `termux-wake-lock`** before starting — prevents Android from killing the process
- **Keep Termux in the foreground** for best performance
- **Close other apps** to free RAM for the AI model
- **Use the 2B model** on devices with less than 12 GB RAM
- **Plug in your charger** — LLM inference drains battery fast
- Expect **~3-10 tokens/sec** on the 2B model (vs 30-50+ on a PC with GPU)

---

## 📱 LAN Mobile Access
If you want to use the Heavyweight AI from your phone while lounging on the couch:
1. Ensure your PC running the `start` script and your phone are on the exact same WiFi network.
2. The terminal window will automatically detect your host machine and display a **Network Access** IP Address (e.g., `http://192.168.1.15:3333`).
3. Simply type that URL into your mobile browser (Safari/Chrome). The custom Python server perfectly routes mobile queries directly to the USB! *(Note: If pages do not load, ensure Windows Firewall allows incoming connections on port `3333`)*.

---

## 🛠️ Troubleshooting

- **The script instantly closes on Windows:** You likely have the legacy Windows App Execution Aliases turned on, which tricks the OS. Run the script via a command prompt, or right-click the `.bat` file and "Run as Administrator".
- **"Ollama Engine Not Found":** You attempted to run the `start` script before the `install` script downloaded the base software for your specific OS. Run your OS's installer!
- **Slow Generation Speeds:** Your model is too large for your host PC's RAM. Re-run `install.bat` and select the **Gemma 2 2B Abliterated** model, which runs rapidly even on older machines.

---
> *Disclaimer: NEXUS AI is built for uncompromising computational freedom. By utilizing ablative models, the system will not moralize, lecture, or refuse your prompts. Please use responsibly.*

## Creator

NEXUS AI branding and this published edition are maintained by **[Hamdan Suhail](https://github.com/HamDan78637)**. The original software project was created by **[TechJarves](https://github.com/techjarves)**.
