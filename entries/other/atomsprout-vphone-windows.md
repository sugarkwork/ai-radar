---
name: "vphone-windows"
genre: "other"
url: "https://github.com/atomsprout/vphone-windows"
flags: ["unverified"]
risk_notes: "READMEによると、インストーラーにiOSイメージは含まれず、イメージ作成にはWSL2と数時間を要する。投稿の「未暗号化IPAをインストール可能」という主張は、提示されたREADMEでは確認できない。ライセンスも不明。 GitHub APIでライセンスを確認できていません。"
repo: "atomsprout/vphone-windows"
stars: 2468
forks: 283
open_issues: 6
size_kb: 15099
language: "Swift"
created: "2026-12-06"
updated: "2026-12-22"
archived: false
license: "unknown"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2135071048164860136"]
fetched_at: "2026-12-22T01:42:42.675806+00:00"
---

# vphone-windows

## 出来ること

- 公式READMEは、x86-64 Windows上でホストGPU描画を使い、iOS 27の仮想iPhoneを通常のウィンドウアプリとして実行すると説明している。マウスによるタップ・スワイプ・長押し、キーボード入力に対応。READMEではSafari、設定、ホーム画面などの動作と、複数のアプリ・ゲームを試した結果を報告している。動作報告は作者によるもので、独立した実測ではない。

## 目的・背景

- READMEによると、vphone-linuxの構成をWindowsへ移植したプロジェクトで、実行時にWSLやLinux VMの中で動作するものではない。READMEは状態を「early proof of feasibility」とし、1台の環境で起動・利用できた段階と説明している。

## 依存関係

- READMEに記載された構成は、QEMUのTCG JITとqemu-vphone fork、apple-gfx、reims-vgpu、metal2vulkan、Windows Vulkanドライバー、SDL3。仮想端末イメージはvphone-linuxのcreate-vm.shで作成し、作成時にWSL2を使ってからWindowsへコピーする。

## 実行条件

- READMEの試験環境はWindows 11、IntelハイブリッドCPU、RAM 32 GB、RTX 4080 SUPER、iOS 27.0.1（iPhone17,3イメージ）。試験は1台のみ。インストーラーにはエミュレーターが含まれるが、iOSイメージは含まれない。別環境での互換性はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEによれば、まずWSL2上でvphone-linuxのcreate-vm.shを使ってファームウェア復元・パッチ適用を行い、作成した端末イメージをWindowsへコピーする。その後、Windows用インストーラーでエミュレーターを導入して起動する。READMEはイメージ作成に数時間かかる場合があるとしている。詳細な手順はREADMEからリンクされた公式ドキュメントに案内されている。

## 変更履歴

- 2026-12-22: 初回登録
