---
name: "Qwen4-35B-A3B IQR-V4 Radiance containers"
genre: "model-serving"
url: "https://huggingface.co/StillDeadcode/qwen4-35b-a3b-iqr-v4"
model: "StillDeadcode/qwen4-35b-a3b-iqr-v4"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "量子化比較値は作者が記載した、特定の評価データ・設定での測定結果。独立した再測定や実機での動作確認は未実施で、他の環境・タスクでの品質や必要VRAMを保証しない。READMEの評価手順詳細とレシピ内容は今回確認していない。"
downloads: 181741
likes: 85
created: "2026-12-05"
updated: "2026-12-15"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2130211694915826013"]
fetched_at: "2027-01-02T05:34:03.020572+00:00"
---

# Qwen4-35B-A3B IQR-V4 Radiance containers

## 出来ること

- Qwen4-35B-A3BをRadianceのtrellis形式で量子化した複数サイズのコンテナを提供。モデルカードには各バリアントのファイルサイズ、推定VRAM、BF16基準との比較値が掲載されている。

## 目的・背景

- 作者はIQR-V4量子化済みコンテナを一つのリポジトリにまとめ、複数の量子化サイズを比較できるようにしている。評価値はREADME記載のデータと設定に基づく作者報告。

## 収録ファイル

- READMEの一覧にはiq2rからiq8rまでの`.rad`コンテナが記載されている。各コンテナにBF16 vision towerやDFlash2 drafterなどを含むと説明されている。変換レシピはリポジトリ内の`recipes/`にあると案内されている。

## 実行条件

- Radiance 2.6.0以降が必要。READMEの例では`ngram-placement: disk`を使い、32 GBカードで収まるバリアントの目安と、より大きいバリアントや同時実行向けのTP設定が説明されている。実際の必要資源は選ぶバリアント、設定、環境による。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEのServe例では、`.rad`ファイルのパス、tensor parallel、最大コンテキスト長、KV cache dtype、ngram配置、checkpoint slots、推測トークン数を設定する。Radianceの起動方法や全設定の説明は同README内のServe節とRadiance資料を参照。

## 変更履歴

- 2027-01-02: 初回登録
