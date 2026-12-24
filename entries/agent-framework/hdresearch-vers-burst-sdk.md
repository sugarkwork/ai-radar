---
name: "Vers Burst SDKs"
genre: "agent-framework"
url: "https://github.com/hdresearch/vers-burst-sdk"
repo: "hdresearch/vers-burst-sdk"
license: "Apache-2.0"
stars: 1
language: "Python"
created: "2026-12-19"
updated: "2026-12-19"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 48
archived: false
flags: ["unverified"]
risk_notes: "投稿にある起動時間、メモリ使用量、状態分岐の時間、Claude CodeやPostgreSQLでの実測値は、添付READMEでは確認できない。READMEが説明するSDK機能と、投稿者が述べた実測値を区別して扱うこと。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136039431375392911"]
fetched_at: "2026-12-24T21:44:41.058678+00:00"
---

# Vers Burst SDKs

## 出来ること

- Vers Burst向けのPythonおよびTypeScript/JavaScript SDK。ファイルの読み書き、NDJSONストリーミング実行、Copy-on-Writeによるbranch・checkout・undo、割り込み、OpenAI function calling用ヘルパーを提供するとREADMEに記載されています。

## 目的・背景

- サブミリ秒のKVMマイクロVMサンドボックスを利用するVers Burstの公式SDKとして公開されています。投稿にある待機時間やベンチマーク値はREADMEでは裏付けられていません。

## 依存関係

- READMEは両SDKをruntime dependencyなしと説明しています。Pythonはurllibとsocket、TypeScriptはネイティブfetchを使用すると記載されています。開発・契約テストの手順にはnpm installが含まれます。

## 実行条件

- Python 3.9以降。TypeScript/JavaScript SDKも提供され、READMEではedge runtimeおよびbrowser safeと説明されています。README記載のデフォルト接続先はhttps://burst.vers.shで、VERS_API_KEYを読み込みます。base_url/baseUrlを指定してセルフホストのvers-vmmにも接続できます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python: `pip install vers-burst` の後、`from vers_burst import Burst`、`burst = Burst()`、`with burst.session() as sh:` でセッションを開き、`sh.exec(...)` などを呼び出します。TypeScript/JavaScript: `npm install vers-burst` の後、`import { Burst } from "vers-burst"`、`const burst = new Burst()`、`await burst.session()` でセッションを開き、利用後に `sh.close()` を呼びます。

## 変更履歴

- 2026-12-24: 初回登録
