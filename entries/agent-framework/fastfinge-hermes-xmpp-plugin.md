---
name: "Hermes XMPP/Jabber plugin"
genre: "agent-framework"
url: "https://github.com/fastfinge/hermes-xmpp-plugin"
repo: "fastfinge/hermes-xmpp-plugin"
license: "MIT"
stars: 19
language: "Python"
created: "2026-05-31"
updated: "2026-12-08"
forks: 8
open_issues: 0
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 25
size_kb: 339
archived: false
flags: ["unverified"]
risk_notes: "READMEでは対応するHermes Agentのバージョン範囲が明記されていない。OMEMOは追加パッケージがある場合のみ有効で、ない場合はTLS接続のみになると説明されている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130512820752031817"]
fetched_at: "2026-12-28T23:18:35.762294+00:00"
---

# Hermes XMPP/Jabber plugin

## 出来ること

- Hermes Agentに第三者製XMPP/Jabberプラットフォーム接続を追加する。READMEには1対1チャット、MUCグループルーム、STARTTLS、入力中表示、HTTPファイルアップロード、データフォーム、アドホックコマンド、メッセージ装飾、スレッド返信、リアクション、OMEMO、任意の音声通話、cronとsend_messageからの配信が記載されている。OMEMOが有効な場合もMUCルームは暗号化されない。

## 目的・背景

- 作者は、Hermes Agent本体へのXMPP関連PRが取り込まれるのを待たずに、セルフホスト環境で使える任意のユーザープラグインとしてまとめたと説明している。READMEは上流PR由来のコードについてクレジットを記載している。

## 依存関係

- READMEの導入手順では、Hermesのプロファイル環境にプラグインを配置し、requirements.txtの依存関係を対象のPython環境へインストールする。OMEMOにはslixmpp-omemoとomemoが必要。管理対象のHermes環境では、READMEは対応するプラグイン管理手段を使うよう案内している。

## 実行条件

- XMPPサーバー上に既存のボットアカウントが必要。プロファイルの.envまたはconfig.yamlでJID、パスワード、許可ユーザーなどを設定し、ゲートウェイを再起動する。READMEではTLS接続を必須とし、OMEMO利用時は追加パッケージの有無に依存すると説明している。対応Hermes Agentバージョンの範囲はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、対象プロファイルのpluginsディレクトリへリポジトリを配置し、対象のHermes Python環境へrequirements.txtをインストール、plugins.enabledにhermes-xmpp-pluginを設定する流れ。次に.envへXMPP_JID、XMPP_PASSWORD、XMPP_ALLOWED_USERSを設定してゲートウェイを再起動し、許可済みJIDからボットへ接続する。

## 変更履歴

- 2026-12-28: 初回登録
