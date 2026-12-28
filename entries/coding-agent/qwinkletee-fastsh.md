---
name: "fastsh"
genre: "coding-agent"
url: "https://github.com/QwinkleTee/fastsh"
repo: "QwinkleTee/fastsh"
license: "MIT"
stars: 2908
language: "Rust"
created: "2026-12-06"
updated: "2026-12-23"
forks: 204
open_issues: 63
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7244
archived: false
flags: ["unverified"]
risk_notes: "速度・時間短縮・API費用削減の数値はREADME記載のベンチマーク報告で、独立した再現確認はしていない。提供されたREADME本文は末尾が途中で切れているため、残りのインストール手順や追加条件は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2130574681790939362"]
fetched_at: "2026-12-28T17:58:14.487373+00:00"
---

# fastsh

## 出来ること

- AIコーディングエージェントからコマンドを受け付ける常駐プログラムとして説明されている。READMEによると、組み込みコマンド、複数コマンドのバッチ実行、Webページや出力の構造化要約、MCPツール（run、run_batch、session）、ローカルの利用状況ダッシュボードを提供する。速度や費用の改善値はREADMEに掲載された作者側のベンチマーク報告。

## 目的・背景

- READMEは、Windowsでコマンドごとにシェルを起動する遅延と、子プロセスが標準出力・標準エラーを開いたままにすることで発生する待ち時間を課題として挙げ、fastshを常駐させる方式を説明している。

## 依存関係

- 提供されたREADME本文から、ビルド時・実行時の依存関係は確認できない。

## 実行条件

- READMEはWindows向けのx86_64版とARM64版の実行ファイルを案内し、Windows 11でのベンチマークを記載している。対応するWindowsの最小バージョンや追加の実行条件は、提供された本文から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順では、GitHub Releasesから該当アーキテクチャの実行ファイルを取得し、SHA256SUMS.txtでハッシュを確認してから、PowerShellで `fastsh-windows-x86_64.exe install --dry-run` を実行し、続けて `fastsh-windows-x86_64.exe install --with-rules` を実行する。ARM64版ではファイル名を `fastsh-windows-arm64.exe` に置き換える。提供本文ではこの後の説明が途切れている。

## 変更履歴

- 2026-12-28: 初回登録
