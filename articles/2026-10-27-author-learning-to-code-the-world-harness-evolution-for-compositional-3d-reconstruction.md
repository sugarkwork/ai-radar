---
name: "Learning to Code the World: Harness Evolution for Compositional 3D Reconstruction"
genre: "article"
url: "https://arxiv.org/abs/2610.37046"
published: "2026-10-27"
flags: ["unverified"]
risk_notes: "記載した性能値と効果は論文著者らの評価報告で、独立した再現・実機検証は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2131539542050292217"]
fetched_at: "2026-12-27T14:57:30.379325+00:00"
---

# Learning to Code the World: Harness Evolution for Compositional 3D Reconstruction

## テーマ

- SceneEvolveは、画像から編集可能な構成的3Dシーンを再構成する枠組み。SceneActでパラメーター付きプリミティブ、階層的なオブジェクト構成、意味的な空間関係を表現し、Blenderの操作へ変換する。SceneHarness-RSIは、開発用データで再構成を評価しながら、エージェントが使う再構成ハーネスを改善する。

## 著者の主張

- 著者らは、モデルの重み、SceneActの操作仕様、実行バックエンドを固定したままハーネスを進化させ、選択後のハーネスは教師エージェントなしで未知シーンに適用できると説明している。論文の要旨では、Qwen3.8-27Bでベースモデル比の平均推論時間47.0%減、GPT-5.6-Solとの比較で再構成品質32.3%増・平均相当デプロイ費用59.8%減と報告。これらは著者らの実験結果であり、一般的な性能保証ではない。

## 裏取り・注意点

- 論文本文が、SceneActの構成とSceneHarness-RSIの提案・実行・評価・採用のループを説明しているため、手順の根拠は論文そのもの。公開リポジトリのREADMEにはPython 3.11以降、Blender、Codex CLI、Qwen/OpenAI APIキーを使うセットアップ例がある。投稿の説明と論文・READMEは概ね一致する。投稿にあるARKitScenesの個別値などは投稿者の要約として扱い、ここでは論文要旨で確認できた範囲の集約値に留めた。論文の性能評価や手順の実用性・再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文・公開日: https://arxiv.org/abs/2610.37046
著者らのコードとセットアップREADME: https://github.com/haoyu-agent/SceneEvolve_Code

## 変更履歴

- 2026-12-27: 初回登録
