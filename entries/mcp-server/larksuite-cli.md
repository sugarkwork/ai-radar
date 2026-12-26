---
name: "lark-cli"
genre: "mcp-server"
url: "https://github.com/larksuite/cli"
repo: "larksuite/cli"
license: "MIT"
stars: 18493
language: "Go"
created: "2026-03-25"
updated: "2026-12-25"
forks: 1350
open_issues: 761
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 41
size_kb: 148053
archived: false
flags: ["unverified"]
risk_notes: "README内でSkills数が「24 structured Skills」と「26 AI Agent Skills」の両方で記載されており、数が一致しない。READMEには、AI Agent利用時のコマンドが実Agentでテスト済みとの作者説明があるが、独立した動作確認ではない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2132806627656929573"]
fetched_at: "2026-12-26T09:36:57.203876+00:00"
---

# lark-cli

## 出来ること

- Lark/FeishuのCLIとして、カレンダー、メッセージ、ドキュメント、Drive、Base、Sheets、Slides、タスク、Wiki、連絡先、メール、会議、勤怠、承認、OKRなどの操作機能をREADMEに掲載。コマンド体系は、人間・Agent向けショートカット、プラットフォームと同期するAPIコマンド、全範囲を扱うraw APIの3層。READMEでは200以上のコマンドとAI Agent Skillsを案内している。Skills数は同じREADME内で24と26の両方が記載されている。

## 目的・背景

- 人間とAI AgentからLark/Feishuの業務機能をCLI経由で扱うための公式ツール。READMEは入力インジェクション対策、端末出力のサニタイズ、OS標準キーチェーンでの認証情報保存を特徴として説明している。

## 依存関係

- npm/npxを使うインストールにはNode.jsが必要。ソースからビルドする場合はGo 1.23以上とPython 3が必要とREADMEに記載。

## 実行条件

- READMEのクイックスタートは `npx @larksuite/cli@latest install` で導入し、`lark-cli config init`、`lark-cli auth login --recommend` の順に設定・ログインする手順。AI Agent向けの例では `lark-cli config init --new`、ログイン、`lark-cli auth status` による確認を案内している。認証設定とログインにはブラウザーで利用者が操作する手順が含まれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入例は `npx @larksuite/cli@latest install`。その後、アプリ認証情報を `lark-cli config init` で設定し、`lark-cli auth login --recommend` でログイン、例として `lark-cli calendar +agenda` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
