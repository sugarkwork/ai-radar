---
name: "GameRecon: Benchmarking and Advancing Interactive World Reconstruction through Recursive Self-Improvement"
genre: "article"
url: "https://arxiv.org/abs/2612.08539"
published: "2026-12-05"
flags: ["unverified"]
risk_notes: "ベンチマーク一式とReconEvolve-rsiのコードは、著者の公式リポジトリで整理・公開準備中とされ、今回利用できることは確認できていない。論文の実験結果・改善幅は著者らの報告であり、独立した再現確認ではない。"
type: "article"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/Maxdkhye/status/2132098901939462318"]
fetched_at: "2026-12-14T12:31:54.628621+00:00"
---

# GameRecon: Benchmarking and Advancing Interactive World Reconstruction through Recursive Self-Improvement

## テーマ

- ゲームのソースコードを見ず、操作と観察を通じて仕組みを推定し、オフラインで動く複製を作るマルチモーダルエージェントの評価・改善研究。

## 著者の主張

- 著者らは、Web系・Three.js・Godotの32ゲームを使うGameRecon-Benchと、実行時・描画・ソースコードの証拠を機能別の基準で評価する方法を提示する。10種類のモデル・ハーネス構成では、進行や勝敗の再現がセッション制御・復旧より難しかったと報告する。また、モデル重みを更新しないReconEvolve-rsiについて、未見8ゲームで初期エージェントよりIntrinsic Logicが17.62点、External Renderingが31.45点向上したと報告している。これらは論文中の著者らの実験報告である。

## 裏取り・注意点

- arXivの要旨と公開日を確認。著者の公式GitHub READMEも確認し、論文の概要と32ゲーム・10構成という説明は一致する。READMEによればベンチマークのハーネス・タスク群・自己改善コードは整理・パッケージ化中で、公開済みの実行可能な一式は確認できない。論文・READMEに記載された実験結果を独立に再現したものではない。投稿文の独立開発者向け4項目の受け入れ基準や商用の品質検査ツール案は投稿者の提案であり、論文の検証済み結論とは区別する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日: https://arxiv.org/abs/2612.08539
著者の公式プロジェクトREADME: https://github.com/learnmorezhan/GameRecon

## 変更履歴

- 2026-12-14: 初回登録
