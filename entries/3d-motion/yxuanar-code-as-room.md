---
name: "Code-as-Room"
genre: "3d-motion"
url: "https://github.com/YxuanAr/Code-as-Room"
repo: "YxuanAr/Code-as-Room"
license: "Apache-2.0"
stars: 268
language: "Python"
created: "2026-05-19"
updated: "2026-10-21"
forks: 28
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 4
size_kb: 8357
archived: false
flags: ["unverified"]
risk_notes: "OpenAI互換APIエンドポイントとAPIキーが必要です。利用するエンドポイントの料金や利用上限はREADMEから確認できません。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/dextune/status/2121815454922539277"]
fetched_at: "2026-12-17T09:26:44.062588+00:00"
---

# Code-as-Room

## 出来ること

- 公式READMEによると、単一のトップダウン室内画像から、形状・素材・照明を含む実行可能なBlenderコードを段階的に生成します。単一室の再構成が対象で、長方形またはそれに近い形状の部屋で最もよく動作するとREADMEは説明しています。テクスチャ生成と小物の詳細処理は任意です。

## 目的・背景

- 画像中の要素と空間関係を解析し、構造化されたシーン理解を経てBlenderシーンを生成するコード合成パイプラインです。READMEでは、Web編集UI、アセット検索データやチェックポイント、より多様な部屋形状への対応などは今後の計画として記載されています。

## 依存関係

- README記載のPythonパッケージは langchain-openai、langchain-core、openai、pillow、requests です。Blender 3.6+ または Blender 4.x が必要で、Blenderが提供する bpy、bmesh、mathutils はBlenderのインストールに含まれます。テキスト・画像理解段階にはOpenAI互換のチャット/VLM APIエンドポイントが必要です。Stage 11のテクスチャ生成には任意の画像生成エンドポイントを使います。

## 実行条件

- Python 3.10以上が必要です。API認証情報は環境変数またはJSON設定ファイルで指定します。READMEの例では `SCENEGEN_MODEL`、`SCENEGEN_BASE_URL`、`SCENEGEN_API_KEY` を設定し、任意のテクスチャ生成には `SCENEGEN_TEXTURE_MODEL`、`SCENEGEN_TEXTURE_BASE_URL`、`SCENEGEN_TEXTURE_API_KEY` を設定します。API呼び出しと実機での生成結果は独立に検証していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、依存パッケージとBlenderを用意し、API認証情報を設定してから、入力画像を指定して実行します。

```bash
python run_pipeline.py --image example/example1.png
```

出力は既定で入力画像の隣に作成され、最終Blenderスクリプトは `<run_dir>/stage12_render/render_output.py` です。出力先は `--output-dir`、Blenderの実行ファイルは `--blender` で指定できます。

## 変更履歴

- 2026-12-17: 初回登録
