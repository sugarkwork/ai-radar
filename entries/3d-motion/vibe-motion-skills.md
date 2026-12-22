---
name: "Vibe Motion Skills"
genre: "3d-motion"
url: "https://github.com/vibe-motion/skills"
repo: "vibe-motion/skills"
flags: ["unverified"]
risk_notes: "リポジトリ全体のライセンスは不明。個別素材にはCC BY-NC 4.0などの条件が記載されている。Skillごとの依存関係やOS要件はREADMEでは網羅されていない。 GitHub APIでライセンスを確認できていません。"
stars: 2979
forks: 162
open_issues: 0
size_kb: 71650
language: "HTML"
created: "2026-03-17"
updated: "2026-11-11"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/okapi_fukugyo/status/2134442597364228376"]
fetched_at: "2026-12-21T13:51:03.078179+00:00"
---

# Vibe Motion Skills

## 出来ること

- 遠近錯視のループ動画、ロゴのSVG化とアニメーション、Remotionによる3D写真ウォール、画像や動画の白黒からカラーへの転換などのSkillを収録。READMEによる説明であり、各出力の品質は独立評価していない。

## 目的・背景

- コード駆動のモーション制作をエージェントから利用するためのSkill集。アニメーションの設計・レビュー用Skillも含む。

## 依存関係

- 導入例はnpxを使用。一部のSkillはRemotion、Three.js、Puppeteerなどを利用し、別リポジトリの取得を指示する。全Skill共通の依存パッケージ一覧はREADMEにない。

## 実行条件

- READMEは対話式インストールと、Claude Codeなど対象エージェントの選択を案内している。Skillの配置先はエージェントによって異なる。OSやバージョン要件はREADMEでは不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx skills add vibe-motion/skills` を実行し、対話画面で必要なSkillと対象エージェントを選択する。READMEの例では `$brand-launch-video-star` を指定し、サイトURL、尺、画幅、素材の要件を入力する。

## 変更履歴

- 2026-12-22: 初回登録
