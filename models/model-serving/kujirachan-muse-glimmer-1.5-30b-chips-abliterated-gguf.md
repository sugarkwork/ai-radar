---
name: "Muse-Glimmer-1.5-30B CHiPS-Abliterated GGUF"
genre: "model-serving"
url: "https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-GGUF"
model: "Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "配布者によるとMeta・Unslothの公式リリースではない。CHiPSの適用レシピは非公開。性能・拒否挙動の評価値は配布者の報告であり、独立実測ではない。改変後の安全性や用途別の品質は不明。"
downloads: 13559
likes: 52
created: "2026-12-19"
updated: "2026-12-20"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/aiaicreate/status/2134681625019727898"]
fetched_at: "2026-12-20T21:21:13Z"
---

# Muse-Glimmer-1.5-30B CHiPS-Abliterated GGUF

## 出来ること

- Muse-Glimmer-1.5-30Bを基にしたGGUF形式の文章生成モデル。配布者はCHiPSによって拒否挙動を低減したと説明している。Q8_0での評価結果は配布者の報告。

## 目的・背景

- UnslothのGGUFを基に、注意機構とMLPの一部の重みを変更した派生版。配布者によれば731テンソル中13個を書き換え、残りは元のデータと同一。

## 収録ファイル

- 16種類の量子化・精度形式を掲載。例としてBF16約55.73 GB、Q8_0約29.61 GB、UD-Q6_K_XL約26.25 GB、UD-Q5_K_XL約21.78 GB。モデルカードにSHA-256の一覧がある。

## 実行条件

- 配布者はmuse-glimmer対応のllama.cppを指定している。必要なメモリは選択ファイルやコンテキスト設定などで変わる。具体的な動作環境の最低要件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 配布者はQ8_0の日本語評価を報告。日本語の一般的な能力や全量子化版での対応品質は未確認。（出典: https://huggingface.co/Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-GGUF）

## 使い方

- モデルカードの例ではllama.cppの対応版から `llama serve -hf Kujirachan/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-GGUF:UD-Q4_K_XL` で起動する。ローカルに取得する場合はHugging Faceのダウンロード手順を参照。

## 変更履歴

- 2026-12-20: 初回登録
