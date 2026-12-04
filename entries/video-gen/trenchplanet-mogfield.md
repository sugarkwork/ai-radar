---
name: "MOGFIELD"
genre: "video-gen"
url: "https://github.com/Trenchplanet/mogfield"
repo: "Trenchplanet/mogfield"
stars: 40
forks: 9
open_issues: 0
size_kb: 17011
language: "TypeScript"
created: "2026-10-26"
updated: "2026-10-31"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 26
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/DYoung_AI/status/2119847590317465929"]
fetched_at: "2026-12-01T13:15:12.776532+00:00"
---

# MOGFIELD

## 出来ること

- ComfyUIワークフローを通じた動画・画像生成、動画のExtend・Re-shoot・Restyle、Character Swap、画像からのキャラクター作成、制作履歴の管理、ベータ版Agentによるストーリーボード作成とショット生成を提供するとREADMEに記載されています。Comfy APIカタログの動画・画像モデルを利用できる機能も説明されています。

## 目的・背景

- 作者は、ComfyUIのワークフローとComfy APIを土台に、動画・画像向けのオールインワン制作スタジオとして作成したと説明しています。

## 依存関係

- README記載の要件はNode.js 22以降、ffmpeg、ffprobeです。リンクからの動画取り込みにはyt-dlpが必要です。準備用ヘルパーにはPython 3、opencv-python、numpyが任意で必要とされ、APIモードにはComfyアカウントとAPIキー、LOCALモードにはComfyUIと記載されたカスタムノードが必要です。

## 実行条件

- READMEにはAPIモード（Comfy Cloud）とLOCALモード（利用者自身のComfyUI）の切り替えが記載されています。APIモードはCOMFY_API_KEYを設定し、LOCALモードは自身のComfyUIを用意します。Comfy未設定時はffmpegのプレビューエンジンでUIを試せると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneし、appディレクトリでnpm installを実行、.env.exampleを.envへコピーしてAPIキーを設定し、npm run build && npm startを実行する流れです。

## 変更履歴

- 2026-12-04: 初回登録
