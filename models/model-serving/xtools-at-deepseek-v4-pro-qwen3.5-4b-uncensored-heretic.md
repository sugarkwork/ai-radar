---
name: "DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic"
genre: "model-serving"
url: "https://huggingface.co/xtools-at/DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic"
model: "xtools-at/DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic"
license: "apache-2.0"
downloads: 9752
likes: 279
created: "2026-11-02"
updated: "2026-11-17"
flags: ["unverified"]
risk_notes: "拒答数5/100、元モデル99/100、KL divergence 0.0378は配布者がモデルカードに記載した評価値で、評価手順や独立検証は確認できていない。投稿にある「2〜3GBのGGUF」「8GB GPU・MacBook・内蔵GPUで実行可能」は対象リポジトリのREADMEで確認できず、この配布物はSafetensorsと記載されている。"
type: "model"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/mingzi206/status/2121842277308043377"]
fetched_at: "2026-12-17T19:08:02Z"
---

# DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic

## 出来ること

- 配布ページでは、Jackrong/DeepSeek-V4-Pro-Qwen3.5-4BをHeretic v2.0.0で変更した実験的な4B級テキスト生成モデルと説明している。用途として数理・STEMの推論や構造化された指示への応答を挙げるが、これは配布者の説明であり、独立評価ではない。

## 目的・背景

- 配布者は、元モデルの拒答傾向を調整する目的で作成したと説明している。モデルカード記載のARA設定はstart_layer_index=16、end_layer_index=32。拒答数5/100、元モデル99/100、KL divergence 0.0378も配布者の報告値。試験プロンプト、評価条件、独立再現は確認できていない。

## 収録ファイル

- Hugging Faceの対象ページはモデル形式をSafetensors、ライセンスをApache-2.0と表示。投稿にあるGGUF配布・ファイルサイズはこの対象リポジトリで確認できない。別リポジトリの量子化物の情報は対象モデルの収録物として扱わない。

## 実行条件

- 対象ページにはTransformers形式のモデルとして掲載されているが、必要なハードウェア、メモリ量、対応OS、依存関係の完全な要件は確認できていない。投稿の「8GB GPU」「MacBook」「内蔵GPUで実行可能」という主張は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 対象ページのInference API例は、Hugging FaceのInferenceClientからmodel="xtools-at/DeepSeek-V4-Pro-Qwen3.5-4B-UNCENSORED-heretic"を指定し、messagesにユーザー入力を渡してclient.chat.completions.createを呼び出す形式。これはページ上の使用例で、API提供状況や利用条件を独立に確認したものではない。

## 変更履歴

- 2026-12-17: 初回登録
