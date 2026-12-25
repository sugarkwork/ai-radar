---
name: "LongCat Video Avatar 1.6をComfyUIで使う手順と構成"
genre: "article"
url: "https://comfyui-wiki.com/en/news/2026-11-19-longcat-avatar-comfyui"
published: "2026-11-19"
flags: ["unverified"]
risk_notes: "ComfyUI Wikiは非公式のコミュニティ運営サイトです。記事中の導入・動作説明とRTX 4090の速度値は記事およびノード作者の記述であり、ここでは独立した実機再現をしていません。ノード作者のREADMEには、音声のボーカル分離がなく、音楽が混ざると口の同期が崩れる場合があること、2話者生成が未対応であることなど、記事にない制限も記載されています。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mapte_fireball/status/2123682843134169215"]
fetched_at: "2026-12-25T16:42:29.425926+00:00"
---

# LongCat Video Avatar 1.6をComfyUIで使う手順と構成

## テーマ

- ComfyUIでMeituanの音声駆動アバター動画モデル LongCat Video Avatar 1.6を使うためのコミュニティノード、モデルファイル、導入経路をまとめた記事。

## 著者の主張

- 記事は、コミュニティノードをComfyUI-Managerで「LongCat Avatar Native」として導入するか、`comfy node install longcat-avatar-native`で導入でき、ComfyUI 0.44でテスト済みと説明しています。Comfy-Orgの配布ファイルは`ComfyUI/models`の各フォルダーに置く構成で、DiT、2つのLoRA、Whisper encoder、UMT5 text encoder、Wan 2.1 VAEを挙げています。ノード作者のREADMEには、導入後にサンプルworkflowを開き、開始画像・音声・promptを指定して実行する手順があります。記事は8-step蒸留ノードと50-step baseノードを紹介し、4090での速度値はポート作者の測定として掲載しています。

## 裏取り・注意点

- Comfy-OrgのHugging Faceページで、モデルがComfyUI向けに再パッケージされたことと、ファイル配置先の案内を確認しました。ノード作者のGitHub READMEには具体的なQuick start、対応環境（ComfyUI 0.44.0、RTX 4090 24 GB、PyTorch 2.14.1/CUDA 13.2/Linux、ComfyUI同梱以外のPython package不要）と制限が記載されています。README上の動作・速度・数値検証は作者報告で、独立検証ではありません。記事公開日としてページに表示されるLast updatedは2026-11-19です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [記事: LongCat Video Avatar 1.6 Now Runs in ComfyUI](https://comfyui-wiki.com/en/news/2026-11-19-longcat-avatar-comfyui)
[Comfy-OrgのComfyUI向け配布ページ](https://huggingface.co/Comfy-Org/LongCat-Video-Avatar)
[ノード作者のGitHub README](https://github.com/PedroMarinhoDev/ComfyUI-LongCat-Avatar)

## 変更履歴

- 2026-12-25: 初回登録
