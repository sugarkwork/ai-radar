---
name: "Seedance 2.0 Storyboard Generator"
genre: "video-gen"
url: "https://github.com/liangdabiao/Seedance2-Storyboard-Generator"
repo: "liangdabiao/Seedance2-Storyboard-Generator"
license: "unknown"
stars: 2983
language: "unknown"
created: "2026-02-16"
updated: "2026-11-16"
forks: 404
open_issues: 7
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 15
size_kb: 96809
archived: false
flags: ["unverified"]
risk_notes: "READMEは内容を学習・参考目的としていると述べていますが、利用許諾の範囲は確認できません。Seedance 2.0の利用条件や生成機能の説明はREADME記載に基づき、独立した動作確認はありません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/0xclayo/status/2119761986682536272"]
fetched_at: "2026-11-30T11:45:10.770631+00:00"
---

# Seedance 2.0 Storyboard Generator

## 出来ること

- READMEでは、物語から四幕構成の脚本、キャラクター・場面・小道具の素材計画、Seedance 2.0向けの時間軸形式の分鏡プロンプトを作成するワークフローを紹介しています。画像素材を用意して各話の動画を生成し、前話の動画を延長して話をつなぐ手順も記載されています。

## 目的・背景

- 小説や物語を複数話の動画シリーズにするための制作フローと、分鏡・素材管理の例を提供するプロジェクトです。READMEには林冲、聶風、項鏈を題材にした例が挙げられています。

## 依存関係

- READMEが挙げる構成要素は、Claude Code/Codex/workbuddy等のエージェント、画像生成ツール（GPT-Image-2、Seedream、Nana Banana Pro等）、Seedance 2.0です。即夢CLIは作者の推奨として記載されています。各サービスの利用条件や必須性はREADMEだけでは確認できません。

## 実行条件

- READMEの説明では、エージェントにGitHubのスキルをインストールさせ、`seedance`に続けて題材を指定して脚本・分鏡を生成します。動画生成にはSeedance 2.0の利用が想定されています。README記載の制約として、1回の生成で画像は最大9枚、参照動画は最大3本・合計15秒です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Codex等のエージェントにREADME記載のGitHubリポジトリからスキルをインストールするよう指示します。
2. `seedance 物語の題材`の形式で脚本と分鏡を作成します。
3. 画像生成ツールで素材を用意し、Seedance 2.0で動画を生成します。
4. 続きの話では、前話の動画を参照して延長するようプロンプトに指定します。

## 変更履歴

- 2026-12-04: 初回登録
