---
name: "TG-Persona"
genre: "agent-framework"
url: "https://github.com/MakkaPakka518/TG-Persona"
repo: "MakkaPakka518/TG-Persona"
license: "AGPL-3.0"
stars: 88
language: "Python"
created: "2026-10-27"
updated: "2026-12-26"
forks: 44
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 26490
archived: false
flags: ["unverified"]
risk_notes: "機能・効果はREADMEの記述に基づき、実用性や再現性は独立確認していません。Telegram等の各サービス規約と利用許可を確認してください。READMEではPython 3.11とDocker対応を明記していますが、依存関係の詳細はここで確認できた範囲に含まれていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/fhwofjow51260/status/2137183719169691723"]
fetched_at: "2026-12-27T20:52:49.546832+00:00"
---

# TG-Persona

## 出来ること

- READMEによると、Telegram個人アカウントでのAIチャット、キーワード自動返信、群聊总结、签到、抢红包、Emby/Jellyfin視聴タスク、複数アカウント管理などをWebパネルから設定できます。AIチャットについては人格・複数タスク・APIローテーション・会話記憶・Token上限などが記載されています。機能の実用性は独立確認していません。

## 目的・背景

- Telegram個人アカウントを自動化する分身として説明されています。READMEは、群内会話、キーワード応答、签到や視聴タスクなどを一つのWebパネルで設定する用途を掲げています。

## 依存関係

- READMEの手動systemd手順はPython 3とvenvを使い、`requirements.txt`から依存パッケージを導入します。Python 3.11のバッジがあり、Dockerにも対応すると記載されています。個々の依存パッケージの詳細は提示されたREADME本文から確認できません。

## 実行条件

- READMEはsystemd方式についてDebian/UbuntuのVPSを案内し、Docker方式には稼働中のDockerを要求しています。arm64でも両方式が動作し、MiniApp签到には案内に従ったChrome依存関係の追加が必要と記載されています。Dockerとsystemdは同時に導入しないよう注意があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のsystemd手順: `git clone https://github.com/MakkaPakka518/TG-Persona.git /opt/tg-persona`、`cd /opt/tg-persona`、`sudo ./install.sh`。Docker手順はREADME掲載の`docker/install.sh`をsudoで実行する方式です。いずれも実行はしていません。

## 変更履歴

- 2026-12-27: 初回登録
