---
name: "/3dicon"
genre: "3d-motion"
url: "https://github.com/samyost1/3dicon"
repo: "samyost1/3dicon"
license: "MIT"
stars: 704
language: "Python"
created: "2026-09-23"
updated: "2026-11-07"
forks: 54
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 7742
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/AKhomssi/status/2138291016247472182"]
fetched_at: "2027-01-01T02:56:40.336811+00:00"
---

# /3dicon

## 出来ること

- プロンプトから、透過付きでループするアニメーション3Dアイコンを生成し、アプリUIに使えるAnimated WebPとして出力する構成です。READMEはGPT Imageで静止画を作り、Seedanceで動画化し、各フレームの背景を除去する流れを示しています。

## 目的・背景

- 生成したアイコンをアプリのUIに配置できる形式で用意することを目的としています。READMEによると、同じ静止画を動画モデルの開始フレームと終了フレームに渡してループを閉じ、選んだ背景色を使って背景除去する設計です。効果の独立検証はREADMEに記載されていません。

## 依存関係

- README記載の導入手順では、OpenRouter APIキー、Python依存パッケージ、PATH上のffmpegが必要です。初回実行時に約180MBのマッティングモデルをダウンロードするとあります。

## 実行条件

- READMEにはOSや最低ハードウェア要件の記載はありません。Claudeのプラグインとして追加・インストールする手順が記載され、APIキーを.envに設定して実行します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `/plugin marketplace add samyost1/3dicon`、`/plugin install 3dicon`で導入。2. `cd ~/.claude/skills/3dicon`で移動し、`pip install -r requirements.txt`を実行。3. `.env.example`を`.env`にコピーして`OPENROUTER_API_KEY`を設定。4. 「make an animated 3d fire icon using /3dicon」のように依頼します。静止画の承認後にモーション案を提示し、再度承認を待つとREADMEに記載されています。

## 変更履歴

- 2027-01-01: 初回登録
