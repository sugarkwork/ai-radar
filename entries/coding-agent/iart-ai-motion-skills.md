---
name: "Motion Graphics Skills for AI Coding Agents"
genre: "coding-agent"
url: "https://github.com/iart-ai/motion-skills"
repo: "iart-ai/motion-skills"
license: "MIT"
stars: 2570
language: "HTML"
created: "2026-06-22"
updated: "2026-11-18"
forks: 284
open_issues: 2
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 8
size_kb: 5044
archived: false
flags: ["unverified"]
risk_notes: "iArtや各エージェントでの出力品質、性能比較、費用対効果はREADMEの作者による説明であり、独立した検証結果としては確認していない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/IkuzoDAO/status/2128405317230961139"]
fetched_at: "2026-12-03T10:17:25.911999+00:00"
---

# Motion Graphics Skills for AI Coding Agents

## 出来ること

- AIコーディングエージェントにモーショングラフィックス、アニメーション、動画制作のワークフローを教えるスキル群。READMEでは全56スキル、19パックを挙げ、キネティックタイポグラフィ、データ可視化、解説動画、縦型短編、3D/WebGL、Manim、生成イラスト、JavaScript Canvasアニメーション、透明なローワーサード、トーク動画用Bロール、Webアニメーションなどを例示している。視覚成果物を作るスキルには、フレーム描画・スクリーンショット・確認のループと小規模なスクリプト群が含まれるとREADMEは説明する。

## 目的・背景

- READMEの説明では、タイミングやイージング、安全領域、フレーム単位の描画、ループなどの制作知識を、各エージェントが読み込める自己完結型スキルとして提供する。モデルのファインチューニングやプラグイン実行環境を必要とせず、スキルはSKILL.mdとreferencesで構成されるとしている。

## 依存関係

- READMEに記載された導入例はSkills CLIのnpx skills add、またはClaude Codeのプラグインマーケットプレイスを使う。動画スキルはRemotionまたはManim、WebスキルはスタンドアロンHTMLを使う場合がある。個々のスキルの追加依存はこのREADMEだけでは特定できない。

## 実行条件

- READMEによると、導入後はClaude Code、Cursor、Codexなど40以上のエージェントで自動検出され、依頼内容に応じて有効化される。個別スキルやエージェントごとの詳細な前提条件はREADMEに網羅されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用したいパックを選び、例として `npx skills add iart-ai/tiktok-video-skills` または `npx skills add iart-ai/data-animation-skills` を実行する。Claude Codeでは `/plugin marketplace add iart-ai/web-animation-skills` の例も掲載されている。

## 変更履歴

- 2026-12-04: 初回登録
