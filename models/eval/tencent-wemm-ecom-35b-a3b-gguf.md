---
name: "WeMM-Ecom-35B-A3B-GGUF"
genre: "eval"
url: "https://huggingface.co/tencent/WeMM-Ecom-35B-A3B-GGUF"
model: "tencent/WeMM-Ecom-35B-A3B-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "必要な実行環境のハードウェア要件はモデルカードに明記されていない。ベンチマーク値は提供者の報告であり、独立実測ではない。"
downloads: 16738
likes: 8
created: "2026-11-23"
updated: "2026-12-01"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mapte_fireball/status/2125113700042608980"]
fetched_at: "2026-12-28T00:11:48Z"
---

# WeMM-Ecom-35B-A3B-GGUF

## 出来ること

- Tencentのモデルカードでは、WeMM-Ecom-35B-A3BのGGUF版として、テキスト、画像、複数画像、動画の内容理解と、llama.cppのInstruct／Thinkingモードを案内している。カードはECベンチマークでQwen3.6-35B-A3Bを平均3.36ポイント上回ると報告しているが、これは提供者側の評価結果であり独立実測ではない。

## 目的・背景

- WeChat Vision, Tencentが開発したEC向けマルチモーダルモデルのGGUF版。モデルカードによると、総パラメータ数35B、活性約3BのMoE構成で、言語モデル重みはQ4_K_M、マルチモーダルprojectorはF16。

## 収録ファイル

- モデルカードのダウンロード例では、`WeMM-Ecom-35B-A3B-GGUF.gguf`（Q4_K_M言語モデル）と`mmproj-F16.gguf`（F16マルチモーダルprojector）を取得する。画像入力には対応するprojectorも読み込む。重みはApache-2.0と記載されているが、第三者コンポーネントは個別の元ライセンスに従うためLICENSEを確認すること。

## 実行条件

- モデルカードはllama.cppの指定revision `a8f8294c45076538f4509754e4c79fc51a1a486b`でのビルド例を掲載。CUDA向けビルド例とCPU向けビルド例があり、動画入力ではFFmpegと`ffprobe`をPATH上で利用可能にする。例ではコンテキストを8192に設定しており、262,144トークンの最大コンテキストを使う設定例やハードウェア要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの手順に従い、Hugging Face HubからモデルGGUFと`mmproj-F16.gguf`を取得し、指定revisionのllama.cppをビルドする。画像は`--image`、複数画像はカンマ区切り、動画は`--video`で渡す例がある。Instructモードは`--reasoning off`、Thinkingモードは`--reasoning on`を指定し、Thinkingでは温度とtop-pもカードの例に合わせる。画像前処理、llama-serverによるOpenAI互換サーバーの起動例もカードに掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
