---
name: "game-creator"
genre: "coding-agent"
url: "https://github.com/PlayableIntelligence/game-creator"
repo: "PlayableIntelligence/game-creator"
license: "unknown"
stars: 408
language: "JavaScript"
created: "2026-01-28"
updated: "2026-11-04"
forks: 53
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 245924
archived: false
flags: ["unverified"]
risk_notes: "READMEは「40+ AI coding agents」対応をうたう一方、記載されたインストール例と参照スキルの説明にはClaudeを中心とした記述もある。各エージェントでの対応範囲・再現性は未確認。ライセンスはGitHub API上でunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xTekki/status/2133351470850339117"]
fetched_at: "2026-12-26T06:18:19.723306+00:00"
---

# game-creator

## 出来ること

- READMEでは、AIコーディングエージェント向けのゲーム制作スキルとして、テンプレートからの2D/3Dブラウザーゲーム作成、ピクセルアート・演出・音声の追加、機能追加、レビュー、QA、デプロイ、Play.fun連携を案内している。`/viral-game`は各コード変更工程の後にQAサブエージェントを実行すると説明されている。

## 目的・背景

- ゲームのアイデアからブラウザーで遊べるゲームを作る作業を、エージェント向けコマンドとテンプレート、参照スキルで支援するプロジェクト。READMEは作成・QA・デプロイ・収益化までのワークフローを掲げる。

## 依存関係

- README記載の構成要素には、2D向けPhaser 3、3D向けThree.js、音声生成のStrudel.cc/Web Audio、QAで使うheadless ChromiumおよびChrome DevTools Protocol、デプロイ先のhere.now等がある。例の実行手順には`npm install`がある。個別コマンドや機能ごとの実際の依存関係はREADMEの範囲で確認できない。

## 実行条件

- READMEのインストール例は`npx skills add playableintelligence/game-creator`。Claude Code、Codex、Cursorを対象にした例も掲載されている。サンプルゲームの手順はNode.js/npm環境を前提に`npm install`、`npm run dev`、`npm run test`、`npm run build`を示す。対応する全エージェントの必要バージョンやOS条件はREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの例に従い`npx skills add playableintelligence/game-creator`を実行する。特定エージェント向けには`-a claude-code`、`-a codex`、`-a cursor`を指定する例がある。
2. エージェントで`/game-creator:viral-game 2d my-game`または`/game-creator:viral-game 3d my-game`を実行する。READMEではテンプレートの足場作成、演出・音声追加、デプロイ等の工程を案内している。
3. 個別作業には`/add-assets`、`/design-game`、`/add-audio`、`/qa-game`等を使う。

## 変更履歴

- 2026-12-26: 初回登録
