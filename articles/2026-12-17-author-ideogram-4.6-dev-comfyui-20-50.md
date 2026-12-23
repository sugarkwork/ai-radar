---
name: "Ideogram 4.6 Dev を ComfyUI で使う解説動画、同じ画像を20回・50回続けて直す比較とワークフローの組み方"
genre: "image-gen"
url: "https://vfx-desk.com/articles/bili-bv1j9utzfehu"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "unverified。記事の比較画像にあるずれ0という表示は測定方法を確認できない。動画側が述べる編集3秒・GGUF版8GBの動作条件は未確認。Snapback ノードの配布元も記事では特定されていない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135169415419412731"]
fetched_at: "2026-12-23T22:32:06.736132+00:00"
---

# Ideogram 4.6 Dev を ComfyUI で使う解説動画、同じ画像を20回・50回続けて直す比較とワークフローの組み方

## テーマ

- Ideogram 4.6 Dev の反復編集と複数画像を使った合成を ComfyUI で組む手順を紹介する記事。記事によると、UNet に ideogram_4.6_bf16、CLIP に qwen3vl_8b_bf16（種類 ideogram4）、VAE に flux2-vae を指定する。Magic Prompt を使う場合は text encoder only の LoRA と Ideogram 4.6 Magic Prompt ノードを接続する。画像編集では入力画像の寸法を32の倍数に合わせ、参照画像を追加する。人物・服・場所の各画像の役割を指示する例も掲載されている。

## 著者の主張

- VFX DESK は Bilibili 投稿者「啦啦啦的小黄瓜」の動画を紹介し、Qwen-Image-2.1、FLUX.3 Klein、Ideogram 4.6 の反復編集例を説明している。動画では Ideogram の20回・50回の編集例にずれ0という表示があると報告している。これらは動画内の表示に基づく紹介であり、記事による独立測定ではない。

## 裏取り・注意点

- 公式 README は参照画像を次の編集へ渡す方法と、複数画像を位置で指定する方法を説明している。ComfyUI の具体的なノード設定は記事が動画から読み取った内容で、公式モデル README には ComfyUI や Snapback の記載がない。公式 README の fp8・nf4 の24GB説明は公式量子化版についての記述で、動画側の GGUF 版8GBを裏付けない。コードは Apache-2.0、重みは別契約。商用利用の100万ドル未満という条件には関連会社の売上を含み、顧客等のためにモデルを運用する場合は相手の売上にも条件がある。API・ホスティング提供や重み自体の有償提供には別契約が必要。顧客への生成画像の納品には契約第2条の条件が適用される。日本語の機能対応は確認できなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事 https://vfx-desk.com/articles/bili-bv1j9utzfehu
公式 README https://github.com/ideogram-oss/ideogram4.6
公式モデルカード https://huggingface.co/ideogram-ai/Ideogram-4.6-dev
重みの契約 https://raw.githubusercontent.com/ideogram-oss/ideogram4.6/main/model_licenses/LICENSE-IDEOGRAM-4-6-NON-COMMERCIAL

## 変更履歴

- 2026-12-23: 初回登録
