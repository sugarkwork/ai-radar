---
name: "Ruby"
genre: "model-serving"
url: "https://github.com/G0ldd1/ruby-gfx906"
repo: "G0ldd1/ruby-gfx906"
license: "MIT"
stars: 68
language: "C++"
created: "2026-12-04"
updated: "2026-12-18"
forks: 13
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7499
archived: false
flags: ["unverified"]
risk_notes: "README記載の速度・品質値は作者側の測定報告であり、ここでは独立に再現確認していません。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/ai_hakase_/status/2134588625157324972"]
fetched_at: "2026-12-21T03:09:46.029080+00:00"
---

# Ruby

## 出来ること

- READMEによると、RubyはAMD gfx906 GPUでGGUFモデルを推論し、OpenAI互換APIサーバーとして提供します。画像・動画入力の案内もありますが、モデルや構成に依存するため、ここではREADME記載の範囲を超えて対応条件を断定しません。

## 目的・背景

- gfx906向けに独自GPUカーネルを使い、llama.cppと同じGGUFファイルを読み込む推論エンジンとして説明されています。READMEの速度・品質比較は作者側の測定結果です。

## 依存関係

- 添付されたREADME本文では、必要な依存関係の詳細を確認できません。

## 実行条件

- READMEは対象GPUとしてAMD MI50、MI60、Radeon VII、Radeon Pro VII（gfx906）を挙げ、ROCm 7.14のバッジを掲載しています。詳細な実行条件は添付された本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 添付されたREADME本文にはQuickstartへのリンクがありますが、手順本文は含まれていないため、具体的な起動手順は記載していません。

## 変更履歴

- 2026-12-21: 初回登録
