---
name: "AM-Studio"
genre: "image-gen"
url: "https://github.com/amgasanoff/AM-Studio"
repo: "amgasanoff/AM-Studio"
license: "MIT"
stars: 58
language: "Python"
created: "2026-11-27"
updated: "2026-12-21"
forks: 3
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10141
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134237034177032252"]
fetched_at: "2026-12-21T23:07:16.947418+00:00"
---

# AM-Studio

## 出来ること

- 公式READMEは、ローカル画像生成、写真編集、古い写真の修復、カラー化、不要物除去、アウトペインティング、LoRA、最大3枚の参照画像、画像フォルダーの一括処理、2倍・4倍アップスケールを機能として紹介しています。モデルマネージャーから対応する量子化GGUFモデルや関連ファイルをアプリ内で取得できるとも記載されています。これらはREADMEに記載された機能で、個別環境での動作を独立検証した結果ではありません。

## 目的・背景

- READMEでは、ComfyUIのような複雑なワークフローを必要としない画像生成・編集・復元用途に向けた、単一ウィンドウのデスクトップGUIとして説明されています。

## 依存関係

- READMEはVulkanまたはApple Metalを利用し、Python・PyTorch・CUDAの導入や手動のC++コンパイルを必要としないと説明しています。

## 実行条件

- README記載の対象はWindows 10–11 x64、Ubuntu 22.04–26.04 / Debian 12以降 / Fedora / ALT Linux、macOS 13以降のApple Siliconです。GPU要件はVulkan対応GPU/iGPUまたはApple Metal（M1–M5）。メモリは最低8–16 GB、9BおよびQ8_0モデルには16–32 GBを推奨としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick Installationに従い、ReleasesからOSに合う配布物を取得します。Windowsはセットアップ実行またはportable ZIPの展開、Ubuntu/Debian/Linux Mintは.debを`sudo apt install ./am-studio_1.1.15_amd64.deb`で導入、Fedora等はRPMを`sudo dnf install ./am-studio-1.1.15-1.x86_64.rpm`で導入、Apple Silicon MacはZIPを展開して`AM-Studio.app`をApplicationsへ移動します。

## 変更履歴

- 2026-12-22: 初回登録
