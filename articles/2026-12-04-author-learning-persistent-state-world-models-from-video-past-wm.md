---
name: "Learning Persistent-State World Models from Video (PAST-WM)"
genre: "article"
url: "https://arxiv.org/abs/2612.06840"
published: "2026-12-04"
flags: ["unverified"]
risk_notes: "コードは公式プロジェクトページで「coming soon」とされており、利用可能性は確認できない。論文記載の性能は著者らの評価結果で、独立実測ではない。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2130225886532104471"]
fetched_at: "2027-01-02T02:21:30.313418+00:00"
---

# Learning Persistent-State World Models from Video (PAST-WM)

## テーマ

- 動画履歴から、観測時点では見えない過去の操作の影響も保持する状態表現を学習し、その状態上で手順計画とオンラインの作業ミス検出を行う世界モデル PAST-WM。

## 著者の主張

- 論文では、動画履歴に条件付けた状態表現、逆・順方向のアクションダイナミクス、複数ステップの予測学習を組み合わせ、言語で指定した目標状態に近づく候補手順を選ぶ方法を説明している。オンラインミス検出では、過去と現在の動画クリップから状態を更新し、各ステップのミス確率を推定する。著者らは、WorldPrediction と新設の PROSE-Bench で手順計画を評価し、CaptainCook4D、HoloAssist、IMPACT-ego、IndustReal などでオンラインミス検出を評価したと報告。PROSE-Bench は515問、24レシピ。これらは論文に記載された著者らの評価であり、独立実測ではない。

## 裏取り・注意点

- 論文本文でモデル構成、候補シーケンスの状態空間での評価方法、ベンチマーク構成を確認。著者らの公式プロジェクトページでも二つの評価タスクと PROSE-Bench の概要を確認した。論文が示す計画課題は提示された候補手順から選択する評価であり、物理環境でロボット等が自律実行することの実証とは区別される。コードの提供状況は公式ページで「coming soon」とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文: https://arxiv.org/abs/2612.06840
著者らの公式プロジェクトページ: https://vision.cs.utexas.edu/projects/PAST-WM/

## 変更履歴

- 2027-01-02: 初回登録
