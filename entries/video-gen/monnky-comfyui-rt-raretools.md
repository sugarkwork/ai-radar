---
name: "ComfyUI-RT-RareTools"
genre: "video-gen"
url: "https://github.com/monnky/ComfyUI-RT-RareTools"
repo: "monnky/ComfyUI-RT-RareTools"
license: "unknown"
stars: 16
language: "Python"
created: "2026-02-18"
updated: "2026-11-27"
forks: 2
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 843
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能説明とインストール手順は作者による記載で、独立した動作確認はありません。ライセンスはGitHub API上でunknownです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/aiaicreate/status/2126589561581224350"]
fetched_at: "2027-01-02T10:05:49.306983+00:00"
---

# ComfyUI-RT-RareTools

## 出来ること

- READMEによると、画像のA/B比較（ワイプ、ズーム、パン、差分合成、全画面表示）、動画の同期比較（ワイプ、タイムライン操作、コマ送り、再生速度調整）を提供します。Qwen Image 2.1およびLTX-2.5向けのローカルプロンプト拡張、LTX2向けのタイル式VAEエンコード／デコード、ストリーミングデコーダー、STG guidance、長尺動画スケジューラー、動画専用LoRAローダー、MiniMax H3向けsigmaスケジューリングとLoRA関連ツールも記載されています。機能の説明はREADMEにある作者の記述です。

## 目的・背景

- ComfyUI向けカスタムノード集として、画像・動画の比較表示、ローカルLLMによるプロンプト拡張、動画生成関連の処理をまとめています。

## 依存関係

- README記載の基本依存パッケージはimageio、imageio-ffmpeg、json-repairです。プロンプト拡張用にllama-cpp-python v0.4.1を記載し、既存のPyTorch環境を保つため--no-depsで導入すると説明しています。

## 実行条件

- READMEにはWindows、Linux、macOS向けの導入方法があります。WindowsはComfyUI Portableまたは標準Python／venv、LinuxとmacOSはComfyUIの仮想環境またはConda環境を想定しています。CUDA対応ビルドとApple Silicon向けMetalビルドの記載がありますが、具体的なGPU要件や各環境での動作確認結果はREADMEに示されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIのcustom_nodesディレクトリで対象リポジトリをcloneし、リポジトリ内のOS別手順に従って依存関係を導入します。Windows PortableではREADME記載のLlama-CPP-Python_Windows(No_Deps).bat、Linux／macOSではinstall.sh、または各環境のPythonでinstall.pyを実行します。

## 変更履歴

- 2027-01-02: 初回登録
