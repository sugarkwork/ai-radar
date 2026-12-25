---
name: "facebookresearch/code-proof"
genre: "coding-agent"
url: "https://github.com/facebookresearch/code-proof"
repo: "facebookresearch/code-proof"
license: "unknown"
stars: 556
language: "Lean"
created: "2026-12-09"
updated: "2026-12-18"
forks: 37
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3951
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2133162824218083614"]
fetched_at: "2026-12-25T23:31:25.142247+00:00"
---

# facebookresearch/code-proof

## 出来ること

- READMEでは、Lean 4を使う3つのレーンを説明しています。breezeは小さな命令型Leanモデルで関数のバグを探し、反例を実コード上で再生します。flightはコードをLeanの意味論へ機械的に変換し、関数や複数関数の性質を検査します。certはCをCompCertのCsemへ抽出し、未定義動作の不在や指定された事後条件・ライブラリ契約を証明します。READMEは、breezeの証明はエンコードが実コードに合う範囲、flightは検査済み意味論が実コードに合う範囲に限られると明記しています。

## 目的・背景

- 実コードのバグを探し、対象・定理の範囲・未確認事項を明示することを目的とするツールです。READMEによれば、breezeとflightは主にバグ検出向けで、反例が実コード上で再生された場合は実際のバグを示します。certは抽出されたCについてCompCert Csem上の未定義動作の不在などを証明します。certの信頼基盤や対象外（符号付きオーバーフロー、終了性、スタックオーバーフロー、モデル化されていない並行性、コンパイラバイナリ等）もREADMEに列挙されています。

## 依存関係

- README記載の共通要件はbash、Python 3.11以降、git、jq、elan経由のLeanです。flightは初回にLakeがMathlibとFloatLibを取得するためネットワークが必要で、各言語の固定された参照実装なども必要です。certはLinux x86_64、gcc、rustcが必要です。breezeの検査・再生はPython標準ライブラリのみでオフライン動作するとREADMEにあります。

## 実行条件

- READMEでは、breezeは任意の言語を対象に数分、flightは任意の言語を対象に数日〜数週間、certはLinux x86_64上のCを対象に数日〜数週間としています。flightの同梱意味論は15言語のブートストラップ例であり完全な言語仕様ではなく、必要に応じて拡張すると説明されています。Leanはコンパイル中にコードを実行する場合があり、breezeの再生やflightのオラクルは検査対象コードをローカルでコンパイル・実行します。READMEは未信頼コードを使う際に使い捨てのworktreeまたはコンテナを勧めています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの導入例では、対応するAgent Skills環境で `npx skills add facebookresearch/code-proof` を実行します。導入後、例えば「Use the code-proof skill in breeze lane to check parse_header in src/parser.c against its docstring.」のように、レーン・対象関数・仕様を指定して依頼します。単に「Use the code-proof skill on …」と依頼した場合は、preflight後にレーン候補を提示し、開始前に承認を求めるとREADMEに記載されています。

## 変更履歴

- 2026-12-25: 初回登録
