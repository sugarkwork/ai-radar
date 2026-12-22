---
name: "rattle-anything"
genre: "eval"
url: "https://github.com/fatihuzuntas/rattle-anything"
repo: "fatihuzuntas/rattle-anything"
license: "MIT"
stars: 42
language: "Rust"
created: "2026-12-19"
updated: "2026-12-20"
forks: 8
open_issues: 28
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 819
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は16種類の不正検出と記述するが、READMEでは正常な移植1件と不正例15件の計16シナリオ。 投稿の「16种作弊检测」に対し、READMEの16シナリオは正常例1件と不正例15件。実証される契約は原関数との完全等価性を保証しない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134820095293792352"]
fetched_at: "2026-12-21T07:27:46.406973+00:00"
---

# rattle-anything

## 出来ること

- 非公式のRust CLI。純粋で決定的な1〜3引数の関数をRattleへ手動移植し、記録・留保入力の再生、requires/ensures候補の抽出、承認した契約の証明を進める。対象型はu8/u16/u32/u64/bool。

## 目的・背景

- 移植先のハードコードや不正なテスト回避を検出するための検査を提供する。READMEによればfake環境は実際に再生するが数学的証明は行わない。実環境で証明された契約も原関数との完全等価性を意味しない。

## 依存関係

- selftestにはPATH上のrustcとpython3が必要。実証明にはRattle、Bazel 9.3.1、ブートストラップ済みコンパイラ等を備えたローカルまたはSSHワーカーが必要。

## 実行条件

- 実証明用ワーカーはx86-64-v3 Linux、十分なRAM・ディスク、指定コミットのクリーンなRattle checkoutが必要。fakeでは全モードがSIMULATEDとなる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- cargo install rattle-anything --locked で導入し、rattle-anything selftest を実行する。READMEでは正常例1件と不正例15件を検査する。手動パイプラインでは init <DIR> 後に -C <DIR> を指定し、fakeを使う場合は --worker fake を設定する。record、scaffold、compare、infer、accept、prove、gate の各工程を進める。実証明前にdoctorでワーカーを確認する。

## 変更履歴

- 2026-12-22: 初回登録
