---
name: "Sparrow"
genre: "model-serving"
url: "https://github.com/Solenvo/sparrow"
repo: "Solenvo/sparrow"
license: "Apache-2.0"
language: "Python"
created: "2026-12-12"
updated: "2026-12-22"
forks: 3
commits_30d: 51
commit_cadence: "daily"
commits_90d: 51
size_kb: 69682
archived: false
stars: 70
open_issues: 0
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134083797130133550"]
fetched_at: "2026-12-22T22:52:53.159605+00:00"
---

# Sparrow

## 出来ること

- READMEでは、Sparrowは物体検出とインスタンスセグメンテーションを行う2.72Mパラメータのモデルで、80カテゴリを認識し、物体ごとのマスク生成と動画内追跡に対応すると説明されています。Python版の参照評価について、COCO val2017でmask AP 34.86、box AP 40.37と記載されています。これらの性能値はREADME記載の評価結果です。

## 目的・背景

- 写真内の物体を検出して個別のマスクを得る用途や、動画中の物体追跡・人数やライン通過の計数を扱うプロジェクトです。READMEはPythonパッケージ、ブラウザー向けJavaScript/TypeScriptパッケージ、Android/iOS向け案内を掲載しています。

## 依存関係

- Python利用ではPython 3.10以降が必要とREADMEに記載されています。動画機能は `pip install -U "sparrow-vision[video]"` で追加します。JavaScript/TypeScript版はNode.js 18以降で導入し、ブラウザーではWebGPUが利用可能なら使用し、利用できない場合はCPU上のWebAssemblyにフォールバックするとREADMEは説明しています。

## 実行条件

- READMEによると、Python版はLinux、Windows、macOSに対応します。JavaScript/TypeScript版はブラウザー内でローカル実行します。Python quickstartでは初回利用時に重みをダウンロードして検証すると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python: `python -m pip install -U sparrow-vision` を実行し、`from sparrow import Sparrow`、`model = Sparrow("sparrow")`、`result = model("photo.jpg")[0]` として画像を処理できます。動画追跡は動画用extraを導入後、`sparrow track --source hall.mp4` を実行します。JavaScript/TypeScriptではアプリのディレクトリで `npm install @solenvo/sparrow` と `npx sparrow-assets public/sparrow` を実行します。

## 変更履歴

- 2026-12-22: 初回登録
