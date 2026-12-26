---
name: "SC117 Qwen4-35B-A3B-abliterated-UD-GGUF"
genre: "other"
url: "https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF"
model: "SC117/Qwen4-35B-A3B-abliterated-UD-GGUF"
license: "apache-2.0"
downloads: 11218561
likes: 1922
created: "2026-12-04"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "作者記載の評価は対象tier・サンプル数・実行条件に限定され、小規模検査で広範な性能改善や能力損失ゼロを証明しないと明記されている。配布者は拒否動作が変化する研究・レッドチーム用リリースとして、回答確認と本番利用時の独立したモデレーション・アクセス制御を求めている。"
type: "model"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/wquguru/status/2133076600950546650"]
fetched_at: "2026-12-26T07:01:40.604475+00:00"
---

# SC117 Qwen4-35B-A3B-abliterated-UD-GGUF

## 出来ること

- Qwen4-35B-A3Bを基に、拒否動作を減らす変更を施したGGUFモデル。作者は元の能力をできるだけ保つことを意図した変更と説明している。9種類のUD量子化tierを提供し、画像入力には別途mmproj-BF16.ggufが必要。Hugging Faceのモデルカードでは、UD-Q4_K_Mの拒否率、テキストドリフトなどの検査結果を提示しているが、記載されたtier・条件・サンプルの範囲に限られる。

## 目的・背景

- SC117による独立した研究・レッドチーム向けリリース。モデルカードは拒否動作が変わるため重要な回答を確認するよう案内し、エンドユーザー向けに展開する場合は独立したモデレーションとアクセス制御を推奨している。

## 収録ファイル

- UD-IQ2_XS、UD-Q2_K_XL、UD-Q3_K_XL、UD-IQ4_XS、UD-Q4_K_M、UD-Q4_K_XL、UD-Q5_K_XL、UD-Q6_K_XL、UD-Q8_K_XLの9 tier。各tierは対応する2つのGGUF shardを同じフォルダに置いて使用する。画像入力用のmmproj-BF16.gguf（0.90 GB）は別ファイル。

## 実行条件

- モデルカード記載の実行先はPlinthまたはQwen4対応のllama.cpp b12971以降。ダウンロード容量はVRAM要件と同じではなく、必要なメモリ量はtier・コンテキスト長・実行設定に左右される。カードはPLE shardを通常システムメモリに置けると説明しているが、長いコンテキストでの保証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 1. 使用するtierを選び、そのtierの`00001-of-00002.gguf`と対応する`00002-of-00002.gguf`を同じフォルダに置く。異なるtierのshardを混ぜない。2. PlinthまたはQwen4対応のllama.cpp b12971以降で、`00001-of-00002.gguf`を選択する。3. 画像入力を使う場合は`mmproj-BF16.gguf`をprojectorとして指定する。

## 変更履歴

- 2026-12-26: 初回登録
