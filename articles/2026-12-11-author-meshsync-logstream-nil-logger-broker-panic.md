---
name: "MeshSync logstreamでnilのLogger／Brokerを扱う際のpanic報告"
genre: "article"
url: "https://github.com/meshery/meshsync/issues/708"
published: "2026-12-11"
flags: []
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/samtagon38824/status/2131261564221317240"]
fetched_at: "2026-12-27T20:30:30.793769+00:00"
---

# MeshSync logstreamでnilのLogger／Brokerを扱う際のpanic報告

## テーマ

- MeshSyncの`logstream` handlerで`Log`または`Broker`がnilの場合に、nil-pointer dereferenceによるpanicが起きるという不具合報告。

## 著者の主張

- 投稿者は、`streamLogs`内の複数のErrorログ呼び出しと`awaitLogStreamStop`のDebugログ呼び出しで`h.Log`のnil確認がなく、`h.Broker.Publish(...)`にもnil確認がないため、該当経路でpanicすると説明している。期待動作として、Loggerのnil確認と、Brokerがnilの場合にpanicせずセッションを正常に片付ける処理を挙げている。

## 裏取り・注意点

- Issue本文に再現条件が記載されている。`Handler`を`Log: nil`または`Broker: nil`で構築し、`GetLogs(...).Stream(ctx)`がエラーを返す経路、または`awaitLogStreamStop`が停止通知を受け取る経路を実行するというもの。これらは投稿者による報告・提案であり、独立した実行検証は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- MeshSync公式リポジトリのIssue #708。

## 変更履歴

- 2026-12-27: 初回登録
