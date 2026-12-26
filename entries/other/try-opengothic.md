---
name: "OpenGothic"
genre: "other"
url: "https://github.com/Try/OpenGothic"
flags: ["unverified"]
risk_notes: "開発中のプロジェクトです。READMEではGothic 1は公式サポート対象外とされ、Ikarus/LeGo、Union、DX11 Rendererなどにも非対応または制限があります。低性能・旧式GPUでは快適に動作しない可能性があるとREADMEに記載されています。"
repo: "Try/OpenGothic"
stars: 1732
forks: 172
open_issues: 167
size_kb: 39922
language: "C++"
created: "2019-01-11"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2124412575958077668"]
fetched_at: "2026-12-26T21:42:55.601424+00:00"
---

# OpenGothic

## 出来ること

- Gothic 2: Night of the Ravenのゲームデータを利用するオープンソース再実装です。READMEによると、本編とアドオンを完了でき、通常のスクリプトを使いメモリ改変に依存しないリテクスチャ、ワールド変更、アニメーション系MODに対応します。現代的なグラフィックス機能としてレイトレーシングなどを利用できます。

## 目的・背景

- オリジナルのGothic 1およびGothic 2を現代のシステムで動かしやすくすることを目的に、オリジナルのゲームデータとMODに互換性のあるゲームクライアントを目指しています。READMEでは開発の主眼をGothic 2としており、Gothic 1は公式サポート対象外としています。

## 依存関係

- プレイには利用者自身が用意したGothic 2: Night of the Ravenが必要です。OpenGothicにはゲームアセットやスクリプトは含まれません。Linuxでビルドする場合はディストリビューション別の依存パッケージがREADMEに列挙されています。

## 実行条件

- README記載の対応環境はWindows（DX12またはVulkan）、Linux（Vulkan）、macOS（Metal）です。Windowsでは配布ビルドを展開してGothic2Notr.exeを起動し、ゲームデータが自動検出されない場合は`-g`で場所を指定します。Linuxではリリースの.deb、AUR、またはCIのポータブルビルドを利用できます。macOS向けにはMac Source PortsのビルドまたはCIビルドが案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Gothic 2: Night of the Ravenを用意します。2. GitHub ReleasesからOpenGothicのプレリリースを取得して展開します（README推奨）。3. `Gothic2Notr.exe`を起動します。ゲームデータを検出できない場合は、起動引数に`-g "ゲームデータのパス"`を指定します。MODは`-game:Karibik.ini`のように`modfile.ini`を`-game:`引数で渡します。

## 変更履歴

- 2026-12-26: 初回登録
