---
name: "Nano Banana 3 Layers, SVG & 8K Starter"
genre: "image-gen"
url: "https://github.com/CodingCatDev/nano-banana-3-layers-starter"
repo: "CodingCatDev/nano-banana-3-layers-starter"
license: "unknown"
stars: 4
language: "TypeScript"
created: "2026-12-08"
updated: "2026-12-08"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 27
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはAPI情報上 unknown で、READMEにも利用条件の記載を確認できない。README記載のモデル料金・機能説明・実行例は独立検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130520313104609663"]
fetched_at: "2026-12-28T20:12:22.854482+00:00"
---

# Nano Banana 3 Layers, SVG & 8K Starter

## 出来ること

- READMEには、透過画像と会話状態を引き継ぐ例、3〜6層への分解とレイヤー合成、レイヤー付きSVG、ハードマスク編集、複数オブジェクトのセグメンテーション、4K/8Kアップスケール、HEXカラーとフォント指定の例が記載されています。TypeScriptとPythonの例があり、一部の処理にはREST例もあります。

## 目的・背景

- CodingCat.devの記事に付属するスターターリポジトリとして説明されています。

## 依存関係

- READMEのTypeScript quickstartは `@google/genai@3.8.0` と pnpm を記載し、レイヤー合成の例では `sharp` に言及しています。Python quickstartは `requirements.txt` のインストールを案内していますが、添付README本文にはその依存一覧がありません。

## 実行条件

- READMEのquickstartでは `GEMINI_API_KEY` を設定し、paid tier API keyを使用するよう記載されています。TypeScriptでは `pnpm install`、Pythonでは仮想環境を作成して `pip install -r requirements.txt` を実行する手順です。モデルの機能・料金表はREADMEの記載であり、独立確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- TypeScriptの場合は `pnpm install`、`.env.example` を `.env` にコピーし、`GEMINI_API_KEY` を設定してから、例に対応する `pnpm demo:...` コマンドを実行します。Pythonの場合は仮想環境を作り、`pip install -r requirements.txt` と `GEMINI_API_KEY` の設定後、README記載のPythonスクリプトを実行します。

## 変更履歴

- 2026-12-28: 初回登録
