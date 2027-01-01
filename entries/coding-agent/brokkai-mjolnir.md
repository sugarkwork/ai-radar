---
name: "Mjolnir"
genre: "coding-agent"
url: "https://github.com/BrokkAi/mjolnir"
repo: "BrokkAi/mjolnir"
license: "GPL-3.0"
stars: 147
language: "Go"
created: "2026-05-18"
updated: "2027-01-01"
forks: 17
open_issues: 114
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 343736
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、既定では最近の会話テキストをBrokk運営のプロキシ経由でFastino GLiDEのホスト分類器Jevへ送信する。Settings → Privacyまたはconfig.tomlで無効化できると記載されている。送信対象の詳細はREADME記載のセキュリティページを参照。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2138832622214103122"]
fetched_at: "2027-01-01T12:47:47.512088+00:00"
---

# Mjolnir

## 出来ること

- Mjolnirは、Claude Code、Codex、Kimi Code、Grok Build、Muse Code、OpenCode、DSH、Antigravity向けのターミナルダッシュボード兼バックグラウンドサービス。セッションを端末終了後も継続し、ローカル、コンテナ、SSH先、EC2で実行できるとREADMEに記載。セッションのサブエージェント委任、独立したチェックアウトでの分離、複数アカウントのクォータ表示、共有プロジェクトメモリ、複数リポジトリのプロジェクト管理、ターミナル・デスクトップ・Web UIも挙げられている。

## 目的・背景

- 複数のリポジトリやサブスクリプションを扱う場合や、利用者が離席している間も作業を継続したい場合を想定したツール。これらはREADMEに記載された開発者側の目的・説明であり、独立した実効性評価ではない。

## 依存関係

- README記載の導入方法はLinux/macOS（WindowsではWSL2を使用）のインストールスクリプト、またはnpm。初回起動時に導入済みエージェントを検出し、必要に応じて管理対象エージェントのセットアップを案内するとされる。詳細なプラットフォーム要件と不足する前提条件はインストールガイドおよび `mj doctor` で確認する。

## 実行条件

- READMEではLinux/macOSを案内し、WindowsはWSL2を使用するとしている。セッション実行先はローカルディレクトリ、Docker・Podman・Apple container、SSH接続可能なLinuxホスト、EC2。SSH先はSSH以外の事前セットアップ不要とREADMEに記載。詳細な要件は公式インストールガイドを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、プロジェクトディレクトリで `mj` を起動し、初回検出後に `ctrl+b c` でセッションを作成、エージェントと実行先を選ぶ。別マシンを使う場合はTargetsペインの「Add machine」に `user@host` 形式のSSH接続先を入力する。

## 変更履歴

- 2027-01-01: 初回登録
