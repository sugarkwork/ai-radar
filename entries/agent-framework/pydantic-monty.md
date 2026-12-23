---
name: "Monty"
genre: "agent-framework"
url: "https://github.com/pydantic/monty"
repo: "pydantic/monty"
license: "MIT"
stars: 9540
language: "Rust"
created: "2023-05-28"
updated: "2026-12-22"
forks: 561
open_issues: 303
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 32308
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は「无需沙箱」（サンドボックス不要）と述べるが、公式READMEはMontyをPythonサンドボックスとして説明している。また投稿のMonty 0.004msという測定値は、READMEの稼働中プールから1ms未満という記載と異なる。 投稿の「无需沙箱（サンドボックス不要）」は公式READMEの説明と食い違う。Monty自体がサンドボックスとして説明されている。また投稿の0.004msという数値はREADMEの「稼働中プールから1ms未満」という記載と一致せず、同じ測定条件か確認できない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/wngxiochun41015/status/2135383342249877857"]
fetched_at: "2026-12-23T07:13:35.604446+00:00"
---

# Monty

## 出来ること

- 公式READMEでは、AI生成コードを実行するPythonサンドボックスとして紹介されている。ファイルシステム、環境変数、ネットワークにはサンドボックス内から直接アクセスできず、渡した関数やマウントを通じてホストに接続する。

## 目的・背景

- コンテナベースのサンドボックスでLLM生成コードを実行する際の遅延、複雑さ、コストを避けることを目的としている。READMEは、稼働中のプールから新しいOSS Montyサンドボックスを起動する時間を1ms未満と説明している。

## 依存関係

- README記載の導入方法は、Pythonが `uv add pydantic-monty`、JavaScript/TypeScriptが `npm install @pydantic/monty`、Rustが `cargo add monty`。

## 実行条件

- OSS版はPython 3.15サンドボックスとして説明されている。ファイルシステム、環境変数、ネットワークはサンドボックス内に存在せず、ホストとの連携には渡す関数やマウントを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonの例では `from pydantic_monty import Monty` で読み込み、`with Monty() as pool:` と `pool.checkout()` でセッションを取得する。`session.feed_run(code, inputs={...}, external_lookup={...})` にコード、入力値、ホスト側で実行する関数を渡して実行する。READMEの例では `nutrition` 関数がホスト側で実行され、その戻り値だけをサンドボックスが受け取る。

## 変更履歴

- 2026-12-23: 初回登録
