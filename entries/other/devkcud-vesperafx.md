---
name: "VesperaFX"
genre: "other"
url: "https://github.com/devkcud/VesperaFX"
repo: "devkcud/VesperaFX"
flags: ["unverified"]
risk_notes: "元投稿の月光積分・深度面交差・Nano Banana 3の処理はREADMEで確認できず、VesperaFXの機能としては掲載しない。READMEの機能一覧に基づく紹介。"
stars: 15
forks: 1
open_issues: 0
size_kb: 9189
language: "GDShader"
created: "2025-05-05"
updated: "2026-07-20"
archived: false
license: "MPL-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2136100598919369176"]
fetched_at: "2026-12-25T00:55:48.240499+00:00"
---

# VesperaFX

## 出来ること

- Bayer、Noise、Pseudo Floyd-Steinberg、Blue Noiseのディザリング、パレット変換、ピクセル化、シャープ化、色調補正、CRT/VHS表現、UVワープ、トレイルを組み合わせられる。実際のFloyd-Steinberg処理や空間シェーダー版は未完了とされる。

## 目的・背景

- レトロな画面表現やゲームの見た目の調整に使うGodot向けツール集。必要なシェーダーモジュールを選んで利用する構成。

## 依存関係

- READMEはGodot 4.4.1を対象とし、各効果の共有コードをinclude/配下に配置している。外部依存パッケージの指定はない。

## 実行条件

- Godotプロジェクトに.gdshaderと必要な.gdshaderincを配置する。RGBパレット照合は画素ごとの総当たりで低速とされる。ピクセル化とシャープ化の併用はアーティファクトを生じる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを複製するか必要なファイルをコピーする。新規.gdshaderでres://からinclude/dither.gdshaderincとinclude/palette.gdshaderincの実際の配置先を指定して読み込む。あるいはmain.gdshaderやexamples/の用途別サンプルを起点にする。

## 変更履歴

- 2026-12-25: 初回登録
