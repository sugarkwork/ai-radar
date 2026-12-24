---
name: "Scaling Managed Agents: Decoupling the brain from the hands"
genre: "article"
url: "https://www.anthropic.com/research/managed-agents"
published: "2026-04-08"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/AKhomssi/status/2133885142175261009"]
fetched_at: "2026-12-24T18:34:02.661750+00:00"
---

# Scaling Managed Agents: Decoupling the brain from the hands

## テーマ

- 長時間動作するエージェントを拡張・復旧しやすくするため、Claudeとハーネスを「brain」、実行環境やツールを「hands」、イベントログをsessionとして分離し、それぞれの境界を安定したインターフェースでつなぐ設計。

## 著者の主張

- Anthropicの著者らは、ハーネスをコンテナ外に置き、セッションログをハーネスから独立させることで、実行環境やハーネスが失敗しても再生成・再開できる設計を説明している。例として、実行環境を `execute(name, input) → string` で呼び出し、`provision({resources})` で初期化すること、ハーネスを `wake(sessionId)` で起動して `getSession(id)` からイベントを復元すること、イベントを `emitEvent(id, event)` で記録することを挙げる。認証情報をサンドボックスから隔離する方法として、リポジトリ用トークンを初期化時に使ってローカルGit remoteを設定する方法や、MCPプロキシがVaultからOAuth認証情報を取得する方法も記載。セッションログをコンテキストウィンドウ外に保持し、`getEvents()` で必要なイベント範囲を取得してハーネス側で加工する設計を示している。著者らはこのアーキテクチャでp50のTTFTが約60%、p95が90%超低下したと報告しているが、記事内の報告値であり独立測定ではない。

## 裏取り・注意点

- Anthropicの公式記事本文に設計説明とインターフェース例があるため、記事そのものを手順・設計知識の出典として扱う。記載された設計や性能値の独立再現・実用性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Anthropic Engineering, “Scaling Managed Agents: Decoupling the brain from the hands”

## 変更履歴

- 2026-12-24: 初回登録
