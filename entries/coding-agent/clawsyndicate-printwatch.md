---
name: "PrintWatch"
genre: "coding-agent"
url: "https://github.com/clawsyndicate/printwatch"
repo: "clawsyndicate/printwatch"
license: "unknown"
stars: 3
language: "Python"
created: "2026-11-06"
updated: "2026-11-17"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 21
size_kb: 151
archived: false
flags: ["unverified"]
risk_notes: "記載された対応機種・機能・安全動作はREADMEの説明に基づき、独立した動作確認はしていない。READMEはMITと記載する一方、取得済みGitHub API情報のlicenseはunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2123989819248328912"]
fetched_at: "2026-12-26T09:12:13.917803+00:00"
---

# PrintWatch

## 出来ること

- READMEによると、Hermes AgentからLAN経由でAnycubic KobraのLAN Mode、Bambu Lab X1/P1/A1系、Klipper/Moonraker対応プリンターの状態確認、ファイル一覧・送信、印刷開始、停止・一時停止・再開、カメラスナップショット取得を行う。STL/3MF/OBJをエージェントホスト上のPrusaSlicerでスライスする機能と、LANプリンターの状態変化を通知するwatcherも説明されている。対応機種や各機能はREADME記載で、独立検証済みではない。

## 目的・背景

- READMEでは、メーカーのクラウドアカウントに依存せず、ローカルネットワーク上でプリンターを操作するHermes Agentプラグインとして紹介されている。

## 依存関係

- README記載の依存パッケージはPython 3.10以上、paho-mqtt、requests、cryptography。スライス機能にはエージェントホスト上のprusa-slicerが必要とされ、READMEは例として `apt install prusa-slicer` を示す。

## 実行条件

- READMEによると、プリンターはローカルネットワークから到達できる必要がある。Bambu接続にはhost、serial、LAN access codeが必要と記載。印刷・アップロード・一時停止・再開・キャンセルはHermesの人間承認ゲートを通り、人間がいない場合は拒否する設計と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストールコマンドは `hermes plugins install <this-repo>`。スライス機能を使う場合は、別途ホストにPrusaSlicerを用意する。READMEの手順・機能は独立検証していない。

## 変更履歴

- 2026-12-26: 初回登録
