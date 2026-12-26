---
name: "Vok"
genre: "model-serving"
url: "https://github.com/vok-sh/vok"
repo: "vok-sh/vok"
license: "Apache-2.0"
stars: 41
language: "TypeScript"
created: "2026-12-09"
updated: "2026-12-26"
forks: 1
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 88252
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された性能値・機能・対応モデルはリポジトリ作者の説明として掲載。今回の確認では独立した実測や実機動作を検証していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/crazyMLguy/status/2136691684906090761"]
fetched_at: "2026-12-26T15:04:08.780377+00:00"
---

# Vok

## 出来ること

- READMEでは、VokをローカルLLMと画像・動画・音声・3Dの推論に対応するネイティブ実行エンジンとして紹介している。`vok serve`によるモデル提供、`vok ai image`・`video`・`upscale`・`object`・`speak`・`transcribe`のCLI例がある。加えて、TypeScript/Vokのコンパイル、ライブWebアプリ、データベース機能も説明されている。機能と対応モデルはREADME上の作者の説明。

## 目的・背景

- READMEが掲げる方針は、Pythonを使わずローカルでLLMおよびマルチモーダル推論を実行し、ネイティブのCLIやAPIとして提供すること。READMEにはOpenAI・Anthropic・MCP APIと`/monitor`の記載がある。

## 依存関係

- READMEによると、初回実行時にコンパイラとネイティブツールをダウンロードする。CUDA/ROCmドライバーを利用する場合はglibcが必要と記載されている。その他の依存条件はREADMEの提示範囲から確定できない。

## 実行条件

- README記載のCLI対応環境はLinux x86-64/ARM64、macOS Apple silicon/Intel、Windows x64。ローカル推論はCUDA・ROCm・Metal・CPUの各経路が説明されている。必要なモデルやハードウェア条件は機能・モデルごとに異なるため、READMEのモデルガイドで確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例ではLinux/macOSで`curl -fsSL https://vok.sh/install | sh`、Windows PowerShellで`irm https://vok.sh/install.ps1 | iex`を使ってCLIを導入する。署名を検証するリリースアーカイブの取得方法やソースからのビルドも案内されている。推論例は`vok serve qwen3.5-0.8b`、画像生成例は`vok ai image "red fox in snow, 35mm film" --model h3-image --size 1024x1024 --out fox.png`。

## 変更履歴

- 2026-12-26: 初回登録
