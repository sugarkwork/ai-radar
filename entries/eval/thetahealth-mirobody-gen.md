---
name: "mirobody-gen"
genre: "eval"
url: "https://github.com/thetahealth/mirobody-gen"
repo: "thetahealth/mirobody-gen"
stars: 14
forks: 3
open_issues: 1
size_kb: 2376
language: "Python"
created: "2026-08-14"
updated: "2026-12-08"
archived: false
license: "Apache-2.0"
commits_30d: 12
commits_90d: 100
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cgnot996/status/2123572429478146347"]
fetched_at: "2026-12-25T07:48:35.038549+00:00"
---

# mirobody-gen

## 出来ること

- 架空の人物について、検査報告書、ウェアラブル記録、スマートフォンの健康データ、遺伝子データなどを生成する。同一人物の複数年の記録を各形式で対応付け、文書に印字された値と指標の意味を正解情報として保持する。PDF・XLSX・CSV、画像化した文書、Apple HealthやGarminなどの形式を扱う。

## 目的・背景

- 健康データの読み取り、指標名・単位の解釈、人物単位の記録統合を評価するための生成器。READMEによると、生理学的な関係式、公開された基準範囲、個体内・個体間変動を用いて値を生成し、シードから再生成できるよう設計されている。mirobody以外の評価にも利用できる。

## 依存関係

- Python 3.11以上。PDFや画像などのレンダリングにはPyMuPDFとPillowを使用する。開発用の追加依存関係はdev extrasで導入でき、pytestとruffが含まれる。

## 実行条件

- READMEは仮想環境でのインストールを案内している。レンダリングには同梱フォントを使用する。手書きページのバイト単位の一致には同じPillowビルドが条件となる。OS固有の対応範囲は添付READMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 仮想環境を作成して有効化し、リポジトリのルートで `pip install -e ".[render]"` を実行する。続いて `mirobody-gen build --seed 7 --out out/p3 --render --pairs 12` で生成する。READMEに従い、`mirobody-gen audit-clinical out/p3/manifest.jsonl`、`mirobody-gen audit-readability out/p3/files.jsonl out/p3/pairs.jsonl`、`mirobody-gen audit-privacy --targets mirobody_gen/resources out/p3`、`mirobody-gen audit-fidelity out/p3/files.jsonl` で監査する。

## 変更履歴

- 2026-12-25: 初回登録
