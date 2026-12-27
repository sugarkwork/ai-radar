---
name: "Orca & Mirasim Plugin Suite"
genre: "agent-framework"
url: "https://github.com/WoYun520/orca-mira-plugins"
repo: "WoYun520/orca-mira-plugins"
license: "MIT"
stars: 56
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-27"
forks: 6
open_issues: 4
commits_30d: 64
commit_cadence: "daily"
commits_90d: 64
size_kb: 2526
archived: false
flags: ["unverified"]
risk_notes: "READMEの機能・性能説明は配布者による記述で、独立した動作・性能検証は確認していない。Mirasim版の一括インストール手順は4プラグインを対象としており、6種類すべてに対応するとはREADMEに記載されていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/xueyu1125/status/2131343243237322807"]
fetched_at: "2026-12-27T18:25:05.403219+00:00"
---

# Orca & Mirasim Plugin Suite

## 出来ること

- READMEではOrcaとMirasim向けの6種類のプラグインを紹介している。Grok Bot、成果物プレビュー台、Museブラウザー連携、ディスク清掃台、微信 Bot、Craft Flowを収録。機能として、AIワークベンチ連携、ブラウザー操作、微信との文字・画像・ファイル送受信、画像・動画・HTML等のプレビュー、ローカルファイル清掃、Google Flow連携などを配布者が説明している。各プラグインは非公式のコミュニティ開発物とREADMEに明記されている。

## 目的・背景

- OrcaとMirasimで利用できるプラグインを一つのリポジトリにまとめ、各プラットフォームから導入できるようにする構成。Orca用のカタログと、Mirasim用のインストーラーを含む。

## 依存関係

- README記載のMirasim版は、MirasimデスクトップアプリとNode.js 20以上が必要。各プラグイン固有の依存条件はREADMEだけでは網羅されていない。

## 実行条件

- Orca版はOrca CLIでカタログを追加し、プラグインを個別にインストールする手順を掲載。Mirasim版はシェルからインストーラーを実行する手順を掲載し、MirasimデスクトップアプリとNode.js 20以上を必要条件としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Orcaでは `orca plugin catalog add WoYun520/orca-mira-plugins` でカタログを追加し、続けて `orca plugin install <plugin-id>` で必要なプラグインを導入する。MirasimではREADME掲載の `mirasim/install.sh` を実行する。READMEは一括インストール対象を4プラグインとしている。

## 変更履歴

- 2026-12-27: 初回登録
