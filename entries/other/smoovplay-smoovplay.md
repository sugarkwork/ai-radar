---
name: "SmoovPlay"
genre: "other"
url: "https://github.com/smoovplay/smoovplay"
flags: ["unverified"]
risk_notes: "READMEはearly releaseと明記。実機での動作・性能は開発者、協力者、利用者の報告に基づく範囲があり、独立した実測ではない。AMD/Intel、キャプチャカード、HDR、Xbox等はExperimentalと記載されている。"
repo: "smoovplay/smoovplay"
stars: 420
forks: 33
open_issues: 16
size_kb: 4751
language: "Python"
created: "2026-11-15"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 37
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RoundtableSpace/status/2123291429086896159"]
fetched_at: "2026-12-24T19:15:23.384745+00:00"
---

# SmoovPlay

## 出来ること

- コンソールからPCへ送られる映像に対して、RIFEで中間フレームを生成し、30 fpsの映像を60、90、最大120 fpsで表示する機能を提供するとREADMEは説明している。AMD FSR 1またはExperimentalのNVIDIA RTX Video Super Resolutionによる拡大・鮮明化にも対応。PS5のRemote Playが推奨経路で、キャプチャカードやXboxアプリ経由はExperimental。

## 目的・背景

- コンソール側にソフトを入れず、PCのGPUで映像をリアルタイム処理して滑らかな表示を目指す。READMEでは、PS5 Remote Play、キャプチャカード、PC上のゲーム配信アプリからの映像取得を挙げている。

## 依存関係

- PS5 Remote Play経由ではオープンソースのchiaki-ngを使用するとREADMEに記載。フレーム生成にはRIFE、拡大・鮮明化にはAMD FSR 1またはExperimentalのNVIDIA RTX Video Super Resolutionを使用する。

## 実行条件

- Windows 10または11（64-bit）、メモリ8 GB、セットアップ時に空き容量12 GBが必要。README記載の推奨GPUはNVIDIA GeForce RTX 30/40/50シリーズ。AMD RadeonとIntel ArcはExperimental。PS5のRemote Play利用時は家庭内ネットワークが必要で、有線または5/6 GHz Wi-Fiを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式ReleasesからSmoovPlay-Setup.exeを取得して実行する。セットアップがPCを確認し、必要なAIランタイムを公式ソースからダウンロードして設定を補助するとREADMEに記載。続いてコンソール接続を設定する。READMEによればセットアップは10〜20分で、管理者権限を要求しない。

## 変更履歴

- 2026-12-24: 初回登録
