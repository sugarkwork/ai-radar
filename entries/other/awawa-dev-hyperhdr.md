---
name: "HyperHDR"
genre: "other"
url: "https://github.com/awawa-dev/HyperHDR"
repo: "awawa-dev/HyperHDR"
license: "MIT"
stars: 2398
language: "C++"
created: "2020-08-01"
updated: "2026-12-20"
forks: 247
open_issues: 43
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 20
size_kb: 66135
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2132434174992699444"]
fetched_at: "2026-12-26T19:04:05.755681+00:00"
---

# HyperHDR

## 出来ること

- テレビや音楽環境の映像・音声ストリームをリアルタイム解析し、LED照明向けの色を生成する。USBキャプチャ機器やPCの画面キャプチャに対応し、音声スペクトラム可視化、MQTT、Home Assistant、zigbee2mqttとの連携、HDR/SDRのトーンマッピングなどをREADMEで案内している。

## 目的・背景

- テレビや音楽セットアップに連動するアンビエント照明を実現するオープンソースソフトウェア。READMEは高精度な映像処理や色変換を設計上の特徴として説明しているが、記載された性能・画質効果は独立に検証されていない。

## 依存関係

- READMEは「no heavy dependencies (e.g. no Python or Java)」と説明している。ビルドシステムはCMakeと記載されている。詳細なビルド依存関係はこのREADME抜粋からは確認できない。

## 実行条件

- README記載の対応OSはWindows、macOS（x64/arm64）、Linux（x64/ARM、Raspberry Piを含む）。USB grabber、DirectX画面キャプチャ（Windows 10/11）、PipeWire/Portal（Linux/Wayland）など、機能によって対応環境が異なる。Dolby Visionは対応ハードウェアでのLLDVに限ると記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubの公式ReleasesまたはREADME記載の公式Linux repositoryから対象環境向けの配布物を選ぶ。導入後の設定や接続手順はREADMEから確認できないため、READMEのDocumentationリンク先Wikiを参照する。

## 変更履歴

- 2026-12-26: 初回登録
