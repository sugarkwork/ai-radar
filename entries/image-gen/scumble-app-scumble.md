---
name: "Scumble"
genre: "image-gen"
url: "https://github.com/scumble-app/scumble"
repo: "scumble-app/scumble"
license: "MIT"
stars: 203
language: "JavaScript"
created: "2026-09-07"
updated: "2026-12-18"
forks: 19
open_issues: 6
commits_30d: 96
commit_cadence: "daily"
commits_90d: 100
size_kb: 74421
archived: false
flags: ["unverified"]
risk_notes: "READMEはプロジェクトを若い（0.1.x）と説明し、一部環境について作者自身が未実行と記載。作者による機能説明であり、独立した実機検証結果ではない。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/dextune/status/2125899874222707140"]
fetched_at: "2026-12-30T20:54:22.339761+00:00"
---

# Scumble

## 出来ること

- 画像の一部を選択するかキャンバス上にボックスを描き、指示文を付けて生成・編集を実行すると、結果を個別レイヤーとして配置する画像編集アプリ。READMEによると、レイヤーの色合わせ、マスク、消去、ブレンドモード、フィルター、テキスト追加に対応し、PSDはレイヤーとマスクを保ったまま書き出し・再読込でき、OpenRasterもレイヤーを保って扱える。作者はComfyUI（ローカルまたはリモート）、Comfy Cloud、APIキー経由で実行できると説明している。

## 目的・背景

- AIモデルを使った画像生成・編集の結果を、元画像上の個別レイヤーとして扱うデスクトップ画像エディター。作者の説明では、既存のComfyUIワークフローや利用者が持つAPIキーを利用し、生成結果を編集可能なレイヤーとしてファイル制作に組み込む設計。

## 依存関係

- README記載の実行先は、ローカルまたはリモートのComfyUI、Comfy Cloud、または対応する画像モデル提供元のAPI。ComfyUIを使わずAPIキーだけで実行する方法も記載されている。READMEの記述以上の依存関係は確認できない。

## 実行条件

- README記載の配布対象はWindows 10/11 64-bit、Linux x64（AppImageまたは.deb、作者未実行の初期ビルド）、macOS Apple Silicon（M1以降、DMG）。WindowsではMicrosoft Store、winget、GitHubインストーラー、ポータブルZIPの入手方法が記載されている。アプリ自体は無料で独自アカウント不要とREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、GitHub ReleasesまたはMicrosoft Storeから対応OS版を入手して起動し、画像の範囲を選ぶかキャンバスにボックスを描いて指示を入力する。実行先としてComfyUI、Comfy Cloud、またはSettings › API providersに登録したAPIキーを使う。結果は新規レイヤーとして戻る。具体的なモデルや実行先の認証・利用条件は各提供元の設定に依存する。

## 変更履歴

- 2026-12-30: 初回登録
