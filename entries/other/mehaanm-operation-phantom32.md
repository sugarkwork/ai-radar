---
name: "Phantom32"
genre: "other"
url: "https://github.com/MehaanM/Operation-Phantom32"
repo: "MehaanM/Operation-Phantom32"
license: "MIT"
stars: 660
language: "C"
created: "2026-11-14"
updated: "2026-12-26"
forks: 130
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4731
archived: false
flags: ["malicious", "unverified"]
risk_notes: "READMEにWi-Fi deauth、evil twin、各種フラッド、信号送信・再送信、RFID複製など、妨害や不正利用に転用可能な機能が列挙されている。READMEは許可を得た利用に限定するよう記載。 READMEはWi-Fi deauth、evil twin、BLE spoofing、信号の再送信、カード複製などの機能を主張している。許可を得た機器・ネットワークに限る旨もREADMEにある。各機能の実機動作や安全性は独立確認していない。提供されたREADME本文はハードウェア欄の途中で終わっており、具体的なビルド・導入手順は確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2132570069095899578"]
fetched_at: "2026-12-26T15:18:10.934847+00:00"
---

# Phantom32

## 出来ること

- READMEは、ESP32上で動作し本体が配信するWebダッシュボードから操作するファームウェアとして紹介している。Wi-Fi/BLEのツール、受動的な異常検知、PCAP取得、対応ボード向けの画面操作などを列挙。PSRAM搭載ボード限定とされる機能もある。これらはREADME上の説明であり、独立した実機確認ではない。

## 目的・背景

- 作者は、複数のESP32向けファームウェアを切り替える手間を減らすため、複数の機能をまとめたと説明している。READMEは、専門的な監査ツールの代替ではなく、所有ネットワーク等で使う携帯向けツールと位置付けている。

## 依存関係

- READMEのバッジにはPlatformIO 6.2.0とある。機能によってCC1101、PN532、IR部品、SDカード等の追加ハードウェアが必要と説明されている。

## 実行条件

- READMEは4MB flashのESP32ボードを対象とし、16ボードでCIビルドしたと記載。一部機能はPSRAM搭載ボードに限定される。提供されたREADME本文が途中で切れているため、完全なビルド条件や導入手順は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提供されたREADME本文では、具体的なビルド・書き込み手順を確認できない。

## 変更履歴

- 2026-12-26: 初回登録
