---
name: "skill-endless-scene"
genre: "3d-motion"
url: "https://github.com/josazar/skill-endless-scene"
repo: "josazar/skill-endless-scene"
license: "MIT"
stars: 80
language: "JavaScript"
created: "2026-11-30"
updated: "2026-12-15"
forks: 14
open_issues: 0
commits_30d: 38
commit_cadence: "daily"
commits_90d: 38
size_kb: 7869
archived: false
flags: ["unverified"]
risk_notes: "入力に含まれたREADME本文は途中で終わっており、インストール方法、詳細な実行条件、依存関係、各手順の続きは確認できない。READMEにある「verified in Play」等は作者側の報告であり、独立した動作確認ではない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131577277829795920"]
fetched_at: "2026-12-27T12:49:22.593327+00:00"
---

# skill-endless-scene

## 出来ること

- カメラと主役を固定し、近景・中景・地平線を動かして連続走行のように見せる3Dシーンを、コードと画像スプライトで構成するスキル。READMEには、編集可能な3Dファイルとして手作業で調整し、3Dウェブサイトとして公開できるとある。サブスキルとして道路、車両、四足動物のGLBリグ、地平線カード、2.5Dスプライト、速度演出、プロップ、草地、雨と濡れた路面、ライティング等を挙げている。

## 目的・背景

- 空の3Dシーンから、乗り物や走者が移動しているように見える編集可能なシネマティックシーンを作ることを目的とする。READMEでは、シーン記述をscene.jsonにまとめ、エディターのスタンドインでレシピと文書をオフライン確認し、見た目はライブプレビューで評価する構成を説明している。

## 依存関係

- 入力されたREADME本文では、依存パッケージや外部サービスの必須条件を確認できない。

## 実行条件

- READMEはClaude Code、Codex、Gemini CLI、およびSKILL.mdを読めるエージェントを対象としている。具体的なOS、導入手順、必要なアプリやバージョンは入力された本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 入力されたREADME本文から確認できる範囲では、scene.jsonでショット（速度テーブル、カメラ、フォグ、各パーツ）を記述し、composerが数値を検査してrun_codeレシピと単一クロック駆動のシーン文書を生成する。スキルをエージェントに使わせ、ライブプレビューで見た目を評価する。導入方法と完全な実行手順は確認できない。

## 変更履歴

- 2026-12-27: 初回登録
