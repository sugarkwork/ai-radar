---
name: "NVIDIAが小型AIスパコンDGX Sparkを4台つなげてメモリ容量512GBを実現する「DGX Spark Developer Kit」を発表、最大700Bのモデルを実行可能"
genre: "article"
url: "https://gigazine.net/news/20261117-dgx-spark-developer-kit/"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "GIGAZINEはストレージ容量を20TBと記載しているが、NVIDIA公式発表は4台合計16TBのNVMeとしている。700Bモデルの実行はNVFP4を用いるという条件付きで、実行速度やコンテキスト長は公式発表に記載がない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:47:53.081180+00:00"
---

# NVIDIAが小型AIスパコンDGX Sparkを4台つなげてメモリ容量512GBを実現する「DGX Spark Developer Kit」を発表、最大700Bのモデルを実行可能

## テーマ

- DGX Sparkを最大4台接続し、ローカルで大規模AIモデルや科学計算を扱うNVIDIA DGX Spark HPC Developer Kitの発表。

## 著者の主張

- GIGAZINEは4台を接続した構成で512GBのメモリを利用でき、DeepSeek-V4.1など最大7000億パラメーターのモデルをローカル実行できると紹介している。

## 裏取り・注意点

- NVIDIAはConnectX-7によるリング接続、ネットワークスイッチ不要、4台合計512GBのメモリと16TBのNVMeストレージを説明している。最大700Bのモデル配備にはNVFP4を使用する。HPC SDKの導入手順書は発表時点で公開予定とされていた。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- GIGAZINE（2026年11月17日）https://gigazine.net/news/20261117-dgx-spark-developer-kit/
NVIDIA公式ブログ（2026年11月16日）https://blogs.nvidia.com/blog/dgx-spark-hpc-developer-kit-sc26/

## 変更履歴

- 2026-12-23: 初回登録
