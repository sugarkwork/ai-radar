---
name: "Kohya's GUI"
genre: "image-gen"
url: "https://github.com/bmaltais/kohya_ss"
repo: "bmaltais/kohya_ss"
license: "Apache-2.0"
stars: 12699
language: "Python"
created: "2022-10-30"
updated: "2026-12-26"
forks: 1607
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 26409
archived: false
flags: ["unverified"]
risk_notes: "入力された投稿本文の見えている範囲にはkohya_ssへの言及がなく、投稿内のリンクとこのリポジトリの対応は確認できていない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/parumezan6/status/2138923205209547175"]
fetched_at: "2027-01-01T11:59:48.033420+00:00"
---

# Kohya's GUI

## 出来ること

- 拡散モデル学習用のGradio GUIとCLIを提供する。READMEではLoRA、LoHa、LoKr、Dreambooth、ファインチューニング、Textual Inversion、LECOの学習を挙げている。

## 目的・背景

- Stable Diffusion系モデルを既存モデルからファインチューニングし、独自のスタイルや用途に合わせたモデルを学習するためのGUIとして説明されている。GUIは学習パラメータを設定でき、必要なCLIコマンドを自動生成する。

## 依存関係

- READMEによると、`uv`でインストール・実行し、Gitと対応GPUが必要。初回起動時に`uv`がPython 3.11と対応するPyTorchビルドを取得し、依存関係を`uv.lock`から導入する。

## 実行条件

- README記載の対応環境はWindows、Linux、Linux ARM64（NVIDIA GPU搭載DGX Spark）、Apple Silicon搭載macOS。NVIDIAではドライバーR570以降とTuring世代以降、AMDではLinux上のROCm 7.2、Intel ArcではLinux上のGPUドライバーとoneAPIランタイムが必要。Apple SiliconはMPSを使い、8-bit optimizerやxformersなどNVIDIA専用機能は利用できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：`git clone --recursive https://github.com/bmaltais/kohya_ss.git`で取得し、リポジトリに移動して起動する。Windowsは`gui-uv.bat`、LinuxとmacOSは`./gui-uv.sh`。LinuxのAMD環境では`--use-rocm`、Intel Arc環境では`--use-ipex`を起動時に指定する。

## 変更履歴

- 2027-01-01: 初回登録
