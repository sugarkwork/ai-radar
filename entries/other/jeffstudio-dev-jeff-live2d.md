---
name: "Jeff Live 2d"
genre: "other"
url: "https://github.com/jeffstudio-dev/Jeff-live2d"
repo: "jeffstudio-dev/Jeff-live2d"
license: "MIT"
stars: 17
language: "TypeScript"
created: "2026-12-10"
updated: "2026-12-11"
forks: 3
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 79677
archived: false
flags: ["unverified"]
risk_notes: "60fps、変形品質、QAゲートの効果はREADME上の作者の説明で、独立した実測や再現確認はしていない。Agent Skillで新規キャラクターを作成する場合はGemini APIまたはGoogle Flowを使う手順が記載されているが、利用条件はこのREADME抜粋では確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131645226678648832"]
fetched_at: "2026-12-27T11:33:22.030269+00:00"
---

# Jeff Live 2d

## 出来ること

- READMEによると、WebGL2を使って複数レイヤーのイラストにメッシュ変形、まばたき、胸部の呼吸表現、GPUシェーダー効果を加え、ブラウザー上で表示する。ズーム・パン、レイヤー確認、WebM録画、PNG出力機能も説明されている。静止画から動くキャラクターを作るAgent Skillを同梱し、レイヤー計画、物理設定、QA手順を案内する。

## 目的・背景

- PSDやLive2D Cubismを使わず、静止イラストをブラウザーで動かすことを目的としてREADMEで紹介されている。エンジンとAgent Skillが同じリポジトリに含まれる。

## 依存関係

- READMEでは、ブラウザー表示にWebGL2対応のモダンブラウザー、ローカル開発とビルドにNode.js 20以上を挙げている。Agent Skillでキャラクターを新規作成する場合はPython 3.9以上とrequirements.txt記載のパッケージが任意で必要。

## 実行条件

- ローカル起動はリポジトリをcloneし、npm install、npm run devを実行してブラウザーで開く。静的ホスティング向けのビルドはnpm run build。Agent SkillのQA・素材処理スクリプトはWindows、macOS、Linuxが対象とREADMEに記載されている。

対応言語: READMEが明記するStudio UI言語は英語、中国語、日本語。これはUI表示言語の記載であり、Agent Skillや生成機能の自然言語対応範囲は不明。（出典: https://github.com/jeffstudio-dev/Jeff-live2d）
日本語対応: Studio UIは日本語表示に対応するとREADMEに明記されている。Agent Skillの入出力や生成処理の日本語対応はREADME抜粋から確認できない。（出典: https://github.com/jeffstudio-dev/Jeff-live2d）

## 最短手順

- 1. `git clone https://github.com/jeffstudio-dev/Jeff-live2d.git` を実行。2. `cd Jeff-live2d`。3. `npm install`。4. `npm run dev` を実行し、表示されたローカルURLをブラウザーで開く。

## 変更履歴

- 2026-12-27: 初回登録
