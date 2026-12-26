---
name: "CAPYBALA BPY SKILL - BLENDER AUTOMATION"
genre: "coding-agent"
url: "https://github.com/capybala18/capybala-bpy-skill"
repo: "capybala18/capybala-bpy-skill"
license: "MIT"
stars: 14
language: "Python"
created: "2026-09-15"
updated: "2026-09-16"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 45442
archived: false
flags: ["unverified"]
risk_notes: "READMEにある効果・品質評価と作例は作者の説明で、独立した実機検証ではない。ギャラリーは作者が選んだ結果で、別モデルでは結果が変わるとREADME自身が説明している。車体と人物は作者が既知の弱点としている。提示されたREADME本文は「Using this with an agent」節の途中で終わっているため、残りの手順や利用条件は確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132853201753796863"]
fetched_at: "2026-12-26T08:38:07.999453+00:00"
---

# CAPYBALA BPY SKILL - BLENDER AUTOMATION

## 出来ること

- Blenderを操作するコーディングエージェント向けの運用手順書と、素材、パラメトリック形状、建物、道路、地形、参照画像からの三視点再構成、形状・寸法計測などのbpyライブラリを提供する。READMEは、部品一覧を先に計画し、カメラ・照明・素材のプリセットを用いて制作し、レンダー統計を見て自己レビューするStage A→B→Cの流れを説明している。シーンが大きい場合にレイアウト、形状、素材、検査を別ファイルに分ける構成例も含む。これらの機能・効果の説明と作例はREADMEにおける作者の説明であり、独立実測ではない。

## 目的・背景

- 一般的なLLMにbpyコードを書かせた場合に起きやすい形状の不整合、素材の見え方、カメラ構図の問題を抑えるため、計画・プリセット・レンダー自己レビューを含む手順と補助コードをまとめたもの。READMEによれば作例はDeepSeek V4.1 FlashをCapybalaの非公開エージェント実行環境で動かして制作した。READMEはギャラリーを選抜作例とし、結果の保証ではないこと、車両と人物を弱点としていることも明記している。

## 依存関係

- README記載では、assets/*.pyライブラリはBlenderに付属するPythonインタープリターで実行でき、別スクリプトの例はBlenderのバックグラウンド実行からPythonスクリプトを指定する。対話操作には任意でahujasid/blender-mcpを利用できる。

## 実行条件

- README記載の要件はBlender 5.1.x（5.1.2で検証済み）とPython 3。作者は他の5.1.xビルドも近いと説明しつつ、SKILL.md冒頭のバージョン差異に関する注意を参照するよう案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された概要手順は、対象の部品一覧を作ってから形状を作成し、調整済みのカメラ・照明・素材プリセットを使い、レンダー統計を確認して自己レビューすること。READMEは詳細手順をSKILL.mdに置いていると説明するが、提示されたREADME本文には同ファイルの詳細内容が含まれていないため、具体的なコマンドや設定値はここでは確認できない。

## 変更履歴

- 2026-12-26: 初回登録
