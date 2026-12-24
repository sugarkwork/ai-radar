---
name: "Quickemu"
genre: "other"
url: "https://github.com/quickemu-project/quickemu"
repo: "quickemu-project/quickemu"
license: "MIT"
stars: 16946
language: "Shell"
created: "2020-03-15"
updated: "2026-12-24"
forks: 773
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3457
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はWindowsもホストOSとして対応すると読めるが、公式READMEの「Host support for Linux and macOS」はホストをLinuxとmacOSに限定して列挙し、Windowsはゲストとして対応記載がある。 投稿はWindows・macOS・LinuxをホストOSとして挙げているように読めるが、READMEに記載されたホスト対応はLinuxとmacOS。Windowsはゲストとしての対応が記載されている。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/ruyi3699/status/2123200580730687926"]
fetched_at: "2026-12-24T09:31:07.345858+00:00"
---

# Quickemu

## 出来ること

- QEMUを包むツールとして、OSイメージの取得と仮想マシン設定の生成をquickgetで行い、quickemuでホストのハードウェアを列挙して構成を選び起動する。READMEはWindows 10/11（TPM 2.0を含む）、macOS、BSD系などのゲスト対応と、約1000種類のOSエディションへの対応を掲げている。ホスト対応として明記されているのはLinuxとmacOS。

## 目的・背景

- READMEによると、当初の目的はLinuxディストリビューションを手早く試せるようにすること。仮想マシンと設定を外部USBストレージやホームディレクトリなど任意の場所に保存でき、実行に昇格権限を必要としないとしている。

## 依存関係

- QEMUのラッパーとして説明されている。READMEには、LinuxホストでLinuxまたはWindowsゲストにvirtiofsを使ったファイル共有を行う場合、ホスト側にvirtiofsdが必要とある。その他の依存関係は、確認したREADME記載範囲からは特定できない。

## 実行条件

- 公式READMEに記載されたホストOSはLinuxとmacOS。仮想マシンの構成・保存先には外部USBストレージなども利用でき、実行に昇格権限は不要と説明されている。個別ゲストや機能による条件は公式ガイドを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの説明に沿った流れは、quickgetで対象OSの上流イメージを取得して設定ファイルを生成し、その設定を使ってquickemuで仮想マシンを起動すること。具体的なコマンドはREADMEの取得済み範囲に含まれていないため省略。

## 変更履歴

- 2026-12-24: 初回登録
