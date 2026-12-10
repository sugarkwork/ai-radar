---
name: "Rust Skills"
genre: "coding-agent"
url: "https://github.com/actionbook/rust-skills"
repo: "actionbook/rust-skills"
license: "unknown"
stars: 1717
language: "Shell"
created: "2026-01-17"
updated: "2026-08-23"
forks: 123
open_issues: 22
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 454
archived: false
flags: ["unverified"]
risk_notes: "READMEはClaude Codeのプラグインモードとskills-onlyモードを区別しています。skills-onlyモードではhooksによる自動起動はなく、手動呼び出しが必要です。投稿にある効果は独立検証されていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/meow2149/status/2130928527495311397"]
fetched_at: "2026-12-10T23:43:16.043582+00:00"
---

# Rust Skills

## 出来ること

- 公式READMEはRust開発向けのClaude Codeプラグインとして、Domain → Design → Mechanicsの3層メタ認知フレームワーク、Cargo.tomlの依存関係からの動的なSkills生成、Rustの最新バージョンやcrate情報の取得、FinTech・ML・Cloud-Native・IoT・Embedded・Web・CLI向け拡張を挙げています。README上の機能説明であり、効果の独立検証を示すものではありません。

## 目的・背景

- READMEは、Rustの所有権エラーに対して機械的に.clone()を提案するのではなく、ドメイン上の制約、設計、言語機構の順に考える支援を目的として説明しています。Arc<T>を使う例はREADME内の説明例です。投稿者は設計推論により.clone()の乱用を避けられると述べていますが、その効果は独立に確認されていません。

## 依存関係

- READMEは、完全な機能のための外部ツールとしてactionbookとagent-browserを記載しています。background agentsはagent-browserの実行許可を必要とすると説明しています。導入するモードや機能によって必要条件が異なります。

## 実行条件

- README記載の導入対象はClaude Codeプラグインモード、およびskillsに対応するcoding agent向けのskills-onlyモードです。プラグインモードはhooks、agents、自動メタ認知起動を含み、skills-onlyモードではhooksによる自動起動がなく手動呼び出しになります。READMEはVercel AIなど他のskills対応agentも例示しています。

対応言語: READMEはRust開発支援を対象とするが、利用者が入力・出力に使える自然言語の対応言語は明記していない。（出典: https://github.com/actionbook/rust-skills）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- skills-onlyモードのREADME記載手順は `npx skills add actionbook/rust-skills` です。Claude Codeでプラグインを使う場合は、マーケットプレイス追加後に `/plugin install rust-skills@rust-skills` を実行する手順が記載されています。ここでは手順を記録しており、インストールや実行はしていません。

## 変更履歴

- 2026-12-10: 初回登録
