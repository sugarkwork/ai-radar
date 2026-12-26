---
name: "Animation skills for Claude Code and Codex"
genre: "coding-agent"
url: "https://github.com/kelvinkn17/skills"
repo: "kelvinkn17/skills"
license: "MIT"
stars: 141
language: "TypeScript"
created: "2026-10-26"
updated: "2026-12-01"
forks: 5
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 12
size_kb: 1781
archived: false
flags: ["unverified"]
risk_notes: "README記載の生成・書き出し機能は作者の説明であり、実用性・再現性は未確認。READMEはCodexを含む複数エージェントへの導入を案内しているが、各環境での動作は個別に確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2132446548768198697"]
fetched_at: "2026-12-26T17:37:06.503197+00:00"
---

# Animation skills for Claude Code and Codex

## 出来ること

- READMEでは、2つのエージェントスキルを案内している。cool-particlesは発光する3D粒子表現、粒子ロゴ、モーフィングする点群などを作成し、テキスト・SVGパス・ロゴ・.glbメッシュから粒子群を構成すると説明されている。fun-isometricは、太い輪郭線のアイソメトリックなアイコンをパーツごとにリグし、キーフレームプリセットで動かす。どちらもReactコンポーネントによる再生や、ループするアルファ動画への書き出しを案内している。これらはREADMEに記載された機能説明で、動作検証はしていない。

## 目的・背景

- CodexやClaude Codeなどのコーディングエージェントに、粒子表現やアニメーション付きアイコンを作らせるためのスキル集。READMEは、生成物をWebページ上で再生するか、透過動画として書き出す用途を示している。

## 依存関係

- READMEによると、導入CLIにはNode.js 22以上が必要。cool-particlesのチェックと動画書き出し、fun-isometricのレンダリングとチェックにはBunが必要で、動画書き出しにはffmpegも必要。PlaywrightのChromiumは初回使用時にインストールされると記載されている。

## 実行条件

- READMEの導入例は `npx skills add kelvinkn17/skills@cool-particles` または `npx skills add kelvinkn17/skills@fun-isometric`。導入後、新しいセッションでClaude Codeでは `/cool-particles` または `/fun-isometric`、Codexでは `$cool-particles` または `$fun-isometric` を呼び出す手順が示されている。cool-particlesのライブ再生にはWebGL2が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Node.js 22以上の環境で、使うスキルに応じて `npx skills add kelvinkn17/skills@cool-particles` または `npx skills add kelvinkn17/skills@fun-isometric` を実行する。2. 新しいCodexセッションを開始する。3. `$cool-particles a rocket launching` のように依頼するか、fun-isometricでは `$fun-isometric a mailbox, motion jolt` のように依頼する。これらはREADME掲載の例であり、出力結果は未検証。

## 変更履歴

- 2026-12-26: 初回登録
