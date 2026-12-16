---
name: "Airgorah"
genre: "other"
url: "https://github.com/martin-olivier/airgorah"
repo: "martin-olivier/airgorah"
license: "MIT"
stars: 7819
language: "Rust"
created: "2022-09-30"
updated: "2026-12-14"
forks: 1174
open_issues: 18
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 38
size_kb: 3127
archived: false
flags: ["unverified"]
risk_notes: "READMEは所有するネットワークのテストを目的としており、所有していないネットワークへの攻撃は多くの国で違法と説明している。具体的なインストール・使用手順はREADMEから確認できない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/RoundtableSpace/status/2121690882818658710"]
fetched_at: "2026-12-16T05:40:09.307575+00:00"
---

# Airgorah

## 出来ること

- 公式READMEは、近隣WiFi通信のキャプチャ、アクセスポイントに接続中のクライアントの検出、deauthentication攻撃、ハンドシェイクとPMKIDの取得、アクセスポイントのパスワード解析を機能として挙げています。READMEの記述であり、独立した実測結果ではありません。

## 目的・背景

- READMEは、所有するネットワークのテストと弱点の発見を目的とするソフトウェアと説明しています。所有していないネットワークへの攻撃は多くの国で違法であるとも記載しています。

## 依存関係

- GUIにGTK4を使用します。特権操作にはpolkit経由でairgorah-agentを起動し、認証を求めるとREADMEにあります。

## 実行条件

- Linux専用です。GUIは通常ユーザーとして動作し、X11とWaylandの両方で動作するとREADMEに記載されています。monitor modeとpacket injectionに対応した無線ネットワークカードが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README本文には具体的なインストール・操作手順はありません。インストールと使用方法について、それぞれ公式WikiのInstallationとUsageを参照するよう案内しています。

## 変更履歴

- 2026-12-16: 初回登録
