---
name: "ParaGravity (pgrav)"
genre: "coding-agent"
url: "https://github.com/edison-land/paragravity"
repo: "edison-land/paragravity"
license: "MIT"
stars: 421
language: "Python"
created: "2026-09-22"
updated: "2026-09-28"
forks: 38
open_issues: 6
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 41
size_kb: 528
archived: false
flags: ["unverified"]
risk_notes: "READMEにはmacOS・Windows対応と記載があるが、Windows手順はリポジトリをcloneしてPATHを設定し `pgrav create work` を実行するもので、macOSの例にある全機能・挙動がWindowsでも同様かは確認できない。READMEはOAuthトークンがプロファイル内の平文ファイルとして保存されると説明しており、`--links full` の既定設定では実環境の `~/.ssh` や `~/.config` などがリンクされる。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/tetumemo/status/2121892049985425851"]
fetched_at: "2026-12-18T09:18:43.751592+00:00"
---

# ParaGravity (pgrav)

## 出来ること

- 公式READMEは、Google Antigravityの複数アカウントを別々のプロファイルとウィンドウで管理するCLIツールと説明している。プロファイルの作成、一覧表示、起動・停止、ログ確認、診断、削除に加え、ホスト環境からの設定継承や既存プロファイルからの複製が記載されている。これらの機能説明はREADME上の記述であり、独立した動作検証ではない。

## 目的・背景

- READMEは、アカウント切り替えやプロファイルごとの作業環境分離を目的として掲げている。分離の安全性や「認証リスクがない」などの効果は作者側の説明で、独立した検証結果ではない。

## 依存関係

- READMEによると、Python 3.8以降が必要で、外部pip/npm依存はないとされる。WindowsではGit cloneとユーザーPATHへの `bin` 追加が案内されている。

## 実行条件

- README記載の対応OSはmacOSとWindows。WindowsではPython 3.8以降をPATHに通し、新しいターミナルを開いてからCLIを使う。macOSのワンラインインストール手順も掲載されている。

対応言語: READMEとCLIの例は英語で記載されている。機能の入力・出力言語やAntigravity側の対応言語について、README本文からは確認できない。（出典: https://github.com/edison-land/paragravity）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsでは公式リポジトリを `git clone https://github.com/edison-land/paragravity.git $HOME\.paragravity` でcloneし、`$HOME\.paragravity\bin` をユーザーPATHに追加する。新しいPowerShellまたはCMDで `pgrav create work` を実行してプロファイルを作成する。設定を継承する場合は `pgrav create work --inherit-config`、既存プロファイルを複製する場合は `pgrav create work2 --clone-from work` を使う。これはREADME記載の手順であり、実用・再現性は未確認。

## 変更履歴

- 2026-12-18: 初回登録
