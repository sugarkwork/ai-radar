---
name: "DEsk"
genre: "other"
url: "https://github.com/fyzugx/DEsk"
repo: "fyzugx/DEsk"
license: "MIT"
stars: 2013
language: "C"
created: "2026-10-10"
updated: "2026-12-26"
forks: 94
open_issues: 25
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 21
size_kb: 567494
archived: false
flags: ["unverified"]
risk_notes: "READMEではベータ版とされ、初期段階で粗い部分があり変更も予想されると説明されている。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Ryrenz/status/2125409644872912949"]
fetched_at: "2026-12-28T09:41:29.043142+00:00"
---

# DEsk

## 出来ること

- 紙のウィンドウ、引き出し型ドック、本棚型アプリ一覧、ゲームスペース、通知センター、Control Panelなどを備えた、現実の机を模したWaylandデスクトップ環境。READMEでは、ウィンドウ操作、アプリ起動、通知確認、ゲーム起動、画面・音量・ネットワーク等の操作を紹介している。

## 目的・背景

- READMEによると、DEskはデスクトップ環境と机を重ねた名称で、iOS 6風のリアルなスキューモーフィズムをLinuxのデスクトップに適用する。画面上の要素を机上の実物のような素材、光、影、使用感で描く設計として説明されている。

## 依存関係

- 提示されたREADME部分には、個別の依存パッケージ一覧やバージョン指定は記載されていない。

## 実行条件

- READMEにインストール手順が示されている対象はDebian 13、Ubuntu 24.04 / 26.04（Linux Mint、Pop!_OSを含む）、Arch Linux（EndeavourOS、Manjaro、CachyOSを含む）、Fedora 43 / 44（Nobaraを含む）、openSUSE Tumbleweed（Slowrollを含む）。インストール後にログアウトし、ログイン画面でDEskを選択する。初回ログインでは部屋の描画にGPU使用時で数秒、GPUなしではより長くかかるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから最新版を取得して展開するか、リポジトリをcloneする。展開先で対象ディストリビューション用のインストールスクリプトを `sudo sh scripts/install_<distribution>.sh` の形式で実行し、ログアウト後にログイン画面からDEskを選択する。READMEは、インストーラーが内容を表示して確認を求めること、`--yes` と `--no-apps` オプションがあることも案内している。

## 変更履歴

- 2026-12-28: 初回登録
