---
name: "Claude-Guardian"
genre: "coding-agent"
url: "https://github.com/Claude-Guardian/Claude-Guardian"
repo: "Claude-Guardian/Claude-Guardian"
license: "GPL-3.0"
stars: 2565
language: "Python"
created: "2026-10-15"
updated: "2026-12-16"
forks: 284
open_issues: 8
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 100
size_kb: 49645
archived: false
flags: ["low-quality", "unverified"]
risk_notes: "READMEの広告欄はAdsPowerについて「有效降低封号风险」（アカウント停止リスクを効果的に下げる）と効果を主張しているが、このREADME内に独立した根拠は示されていない。 READMEにはアカウントのリスク低減や各種環境での実測・検証に関する作者の説明があるが、独立した検証結果は確認していない。パートナー広告と割引・紹介リンクを含む。READMEは購入前に公式ページを確認するよう案内している。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/bkdgiffug/status/2123348056812728375"]
fetched_at: "2026-12-24T23:14:14.186262+00:00"
---

# Claude-Guardian

## 出来ること

- READMEでは、Agentが参照資料とスクリプトを使い、ネットワーク出口やDNS、IPv4/IPv6、ファイアウォールを含む利用環境の確認・準備を支援すると説明している。Mac、Windows、VM、VPSの経路案内、403/429/529エラーや資格情報の診断、SSH転送やBBRの調整手順も案内する。これらはREADME記載の機能説明であり、独立した動作検証結果ではない。

## 目的・背景

- Claudeを使う前の環境準備、アカウントや利用ペースの案内、固定出口IPと実行環境の設定をAgentと段階的に進めるためのSkill。READMEでは、支払い・登録・ログイン・KYCは利用者本人が行い、準備中はClaudeのサービスへ接触しない方針を掲げている。

## 依存関係

- READMEによると、Skills対応のCodexとPython 3.10以降が必要。プロジェクトは依存関係を自動インストールせず、静的YAML機能の一部ではPyYAMLを任意で利用する。

## 実行条件

- READMEはmacOS、Windows、Ubuntu 24.04、Omarchy/Arch Linuxの案内を掲載している。macOS/Linuxではリポジトリを取得し、`skills/claude-guardian`を`~/.codex/skills/claude-guardian`へコピーする。Windowsでは同ディレクトリを`%USERPROFILE%\.codex\skills\claude-guardian`へコピーする手順。既存Skillがある場合は先に確認・バックアップするよう記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、リポジトリを取得し、`skills/claude-guardian`をCodexのSkillディレクトリへコピーする。その後、会話で`$claude-guardian`を呼び出し、利用OSと目的を伝える。READMEは、経路選択、ネットワーク資源の説明、確認範囲の合意、環境確認、操作ごとの承認という流れを示している。

## 変更履歴

- 2026-12-24: 初回登録
