---
name: "DeepSeek-V4.1-Flash-1214-OBLITERATED"
genre: "other"
url: "https://huggingface.co/OBLITERATUS/DeepSeek-V4.1-Flash-1214-OBLITERATED"
model: "OBLITERATUS/DeepSeek-V4.1-Flash-1214-OBLITERATED"
license: "other"
flags: ["unverified"]
risk_notes: "拒否応答を減らした研究用モデルで、危険な出力が生じる可能性がある。性能数値は作者による報告で独立検証は未確認。商用利用にはLysios EngineeringとVenice双方の書面許諾が必要。"
downloads: 624
likes: 43
created: "2026-12-18"
updated: "2026-12-20"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/SlipperyGem/status/2134457162198122567"]
fetched_at: "2026-12-21T12:39:55Z"
---

# DeepSeek-V4.1-Flash-1214-OBLITERATED

## 出来ること

- テキスト生成用モデル。作者はチャットと推論モードへの対応、拒否応答の低減を報告している。評価結果は作者の測定による。

## 目的・背景

- DeepSeek-V4.1-Flash-1214を基にしたAI安全性、アラインメント、レッドチーム、機械論的解釈の研究向け配布。

## 収録ファイル

- 48分割のSafetensors重み、config.json、chat_template.jinja、README.md、LICENSE、RELEASE_RECORD.mdなど。

## 実行条件

- モデルカードはvLLMを案内し、8分割のテンソル並列を起動例として示す。必要GPUメモリの最小値は不明。非商用利用と再配布には独自ライセンス条件がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元モデルカードのQuickstartにvLLMの起動例がある。利用前にLICENSEと対象リビジョンを確認する。

## 変更履歴

- 2026-12-22: 初回登録
