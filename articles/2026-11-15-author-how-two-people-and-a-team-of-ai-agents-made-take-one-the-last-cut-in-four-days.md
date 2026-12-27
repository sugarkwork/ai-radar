---
name: "How two people and a team of AI agents made Take One: The Last Cut in four days"
genre: "article"
url: "https://bokostudio.itch.io/take-one-the-last-cut/devlog/1781948/how-two-people-and-a-team-of-ai-agents-made-take-one-the-last-cut-in-four-days"
published: "2026-11-15"
flags: ["unverified"]
risk_notes: "技術上の出来事・数値・手法は記事著者の報告であり、独立検証は未実施。記録方法は記事に記載されているが、手順や結果の再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124807167140368567"]
fetched_at: "2026-12-27T10:37:35.076615+00:00"
---

# How two people and a team of AI agents made Take One: The Last Cut in four days

## テーマ

- Unreal Engine 5.8とエディター内蔵MCPサーバーを介してAIコーディングエージェントを使い、2人で4日間のゲームジャム作品を制作した記録。視覚チェック、autopilotによる反復テスト、人間のプレイテスト、並列エージェント運用で発生した問題と対処を扱う。

## 著者の主張

- 著者によると、エージェントが作ったautopilotは決められた経路を走り、ゲートを滑り抜け、障害物をダッシュで避けた。2.5秒ごとのキャプチャをコンタクトシートに並べることで、ログでは見えにくい浮遊物やカメラの向きなどを発見した。一方、autopilotがジャンプしなかったため、ボスのレーザーを越えるのに必要なジャンプの高さの不整合は人間がプレイして発見した、と報告している。著者は、出荷対象をテストすること、画面を人が確認すること、反復テストに加えて測定を使うこと、作業バッチごとに保存・コミットすることを教訓として挙げる。

## 裏取り・注意点

- 記事は著者2名の開発記録で、記事内ではログ、固定カメラの記録、Git履歴を根拠としている。ここでの数値や不具合、改善効果は著者の報告として扱う。独立した実機検証や同じ手順での再現は確認していない。記事は事前に用意したツール類や観測方法を説明するが、完全な設定手順一式を提供するものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [開発ログ（Yogev Bokobza・Tomer Menashe、2026-11-15公開）](https://bokostudio.itch.io/take-one-the-last-cut/devlog/1781948/how-two-people-and-a-team-of-ai-agents-made-take-one-the-last-cut-in-four-days)

## 変更履歴

- 2026-12-27: 初回登録
