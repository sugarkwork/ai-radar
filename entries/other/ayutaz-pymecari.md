---
name: "pymecari"
genre: "other"
url: "https://github.com/ayutaz/pymecari"
repo: "ayutaz/pymecari"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はpymecari v0.4.0の公開とParquet / Arrow並列処理を告知しているが、READMEはv0.4.0を未公開とし、Parquet / Arrowファイルの複数プロセス処理を開発版の機能としている。 投稿はv0.4.0公開済みと述べていますが、READMEではv0.4.0は未公開と記載されています。Parquet / Arrowの複数プロセス処理は開発版の機能と説明されているため、投稿記載のv0.4.0機能や「GPUなしで1,000万行を約6分」の処理実績は、このREADMEからは確認できません。"
stars: 8
forks: 1
open_issues: 1
size_kb: 2962
language: "Python"
created: "2026-12-15"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ayousanz/status/2136079712283963576"]
fetched_at: "2026-12-24T16:17:40.126939+00:00"
---

# pymecari

## 出来ること

- Google Mecariの公式C++コアをPythonから利用し、日本語テキストの読み、発音、ピッチアクセントを推定します。READMEにはTXT / JSONL / CSV / TSVの前処理、チェックポイントと中断後の再開、複数ワーカープロセスによる処理が記載されています。

## 目的・背景

- 公式MecariをPythonアプリケーションや前処理CLIから利用するための、コミュニティ管理の非公式プロジェクトです。

## 依存関係

- ソースからビルドする場合はBazel（bazelisk経由）とclangが必要とREADMEにあります。Parquet / Arrowファイル処理には `pymecari[parquet]` のインストールが必要です。

## 実行条件

- README記載のPython対応範囲はCPython 3.11〜3.15および3.13t / 3.14t / 3.15tです。Linux x86_64 / aarch64、macOS arm64 / x86_64、Windows x86_64 / arm64向けwheelが記載されています。初回分析時にモデルをダウンロードし、圧縮状態で約15〜26 MBとされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `pip install pymecari` で導入し、`pymecari.pronunciation("今日はいい天気です。")` のように呼び出します。大きなテキストファイルは `pymecari preprocess corpus.txt -o out.jsonl --fields pron,accent --progress 10` で処理でき、中断後は `--resume` を指定します。README記載のParquet / Arrow処理は開発版の機能です。

## 変更履歴

- 2026-12-24: 初回登録
