---
name: "Wiggle Bones"
genre: "3d-motion"
url: "https://github.com/Hans-xwh/wiggle-bones"
repo: "Hans-xwh/wiggle-bones"
license: "GPL-3.0"
stars: 25
language: "Python"
created: "2026-05-22"
updated: "2026-12-24"
forks: 1
open_issues: 2
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 7218
archived: false
flags: ["unverified"]
risk_notes: "Bone Pairs機能はREADMEで実験的かつ動作が不完全な可能性があると説明されています。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/AKhomssi/status/2138274407936041149"]
fetched_at: "2026-12-31T19:04:22.366615+00:00"
---

# Wiggle Bones

## 出来ること

- READMEでは、ボーンをばね状の剛体としてリアルタイムに物理シミュレーションすると説明されています。メッシュやコレクションとの衝突、ピン留めと複数のソルバー、ライブラリリンクとオーバーライド、シミュレーションのキーフレームへのベイクに対応すると記載されています。

## 目的・背景

- Wiggle 2のフォークを基にした部分的なリファクタリングです。READMEはBlender 5.0以降との互換性確保と従来の問題の修正を目的として挙げています。

## 依存関係

- READMEに依存ライブラリの記載はありません。

## 実行条件

- READMEはBlender 5.0以降との互換性を目標として説明しています。比較例にはBlender 5.1とBlender 3.6の記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、アドオンを有効化し、Armatureオブジェクトを選択してArmatureのWiggleを有効化、Pose Boneを選んでボーンの頭または尾にWiggleを設定し、物理設定を調整します。必要なら衝突対象を指定し、Pose ModeでBake Wiggleを実行してキーフレーム化します。

## 変更履歴

- 2026-12-31: 初回登録
