---
name: "OPC Skills"
genre: "coding-agent"
url: "https://github.com/ReScienceLab/opc-skills"
repo: "ReScienceLab/opc-skills"
license: "Apache-2.0"
stars: 1965
language: "Python"
created: "2026-01-17"
updated: "2026-12-26"
forks: 177
open_issues: 22
commits_30d: 27
commit_cadence: "daily"
commits_90d: 94
size_kb: 14973
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: READMEのライセンスバッジはMITと表示する一方、README本文のLicense節はApache 2.0としている。 README内でライセンス表記が食い違う。バッジはMIT、本文はApache 2.0としており、適用ライセンスをREADMEだけでは確定できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124624212107386973"]
fetched_at: "2026-12-27T04:54:34.436021+00:00"
---

# OPC Skills

## 出来ること

- READMEでは、SEO・GEO最適化、Reddit・X・GitHubでの需要調査、ドメイン探索、AIによるロゴ・バナー作成、RedditやXの検索・取得、Product Hunt検索、セッション知識の整理など10種類のSkillを掲載。Claude Code、Cursor、Codexなど16以上のAIエージェントで利用できると説明している。

## 目的・背景

- 個人開発者、インディーハッカー、一人会社向けに、運営や調査などの作業をAIエージェント用Skillとして提供するリポジトリ。READMEはSkillを、専門タスク向けにエージェントが読み込む指示・スクリプト・リソースのフォルダとして説明している。

## 依存関係

- READMEによると、domain-hunterはtwitterとreddit、logo-creatorとbanner-creatorはnanobananaに依存する。これらのSkillを使う場合は依存Skillもインストールする手順が掲載されている。

## 実行条件

- README記載の導入方法は、Claude CodeのPlugin Marketplace経由、または`npx skills add ReScienceLab/opc-skills`を使うUniversal Installation。特定Skillのみの追加や特定エージェントへの追加例もある。個別Skillの外部サービス要件や認証条件は、このREADMEの記載だけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、全Skillを追加するには`npx skills add ReScienceLab/opc-skills`、個別Skillなら`npx skills add ReScienceLab/opc-skills --skill reddit`を実行する。Claude Codeでは`/plugin marketplace add ReScienceLab/opc-skills`の後に`/plugin install`でSkillを追加する方法も記載されている。

## 変更履歴

- 2026-12-27: 初回登録
