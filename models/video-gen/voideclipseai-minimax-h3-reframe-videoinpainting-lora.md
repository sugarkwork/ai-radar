---
name: "ReFrameVideo H3 LoRA"
genre: "video-gen"
url: "https://huggingface.co/VoidEclipseAI/MiniMax-H3-ReFrame-VideoInpainting-LoRA"
model: "VoidEclipseAI/MiniMax-H3-ReFrame-VideoInpainting-LoRA"
license: "other"
downloads: 3590
likes: 61
created: "2026-11-18"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "LoRAはMiniMax H3 Community License Agreementの派生物で、カード記載ではEU・英国・韓国・米国が適用地域から除外されている。利用前に対象地域およびライセンス原文を確認すること。RTX 4090で約5秒の動画を4〜5分とする値は作者の記載で、独立測定値ではない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/toyxyz3/status/2130063472771891308"]
fetched_at: "2026-12-15T07:33:09Z"
---

# ReFrameVideo H3 LoRA

## 出来ること

- 作者の説明では、MiniMax H3 Ref2VA用LoRAが、移動・拡大縮小・削除などを加えた粗編集動画を入力として、空いた領域を周囲に合う背景や映像内容で補い、編集後のクリップを再生成する。入力は、被写体を新しい位置に置き、空白をRGB 128の灰色で塗った粗編集動画と、塗り直す領域および境界のブレンド帯を示すピクセルマスク。任意の初 frame参照画像は背景の安定に役立つと説明されている。これはモデルカード上の機能説明で、独立検証結果ではない。

## 目的・背景

- 作者は、粗編集で生じる空白をH3が画像内容として保持・複製しがちな問題に対し、LoRAで灰色（RGB 128）を「空白、補完対象」として扱わせると説明している。3D再構成は行わず、強いカメラ移動では奥行き・遮蔽・接触関係が誤る場合がある。人物形状の大きな穴に別の人物が生成される、手や細部が劣化する、マスク外の映像も元と少し異なる場合がある。作者によれば学習素材は実写映像のみで、アニメや3D映像では汎化が弱い可能性がある。カードは実験的なv1と記載。

## 収録ファイル

- モデルカードの記載では、`ReFrameVideo-H3-LoRA-v1.safetensors`（LoRA本体）、MiniMax H3 Community License Agreementの`LICENSE`、派生物に必要な`NOTICE`を収録。LoRAは`ComfyUI/models/loras/`に置く。

## 実行条件

- 推奨設定として、ベースモデルMiniMax H3 Ref2VA（`minimax_h3_ref2va_int8_convrot.safetensors`）、本LoRA強度1.0、任意の高速化LoRA Pika H3 Flex強度1.0、併用時6 steps、短辺768pxがカードに記載されている。READMEではエディタにPython 3.10以上、PATH上のFFmpeg、ComfyUIが必要とされ、Windowsでのみ完全にテスト済みと明記。READMEのAGPL-3.0はエディタとComfyUIノードのライセンスであり、LoRA本体にはMiniMax H3 Community License Agreementが適用される。カードはRTX 4090で約5秒のクリップを約4〜5分と報告しているが、作者記載の値。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- カード記載の推奨手順：1) ReFrameVideoと付属ComfyUIノードパックをインストール。2) LoRAを`ComfyUI/models/loras/`へ配置。3) ReFrameVideoのGenerateパネルでLoRA（必要なら高速化LoRAも）を追加し、stepsを設定。4) ショットを編集してGenerate videoを実行する。独自ComfyUIワークフローでは、粗編集動画の空白を正確にRGB 128にし、マスクを`ComfyUI-Reframe`の`ReframeH3InpaintMask`ノードでH3のlatent gridに変換する。マスクの255値を保つためロスレス保存（例：PNGエンコードMOV）し、同じ粗編集動画を768px幅に縮小して`<Video 1>`参照として渡す。任意で初 frame・背景・人物参照画像を加え、H3 Ref2VAの6セクション形式のプロンプトを使用する。READMEには導入と編集・生成の具体例も掲載されている。

## 変更履歴

- 2026-12-15: 初回登録
