---
name: "MuseConnect"
genre: "agent-framework"
url: "https://github.com/znc15/MuseConnect"
repo: "znc15/MuseConnect"
license: "MIT"
stars: 95
language: "Python"
created: "2026-12-08"
updated: "2026-12-25"
forks: 24
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 5086
archived: false
flags: ["unverified"]
risk_notes: "READMEはMuseConnectがmuse.aiへ非公式プロトコルで接続し、個人の自托管利用に限ると記載。公開時は強力なADMIN_TOKENとHTTPS/WSSを設定するよう案内している。投稿にあるメール確認、予定管理、リマインダー、資料検索、深度調査、文書生成の各機能がどの条件で利用可能かは、添付READMEだけでは確認できない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/awe0_io/status/2130225004839379031"]
fetched_at: "2027-01-02T01:37:01.511612+00:00"
---

# MuseConnect

## 出来ること

- Meta Museを複数のIM、Web群聊、互換API、IDEへ接続する自托管ゲートウェイ。READMEはQQ OneBot v11、Telegramなど11のIMプラットフォーム、OpenAI/Anthropic互換API、ACP v1 IDE連携を記載。画像・ファイルの送受信、OpenAI互換STT、複数のTTSも掲げる。投稿が述べるメール確認、予定管理、リマインダー、資料検索、深度調査、文書生成は、添付READMEでは具体的な対応条件を確認できない。

## 目的・背景

- READMEの説明では、複数アカウントのMuseをIMやWeb群聊、互換API、IDEから利用できるようにする自托管のマルチプラットフォームゲートウェイ。

## 依存関係

- 技術スタックとしてPython 3.11+、FastAPI、muse-cli、SQLite、React 19、Vite、Tailwind CSS、Radix UIを記載。本機実行ではuv、Node.js 22+、ChromeまたはEdgeが必要。

## 実行条件

- READMEは個人の自托管利用に限ると記載。LinuxではDocker Composeによる導入手順があり、本機実行にはuv、Node.js 22+、ChromeまたはEdgeを案内。公開時は強力なADMIN_TOKENとHTTPS/WSSを設定するよう注意している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- LinuxではREADME記載のinstall.shを使うか、リポジトリをcloneして.env.exampleから.envを作成し、ADMIN_TOKENを強いランダム値に変更してdocker compose up -dを実行する。本機実行はwebでnpm ciとnpm run buildを行い、uv run --locked muse-connect run --host 127.0.0.1を実行する。

## 変更履歴

- 2027-01-02: 初回登録
