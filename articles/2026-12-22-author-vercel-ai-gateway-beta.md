---
name: "Vercel AI Gateway のバッチ処理（beta）"
genre: "article"
url: "https://vercel.com/changelog/batch-processing-now-available-on-ai-gateway"
published: "2026-12-22"
flags: []
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/0xwolverines/status/2135737479462273395"]
fetched_at: "2026-12-24T02:53:58.672972+00:00"
---

# Vercel AI Gateway のバッチ処理（beta）

## テーマ

- Vercel AI Gatewayのバッチ処理がbeta提供になったという、Vercel公式の変更記事。評価、分類、一括抽出など、即時応答を必要としないテキスト生成ジョブを対象としている。

## 著者の主張

- Vercelは、バッチを各プロバイダーのネイティブAPIへ送り、プロンプトや応答をVercel側では保存しないと説明している。また、プロバイダーの割引バッチ料金が適用され、Gateway側の加算はないとしている。これらは記事の説明であり、独立に料金請求やデータ処理を測定した結果ではない。

## 裏取り・注意点

- 記事掲載のAI SDK例では、`experimental_startBatch`でリクエストを送信し、返されたbatchを保存して`experimental_getBatchStatus`で状態を確認し、完了後に`experimental_getBatchResults`で結果を読む。送信時に`webhookUrl`を渡す方法も記載されている。1バッチ内のリクエストは同じモデルを使い、結果は順不同で返る場合があるため、`id`または`custom_id`で対応付ける。処理は24時間以内に完了すると記事は説明する。上流プロバイダーが結果取得または期限切れまで入出力を保持するため、Zero Data RetentionおよびAudited ZDRの対象外で、いずれかが有効な場合は送信時に失敗すると明記されている。beta機能であり、実運用での挙動・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Vercel公式変更記事「Batch processing now available in beta on AI Gateway」（2026-12-22）。記事内にAI SDKの送信・状態確認・結果取得例と、モデル単位・順不同・ZDR制約の説明がある。

## 変更履歴

- 2026-12-24: 初回登録
