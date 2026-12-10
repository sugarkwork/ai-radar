---
name: "smolmaxxing"
genre: "model-serving"
url: "https://github.com/hyperionaidev/smolmaxxing"
repo: "hyperionaidev/smolmaxxing"
license: "MIT"
stars: 1236
language: "C"
created: "2026-11-04"
updated: "2026-12-06"
forks: 90
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 10262
archived: false
flags: ["unverified"]
risk_notes: "掲載ベンチマークの一部は投稿者やコントリビューターの報告で、各端末での再現条件や独立検証は未確認。READMEの提示範囲ではTVボックスガイドの具体的なコマンド、必要なモデルファイルの入手先・サイズ、iPad手順の詳細は確認できない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/RoundtableSpace/status/2121147301460951368"]
fetched_at: "2026-12-10T08:36:12.529358+00:00"
---

# smolmaxxing

## 出来ること

- 公式READMEによると、smolmaxxingはllama.cppのパッチ版で、チップ向けカーネル、メモリ使用量の調整、重みのストレージ読み込みを組み合わせ、小容量RAMの端末で大きな言語モデルを動かす構成を扱う。Mixture-of-Expertsでは一部のexpertをRAMに置き、他を必要に応じてフラッシュから読み込むと説明されている。対応端末としてXiaomi TV Box S（第3世代）、iPad Air（2013）、複数のAndroid端末などが挙げられている。

## 目的・背景

- 手元のTVボックス、旧型タブレット、スマートフォン、シングルボードコンピューター等のCPU・RAM・フラッシュストレージを使い、搭載RAMより大きな言語モデルを実行することを目的としている。

## 依存関係

- 公式READMEは全端末の実装がllama.cppへのパッチを基盤にすると説明している。TVボックスとiPad向けの配布モデルにはパッチ版llama.cppが必要で、READMEは標準版llama.cppでは読み込めないとしている。

## 実行条件

- README記載の例では、Xiaomi TV Box S（第3世代）はAndroid 14・root不要・約1 GB使用可能RAM、iPad Air（2013）は脱獄済みiOS 12.5.7・約700 MB使用可能RAM。端末やモデルにより要件は異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「Try it」はHugging Faceの既成モデルファイルから始める方法を案内し、TVボックスとiPadのモデルにはパッチ版llama.cppが必要としている。投稿者のX投稿はTVボックスについて、ネットワークデバッグ（ADB）を有効化し、リポジトリのTVボックスガイドに従ってパッチ版llama.cppを導入し、既成モデルファイルを転送し、端末のURLをスマートフォンで開いてチャットする流れを述べている。この手順は投稿者の説明であり、URLや具体的な導入コマンドは提示情報から確認できない。

## 変更履歴

- 2026-12-10: 初回登録
