---
name: "What's new in Hindsight Coding Agents 0.10"
genre: "article"
url: "https://hindsight.ai/oss/blog/2026/12/24/coding-agents-0-10"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "著者はHermesプラグインで20ターンの会話を1回測定し、約80%少ないトークンで同程度の事実を学習したと報告している。記事も数値を概算としている。独立実測および実用・再現性は未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/twryunosuke/status/2137489988455411747"]
fetched_at: "2026-12-28T19:10:33.562576+00:00"
---

# What's new in Hindsight Coding Agents 0.10

## テーマ

- Hindsight Coding Agents 0.10の変更点と設定。Sessionsを使った会話の保存、対応エージェントの追加、回答の根拠となった記憶の表示、関連リポジトリ間での記憶共有などを解説する。

## 著者の主張

- 記事によると、会話をSessionsにまとめて送り、10メッセージごと、またはセッションが10分間静かなときに保存する。著者はHermesプラグインで20ターンの会話を1回実行し、保存回数が20回から2回、モデル呼び出しが168回から29回になり、約80%少ないトークンでほぼ同じ事実を学習したと報告している。記事はこの数値を単一実行の概算としている。`reflectIncludeSources: true`を設定すると回答とともに参照した記憶のID・文書・テキストを返す。Sessions利用にはHindsight 1.4またはHindsight Cloudが必要で、Sessions非対応または無効のサーバーではターンごとの保存にフォールバックする。

## 裏取り・注意点

- 公式記事に記載された仕組み、設定値、要件、制約を確認した。トークン削減値と学習内容の同等性は記事著者の測定報告であり、独立に確認された結果ではない。記事には20ターンの会話を使った1回の測定と明記され、他の会話や環境での効果・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Hindsight公式記事「What's new in Hindsight Coding Agents 0.10」

## 変更履歴

- 2026-12-28: 初回登録
