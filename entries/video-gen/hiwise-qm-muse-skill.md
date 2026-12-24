---
name: "qm-muse-skill"
genre: "video-gen"
url: "https://github.com/hiwise/qm-muse-skill"
repo: "hiwise/qm-muse-skill"
license: "MIT"
stars: 130
language: "unknown"
created: "2026-12-17"
updated: "2026-12-17"
forks: 30
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 20
archived: false
flags: ["unverified"]
risk_notes: "投稿者はMuse Agentでの一連の自動処理を述べているが、このリポジトリのREADMEだけでは投稿の実行環境や再現結果を確認できない。各Skillの実用性・再現性は未確認。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/hiwise_aigc/status/2133859834583810534"]
fetched_at: "2026-12-24T05:43:39.659032+00:00"
---

# qm-muse-skill

## 出来ること

- READMEによると、rea-videoは参考動画のカット分けや制作方式の判定、分镜表と复刻方案の作成を支援する。ai-video-replicaは规格確認、人物デザインの固定、カットごとの生成、拼装、抽帧確認、偏差の報告を扱う。volcengine-doubaoは旁白・効果音・背景音楽を混合した音声生成、固定音色や参考音声による音声复刻、字幕タイムスタンプに対応すると説明されている。

## 目的・背景

- 動画の分析から复刻制作、音声追加までをAgent Skillとして再利用できるようにまとめたリポジトリ。READMEは、Skillの内容が実際の复刻プロジェクトで得た知見や検品ルールに基づくと説明している。

## 依存関係

- rea-videoには上流のJuneYaooo/rea-video、Python 3.10以上、ffmpegが必要。ai-video-replicaには参考画像またはテキストから動画を生成できるツールとffmpeg/ffprobeが必要。volcengine-doubaoには火山引擎アカウント、豆包音声サービスの有効化、API Keyが必要で、同梱スクリプトはPython 3標準ライブラリのみを使うとREADMEに記載されている。

## 実行条件

- Agent Skills形式に対応するツールで、各Skillのディレクトリをそのツールのskillsディレクトリへコピーして読み込む。READMEはClaudeのskillsディレクトリを例示している。音声生成は従量課金とされ、料金や無料枠はサービス提供元で確認するよう案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをgit cloneし、利用するSkillディレクトリを対応Agentのskillsディレクトリへコピーして、Agentを再起動または再読み込みすること。対話でSkillを指定する方法も記載されている。

## 変更履歴

- 2026-12-24: 初回登録
