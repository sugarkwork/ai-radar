---
name: "Bot HQ"
genre: "agent-framework"
url: "https://github.com/nickvasilescu/bot-hq"
repo: "nickvasilescu/bot-hq"
license: "MIT"
stars: 398
language: "TypeScript"
created: "2026-11-11"
updated: "2026-11-21"
forks: 169
open_issues: 3
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 17
size_kb: 2038
archived: false
flags: ["unverified"]
risk_notes: "実用性・再現性は独立確認していない。README記載の導入にはOrgo上のLinuxコンピューター、Hermes、Node.js 22以上、Googleサインイン設定、および設定に応じたxAI・Composio等の認証情報が必要。README記載の仕様・機能は作者側の説明であり、独立実測ではない。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/GitTrend0x/status/2121815476053402023"]
fetched_at: "2026-12-17T10:15:41.177652+00:00"
---

# Bot HQ

## 出来ること

- READMEによると、Hermes Agentを使うボットチームをチャットで操作し、各ボット専用の画面を共有コンピューター上に用意して、作業の閲覧やマウス・キーボード操作を行える。ボット間メッセージ、定期タスク、音声会話、X検索、接続アプリ、タスク一覧、生成ファイルのライブラリも説明されている。接続アプリの操作は、チャット内カードで承認する設定とされる。これらはREADME上の説明で、独立実測ではない。

## 目的・背景

- READMEでは、既存のHermes Agentを基盤に、ボットごとの画面、アプリ連携、会話、スケジュール実行などをまとめて扱う独立のボット層として説明している。Hermes DesktopのBot Modeとは別実装であり、Bot HQで作成したボットは同DesktopのBotsタブには表示されないと記載されている。

## 依存関係

- README記載の構成要素はNode.js、Hono、SQLite、Hermes Agent、Orgo、Composio、xAI。音声・X検索にはxAI、接続アプリにはComposioを使用する説明がある。

## 実行条件

- READMEのバッジはNode.js 22以上を示す。導入先はHermesと同じOrgo Linuxコンピューター。インストール手順ではGoogleサインイン用設定が案内され、KEYS_FILEにはXAI_API_KEYとCOMPOSIO_API_KEY（Hermes側にORGO_API_KEYがない場合はそれも）を記載する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Install on the computer」に従う場合、手元の環境で `npm ci && scripts/pack.sh hq-app.tgz` を実行し、生成物と `scripts/install-on-computer.sh` をOrgoコンピューターへコピーする。Orgoでポート8787の公開URLを作成し、コンピューター上でrootとして `PUBLIC_URL`、`ORGO_COMPUTER_ID`、`ALLOWED_EMAILS`、`OWNER_EMAIL`、`KEYS_FILE` 等を指定してインストールスクリプトを実行する。続けて `python3 /opt/hq/app/scripts/add-hq-to-hermes.py` でHermesにMCPツール設定を追加し、公開URLからGoogleサインインする。具体的な設定値と任意条件はREADMEを参照。

## 変更履歴

- 2026-12-17: 初回登録
