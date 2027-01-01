---
name: "Inkling 2 Mini for Strata"
genre: "model-serving"
url: "https://huggingface.co/strata-engine/Inkling-2-Mini-Strata"
model: "strata-engine/Inkling-2-Mini-Strata"
license: "apache-2.0"
downloads: 3179
likes: 418
created: "2026-11-21"
updated: "2026-11-26"
flags: ["unverified"]
risk_notes: "4 GiB GPUはシステムRAMへのオフロードを使って起動可能とされるが、4 GiB VRAMだけでモデル全体が収まるという意味ではない。生成速度と品質の比較値は配布者の測定で、独立再現は未確認。画像入力には別ファイルInkling-2-Mini-Vision.strataが必要。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/mingzi206/status/2126195274704158752"]
fetched_at: "2027-01-01T02:37:47.923059+00:00"
---

# Inkling 2 Mini for Strata

## 出来ること

- Thinking Machines LabのInkling 2 MiniをStrataでローカル実行するためのパックを配布。配布元によると、モデルは26.4Bパラメータ、1トークンあたり3.4Bを使用するMoEで、テキストと画像を入力でき、最大1,048,576トークンのコンテキストに対応する。画像入力にはVision sidecarが必要。

## 目的・背景

- Inkling 2 Miniをローカルハードウェアで動かすため、GPUメモリ容量別のStrataパックを提供する。GPUに載らない部分はシステムRAMに置く方式も案内されている。

## 収録ファイル

- SQ-10（10.47 GB、推奨12 GiB GPU）、SQ-15（14.35 GB、推奨16 GiB GPU）、SQ-20（19.35 GB、推奨24 GiB GPU）。画像入力用のInkling-2-Mini-Vision.strata（0.64 GB）も配布ページに記載。

## 実行条件

- StrataアプリはWindows、Linux、Mac向け。配布ページは4 GiB GPUから起動可能と説明し、GPUに載らない部分はシステムRAMへ置くとしている。SQ-10/15/20の推奨GPUメモリはそれぞれ12/16/24 GiB。Strataアプリの利用にアカウントは不要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Strataをインストールし、Inkling 2 MiniとGPUメモリに合うパックを選択してチャットを開始する。ターミナルではStrataを導入して`strata launch`を実行し、案内に従う。Windows、Linux、Mac向けの導入リンクと手順はStrata READMEに掲載。

## 変更履歴

- 2027-01-01: 初回登録
