---
name: "Xing4.1-Preview-32G96G-GGUF"
genre: "other"
url: "https://huggingface.co/zephel01/Xing4.1-Preview-32G96G-GGUF"
model: "zephel01/Xing4.1-Preview-32G96G-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "BETA版で、配布者が示す速度・品質確認は同一PC等の限定条件での記録。別環境での再現性は未確認。日本語の短い事実質問での正答率は、配布者の12問評価でQ8_0版より低いと報告されている。Abyssでのツール呼び出しには未対応。"
downloads: 7212
likes: 1
created: "2026-12-01"
updated: "2026-12-01"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2137334236101128312"]
fetched_at: "2027-01-02T00:30:24Z"
---

# Xing4.1-Preview-32G96G-GGUF

## 出来ること

- Xing4.1-Previewを量子化したGGUF。配布者はコーディングとエージェント用途を想定し、通常の会話とコード生成ができると説明しています。Abyssではモデルの`<tool_call>`形式をOpenAI／Anthropic形式へ変換しないため、ツール呼び出しは未対応です。

## 目的・背景

- 配布者によると、公式FP8チェックポイントをBF16へ変換してから量子化し、32GB GPUと96GB RAMを搭載するPC向けに全エキスパートを保持した91.9GBのGGUFにしています。モデルは285Bパラメータ、17B activeと記載されています。

## 収録ファイル

- GGUF本体は`Xing4.1-Preview-32G96G-00001-of-00002.gguf`（47.5GB）と`-00002-of-00002.gguf`（44.4GB）の2分割で、合計91.9GB。重要度行列ファイル`Xing4.1-Preview-32G96G.imatrix.gguf`も掲載されていますが、実行には不要と説明されています。

## 実行条件

- 配布者はAbyss v1.3.240以降、または2026-12-01時点の未改変llama.cppでの読み込み例を掲載しています。速度の記録はRTX 5090 32GBとRAM 123GB（うちRAM tier 60GB）の環境です。24GB GPU＋96GB RAM、および32GB GPU＋64GB RAMは未測定。記録された速度は特定環境・設定での配布者報告です。

対応言語: 配布者が引用する元モデルカードの対応言語は中国語と英語。配布者は日本語のコード依頼例と日本語質問評価も記載しているが、これらは対応言語の公式明示ではない。（出典: https://huggingface.co/zephel01/Xing4.1-Preview-32G96G-GGUF）
日本語対応: 配布者の説明では、元モデルカードに記載された対応言語は中国語と英語のみ。日本語の短い事実質問12問では本GGUFが8問正解だったと報告されており、日本語対応を保証する記載ではない。（出典: https://huggingface.co/zephel01/Xing4.1-Preview-32G96G-GGUF）

## 使い方

- llama.cppでは分割GGUFの先頭ファイルを指定します。掲載例：`llama-server -m Xing4.1-Preview-32G96G-00001-of-00002.gguf -ngl 99 -ot exps=CPU -c 8192 --jinja`。Abyssでは`./setup-deepseek.sh --model xing41`を使う手順が記載されています。実行前に各ランタイムの導入とモデルファイルの用意が必要です。

## 変更履歴

- 2027-01-02: 初回登録
