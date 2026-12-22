---
name: "Vercel CLI の vercel httpstat でリクエスト遅延を確認する"
genre: "article"
url: "https://vercel.com/changelog/debug-request-latency-with-vercel-httpstat"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135232359431823772"]
fetched_at: "2026-12-22T08:33:12.518991+00:00"
---

# Vercel CLI の vercel httpstat でリクエスト遅延を確認する

## テーマ

- Vercel CLI の `vercel httpstat` を使い、デプロイへのリクエスト時間を確認する公式手順。

## 著者の主張

- Vercel公式記事は、CLI 69.5.0以降をリンク済みプロジェクトのディレクトリで使い、`vercel httpstat /` で本番エイリアス（未設定の場合は最新デプロイ）を対象にできると説明している。特定デプロイを指定する例は `vercel httpstat / --deployment https://my-app-abc123.vercel.app`。出力にはHTTPステータスコードと、DNS lookup、connection、TLS setup、first byte、completionまでの経過時間（秒）が含まれる。記事によれば、独立版 `httpstat` がインストールされていない場合はCLIが `curl` を使う。TLS接続後に最初のバイトを待った時間は、First byteからTLS readyを引いて求める。

## 裏取り・注意点

- 手順と機能説明はVercel公式更新記事の記載に基づく。公式記事はリクエストオプションを `--` の後に渡す場合は `httpstat` が必要とも記載している。ここでは実機での動作や測定値の再現性を独立に確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式更新記事「Debug request latency with `vercel httpstat`」: https://vercel.com/changelog/debug-request-latency-with-vercel-httpstat

## 変更履歴

- 2026-12-22: 初回登録
