---
name: "kototok（AsymScript-BPE）"
genre: "other"
url: "https://github.com/sahenjp/kototok"
repo: "sahenjp/kototok"
license: "Apache-2.0"
stars: 18
language: "Rust"
created: "2026-11-22"
updated: "2026-11-29"
forks: 1
open_issues: 0
commits_30d: 54
commit_cadence: "daily"
commits_90d: 54
size_kb: 76962
archived: false
flags: ["unverified"]
risk_notes: "投稿の「MIT / Apache-2.0」と速度56.2 MB/s・177.3 MB/sは、確認できた情報と一致しない。リポジトリAPIのライセンス表示はApache-2.0で、READMEの速度記載はモデル・条件により約65 MB/s、または15.17 MB/s（比較対象はCustom Global 264,498、3.35 MB/s）である。投稿のライセンスと速度条件は確認できない。ベンチマークや品質値はREADME記載の開発者側の評価であり、独立検証ではない。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/sahenjpn/status/2129224881749508262"]
fetched_at: "2026-12-06T17:00:59.418605+00:00"
---

# kototok（AsymScript-BPE）

## 出来ること

- READMEによると、日本語・英語・多言語・コード・数式が混在する入力向けのRust製サブワードトークナイザー。`.ktok`、kototok JSON、Hugging Face `tokenizer.json`／ディレクトリ、OpenAI `.tiktoken`、GPT-2形式を読み書きできる。strict／compressのモード切替も説明されている。圧縮率、境界品質、速度の数値はREADMEに記載された評価結果で、独立実測ではない。

## 目的・背景

- READMEは、日本語の単語境界と多言語・コード・数式の圧縮効率を両立することを目的として説明している。辞書なしの境界調整や可逆エンコードも開発者の説明として記載されている。

## 依存関係

- PythonでHugging Face形式を使う例では `tokenizers` を利用する。READMEはRustビルドなしでの読み込みを説明している。CLIのビルド例はCargoを使用する。

## 実行条件

- READMEのPython例は `tokenizers` から同梱のHugging Face `tokenizer.json` を読み込む。CLI例は `cargo build --release` 後、生成された `target/release/kototok` を実行する。OS要件はREADMEの確認範囲では明記されていない。

対応言語: 日本語・英語・多言語の入力を対象とする旨をREADMEが説明。68ドメイン評価には多言語、数式、コードが含まれる。個別の対応自然言語一覧は確認範囲で不明。（出典: https://github.com/sahenjp/kototok）
日本語対応: 日本語入力を対象に含むとREADMEに明記。strictモードでは日本語の境界補正にSudachiを用いると説明されている。（出典: https://github.com/sahenjp/kototok）

## 最短手順

- Python: `from tokenizers import Tokenizer`、`Tokenizer.from_file("models/kototok_global_264k_hf/tokenizer.json")` で読み込み、`tok.encode("日本語と English と `fn main()` を同時に処理します。")` でエンコードする。CLI: `cargo build --release` の後、`./target/release/kototok encode --model models/kototok_global_264k.ktok --text "新しいトークナイザー" --pieces` を実行する。

## 変更履歴

- 2026-12-06: 初回登録
