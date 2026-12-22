---
name: "BEARX Toolbox"
genre: "finance-quant"
url: "https://github.com/european-central-bank/BEAR-toolbox"
repo: "european-central-bank/BEAR-toolbox"
license: "unknown"
stars: 148
language: "MATLAB"
created: "2020-12-15"
updated: "2026-07-01"
forks: 44
open_issues: 47
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 577453
archived: false
flags: ["unverified"]
risk_notes: "READMEは利用にEULAへの同意が必要と記載していますが、EULA本文と具体的な利用条件は今回確認できていません。READMEではWindows 10/11とMATLAB R2021a–R2026aでテスト済み、Linuxは対応予定で一部環境では不安定な場合があるとされています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135211977496785401"]
fetched_at: "2026-12-22T05:50:07.989899+00:00"
---

# BEARX Toolbox

## 出来ること

- ベイズVARの推定・分析・報告を行うMATLABツールボックス。OLS、Minnesota、Normal-Wishartなどの推定器に加え、時変、パネル、FAVAR、閾値、混合頻度の各種VAR推定、構造識別、予測、インパルス応答、ショック分解などをREADMEが挙げています。GUIは編集可能なMATLABスクリプトを生成すると説明されています。

## 目的・背景

- BEARXは従来のBEAR Toolbox（version 5）を拡張し、新しいCLIとGUIを加えたものとしてREADMEに説明されています。

## 依存関係

- MATLABのツールボックスです。READMEに記載されたユーザー向けインストールはMATLAB Add-Onsまたは`.mltbx`ファイルを使います。

## 実行条件

- READMEではWindows 10/11、MATLAB R2021a–R2026aでテスト済みとしています。LinuxおよびLinuxコンテナも対応対象とされていますが、一部環境ではWindowsより不安定な場合があるとの説明です。利用にはEULAへの同意が必要と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHubのReleasesから`BEARtoolbox.mltbx`を取得し、MATLABでファイルをダブルクリックするか、`matlab.addons.install('BEARtoolbox.mltbx')`を実行します。起動はMATLABで`BEAR6`を実行します。新規セッションは空のフォルダーで`gui.start`、既存セッションの再開は作業ディレクトリで`gui.resume`を実行する手順がREADMEにあります。

## 変更履歴

- 2026-12-22: 初回登録
