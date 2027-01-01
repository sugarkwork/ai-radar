---
name: "Ray"
genre: "other"
url: "https://github.com/kuwacom/ray"
repo: "kuwacom/ray"
license: "unknown"
stars: 623
language: "GLSL"
created: "2026-10-18"
updated: "2026-12-19"
forks: 13
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 105606
archived: false
flags: ["unverified"]
risk_notes: "アルファ版で、作者は見た目と負荷を調整中としています。GPU要件は未測定で、Linuxの動作確認も未完了です。機能説明はREADMEに記載された作者の説明であり、独立した実測ではありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126247158324265425"]
fetched_at: "2027-01-01T07:33:51.912755+00:00"
---

# Ray

## 出来ること

- 公式READMEによると、ブロック・プレイヤー・モブなどで遮られる光源の影、反射・屈折・コースティクス、水面表現、レンズプリセット、マニュアル露出を備えます。作者はリプレイMODやレンダリングMODを使った撮影向けと説明しています。

## 目的・背景

- 作者が欲しかった機能をまとめた、Minecraft Java EditionのIris向けシェーダーパックです。外部CGツールを挟まず、ゲーム内でシネマティックな映像表現を行うことを目的としています。

## 依存関係

- Iris 1.7以降が必要で、Sodiumとの併用を前提としています。OptiFineでは動作しません。READMEはOpenGL 4.6を要件として記載しています。

## 実行条件

- README記載のMinecraft対応範囲はJava Edition 1.20.1〜26.xです。開発・動作確認はWindowsのみ。macOSはcompute shaderが使えないため動作せず、GPU性能要件は未測定です。Distant Horizonsには未対応です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub ReleasesのnightlyからRayのZIPを取得し、展開せずMinecraftインスタンスのshaderpacksフォルダへ置きます。ゲーム内の「ビデオ設定」→「シェーダーパック」でRayを選択します。

## 変更履歴

- 2027-01-01: 初回登録
