---
name: "Qwen4-35B-A3B-Enpitsu-JA-GGUF"
genre: "model-serving"
url: "https://huggingface.co/yasono-enpitsu/Qwen4-35B-A3B-Enpitsu-JA-GGUF"
model: "yasono-enpitsu/Qwen4-35B-A3B-Enpitsu-JA-GGUF"
license: "apache-2.0"
downloads: 50178
likes: 39
created: "2026-12-08"
updated: "2026-12-10"
flags: ["unverified"]
risk_notes: "作者による評価はllama.cpp・思考なし・RTX 5090での参考値で、混入抑制は完全ではない。長文脈、画像理解、日本語・英語以外の言語は十分に測定されていない。再現性・実用上の効果は独立確認されていない。モデルカードは最新版として別リポジトリのv2を案内しているが、本候補の説明は指定された元リポジトリの記載に限定した。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/sa38_aojiru100/status/2130190115347853611"]
fetched_at: "2026-12-15T07:32:16Z"
---

# Qwen4-35B-A3B-Enpitsu-JA-GGUF

## 出来ること

- Qwen4-35B-A3Bを基に、日本語回答で英語・中国語などが混ざりにくく、拒否しにくくなるよう改造したUD-Q4_K_XL GGUFモデル。画像用mmproj-BF16.ggufも任意ファイルとして掲載されている。混入抑制や拒否傾向の説明はモデル作者の記述であり、モデルカード記載の評価も作者自身による参考値。

## 目的・背景

- 作者は前作から日本語回答への外国語混入抑制などを改良した非公式コミュニティ派生モデルとして公開。Qwenチームや派生元の作者から公認を受けていないと明記している。

## 収録ファイル

- 改造した本体の分割GGUF 2ファイル（UD-Q4_K_XL、約24.7 GBと11.5 GB）、および任意の画像用mmproj-BF16.gguf。READMEは2つ目のGGUFとmmprojをUnsloth由来の未変更ファイルと説明している。

## 実行条件

- モデルカードはllama.cpp・思考なし・RTX 5090を作者評価の条件として記載。利用時の必須ハードウェア条件や他の実行環境の互換性は、確認できた記載からは確定できない。

対応言語: モデルカードは日本語回答への英語・中国語の混入抑制を目的に記載。その他の自然言語の対応範囲は明確でなく、英語以外を含む言語の評価は十分でない。（出典: https://huggingface.co/yasono-enpitsu/Qwen4-35B-A3B-Enpitsu-JA-GGUF/blob/main/README.md）
日本語対応: 日本語回答を対象とする改造モデル。作者は日本語トークンを保持した改造と日本語向け評価を説明。評価は作者自身の報告であり、独立確認ではない。（出典: https://huggingface.co/yasono-enpitsu/Qwen4-35B-A3B-Enpitsu-JA-GGUF/blob/main/README.md）

## 使い方

- README記載のサンプラー設定: 既定または厳密な形式指示ではpresence_penalty=0.0、繰り返しや冗長化を抑えたい普段使いではpresence_penalty=0.5を推奨。presence_penalty>=1.0やrepeat_penalty=1.08は混入増加・指示追従低下が見られたとして非推奨。これらは作者の報告。

## 変更履歴

- 2026-12-15: 初回登録
