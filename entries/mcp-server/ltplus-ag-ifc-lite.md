---
name: "IFClite"
genre: "mcp-server"
url: "https://github.com/LTplus-AG/ifc-lite"
repo: "LTplus-AG/ifc-lite"
stars: 541
forks: 142
open_issues: 115
size_kb: 967584
language: "TypeScript"
created: "2026-01-10"
updated: "2026-12-23"
archived: false
license: "MPL-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135441171443011913"]
fetched_at: "2026-12-23T03:12:25.215996+00:00"
---

# IFClite

## 出来ること

- 公式READMEによると、IFCファイルをクライアント側で解析、表示、検索、編集、検証、エクスポートできます。Rust製コアをWASMにコンパイルし、WebGPUレンダラーとnpmパッケージ群を提供すると説明されています。READMEはMCPサーバーについて説明していません。

## 目的・背景

- READMEはIFCデータとジオメトリを扱う開発者向けツールと説明しています。READMEに記載された機能・検証内容はプロジェクト側の説明であり、この候補の評価では独立に実測していません。

## 依存関係

- READMEの利用例はNode.jsの`node:fs/promises`と`@ifc-lite/sdk/headless`を使います。既存プロジェクト向けには`@ifc-lite/parser`、`@ifc-lite/geometry`、`@ifc-lite/renderer`のインストール例があります。

## 実行条件

- READMEにはheadless SDKの利用例として`npm install @ifc-lite/sdk`の後、TypeScriptからIFCファイルを開いて要素を検索する手順があります。WebビューアーはWebGPUを使うと説明されています。対象環境での動作はこの候補の評価では実測していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- データ自動化では`npm install @ifc-lite/sdk`を実行し、`@ifc-lite/sdk/headless`から`openModel`を読み込みます。`openModel(await readFile('model.ifc'))`でモデルを開き、`model.bim.query().byType('IfcDoor').count()`でドア要素数を取得し、最後に`model.close()`を呼ぶ例がREADMEにあります。

## 変更履歴

- 2026-12-23: 初回登録
