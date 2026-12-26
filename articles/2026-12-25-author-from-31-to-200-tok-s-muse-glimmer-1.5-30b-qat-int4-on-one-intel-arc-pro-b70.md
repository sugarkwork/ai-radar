---
name: "From 31 to 200 tok/s: Muse Glimmer 1.5 (30B, QAT INT4) on One Intel Arc Pro B70"
genre: "model-serving"
url: "https://nanowire.sh/logs/muse-glimmer-arc-pro-b70/"
published: "2026-12-25"
flags: ["unverified"]
risk_notes: "速度、品質への影響、安定性の数値は記事著者の報告で、独立実測は未確認。記事自身も、カスタムカーネルでは出力がstock B-Lineと一部異なり、プロンプト別の速度は変動すると記載している。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2136654739626414557"]
fetched_at: "2026-12-26T09:50:42.290435+00:00"
---

# From 31 to 200 tok/s: Muse Glimmer 1.5 (30B, QAT INT4) on One Intel Arc Pro B70

## テーマ

- Intel Arc Pro B70でMuse Glimmer 1.5（30B、INT4）をローカル推論する構成と、SYCL/Xe2向け最適化の技術解説。記事にはモデル素材の取得、B-Lineのビルド、環境変数と起動オプションを含む再現手順がある。

## 著者の主張

- 著者は、Arc Pro B70 1枚で日常のコーディングやチャットが約90〜200 tok/s、既存ファイル編集が約490〜908 tok/s decodeになったと報告。24-row検証ステップについて、stock B-Lineの37.1 msからカスタムXe2 ESIMDカーネルで35.2 msになったと述べる。これらは記事著者による測定報告。

## 裏取り・注意点

- 記事に記載された構成条件はArc Pro B70（32 GB）、Level Zero対応ドライバー、Intel oneAPI 2026.2、oneDNN 2026.1、約40 GBの空き容量。記事はモデル取得、B-Line v1.5.5向けパッチ適用、ビルド、起動のコマンドを示す。カスタムカーネルの出力はstock B-Lineと常に同一ではなく、著者は一部のgreedy coding/JSON出力が約150文字以降で分岐したと記載。また、速度はワークロードや投機デコードの受理数で変動するとしている。手順と性能報告の実用性・再現性は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文「Run it yourself」には必要環境、モデル取得、B-Lineのビルド、起動コマンドが掲載されている。性能値や比較結果は同記事の著者報告として記載。

## 変更履歴

- 2026-12-26: 初回登録
