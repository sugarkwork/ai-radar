---
name: "TaoMate-RefVSR の ComfyUI ワークフローと作例一式（18MB）を開発チームが配布、参照画像2枚で 480p の AI 動画を2ステップで 2K に上げる"
genre: "video-gen"
url: "https://vfx-desk.com/articles/workflow-480p-to-2k-in-two-steps-with-two"
published: "2026-12-16"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2134433759877615683"]
fetched_at: "2026-12-21T14:15:19.743992+00:00"
---

# TaoMate-RefVSR の ComfyUI ワークフローと作例一式（18MB）を開発チームが配布、参照画像2枚で 480p の AI 動画を2ステップで 2K に上げる

## テーマ

- 商品ラベルを含む480p動画を、参照画像を使って2560×1440へ拡大する ComfyUI 作例の解説。実用性・再現性は未確認。

## 著者の主張

- 記事は開発元の茶箱作例を紹介。ZIPを展開し、input 内の3ファイルを ComfyUI/input/ にコピーして workflows/Tea.json をキャンバスへ読み込む。balanced を選び、scale=3、size=2560x1440、Euler 2ステップ、sigma=0.5、seed=42 で実行する手順を説明している。正面・側面画像を順に接続し、プロンプトで各画像の役割を指定する。開発元は1秒、2.5秒、4.5秒付近の文字を比較するよう案内している。

## 裏取り・注意点

- 公式 README と再現手順で設定と作例の構成を確認。Tea.json はラベル文字と先頭フレームの手がかりも使う。参照画像だけの影響を見る場合は Tea-0refs.json と Tea-2refs.json を使い、両方で hd_reference を外す。開発元は動きのある文字が変形する場合を報告している。Linux、ネイティブBF16対応NVIDIA GPU、CUDA対応PyTorch、FFmpeg・FFprobeを案内。Windows Portable は実験的。19.20 GiBのGPUメモリ、50.23 GiBのホストRSS、599.66秒は開発元の特定条件での測定値で、最低要件ではない。元の H3 Ref2VA と対応する重み一式が必要。H3の地域制限および研究・デモ用途の注意を確認する。記事と一次資料を照合したが、実行・映像の独立評価は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [VFX DESK 元記事](https://vfx-desk.com/articles/workflow-480p-to-2k-in-two-steps-with-two)
[開発元 ComfyUI README](https://github.com/TaoLiveAIGC/TaoMate-RefVSR/blob/comfyui/README.md)
[開発元 作例再現手順](https://github.com/TaoLiveAIGC/TaoMate-RefVSR/blob/demo/examples/tea-1550/REPRODUCE.md)
[開発元モデルカード](https://huggingface.co/TaoLiveAIGC/TaoMate-RefVSR)

## 変更履歴

- 2026-12-22: 初回登録
