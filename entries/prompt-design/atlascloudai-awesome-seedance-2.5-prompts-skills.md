---
name: "Awesome Seedance 2.5 Prompts + Seedance 2.5 Skill"
genre: "prompt-design"
url: "https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills"
repo: "AtlasCloudAI/awesome-seedance-2.5-prompts-skills"
license: "unknown"
stars: 308
language: "TypeScript"
created: "2026-06-15"
updated: "2026-12-28"
forks: 29
open_issues: 6
commits_30d: 31
commit_cadence: "daily"
commits_90d: 87
size_kb: 12116
archived: false
flags: ["unverified"]
risk_notes: "READMEは動画モデルの機能やSkillの効果を説明しているが、独立した実機検証結果は提示されていない。README記載のSeedance 2.5は2026年8月の公開予定とされ、実行時は利用可能なモデルを確認し、Seedance 2.0を既定としてSeedance 2.5に対応するプロバイダーでのみ切り替えると説明されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/beautysheep1/status/2137412728998519048"]
fetched_at: "2026-12-28T08:19:24.039698+00:00"
---

# Awesome Seedance 2.5 Prompts + Seedance 2.5 Skill

## 出来ること

- READMEによると、プロンプト集に加えて、クリエイティブブリーフ、既存プロンプト、参照素材、絵コンテから制作向けプロンプトと必要な中間素材を用意し、動画生成要求と結果レビューを行うAgent Skillを提供する。複数ショット計画や視覚的一貫性が必要な場合にSeedream 5.0 Proで絵コンテを作成し、動画は利用可能なSeedanceモデルで生成すると説明されている。

## 目的・背景

- 参照画像・動画・音声の役割、観察可能な動作の時間順、空間関係、カメラとカット、ビジュアルスタイル、音声、維持すべき制約を明確にして、制御しやすい動画生成プロンプトを組み立てるための資料とSkill。

## 依存関係

- README記載の導入例はnpx skills addを使い、seedance-2-5-skill、universal-video-prompt-skill、Atlas Cloud実行Skillを追加する。絵コンテ画像にはSeedream 5.0 Pro、動画生成には選択したAtlas Cloud経路を使うと説明されている。

## 実行条件

- READMEは動画実行の既定をSeedance 2.0とし、選択したプロバイダーがSeedance 2.5を公開している場合にのみ切り替えると説明している。APIキー取得ページへのリンクはあるが、料金、無料枠、カード要否、各プロバイダーの実行条件はこのREADME抜粋では確認できない。

対応言語: READMEのプロンプト手順では画像・動画・音声参照を使えるとするが、生成プロンプトや音声の自然言語対応言語は特定されていない。READMEには日本語を含む複数言語版へのリンクがある。（出典: https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills）
日本語対応: リポジトリのREADMEには日本語版へのリンクがあるが、Seedanceのプロンプト入力・音声出力における日本語対応はこの資料から確認できない。（出典: https://github.com/AtlasCloudAI/awesome-seedance-2.5-prompts-skills）

## 最短手順

- READMEの例に従い、`npx skills add AtlasCloudAI/awesome-seedance-2.5-prompts-skills --skill seedance-2-5-skill`、続けて`--skill universal-video-prompt-skill`を実行し、既定のAtlas Cloud実行Skillを追加する場合は`npx skills add AtlasCloudAI/atlas-cloud-skills --skill atlas-cloud`を実行する。プロンプトでは参照素材の役割、時間順の動作、空間関係、必要なカメラ・カット、スタイル、対応時の音声、必須制約を指定する。

## 変更履歴

- 2026-12-28: 初回登録
