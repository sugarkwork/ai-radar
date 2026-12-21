---
name: "Muse Glimmer 1.5 30B NVFP4"
genre: "model-serving"
url: "https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4"
model: "meta-models/Muse-Glimmer-1.5-30B-NVFP4"
license: "apache-2.0"
downloads: 7489
likes: 180
created: "2026-12-10"
updated: "2026-12-18"
flags: ["unverified"]
risk_notes: "投稿にある「--max-context 524288」「--vision dynamic」およびNVFP4重みを量子化せずコピーする手順は、確認したBasalt v0.10.0 READMEでは該当オプション・変換手順まで照合できていない。Basalt READMEはMuse Glimmer 1.5を1M context、画像対応、DFlash 2対応として掲載するが、投稿記載の具体的な起動条件や実用・再現性は未確認。Basaltの前提はNVIDIA Blackwell GPU、対応OS、R580以降のドライバーとCUDA 13。"
type: "model"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/rS_alonewolf/status/2134573905822241129"]
fetched_at: "2026-12-21T04:09:00Z"
---

# Muse Glimmer 1.5 30B NVFP4

## 出来ること

- Metaのモデルカードによると、Muse Glimmer 1.5はテキスト・画像・動画を入力し、テキストを出力する約29.6Bパラメータのモデル。NVFP4版はModelOptチェックポイントで、量子化済みの視覚エンコーダーを含み、NVIDIA Blackwell GPU向け。Basalt v0.10.0のREADMEもMuse Glimmer 1.5について画像・動画・DFlash 2対応を記載している。

## 目的・背景

- Metaはエージェント作業やコーディング、ローカル推論向けのモデルとして説明している。これらはMetaによる用途・効果の説明であり、利用環境での性能を独立に確認したものではない。

## 収録ファイル

- 対象リポジトリはmeta-models/Muse-Glimmer-1.5-30B-NVFP4。モデルカードはNVFP4重みと量子化済み視覚エンコーダーを説明し、ファイル一覧にはsafetensors、設定、tokenizer等がある。投稿は別途、NVFP4本体とDFlash 2 drafterをBasaltのtools/convert/convert.pyで.basaltへ変換する手順を紹介している。

## 実行条件

- MetaのモデルカードではNVFP4をNVIDIA Blackwell GPU向けとしている。Basalt v0.10.0 READMEの要件は、Linux x86-64またはWindows 10 1903以降のx64とBlackwell GPU、または対応するBlackwell搭載Arm64環境、R580以降のNVIDIAドライバー、CUDA 13。Linuxの配布アーカイブにはglibc 2.38等の条件も記載されている。投稿の512K context設定を含む実行条件は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 投稿者が示した手順: NVFP4本体とDFlash 2 drafterを取得し、Basalt v0.10.0のtools/convert/convert.pyで本体を--checkpoint、drafterを--drafterに指定して.basaltへ変換し、basalt serveで起動する。投稿者は重みをNVFP4のまま写すため追加の量子化は不要と述べ、--max-context 524288と--vision dynamicを挙げている。これは投稿に記された手順で、各オプションのv0.10.0での実行可否・再現性は独立確認していない。

## 変更履歴

- 2026-12-21: 初回登録
