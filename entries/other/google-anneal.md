---
name: "Anneal"
genre: "other"
url: "https://github.com/google/anneal"
repo: "google/anneal"
license: "Apache-2.0"
stars: 3020
language: "Lean"
created: "2026-11-24"
updated: "2026-12-10"
forks: 77
open_issues: 536
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 317171
archived: false
flags: ["unverified"]
risk_notes: "Alpha品質で急速に開発中。READMEは、仕様が現在は外部Leanモジュールに置かれること、FFIとインラインアセンブリなどRust Abstract Machine外のコードは未検証で公理化が必要なこと、正しさの保証はTCB監査ログと仮定の正しさ、エラーなしの実行環境に条件付けられることを説明している。投稿文の「最後のunsafeも完全に封じる」という表現は無条件の保証ではない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/mingzi206/status/2130644364418240777"]
fetched_at: "2026-12-10T08:24:36.122745+00:00"
---

# Anneal

## 出来ること

- Rustプログラム、意図する動作の仕様、仕様に適合することの証明を検証し、何が証明済みか、何が仮定か、何が適合しないかを示す人間可読なreceiptを生成する。READMEは、検証済みコードが未定義動作を起こさず仕様に従うという保証を、TCB監査ログ、仮定、検証環境などの条件付きで説明している。

## 目的・背景

- Rustの型システムはsafe Rustのメモリ安全性を担保するが、unsafe Rustでは型だけで表せない不正な値が未定義動作を起こし得る。AnnealはLean 4で検査する形式証明を用いて、unsafeコードや開発者定義の契約も機械検証の対象にすることを目指す。作者はAlpha品質で、信頼できる正しさの判定器ではない一方、バグの発見に役立つと説明している。

## 依存関係

- READMEにはLean 4の証明カーネル、RustコンパイラのMIR取り込み、Leanモジュールで記述する仕様への言及がある。具体的な依存関係一覧は、このREADME抜粋では確認できない。

## 実行条件

- READMEは `cargo anneal verify` を検証コマンドとして示す。仕様は現在、Leanモジュールに外部記述する。FFIやインラインアセンブリなどRust Abstract Machine外のコードは検証範囲外で、公理化が必要とされる。README抜粋から、必要なツールのバージョンや詳細な導入条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rustプログラム、意図する動作の仕様、適合性の証明を用意し、`cargo anneal verify` を実行する。仕様は現行Alphaでは外部Leanモジュールに記述する。

## 変更履歴

- 2026-12-10: 初回登録
