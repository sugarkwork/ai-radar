---
name: "Hy4.1-flash-Unbound-v1.0"
genre: "other"
url: "https://huggingface.co/nokeepai/Hy4.1-flash-Unbound-v1.0"
model: "nokeepai/Hy4.1-flash-Unbound-v1.0"
license: "other"
downloads: 31
likes: 0
created: "2026-12-24"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "拒否応答を抑制し、安全層を再適用していないと作者が明記している。利用者向けに提供する場合は独自のモデレーション層が必要。性能・量子化品質の数値は作者の報告で、独立した再現確認は未確認。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2136448805935472783"]
fetched_at: "2026-12-25T21:29:13Z"
---

# Hy4.1-flash-Unbound-v1.0

## 出来ること

- Tencent Hy4.1-flash由来の220B（作者ページ表記では220B-A11.3B）モデルを利用できる。作者は拒否応答を抑制したモデルと説明し、安全層を再適用していないため、利用者向けに提供する場合は独自のモデレーション層を設けるよう案内している。

## 目的・背景

- nokeep labsがTencent Hy4.1-flashを元に公開したモデル。作者ページにはBF16、GGUF、Basaltの各形式が案内されている。

## 収録ファイル

- 対象リポジトリは410.3 GiB、132 shardのBF16チェックポイント。GGUF版とBasalt版は別リポジトリで配布される派生形式。

## 実行条件

- 作者ページはBF16版について、SGLangとDFly2.1を使い8×H100/H200または4×B200での実行を案内している。GGUF版・Basalt版には別の必要条件があるため、対象BF16配布物の条件と混同しないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者ページはBF16版をSGLangで提供する手順を案内している。作者案内では、BF16版の実行にSGLangとDFly2.1を用いる。

## 変更履歴

- 2026-12-25: 初回登録
