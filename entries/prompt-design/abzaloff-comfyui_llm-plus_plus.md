---
name: "ComfyUI LLM++"
genre: "prompt-design"
url: "https://github.com/abzaloff/Comfyui_LLM-plus_plus"
repo: "abzaloff/Comfyui_LLM-plus_plus"
license: "unknown"
stars: 4
language: "Python"
created: "2026-06-14"
updated: "2026-12-15"
forks: 1
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 12
size_kb: 120
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンス情報の記載がなく、ライセンスは確認できません。記載されたモデル名や対応条件はREADME上の説明であり、実機での動作は未確認です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/aiaicreate/status/2125387836685959421"]
fetched_at: "2026-12-28T07:52:35.156502+00:00"
---

# ComfyUI LLM++

## 出来ること

- ComfyUIに追加する「LLM++ Prompt」ノードで、テキストと任意の画像を選択したモデルに渡し、生成されたプロンプトをSTRINGとして出力します。READMEにはMistral、Gemini、Groq、LM Studio、Unsloth Studioのモデル利用と、対応するComfyUIテキストエンコーダーを使ったローカル生成が記載されています。別の「User_Prompt」ノードにはクリップボード操作とGoogle Translateを使った翻訳機能があります。これらはREADMEの説明であり、実機での動作は未確認です。

## 目的・背景

- 画像生成用の指示文を作成・改善し、ComfyUIのCLIP Text Encodeなど、文字列を受け取るノードへつなぐためのカスタムノードです。画像なしでテキスト指示だけを改善・拡張する使い方もREADMEに示されています。

## 依存関係

- README記載のPythonパッケージはrequests、Pillow、numpy、googletrans-py==4.0.0です。最後のパッケージは別のUser_Prompt翻訳ノード用と説明されています。requests、Pillow、numpyはComfyUIに通常含まれるとREADMEは述べています。

## 実行条件

- プロジェクトをComfyUI/custom_nodes/Comfyui_LLM++に配置してComfyUIを再起動します。クラウドモデル利用には各サービスのAPIキーが必要です。LM StudioとUnsloth Studioはローカルサーバーを起動し、API互換エンドポイントを設定します。ローカル生成でCLIP入力を使う場合、接続先エンコーダーがComfyUIのTextGenerate操作に対応している必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUI/custom_nodes/Comfyui_LLM++に配置します。2. README記載の依存パッケージをComfyUIと同じPythonまたはUV環境にインストールします。3. ComfyUIを再起動し、LLM++ → LLM++ Promptを追加します。4. 利用するクラウドAPIキーまたはローカルサーバー設定を入力し、モデルを選択します。5. 必要に応じて画像を接続し、出力STRINGをCLIP Text Encodeなどへ接続します。

## 変更履歴

- 2026-12-28: 初回登録
