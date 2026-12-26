---
name: "EmbodiedBrain: 3D Visual Harness for Embodied Agents"
genre: "article"
url: "https://aim-uofa.github.io/EmbodiedBrain/"
published: "2026-11-29"
flags: ["unverified"]
risk_notes: "コードはプロジェクトページで「Coming Soon」とされ、現時点で再現実行できる配布物は確認できない。GOAT-Benchの数値は論文著者らの報告で、独立実測ではない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132324705814356420"]
fetched_at: "2026-12-26T20:24:45.511367+00:00"
---

# EmbodiedBrain: 3D Visual Harness for Embodied Agents

## テーマ

- EmbodiedBrainは、視覚言語モデル（VLM）をナビゲーションや環境内タスクに接続する3Dビジュアル・ハーネス。公式ページの例では、モデルが現在の一人称画像、占有BEV、選択されたシーン記憶を参照し、BEV上の移動可能地点を選択する。制御器がその点をワールド座標に対応付けて経路を実行し、次の観測をモデルへ戻す。

## 著者の主張

- 著者らは、タスク進捗・物体位置・視覚的証拠・シーン知識を記憶バンクに保持し、同じ環境内の連続した目標間でシーン記憶を再利用できると説明している。GOAT-Benchのval-unseen評価では、Qwen3.8-27Bを用いて成功率66.5%、SPL 46.1%を報告。比較表にはEvoMemNavの成功率59.6%、SPL 38.9%も掲載されている。これは論文・プロジェクトページ上の著者らの評価結果であり、独立実測を示すものではない。

## 裏取り・注意点

- 公式ページには、寝室で以前見た電子レンジの画像目標を受け、記憶された電子レンジ位置を参照しつつ、別の到達可能なウェイポイントを選び、制御器の実行後に新しい観測を得るGOAT-Benchの記録例がある。追加の判断後に目標を確認する記録も示されている。公式ページは、記憶内容の編集と環境動作の実行、モデル選択点の3D座標への対応付け、制御器による経路処理を説明している。プロジェクトページではコードはComing Soon。実行環境や再現手順を独立に確認できる配布コードは確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式プロジェクトページ（構成・記録例・GOAT-Bench評価・コード公開状況）: https://aim-uofa.github.io/EmbodiedBrain/\narXiv論文ページ（論文情報・著者報告）: https://arxiv.org/abs/2611.39655

## 変更履歴

- 2026-12-26: 初回登録
