---
name: "douyin-ai-ecommerce-skill"
genre: "prompt-design"
url: "https://github.com/AllenZhan0707/douyin-ai-ecommerce-skill"
repo: "AllenZhan0707/douyin-ai-ecommerce-skill"
license: "MIT"
stars: 16
language: "unknown"
created: "2026-12-22"
updated: "2026-12-22"
forks: 6
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 30
archived: false
flags: ["unverified"]
risk_notes: "READMEは「跨品类验证」と説明するが、検証方法や結果は提示されていない。生成内容の実用性・再現性は独立確認されていないため、商品情報、価格、効果、規約適合性は利用者が確認する必要がある。動画生成・編集・公開は別ツールで行う。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135772905388802427"]
fetched_at: "2026-12-24T04:11:19.654474+00:00"
---

# douyin-ai-ecommerce-skill

## 出来ること

- 商品名・価格帯・卖点・买家顾虑などを入力し、抖音向けの定位、卖点の階層化、冒頭フック、秒単位の分镜脚本、合规チェック、動画生成向けの分割プロンプトや验收清单を作るMarkdownベースのAgent Skill。AI UGC形式と短剧形式を想定し、Kling 4.5、Muse Video 2、MAGI-2向けのプロンプト案を含む。リポジトリの説明では動画生成や自動投稿は行わず、生成・編集・公開には別ツールが必要とされている。

## 目的・背景

- READMEは、抖音の带货脚本と分镜の作成を支援するワークフローとして説明している。構成テンプレート、冒頭フック、卖点整理、合规確認、動画プロンプトの資料をまとめ、毎回長い指示を組み立てる手間を減らす用途を掲げる。READMEにある「跨品类验证」は作者の説明であり、検証方法や結果はこの資料から確認できない。

## 依存関係

- Agent Skillsに対応するクライアントが必要。動画の生成・編集・公開には別のツールを使う。READMEはCodex、Claude Code、Antigravity等の対応を説明し、クライアントごとの現在の読み込み方法は各クライアントの文書で確認するよう案内している。

## 実行条件

- リポジトリ全体をクライアントのSkillsディレクトリへ配置し、SKILL.mdとreferences、examplesの相対配置を保つ。Skill名はdouyin-ai-commerce-skillのため、READMEはSKILL.mdを含むフォルダを同名に変更して配置するよう指示している。入力には商品名・品类・価格・画面で示せる卖点・顧客の懸念・形式などを指定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリを取得し、SKILL.md、references、examplesを同じ相対配置で保つ。2. SKILL.mdを含むフォルダをdouyin-ai-commerce-skillにし、使用するAgentクライアントのSkillsディレクトリへ配置する。3. 商品名、価格帯、卖点、顧客の懸念、形式をAgentへ伝える。最初に3つの冒頭フックと推奨テンプレートを求め、選択後に分镜、口播、合规確認、動画プロンプトを出力させる。

## 変更履歴

- 2026-12-24: 初回登録
