# 🎨 BG Remover (v7.1.0)

[![GitHub stars](https://img.shields.io/github/stars/meeranrashith166-lang/BGRemover.svg?style=flat-square&logo=github)](https://github.com/meeranrashith166-lang/BGRemover/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/meeranrashith166-lang/BGRemover.svg?style=flat-square&logo=github)](https://github.com/meeranrashith166-lang/BGRemover/network/members)
[![GitHub license](https://img.shields.io/github/license/meeranrashith166-lang/BGRemover.svg?style=flat-square)](LICENSE.txt)
[![WinGet Version](https://img.shields.io/winget/v/MeeranRashith.BGRemover?style=flat-square)](https://winstall.app/apps/MeeranRashith.BGRemover)

BG Remover is a lightweight, high-performance desktop application for Windows that utilizes state-of-the-art local AI models to automatically remove backgrounds from images completely offline. 

Running 100% locally on your machine, it ensures complete data privacy since no photos or user files are uploaded to remote servers.

---

## 👑 BG Remover Pro vs Community Free

| Feature | Community Free Tier | Pro Commercial Tier |
| :--- | :---: | :---: |
| **Baseline AI Models** (U²Net, MODNet, IS-Net, BASNet) | ✅ Included | ✅ Included |
| **✦ BiRefNet General & Lite** (Ultra-High Resolution) | 🔒 Locked | ✅ Included |
| **✦ InSPyReNet** (Extreme Edge Product Precision) | 🔒 Locked | ✅ Included |
| **✦ ViTMatte** (Studio Alpha Matting for Hair & Glass) | 🔒 Locked | ✅ Included |
| **Batch Remove Studio** | 🔒 Locked | ✅ Unlimited |
| **Photoshop PSD Multi-Layer Export** | 🔒 Locked | ✅ Included |
| **100% Offline Local Inference** | ✅ Yes | ✅ Yes |
| **Commercial Client Work Rights** | Personal use | ✅ Full Commercial Use |

🛒 **Get BG Remover Pro:** [polar.sh/bg-remover](https://polar.sh/bg-remover)  
💰 **Pricing (Inclusive of all applicable taxes / GST):**
- **Pro Monthly:** **\$25 / month** *(International)* | **₹449 / month** *(India)*
- **Pro Yearly:** **\$85 / year** *(International — Save 72%)* | **₹4,499 / year** *(India — Save 16%)*
- **Community Free:** Unlimited baseline models + **2 free Pro AI model trials**

🔒 **What's New in v7.1.0:**
- Enforced strict TLS certificate verification across all HTTPS downloads and Polar API calls (`certifi`)
- Added SHA-256 integrity verification across all 12 AI models
- Hardened save-path boundary validation (`os.path.commonpath`) including `ProgramFiles(x86)` & `ProgramData`
- Removed `shell=True` from hardware ID lookup and global `urllib.request.install_opener`
- Updated tax-inclusive Pro subscription pricing

---

## 📥 Installation

### 💻 1. Direct Installer (Recommended)
You can download the standalone setup installer (`BG_Remover_Setup.exe`) from our distribution channels:
* **Hugging Face Release:** [huggingface.co/meeranrashith166/BG-Remover-Updates](https://huggingface.co/meeranrashith166/BG-Remover-Updates)
* **Featured On: [MajorGeeks](https://www.majorgeeks.com/files/details/bg_remover.html)**
* **Direct Hosting: [SourceForge](https://sourceforge.net/projects/bg-remover/)**
* **Releases: [GitHub Releases](https://github.com/meeranrashith166-lang/BGRemover/releases)**

### 📦 2. Package Managers

#### **WinGet (Official Microsoft Registry — LIVE ✅)**
```powershell
winget install MeeranRashith.BGRemover
```

#### **Scoop**
```powershell
scoop install https://raw.githubusercontent.com/meeranrashith166-lang/scoop-bucket/main/bucket/bg-remover.json
```

#### **Chocolatey**
```powershell
choco install bg-remover --version=7.1.0
```

---

## 🛠️ Requirements

- **Operating System**: Windows 10 or Windows 11 (64-bit)
- **Memory**: 4GB RAM minimum (8GB recommended for high-resolution models)
- **Hardware Acceleration**: Runs on CPU by default. Automatically accelerates with DirectML/CUDA compatible hardware.

---

## 📄 License & Terms

Commercial software governed by the [EULA.txt](EULA.txt). Third-party open-source components and model licenses are credited in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).
