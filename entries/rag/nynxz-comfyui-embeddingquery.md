---
name: "ComfyUI-EmbeddingQuery"
genre: "rag"
url: "https://github.com/Nynxz/ComfyUI-EmbeddingQuery"
flags: ["unverified"]
risk_notes: "機能・性能の説明と動作条件はリポジトリ作者の記述に基づき、独立した実機確認はありません。記載されたComfyUI v0.41.0でのテストや速度・パリティの数値も独立検証されていません。"
repo: "Nynxz/ComfyUI-EmbeddingQuery"
stars: 9
forks: 0
open_issues: 0
size_kb: 869
language: "Python"
created: "2026-11-13"
updated: "2026-11-13"
archived: false
license: "Apache-2.0"
commits_30d: 13
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/toyxyz3/status/2121424721380323688"]
fetched_at: "2026-12-13T06:28:57.997995+00:00"
---

# ComfyUI-EmbeddingQuery

## 出来ること

- ComfyUIのinput/・output/以下のフォルダを索引化し、画像とテキストを検索するEmbedding Searchノードです。READMEでは、テキストから画像、画像から画像、テキスト、画像とテキストを組み合わせた検索に対応すると説明しています。結果をノード出力にしたり、画像結果をLoad Imageノードへドラッグしたりできます。これらはREADMEに記載された機能で、独立実測ではありません。

## 目的・背景

- 生成画像を含むComfyUIのファイル群を、フォルダ単位で意味検索できるようにするツールとして説明されています。索引はinput/・output/内の対象ファイルを検索するためのもので、READMEによると索引データはComfyUIのユーザーデータ領域に保存されます。

## 依存関係

- READMEによると、ComfyUIのGemma 4対応が必要で、作者はv0.41.0でテストしたと記載しています。検索モデルとして、配布者がEmbeddingGemma 2を1ファイルに再構成したと説明するembeddinggemma_2_bf16.safetensorsを別途配置します。READMEはPython依存関係がComfyUIに含まれるとしています。

## 実行条件

- README記載の手順では、ComfyUI/custom_nodes/にリポジトリをcloneし、モデルをComfyUI/models/text_encoders/embeddinggemma_2_bf16.safetensorsとして配置して、ComfyUIを再起動します。ノードを追加した後、検索するフォルダを有効にすると初回索引化が始まります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUI/custom_nodes/で `git clone https://github.com/Nynxz/ComfyUI-EmbeddingQuery` を実行します。
2. READMEが指定する配布先からembeddinggemma_2_bf16.safetensorsを取得し、ComfyUI/models/text_encoders/に置きます。
3. ComfyUIを再起動し、Embedding Searchノードを追加します。
4. ノードのフォルダ一覧から検索対象を有効化し、検索語を入力します。フォルダの初回索引化が必要です。

## 変更履歴

- 2026-12-13: 初回登録
