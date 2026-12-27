---
name: "crate"
genre: "other"
url: "https://github.com/oneamendez/crate-ios"
repo: "oneamendez/crate-ios"
license: "MPL-2.0"
stars: 591
language: "Swift"
created: "2026-11-13"
updated: "2026-12-02"
forks: 40
open_issues: 27
commits_30d: 52
commit_cadence: "daily"
commits_90d: 100
size_kb: 7657
archived: false
flags: ["unverified"]
risk_notes: "無料Appleアカウントでの署名が7日間有効という投稿の条件は、READMEで確認できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenxiankk/status/2131279313521820030"]
fetched_at: "2026-12-27T19:47:26.396122+00:00"
---

# crate

## 出来ること

- READMEによると、iPhone/iPad本体上でUbuntu 26.04 LTS（GNOME）、Debian 13またはArch Linux ARM（KDE PlasmaまたはXfce）を仮想マシンとして実行できる。ゲストのOpenGL描画をiPhone/iPadのGPUで行い、対応環境ではVenus経由のVulkanも利用可能と説明されている。外部モニターをVMの画面にし、端末をトラックパッドとして使う機能も記載されている。

## 目的・背景

- READMEは、リモートデスクトップやクラウドVMではなく、端末内でオフライン動作するLinux環境を目的として説明している。エンジンはRustで一から作成したと作者が述べ、Mac上のベンチマークとしてQEMU TCGの130.5秒に対してcrateが24.5秒だったと報告している。この数値はREADMEに記載された作者側の測定報告であり、独立測定ではない。

## 依存関係

- READMEではGPU描画経路としてvirglrenderer、ANGLE、MoltenVKを挙げている。VulkanはKosmicKrisp上のVenusを経由すると説明されている。

## 実行条件

- iPhone/iPad上で実行するiOSアプリ。READMEによるとJITが必要で、各リリースの未署名IPAをMacから自分のAppleアカウントで署名してインストールし、crate内蔵のStikJITまたはStikDebugでJITを有効にする。開発環境としてiOS 27.1のiPhone Duoが記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内に従い、GitHub Releasesから未署名IPAを取得し、Macから自分のAppleアカウントで署名して端末へインストールする。続いてアプリのSettingsでJITを設定し、内蔵StikJITまたはStikDebugを使って有効化する。READMEは詳しい手順をINSTALL.mdに案内している。

## 変更履歴

- 2026-12-27: 初回登録
