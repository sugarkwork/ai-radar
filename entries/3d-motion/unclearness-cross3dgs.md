---
name: "Cross3DGS"
genre: "3d-motion"
url: "https://github.com/unclearness/cross3dgs"
repo: "unclearness/cross3dgs"
license: "AGPL-3.0"
stars: 22
language: "C++"
created: "2026-10-30"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 16
size_kb: 25663
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2123642496206975317"]
fetched_at: "2026-12-25T09:30:20.188099+00:00"
---

# Cross3DGS

## 出来ること

- Vulkan computeベースの3D Gaussian Splattingトレーナー。READMEではCUDAを使わず、NVIDIA・AMD・Intel GPUをWindows/Linuxで、Apple GPUをmacOS/iOSで、Arm Mali・Qualcomm Adreno GPUをAndroidで扱うと説明しています。Android/iOSアプリには、AR撮影、フレーム抽出、CPU COLMAPによるStructure from Motion、3DGS学習、自由視点ビューアを含むと記載されています。

## 目的・背景

- ワークステーションからモバイル端末まで、共通のC++20コアで3D Gaussian Splattingを学習する実装です。デバイス制限、ワークロード、既知のドライバー問題から実行可能なスケジュールを選び、選択したスケジュールをrunのbench.jsonに記録するとREADMEは説明しています。

## 依存関係

- デスクトップではVulkan 1.1 compute対応GPU・ドライバー、C++20コンパイラー、Git、CMake 3.28以上、LunarG Vulkan SDK、Python 3.12、uvが必要です。AndroidアプリはAndroid Studio/JDK 17、Android SDK Platform 36、NDK 28.2.13676358、CMake 3.31.6、arm64端末等が必要。iOSはMac、Xcode、CMake、macOS向けLunarG Vulkan SDK、署名用Apple ID等が必要です。capture-to-viewアプリのビルドには追加でvcpkg等が必要です。

## 実行条件

- README記載のデスクトップ手順は、再帰clone後に`uv sync`を実行し、Windowsは`cmake --preset msvc`と`cmake --build --preset release`、Linuxは`cmake --preset linux`と`cmake --build --preset linux-release`、macOSは`cmake --preset macos`と`cmake --build --preset macos-release`でビルドします。学習例は`uv run python scripts/run_desktop.py --scenes bicycle --seeds 20260815 20260816 20260817 --output out/desktop`。端末別の追加要件はREADMEのRequirementsを参照してください。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone --recursive https://github.com/unclearness/cross3dgs.git`、`cd cross3dgs`、`uv sync`。その後、使用OSに合うCMake presetでビルドします。デスクトップ学習の例やAndroid/iOS向けの条件はREADMEに記載されています。

## 変更履歴

- 2026-12-25: 初回登録
