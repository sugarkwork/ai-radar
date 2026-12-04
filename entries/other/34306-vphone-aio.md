---
name: "vphone-aio"
genre: "other"
url: "https://github.com/34306/vphone-aio"
flags: ["unverified"]
risk_notes: "READMEはSIPの無効化とamfi_get_out_of_my_way=1の設定を要求しており、端末のセキュリティ保護を弱める。また作者は更新とサポートのためvphone-cliの利用を推奨している。README記載のiOS 26.1対応およびvphone-cliのiOS 27対応は作者の説明で、独立確認はしていない。 GitHub APIでライセンスを確認できていません。"
repo: "34306/vphone-aio"
stars: 8400
forks: 1374
open_issues: 32
size_kb: 2741
language: "Shell"
created: "2026-02-28"
updated: "2026-08-27"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ruyi3699/status/2120320352064844273"]
fetched_at: "2026-11-30T22:15:16.409308+00:00"
---

# vphone-aio

## 出来ること

- READMEによると、脱獄済みでfull bootstrap導入済みの端末にvphone（iOS 26.1）を展開し、VNCクライアントから接続する。

## 目的・背景

- READMEは、リポジトリがXで再び拡散したと述べ、更新とサポートを重視する利用者にはvphone-cliを推奨している。

## 依存関係

- README記載の前提ツールはgit-lfs、wget、zstd、libimobiledevice。インストール例はbrew install git-lfs wget zstd libimobiledevice。

## 実行条件

- READMEは脱獄済みかつfull bootstrap導入済みの端末、SIP無効化、amfi_get_out_of_my_way=1の設定を要求する。空き容量は128GB超を推奨し、展開には約15分かかるとの記載がある。所要時間と動作条件は作者の説明で、独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、前提ツールをインストールし、指定設定を行ってからリポジトリを取得し、vphone-aio.shを実行する流れ。分割ファイル欠落時は自動取得されると説明されており、記載されたSHA-256値とshasum -a 256 vphone-cli.tar.zst.part_a*で検証できる。完了後はvnc://127.0.0.1:5901へ接続する。

## 変更履歴

- 2026-12-04: 初回登録
