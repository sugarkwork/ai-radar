---
name: "Qwen4-35B-A3B lossless tables"
genre: "model-serving"
url: "https://huggingface.co/Dyluhn/Qwen4-35B-A3B-Lossless-Tables"
model: "Dyluhn/Qwen4-35B-A3B-Lossless-Tables"
license: "apache-2.0"
downloads: 0
likes: 0
created: "2026-12-12"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "作者のモデルカードに記載された容量削減・互換性・一致検証の報告であり、独立検証ではない。直接推論には対応readerが必要で、対応ランタイムとハードウェアは限定される。モデル本体は別途必要。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rS_alonewolf/status/2131966089664016497"]
fetched_at: "2026-12-27T06:43:09.708773+00:00"
---

# Qwen4-35B-A3B lossless tables

## 出来ること

- Qwen4-35B-A3BのBF16 n-gram embedding（PLE/engram）とinput token embeddingをブロック形式に可逆圧縮し、互換readerで要求行を元のビット列に復元するためのファイルとツールを提供する。モデルカード記載の容量は2表合計で39.10 GiBから26.32 GiB。圧縮テーブルを直接使う推論には対応readerが必要。

## 目的・背景

- 巨大なBF16 embeddingテーブルの保存容量とホストメモリ使用量を減らしながら、元のテーブル値を保持することを目的とする。モデルカードは、名称だけでは手元のモデルとの互換性を確定できないため、対象テンソルを確認するよう案内している。

## 収録ファイル

- 圧縮済みの`ple-block-v1.bin`と`vocab-block-v1.bin`、変換・検査・復元用ツールキット、参照manifest、ドキュメント、テストを配布。全リポジトリのcloneは26 GiB超になるため、モデルカードは必要なsource kitまたはLinux AMD kitだけを取得する方法を示す。

## 実行条件

- ツールキットはlittle-endian Linux、Python 3.10以降、NumPyが必要。source kitでpackingする場合はC++20 compilerとOpenMPも必要。掲載済みのprebuilt kitはLinux x86-64、AMD gfx1201、Radiance 2.9.0向けで、libamdhip64.so.7、libgomp、glibc 2.38以降、GLIBCXX_3.4.31を要する。ほかのランタイムで直接利用するにはreader対応が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、Hugging Face CLIでsource kitとSHA256SUMSを取得し、チェックサムを検証して展開後、`python3 -m q4pack inspect /path/to/model.rad --match reference/tables.json`で対象モデルのテーブルを照合する。Radiance向けは`q4pack compact`でRADを作成し、`q4serve ... --check`、`--test`を実行してから起動する。既存の互換テーブルを再利用する例として`q4pack check`と`q4pack compact ... --reuse`も記載。これらは作者の公開手順であり、個別環境での実行確認を示すものではない。

## 変更履歴

- 2026-12-27: 初回登録
