---
name: "ComfyUI Portableで追加モデルパスを設定する"
genre: "article"
url: "https://docs.comfy.org/installation/comfyui_portable_windows#adding-extra-model-paths"
published: "2026-12-01"
flags: []
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2139220884686787036"]
fetched_at: "2027-01-02T09:06:09.224094+00:00"
---

# ComfyUI Portableで追加モデルパスを設定する

## テーマ

- ComfyUI Portableで、ComfyUI/modelsの外にあるモデルフォルダを追加パスとして設定する方法。複数のComfyUI環境でモデルファイルを共有する用途にも使えると公式ドキュメントが説明しています。

## 著者の主張

- 公式手順では、ComfyUI直下のextra_model_paths.yaml.exampleをextra_model_paths.yamlに複製・リネームし、同じディレクトリに置きます。base_pathに共有フォルダを指定し、checkpoints、diffusion_models、loras、vaeなどの相対パスを設定して保存後にComfyUIを再起動します。投稿のYAML例は、この形式に沿った設定例です。各環境で設定ファイルとパスを適切に用意する必要があります。

## 裏取り・注意点

- 設定ファイルの場所、追加パスの例、再起動が必要なことは公式ドキュメントで確認しました。共有先の実際のディレクトリ構成や、投稿例のパスが投稿者の環境で動作したかは確認していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- ComfyUI公式ドキュメント「ComfyUI Portable for Windows」— Adding Extra Model Paths。https://docs.comfy.org/installation/comfyui_portable_windows#adding-extra-model-paths

## 変更履歴

- 2027-01-02: 初回登録
