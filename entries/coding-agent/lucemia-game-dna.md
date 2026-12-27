---
name: "Game DNA"
genre: "coding-agent"
url: "https://github.com/lucemia/game-dna"
repo: "lucemia/game-dna"
license: "MIT"
stars: 65
language: "HTML"
created: "2026-11-24"
updated: "2026-12-18"
forks: 5
open_issues: 1
commits_30d: 25
commit_cadence: "daily"
commits_90d: 42
size_kb: 156766
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131690527003128078"]
fetched_at: "2026-12-27T10:35:08.877821+00:00"
---

# Game DNA

## 出来ること

- READMEによると、100以上のゲーム要素をコーディングエージェントで既存のブラウザーゲームへ組み込める。各要素には、依存関係のない小さなJavaScriptモジュール、統合先や変更箇所・注意点を説明するプロンプト、プレイ可能なデモが用意されている。要素はゲームの手触り、演出、UI、音、ライティングなどの追加機能と、エージェントが拡張するスターターゲームに分かれる。サイトのBasketは複数要素の組み合わせを確認し、統合プロンプトとモジュールZIPを作成するとREADMEに記載されている。これらの説明とテスト・デモの主張はREADME記載に基づき、独立した動作確認ではない。

## 目的・背景

- READMEでは、短い指示だけでエージェントに機能追加を頼むと、HUDとの重なりや既存機能の破損などが起こり得るとしている。モジュール、統合プロンプト、自己チェックと目視可能な受け入れチェックを要素ごとに用意し、実装時の推測を減らすことを目的としている。

## 依存関係

- READMEでは各要素のJavaScriptモジュールを依存関係なしと説明している。スキルの導入例は `npx skills add https://game-dna.pages.dev`。GitHubからの導入例は `npx skills add lucemia/game-dna` で、READMEはリポジトリ全体をcloneすると説明している。

## 実行条件

- READMEはClaude Code、Codex、Cursorおよび「most other coding agents」での利用を案内している。利用には対象ゲームのフォルダーでエージェントに要素の追加を依頼する手順が示されている。READMEに個別のOSやNode.jsのバージョン条件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、(1) ギャラリーから要素を選ぶ、(2) デモを確認する、(3) ゲームのフォルダーでエージェントに一文で追加を依頼する、の順。例として、`damage-pop` の `prompt.md` と `module` を参照するよう指定する文面が掲載されている。導入する場合は `npx skills add https://game-dna.pages.dev` も案内されている。

## 変更履歴

- 2026-12-27: 初回登録
