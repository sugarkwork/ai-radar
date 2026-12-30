---
name: "ローカルLLMでクレーンシミュレーターを作成・比較した報告"
genre: "article"
url: "https://x.com/ai_hakase_/status/2138157394781733297"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "スコアは投稿者がAstra 6.3で179項目を評価した結果で、独立評価ではない。各設定1回のみで、推論レベルやツールも異なるため量子化単独の効果は判定できない。トークン速度・制作時間・ミッション達成状況は投稿者の報告で、独立再測定はしていない。"
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/ai_hakase_/status/2138157394781733297"]
fetched_at: "2026-12-30T12:38:57.606748+00:00"
---

# ローカルLLMでクレーンシミュレーターを作成・比較した報告

## テーマ

- ローカルLLMなど5設定に、Three.jsを使った単一HTMLの3Dクレーンシミュレーターを作らせ、生成物を比較した投稿者の報告。課題には振り子挙動、風、衝突、積荷、3つのミッション、4種類のカメラなどが含まれる。

## 著者の主張

- 投稿者は、各設定で初回生成を1回行い、要件を見直して修正する追加パスも1回実施。最終ビルドをブラウザテストとコード確認を含む179項目・10カテゴリで採点したと説明している。報告スコアはNemoChonk Nano 95B A7B（Gufo、UD-Q4）が93.7〜95.7、同モデル（LM Studio、MXFP4）が93.2〜95.1、Qwen4 35B A3Bが93.0〜94.0、Muse Glimmer 1.5が91.2〜92.5、Sonnet 5が84.5〜85.5。投稿者によれば、3ミッションを完了できたのは最初のNemoChonk設定のみ。Sonnet 5のビルドでは過負荷で積荷を落とした後も勝利画面が出た事例があったという。

## 裏取り・注意点

- 投稿者本人の詳細記事では、実行環境をASUS ROG Flow Z13（AMD Strix Halo、Ryzen AI Max+ 395、メモリ128 GB）とし、ローカルモデルにはLM Studio Bionic、Sonnet 5にはDevin IDEを使用したと記載。各設定の試行は1回で、上位3設定のスコア範囲は重複している。ツールと推論レベルも揃っていないため、量子化方式だけの差を示す比較ではない。スコア、速度、達成状況はいずれも記事投稿者の報告として扱う。実機での再検証はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対象投稿: https://x.com/ai_hakase_/status/2138157394781733297
投稿者本人の詳細記事: https://www.reddit.com/r/LocalLLaMA/comments/1yvpz56/i_asked_4_local_llms_and_sonnet_5_to_build_a/
課題プロンプト: https://localllmking.github.io/prompt.html

## 変更履歴

- 2026-12-30: 初回登録
