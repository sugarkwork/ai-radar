---
name: "MiniMax-H3-Image Character Swap"
genre: "image-gen"
url: "https://huggingface.co/akhaliq/MiniMax-H3-Image-Character-Swap"
model: "akhaliq/MiniMax-H3-Image-Character-Swap"
license: "other"
downloads: 355
likes: 103
created: "2026-11-14"
updated: "2026-11-14"
flags: ["unverified"]
risk_notes: "カードの機能説明と比較結果は公開者による報告で、独立検証は未確認。Diffusersでの実行にはdiffusers==0.43.0と約140 GBのVRAMが必要と記載されている。ComfyUI手順にはComfyUI 0.45.0以上とtemplate pack 0.11.104以上が必要。ライセンスはMiniMax-H3-Image Community License Agreementと記載され、米国・EU・英国・韓国を除く地域で商用利用可能とのカード要約があるが、適用地域や利用条件はライセンス本文で確認すること。"
type: "model"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/Machinedelusion/status/2121771916839018663"]
fetched_at: "2026-12-16T19:55:14Z"
---

# MiniMax-H3-Image Character Swap

## 出来ること

- 公開者の説明では、シーン画像を<Picture 1>、キャラクター参照画像を<Picture 2>として対象人物を指定し、背景・照明・他の人物・ポーズを保ちながらキャラクターを差し替える画像編集モデル。公開者はアニメ・イラストから実写シーンへの差し替えも説明している。これらの効果は公開者の主張であり、独立検証は未確認。

## 目的・背景

- モデルカードによると、MiniMaxAI/MiniMax-H3-Imageにakatz-ai/MiniMax-H3-Character-Swap-LoRAを統合したチェックポイント。公開者はベースモデルとの比較例や小規模な評価結果を掲載しているが、広範な独立ベンチマークではないと記載している。

## 収録ファイル

- モデルカードには統合済みDiffusersチェックポイントとComfyUI用チェックポイント、ワークフローが案内されている。カード記載のComfyUI用チェックポイントは約40 GB。

## 実行条件

- Diffusers手順はdiffusers==0.43.0を要求し、ローカル実行には約140 GB VRAMが必要とカードに記載。ComfyUI手順はComfyUI 0.45.0以上およびtemplate pack 0.11.104以上を要求する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Diffusersではモデルカード記載のコードでModularPipelineから対象リポジトリを読み込み、画像編集パイプラインを初期化してbfloat16でコンポーネントを読み込み、CUDAに配置する。入力はシーン画像を先、参照キャラクター画像を後の順に渡し、対象人物と保持したい要素をプロンプトで指定する。ComfyUIでは対応テンプレートを開き、拡散モデルローダーに統合済みチェックポイントを設定し、シーン画像と参照画像をそれぞれ読み込む。手順の出典は対象モデルカード。実機での再現性は未確認。

## 変更履歴

- 2026-12-16: 初回登録
