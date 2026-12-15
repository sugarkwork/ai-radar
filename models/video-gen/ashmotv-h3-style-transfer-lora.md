---
name: "H3 Style Transfer LoRA"
genre: "video-gen"
url: "https://huggingface.co/Ashmotv/H3-Style-Transfer-LoRA"
model: "Ashmotv/H3-Style-Transfer-LoRA"
license: "other"
flags: ["unverified"]
risk_notes: "Hugging Faceのモデルカードはライセンスを「minimax-community-license」と表示していますが、候補の取得済みメタデータでは「other」です。利用条件の確定にはライセンス本文の確認が必要です。効果は作者の小規模な評価に基づき、記載の設定での独立した再現確認はありません。"
downloads: 12687
likes: 446
created: "2026-11-25"
updated: "2026-12-05"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Machinedelusion/status/2127086938788417701"]
fetched_at: "2026-12-15T08:18:11Z"
---

# H3 Style Transfer LoRA

## 出来ること

- MiniMax H3 Ref2VA向けのスタイル転写LoRA。モデルカードによると、画像または動画のスタイル参照と内容プロンプトを使い、参照の被写体ではなくスタイルを新しい動画へ反映することを目的とする。

## 目的・背景

- 作者は、参照と生成対象の被写体・環境が異なるペアを用意し、参照の被写体を複写するよりスタイルを移すよう学習させたと説明している。評価は少数の参照・プロンプトを主に単一seedで行ったとしている。

## 収録ファイル

- モデルカードにはDiffSynth-Studio学習のrank 16チェックポイント、AI-Toolkit学習のrank 4チェックポイント、実験的なマージ版および未評価度の高いテストチェックポイントが記載されている。単体利用時の強度として前者1.0、後者1.25–1.6、併用時は前者1.0・後者0.75を作者が提示。

## 実行条件

- モデルカードのComfyUI手順はMiniMaxH3ReferenceToVideoノード、LoraLoaderModelOnly、スタイル参照を<P​​icture 1>へ接続する構成。作者が使用した設定は28 steps、res_multistep/beta、672×384・73フレーム、ref_image_size=match。公式ノードREADMEは、動作するComfyUIとネイティブMiniMax H3対応、対応するH3モデルファイル（diffusion model、text encoder、video VAE）を必要条件として挙げ、LoRAはmodels/loras/に置くとしている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の手順: MiniMaxH3ReferenceToVideoにスタイル参照画像を<P​​icture 1>として接続し、LoraLoaderModelOnlyでLoRAを読み込む。推奨strengthを設定し、プロンプトに「Styl3_transf3r, Use <Picture 1> as the exact style reference.」と学習時のshot形式を含める。未使用のref_video/ref_audio入力は切断する。短いスタイル説明をプロンプトに加える方法も作者が推奨している。作者は8 stepsでは28 stepsよりスタイルが弱まったと報告している。

## 変更履歴

- 2026-12-15: 初回登録
