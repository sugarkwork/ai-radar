---
name: "Qotion"
genre: "other"
url: "https://github.com/fastestdevalive/qotion"
repo: "fastestdevalive/qotion"
license: "MIT"
stars: 291
language: "TypeScript"
created: "2026-12-23"
updated: "2026-12-30"
forks: 56
open_issues: 10
commits_30d: 27
commit_cadence: "daily"
commits_90d: 27
size_kb: 5802
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/RoundtableSpace/status/2138775962582233525"]
fetched_at: "2027-01-01T14:55:56.719704+00:00"
---

# Qotion

## 出来ること

- 公式READMEによると、ページのリアルタイム共同編集、テーブル・ボード・カレンダー・リスト形式のデータベース、コメント、チームスペース、テンプレート、オフライン編集に対応する。MCPサーバーを内蔵し、許可したワークスペースでエージェントが検索・閲覧・作成・編集できる。

## 目的・背景

- 自分のPCまたはサーバーで動かす、ドキュメント・データベース・チーム議論用のワークスペースとして説明されている。Claude、Cursorなどのエージェントも同じページを利用できる。

## 依存関係

- READMEのQuick startではDocker with Composeが必要。構成説明ではPostgresを使用し、アプリは単一コンテナとして説明されている。

## 実行条件

- README記載の起動手順は、Docker Composeでアプリを起動し、初回に表示されるリンクをChromeまたはFirefoxで開いてアカウントを作成する。READMEはセルフホスト構成を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick startに従い、`mkdir qotion && cd qotion`で作業ディレクトリを作成し、GitHub Releasesから`compose.yaml`を取得する。案内されたDockerコマンドで環境設定ファイルを作成し、`docker compose up -d --wait`で起動する。`docker compose logs app | grep /setup`で初回アカウント作成リンクを確認し、ChromeまたはFirefoxで開く。

## 変更履歴

- 2027-01-01: 初回登録
