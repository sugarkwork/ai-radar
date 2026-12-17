---
name: "Blender Headless Harness"
genre: "3d-motion"
url: "https://github.com/pharrowboy/BlenderHarness"
repo: "pharrowboy/BlenderHarness"
license: "unknown"
stars: 26
language: "Python"
created: "2026-12-13"
updated: "2026-12-13"
forks: 5
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 981
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub API上でunknownです。Codex経由の利用条件や利用上限は利用者のChatGPTプランに依存するとREADMEにあります。生成品質や実用性は独立検証されていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/dextune/status/2133230682906546303"]
fetched_at: "2026-12-17T07:24:18.780167+00:00"
---

# Blender Headless Harness

## 出来ること

- READMEによると、参照画像をもとに、画像を扱えるモデルがBlender Pythonコードを段階的に作成し、ヘッドレスBlenderで実行します。結果を複数方向からレンダリングして参照画像と比較し、その情報をモデルへ返して調整します。Web UIで生成過程を確認でき、生成後もチャットで変更を依頼できます。空間補助機能として、画像上の測定グリッド、色パレットの計測、カメラ角度・外接範囲・各パーツの形状・サイズ・位置を含む空間設計図、ブロックアウト比較、注釈付きビュー、シルエット比較を説明しています。これらはREADMEに記載された機能であり、独立した性能評価ではありません。

## 目的・背景

- READMEは、言語モデルは3D位置の把握が弱いため、ハーネス側で参照画像を計測し、その情報をモデルへ渡す設計だと説明しています。

## 依存関係

- Python 3.11以上、Blender 4.2以上、および画像入力に対応するモデルが必要です。READMEには、Codex（インストール済みでログイン済み）またはOpenAI互換の /v1/chat/completions エンドポイントを持つモデルサーバーが記載されています。依存パッケージは requirements.txt からインストールします。

## 実行条件

- READMEではPython 3.11/3.12、Blender 4.2/4.4/5.1でのテストを記載しています。Blenderの選択には HH_BLENDER または --blender を使えます。Codex経由ではCodexのサインインとプランを利用し、各応答がプランの使用量に算入されると説明しています。モデルサーバーを使う場合は設定画面、HH_PROVIDER、--provider、--base-url で指定できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pip install -r requirements.txt` を実行し、`python -m harness doctor` でBlenderとモデルを確認してから、`python -m harness serve --open` でWeb UIを起動します。UIで画像をドロップし、スタイルを選び、Generate 3D model を押します。ジョブ完了後はチャットで追加変更を指示できます。

## 変更履歴

- 2026-12-17: 初回登録
