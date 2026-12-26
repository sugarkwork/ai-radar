---
name: "Qwen4-35B-A3B MTP Q4_0 tables GGUF"
genre: "model-serving"
url: "https://huggingface.co/DevParker/qwen4-35b-a3b-mtp-q4-tables-gguf"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "速度比較はページ記載の特定のモデル構成・GPU・プロンプト・設定に限られる。別のチェックポイントや環境での互換性・性能は未確認で、作者も個別確認を案内している。"
model: "DevParker/qwen4-35b-a3b-mtp-q4-tables-gguf"
downloads: 849
likes: 2
created: "2026-12-11"
updated: "2026-12-11"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2132597640277725220"]
fetched_at: "2026-12-26T13:02:12.968505+00:00"
---

# Qwen4-35B-A3B MTP Q4_0 tables GGUF

## 出来ること

- Qwen4-35B-A3B系チェックポイント向けの投機的生成用ドラフトGGUF。ページには、元のQwen4-35B-A3B UD-IQ4_XS、Heretic SMX4_L、Unbound v1.3 Q4_K_Mとの組み合わせが記載されている。対象モデル本体は別途必要。

## 目的・背景

- MTPドラフトの入力埋め込みと出力射影をQ8_0からQ4_0へ再量子化した配布物。配布者は、上記の特定構成をLinux・RTX 4090で確認したと説明している。性能値は配布ページ上の作者報告であり、独立測定ではない。

## 収録ファイル

- 配布ページによれば、ドラフトGGUFは1,020.3 MiBで、248,320個のtoken IDを保持する。30個の残りのテンソルは上流版と一致し、56個のメタデータ項目を確認したと記載。再構築スクリプトとベンチマーク手順もページに掲載されている。

## 実行条件

- 互換性のあるllama.cppビルドと、対応するQwen4-35B-A3B系ターゲットGGUFが必要。例では `--spec-type draft-mtp` と `--spec-draft-model` を指定する。元モデルUD-IQ4_XSでは対応する外部Engramファイルも指定するよう案内されている。アーキテクチャ、tokenizer、token ID順、投機的デコード方式が異なる場合や別のfine-tuneでは互換性が保証されない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging Face CLIでドラフトGGUFを取得し、既存のllama-server起動時に `--spec-type draft-mtp --spec-draft-model <ドラフトGGUF> --spec-draft-n-max 2` を追加する例がある。起動後、応答のtimingsに `draft_n` と `draft_n_accepted` が正の値で出ることを確認する手順も記載されている。詳細なHeretic設定例と再構築・比較コマンドは配布ページを参照。

## 変更履歴

- 2026-12-26: 初回登録
