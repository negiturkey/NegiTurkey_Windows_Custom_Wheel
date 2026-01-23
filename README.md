# NegiTurkey Windows Custom Wheel Repository

---

## 🇺🇸 English Info

### Description
This repository hosts custom-built wheels and binaries for Windows for personal experimental use.
The main purpose is to test specific combinations of CUDA, PyTorch, and Python versions (e.g., CUDA 13.1, PyTorch 2.9.1) that may not be officially available yet.
The purpose is mainly for my own build practice and to verify the operation when there is a combination of CUDA, PyTorch, and Python version that is not yet officially provided (e.g. CUDA 13.1 / PyTorch 2.9.1, etc.).

### ⚠️ Disclaimer (IMPORTANT)
**This is a personal experimental build.**
- These files are provided "as is" without warranty of any kind, express or implied.
- The author aims to test functionality but **does not take any responsibility** for any damage, data loss, or system instability caused by using these files.
- **Use at your own risk.**

### Experimental Build Info
**Environment:**
- OS: Windows 11 Pro 64bit
- CUDA: 13.1
- PyTorch: 2.9.1 / 2.10.0
- Python: 3.13

**Included Libraries:**
- FlashAttention2 v2.8.3
- sageattention v2.2.0.post4
- xformers v0.0.34
- Triton v3.6.0

**AMD Build Test:**
- OS: Windows 11 Pro 64bit
- ROCm: 7.1.1
- PyTorch: torch-2.9.0+rocmsdk20251116
- Python: 3.12
- GFX 1200/1201
- sageattention 2.2.0+rocm711(Triton Backend)
- bitsandbytes 0.49.2.dev0+rocm711
- flashattention 2.2.0+rocm711(Triton Backend)
---

## 🇯🇵 日本語案内

### 概要
本リポジトリは、個人の実験目的で作成されたWindows用カスタムホイール（Wheel）やバイナリファイルを公開・保管するための場所です。
主に、私自身のビルド練習や公式ではまだ提供されていないCUDA、PyTorch、Pythonバージョンの組み合わせ（例：CUDA 13.1 / PyTorch 2.9.1 など）がある場合の動作検証を目的としています。

### ⚠️ 免責事項（重要）
**本ファイルはあくまで「個人の実験用ビルド」です。**
- 本リポジトリに含まれるすべてのファイルは、無保証で提供されます。
- 作者は動作確認を行っていますが、これらのファイルの使用によって生じたいかなる損害、不具合、データ消失、システムトラブル等について、**一切の責任を負いません**。
- **必ず自己責任においてご使用ください。**

### 実験的ビルドの詳細
**ビルド環境:**
- OS: Windows 11 Pro 64bit
- CUDA: 13.1
- PyTorch: 2.9.1 / 2.10.0
- Python: 3.13

**収録ライブラリ:**
- FlashAttention2 v2.8.3
- sageattention v2.2.0.post4
- xformers v0.0.34
- Triton v3.6.0

**AMDビルドテスト:**
- OS: Windows 11 Pro 64bit
- ROCm: 7.1.1
- PyTorch: torch-2.9.0+rocmsdk20251116
- Python: 3.12
- GFX 1200/1201
- sageattention 2.2.0+rocm711(Triton Backend)
- bitsandbytes 0.49.2.dev0+rocm711
- flashattention 2.2.0+rocm711(Triton Backend)



