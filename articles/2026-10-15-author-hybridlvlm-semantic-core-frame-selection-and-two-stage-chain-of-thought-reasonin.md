---
name: "HybridLVLM: Semantic Core-Frame Selection and Two-Stage Chain-of-Thought Reasoning for Continuous Driver Action Recognition"
genre: "article"
url: "https://hal.science/hal-05904311v1"
published: "2026-10-15"
flags: ["unverified"]
risk_notes: "HALの対象ページは今回取得できず、HAL掲載版のメタデータや本文は直接照合できていない。公開日は同一論文の掲載誌ページで確認。52.0%のVideo-mAPと61.4%のmean F1-scoreは著者らの論文中の実験報告であり、独立実測ではない。実用条件や再現性は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/arnaudmercier/status/2131739156023783896"]
fetched_at: "2026-12-27T08:50:35.039710+00:00"
---

# HybridLVLM: Semantic Core-Frame Selection and Two-Stage Chain-of-Thought Reasoning for Continuous Driver Action Recognition

## テーマ

- 未分割動画を対象に、運転者の注意散漫行動をフレーム単位から時間的に連続した行動区間として認識するHybridLVLMの構成を扱う研究論文。

## 著者の主張

- 論文要旨によると、サンプリングした各フレームを自然言語キャプションに変換し、テキスト言語モデルで注意散漫行動の証拠とコアフレームを選ぶ。オープン語彙検出器で運転者や関連物体の領域を特定し、コアフレームと領域情報を使う2段階のChain-of-Thought推論で各フレームの行動を推定する。その後、時間方向の後処理で連続行動区間を表すaction tubeにする。著者らはUTCDriverActデータセットで、運転データによる学習なしにVideo-mAP 52.0%、STT-IoU 0.3でmean F1-score 61.4%を報告している。また、行動の継続時間に応じて適切なサンプリング密度が異なると述べている。

## 裏取り・注意点

- 掲載誌の論文ページでタイトル、著者、要旨、公開日を確認。数値と手法の説明は著者らによる論文上の報告で、独立した再測定や実環境での動作確認ではない。今回、HALの対象ページは取得できず、HAL掲載版との版差や本文全体は照合できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 掲載誌の論文ページ: https://jst.vn/index.php/dsai/article/view/1572

## 変更履歴

- 2026-12-27: 初回登録
