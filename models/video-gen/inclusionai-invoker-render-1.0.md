---
name: "Invoker-Render 1.0"
genre: "video-gen"
url: "https://huggingface.co/inclusionAI/invoker-render-1.0"
model: "inclusionAI/invoker-render-1.0"
license: "other"
flags: ["unverified"]
risk_notes: "モデルカードはApache-2.0とCC BY-NC 4.0の両方を記載している。商用利用の可否はこの記載だけでは確定できない。追加モデルにはMiniMax H3 Community Licenseの同意が必要。24 FPSは入力動画のフレームレートであり、生成速度は保証されない。"
downloads: 142528
likes: 29
created: "2026-11-16"
updated: "2026-12-24"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Machinedelusion/status/2123502318796566588"]
fetched_at: "2026-12-25T05:52:30Z"
---

# Invoker-Render 1.0

## 出来ること

- 構造プロキシ動画、外観の参照画像1枚、テキストを入力し、映像を生成する。公式モデルカードによると、プロキシにはセマンティックマップ、疎な3Dボックス、被写体マスク、陰影付き形状、骨格付きボックスを使用できる。プロキシでカメラ経路・配置・動きを指定し、モデルが外観を生成する。入力が続く間、固定参照画像と有限の履歴を使ってストリーミングを継続する設計。

## 目的・背景

- Code World Model 2.0では、世界の状態を上流のエンジンで管理し、映像の外観生成をInvoker-Renderが担当する。公開モデルは因果型の4ステップ生成用。長時間の一貫性は作者が説明する設計上の狙いであり、任意の入力で品質が維持される保証はない。

## 収録ファイル

- 主重みは33.12Bパラメータの非量子化FP32、約132.5 GB、29個のsafetensorsシャード。config.jsonとシャード索引を収録。別途、双方向教師モデル用の約2.3 GBのLoRAがある。作者はこのLoRAを因果型主重みに適用しないよう明記している。VAE、Qwen、因果デコーダー、推論バンドルは同梱されない。

## 実行条件

- 公式のproduction構成はLinux、Python 3.11または3.12、NVIDIA CUDA、同一ノードの96 GiB以上のGPU 8台。公式ガイドの測定では推論中に各GPU約86～93 GiBを使用。SGLang、SGLang-Omni、MiniMax-H3、StreamRender-H3を使用し、必要な選択ファイルは合計約216 GB。JITにはninja、g++、nvccも必要。依存関係は公式マニフェストの制約に従う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式CodeWorldModelを取得し、docs/INFERENCE.mdに従って環境を構築する。pip checkとinvoker_render.py check-envで依存関係を確認。公式ガイドのhf download手順で主重み、MiniMax-H3のRef2VA、StreamRender-H3のデコーダーを取得し、invoker_render.py prepareでバンドルを作成する。参照画像は1344×768 RGB、プロキシは448×256・24 FPS、ファイル推論では17*N+5フレームかつ最低39フレームを用意する。serveでサービスを起動し、inferで画像とプロキシを渡す。出力のvideo.mp4、inference.json、フレーム数と終了応答を確認する。

## 変更履歴

- 2026-12-25: 初回登録
