---
name: "Film Director / film-director-skill-plugin"
genre: "video-gen"
url: "https://github.com/memoryoffish/film-director-skill-plugin"
repo: "memoryoffish/film-director-skill-plugin"
stars: 156
forks: 24
open_issues: 0
size_kb: 23152
language: "Python"
created: "2026-11-22"
updated: "2026-11-24"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2124827890927734997"]
fetched_at: "2026-12-27T12:16:03.833376+00:00"
---

# Film Director / film-director-skill-plugin

## 出来ること

- READMEの説明では、脚本から分鏡・キーフレーム・生成・確認・編集まで進めるSkillと、動画・画像モデルへのタスク送信や各ショットの入力・生成結果を確認する機能を提供する。Blenderで白模を作り、位置・向き・カメラを定めて動画モデルの参照にする手順も含む。これらはREADMEに記載された機能・目的であり、独立した動作検証結果ではない。

## 目的・背景

- READMEは、短編映像のショット間の接続や物語のテンポを扱い、Blenderの白模、音声処理、編集を組み合わせる方法として説明している。

## 依存関係

- README記載の条件はPython 3.10以上、numpy、opencv-python、ffmpeg。Blender白模機能にはBlender 5.3とPython 3.13が必要とされ、別バージョンは未テスト。Skillの導入にはNode.jsが必要。動画・画像生成に使うAPIキーは利用者自身で用意する旨が記載されている。

## 実行条件

- READMEには、Skill単体で利用できること、Claude Code用プラグインは任意であることが記載されている。白模機能の環境条件はBlender 5.3（`bpy==5.3.0`、Python 3.13）。APIキーとして`DASHSCOPE_API_KEY`、`OPENAI_API_KEY`が例示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、脚本をフォルダに置き、Agentに短編化を依頼する。Agentが計画とショット表を作成し、各生成のタスク票を動画モデルへ渡し、戻った映像を確認して必要なら再生成し、最後に編集する。Blenderで白模を使う場合は、位置関係が重要な場面を先に組み立てる。Skillの導入例は`npx skills add memoryoffish/film-director-skill-plugin`。

## 変更履歴

- 2026-12-27: 初回登録
