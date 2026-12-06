---
name: "line-art-animation"
genre: "coding-agent"
url: "https://github.com/JDhruv14/line-art-animation"
repo: "JDhruv14/line-art-animation"
license: "MIT"
stars: 1544
forks: 208
open_issues: 1
size_kb: 7327
language: "TypeScript"
created: "2026-11-10"
updated: "2026-11-28"
archived: false
commits_30d: 7
commits_90d: 7
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/eluchocha/status/2129525200978907497"]
fetched_at: "2026-12-06T13:42:01.851868+00:00"
---

# line-art-animation

## 出来ること

- 公式READMEによると、SVGで線画の人物や場面を描画し、歩行・走行、ばねや振り子、風、時間帯による配色などを組み合わせられます。エージェント用スキルとMCPサーバー、歩行者と村の作例、参照動画の分析スクリプト、動画キャプチャ手順も含まれます。

## 目的・背景

- 線画の人物や場面を動かすためのエージェント用プラグインとTypeScriptライブラリです。READMEは、描画がライブSVGで行われ、拡大しても鮮明でポインターに反応すると説明しています。

## 依存関係

- スキルとMCPサーバーはnpm installなしで利用できるとREADMEに記載されています。作例のプレビューにはnpm依存関係、キャプチャにはChromeまたはChromium、動画エンコードとクリップ分析にはFFmpegが必要です。

## 実行条件

- プラグイン導入と作例の実行にはNode.js 22.18以上が必要です。クライアント別の導入手順はREADMEを参照してください。ビルド、キャプチャ、クリップ分析は書き込み可能なプロジェクトまたはチェックアウト内で実行するよう記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをチェックアウトし、利用するエージェントに応じてREADMEの導入コマンドを実行します。例としてCodexでは、リポジトリのルートから `codex plugin marketplace add "$PWD"`、続けて `codex plugin add line-art-animation@line-art-animation-kit` を実行します。その後、新しいセッションで線画アニメーションを依頼します。作例を動かす場合はREADMEの「Run the examples」に従い、`npm install` と `npm run dev` を実行します。

## 変更履歴

- 2026-12-06: 初回登録
