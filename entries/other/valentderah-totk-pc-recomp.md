---
name: "TotK Recomp"
genre: "other"
url: "https://github.com/valentderah/totk-pc-recomp"
repo: "valentderah/totk-pc-recomp"
license: "MIT"
stars: 9254
language: "C"
created: "2026-10-29"
updated: "2026-12-17"
forks: 736
open_issues: 540
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 12295
archived: false
flags: ["unverified"]
risk_notes: "記載された機能・動作状況・手順は公式README上の説明であり、独立した実機検証はしていない。READMEによると、利用者自身が所有するゲームのベースデータと更新データ1.1.0、1.2.1または1.4.3が必要。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/RoundtableSpace/status/2121879626620301485"]
fetched_at: "2026-12-18T04:17:29.627068+00:00"
---

# TotK Recomp

## 出来ること

- 公式READMEは、TotKをWindows/Linux向けx86-64ネイティブアプリへ静的再コンパイルすると説明している。エミュレーションではないネイティブコード、対応更新版1.1.0・1.2.1・1.4.3、各種解像度・アップスケーリング・HDR・ウルトラワイド表示、キーボード・マウス・ゲームパッド、MOD等を機能として挙げている。プロジェクトは早期開発段階で、視覚的な不具合やクラッシュが予想されるとの記載がある。

## 目的・背景

- Nintendo Switch版『ゼルダの伝説 ティアーズ オブ ザ キングダム』をネイティブアプリとして動作させるファンプロジェクト。READMEはNintendoとの提携・公認関係がないと明記している。ゲームファイルは同梱されず、利用者自身の合法的に取得したゲームデータを利用者のマシン上で使う。

## 依存関係

- README記載の実行条件として、x86-64 CPUとSSE4.2、Vulkan 1.3対応GPUが必要。WindowsではWindows 10以降、LinuxではLinux 6.7以降とglibc 2.34以降が必要。VulkanのVK_EXT_external_memory_hostは推奨で、未対応時はメモリプールをコピーするため遅くなると説明されている。

## 実行条件

- Windowsはセットアップ中約36 GiB、導入後20 GiBの空き容量が必要。LinuxはWindowsと同じCPU・GPU条件に加え、Linux 6.7以降、glibc 2.34以降が必要。READMEはUbuntu 22.04、Debian 12、Fedora 35、SteamOS 3を例示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: セットアップおよびゲーム内メニューは日本語に対応。ゲームの日本語テキスト・音声は原作収録言語として維持されるとのREADME記載。（出典: https://github.com/valentderah/totk-pc-recomp）

## 最短手順

- Windows: ReleasesからTotK-Setup-<version>-windows.zipを取得して展開し、TotK-Setup.exeを起動する。ゲームファイル、言語、導入先を指定してStartを押し、導入先のtotk.exeを起動する。Linux: ReleasesからTotK-Setup-x86_64.AppImageを取得（またはREADME記載のビルド手順を使用）し、chmod +x TotK-Setup-x86_64.AppImageで実行権限を付けて起動する。ゲームファイル、言語、導入先を指定してStartを押し、導入先のtotkを起動する。どちらも利用者自身のゲームデータが必要で、READMEは取得方法を提供しないとしている。

## 変更履歴

- 2026-12-18: 初回登録
