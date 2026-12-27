---
name: "Harness, Loop and Graph: How to Build AI Agents That Actually Finish the Job"
genre: "article"
url: "https://x.com/i/article/2131656733340688384"
published: "2026-12-12"
flags: ["unverified"]
risk_notes: "unverified: 記事中の設計例・効果について独立した実装検証や実測は確認していない。成功例は説明用の仮想例を含み、記事の有用性や一般的な効果を実証するものではない。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/SolhawkGo/status/2132038061626392931"]
fetched_at: "2026-12-27T05:18:08.183757+00:00"
---

# Harness, Loop and Graph: How to Build AI Agents That Actually Finish the Job

## テーマ

- AIエージェントを取り巻く実行環境、反復検証、複数処理のworkflow graphを、harness・loop・graphの3層に分けて設計する方法。

## 著者の主張

- 著者は、成果の違いをモデルの賢さだけで説明せず、実行環境の境界、失敗後のフィードバックと停止条件、作業間の依存関係を設計することが重要だと述べる。記事では、完了条件を先に定義し最小限のツールを与える、複数例を手動で試して検出可能な失敗にvalidatorを加える、上限と停止条件を持つ修復loopを作る、その後に依存関係や独立分岐が必要な箇所だけgraphへ分割する、という順序を提案。loopではモデルの自己申告でなく証拠に基づいて完了を判定し、成功・予算切れ・停滞の終了条件を設ける。graphではnode間の入出力契約、並列化の条件、失敗時に無効化して再実行する範囲、不可逆な操作の承認gateを設計する。これらは記事著者の説明と提案であり、独立した効果測定ではない。

## 裏取り・注意点

- 著者本人のX記事の公開ミラーで、本文に完了条件の例、loopのtrigger/goal/state/action/evidence/feedback/exit、成功・予算・停滞の終了条件、chain/router/fan-out/join/cycleのgraph形状、最初は単一タスクから段階的に構築する手順を確認した。引用可能な技術根拠の原文：「Start with one repeated task that has a usable definition of done.」「Then: introduce a bounded repair loop. Persist its artifacts and terminal states.」「Only after that: separate work into nodes where you have genuine dependencies, independent branches or distinct context requirements.」記事内の例は設計説明用で、実機での再現性・効果は未確認。Xの指定記事URLは閲覧ツールで直接取得できず、著者名・記事タイトル・日付を示す公開ミラーを本文確認に利用した。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象記事（X）: https://x.com/i/article/2131656733340688384
著者本人の記事の本文確認に使った公開ミラー: https://xitter.gq/0xjmori/article/2131733742292963674

## 変更履歴

- 2026-12-27: 初回登録
