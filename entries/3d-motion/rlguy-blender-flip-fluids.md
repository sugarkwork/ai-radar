---
name: "FLIP Fluids"
genre: "3d-motion"
url: "https://github.com/rlguy/Blender-FLIP-Fluids"
flags: ["unverified"]
risk_notes: "アドオンコードはGPL、シミュレーションエンジンはMIT、一部コンテンツはStandard Royalty FreeとREADMEに記載。Standard Royalty Free対象コンテンツの利用条件の詳細はREADMEだけでは確定できない。全機能版の購入条件は公式マーケットプレイスの案内を参照。"
repo: "rlguy/Blender-FLIP-Fluids"
stars: 2011
forks: 219
open_issues: 4
size_kb: 78453
language: "C++"
created: "2017-08-31"
updated: "2026-12-09"
archived: false
license: "GPL-3.0"
commits_30d: 3
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2123242355834970291"]
fetched_at: "2026-12-24T12:48:32.418726+00:00"
---

# FLIP Fluids

## 出来ること

- Blender内で液体シミュレーションの設定、実行、レンダリングを行うアドオン。独自の流体エンジンはFLIPシミュレーション技法に基づく。無料のデモアドオンがあり、ライセンス購入で全機能とコンテンツ、ツールサポートを利用できるとREADMEに記載。

## 目的・背景

- シミュレーターをBlenderアドオンとして統合し、Blender内で液体エフェクトを扱うことを目的としている。READMEではエンジンが2016年から開発され、製品の初回リリースは2018年5月と説明されている。

## 依存関係

- 利用時の依存関係はREADMEに明記なし。ソースからビルドする場合は、C++17対応コンパイラー、CMake、GNU Make、Alembic、Imath 3が必要。自動ビルドスクリプトにはPython 3.3以降が必要。

## 実行条件

- README記載の対応環境はWindows、macOS、Linux、Blender 4.5〜5.3、64-bit Intel/AMDまたはApple SiliconのマルチコアCPU。RAMは最低8 GB、16 GB以上を推奨。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 通常利用はREADMEからデモアドオンまたは公式販売マーケットプレイスの案内へ進む。ソースからビルドする場合は、必要なコンパイラーと依存関係を用意し、リポジトリのルートで `python build.py` を実行する。成功すると `build/bl_flip_fluids/` にアドオンとインストール用ZIPが生成される。

## 変更履歴

- 2026-12-24: 初回登録
