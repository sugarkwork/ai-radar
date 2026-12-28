---
name: "autodecoder"
genre: "coding-agent"
url: "https://github.com/JetBerri/wazuh-autodecoder"
repo: "JetBerri/wazuh-autodecoder"
license: "GPL-2.0"
stars: 2
language: "Python"
created: "2026-12-09"
updated: "2026-12-09"
forks: 0
open_issues: 0
commits_30d: 63
commit_cadence: "daily"
commits_90d: 63
size_kb: 1526
archived: false
flags: ["unverified"]
risk_notes: "READMEの公開内容は提示された範囲で確認。評価値はREADME記載の手動テストセットおよびE2E実行結果で、独立した再現確認はしていない。README中のmodel.urlの値は非公開として省略されている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/rS_alonewolf/status/2131077987386736915"]
fetched_at: "2026-12-28T02:28:52.889274+00:00"
---

# autodecoder

## 出来ること

- Wazuhが未対応のログ形式について、未解析イベントを形式ごとにまとめ、CPU上で動く1.5Bモデルにデコーダーを生成させます。提案前にwazuh-logtestで検証し、管理者が確認してから手動で適用します。READMEでは、この版が扱うのはsyslogヘッダーの有無を問わないkey=value形式で、自由文形式は未対応として報告すると説明しています。

## 目的・背景

- Wazuhでデコーダーのないログはフィールドが抽出されず、ルールで利用できません。本リポジトリは未解析ログからデコーダー案を作り、人が確認・導入する流れを提供します。

## 依存関係

- README記載の要件はPython 3.11以上、uv、Docker、llama.cppのllama-serverです。Wazuh Managerへの導入ではWazuh 4.xとllama-serverも必要です。

## 実行条件

- READMEのQuickstartはUbuntu 24.04上のDocker Wazuh Manager 4.14.11を使う例を掲載しています。モデルのQ8_0 GGUFはCPU実行に対応し、READMEでは4スレッドで十分としています。Q8_0のサービス稼働時RAMは1.8〜3.3 GBと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、リポジトリをcloneして`make install`、`make lab`を実行し、配布モデルページから`autodecoder-1.5b-Q8_0.gguf`を取得することです。その後、`uv run autodecoder examples`で例を確認し、`uv run autodecoder propose --example vpn-gateway --model autodecoder-1.5b-Q8_0.gguf`で提案を試します。自分のログには`uv run autodecoder propose my.log --model autodecoder-1.5b-Q8_0.gguf --out my_decoder.xml`を使います。

## 変更履歴

- 2026-12-28: 初回登録
