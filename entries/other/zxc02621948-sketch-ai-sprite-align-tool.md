---
name: "AI Sprite Frame Align Tool"
genre: "other"
url: "https://github.com/zxc02621948-sketch/ai-sprite-align-tool"
repo: "zxc02621948-sketch/ai-sprite-align-tool"
license: "MIT"
stars: 14
language: "HTML"
created: "2026-06-03"
updated: "2026-07-07"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7084
archived: false
flags: ["unverified"]
risk_notes: "元投稿のAI Sprite Animatorによる動画からのスプライト生成・背景除去の説明は、対象リポジトリのREADMEでは確認できない。対象ツールは既存のスプライトシートを整列・補正するもの。READMEの改善効果の説明は作者によるもので、独立した実測ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Maxdkhye/status/2135737062532001921"]
fetched_at: "2026-12-24T06:21:55.737216+00:00"
---

# AI Sprite Frame Align Tool

## 出来ること

- PNG / JPG / WebPのスプライトシートを読み込み、行列数を設定して、各フレームの切り出し範囲と整列基準を調整できる。アニメーションをプレビューし、補正済みPNGまたはPNGとJSONフレームデータを出力できる。Godot / Unity用のインポート設定をコピーする機能もREADMEに記載されている。

## 目的・背景

- 作者は、スプライトシートのフレーム位置のずれ、エフェクトのグリッド越境や隣接フレームへの重なり、複数行アニメーションの行切り替え時の跳ねを調整する用途として説明している。

## 依存関係

- READMEではブラウザー内で動作し、インストール不要と説明されている。追加の依存関係はREADMEに記載されていない。

## 実行条件

- READMEの手順はindex.htmlを開いて使用する方法で、ローカルではindex.htmlを直接開くか、付属のWindows用run.batを使うとされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. index.htmlを開く。2. スプライトシートをドロップするかファイルを開く。3. 列数と行数、アンカーモードを設定する。4. 必要に応じてEdit Source Rectでフレームの切り出し範囲を調整する。5. Auto Alignを実行する。6. プレビュー後、補正済みPNGまたはPNGとJSONを出力する。

## 変更履歴

- 2026-12-24: 初回登録
