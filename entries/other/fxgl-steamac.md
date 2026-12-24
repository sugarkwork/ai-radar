---
name: "FX Steam Launcher（Steamac）"
genre: "other"
url: "https://github.com/fxgl/steamac"
repo: "fxgl/steamac"
license: "Apache-2.0"
stars: 3777
language: "Swift"
created: "2026-10-04"
updated: "2026-12-23"
forks: 165
open_issues: 76
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 29066
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/bkdgiffug/status/2123143706261717380"]
fetched_at: "2026-12-24T07:28:45.919983+00:00"
---

# FX Steam Launcher（Steamac）

## 出来ること

- 公式READMEによると、Apple Silicon Macの仮想マシン内でValve公式ARM64 SteamOSを実行し、Steam、Proton、FEXを利用してx86-64のWindows/Linuxゲームを動かす構成。GPUはVulkan経由でMetalに接続する。READMEはDirectX 9/10/11（DXVK）、DirectX 12（vkd3d-proton）、OpenGL（zink）、各種ゲームコントローラー、CoreAudio、Desktop Mode、共有クリップボード・フォルダーなどを挙げている。ゲームの動作や性能はゲームと環境に依存し、プレイヤー報告の統計ページが案内されている。

## 目的・背景

- macOS上の軽量VMでSteamOSを起動し、MacのGPU、ウィンドウ、コントローラー、音声などをSteamOSに提供するランチャー。READMEでは、SteamOSのルートファイルシステムを変更せず、Valve署名済みイメージを使うと説明している。

## 依存関係

- ビルドにはXcode 26以降、Homebrew、rustup、OrbStack（またはarm64対応かつ特権コンテナーを使えるDocker）が必要とREADMEに記載。ランタイムではHypervisor.frameworkを使用し、SteamOS内のSteam、Proton 11（ARM64）、FEXを利用する。

## 実行条件

- Apple Silicon搭載MacとmacOS 15以降、ディスク作成時に約27 GBの空き容量、Steamアカウントが必要。KosmicKrisp VulkanドライバーにはmacOS 26が必要。READMEには、DirectX 12 feature level 12_1が必要なゲームやshader model 6.0超のゲーム、仮想マシンを拒否するアンチチートには制限があると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: GitHub ReleasesからDMGを取得して開き、FX Steam LauncherをApplicationsへドラッグする。アプリで「Install SteamOS」を選び、保存先やSteamクライアントを設定してValveのSteamOSライセンスとSteam Subscriber Agreementに同意する。ランチャーがValve署名済みイメージを取得・検証してディスクへ書き込む。起動後Steamにサインインしてゲームをインストールする。SteamがProton 11（ARM64）とFEXを導入すると説明されている。

## 変更履歴

- 2026-12-24: 初回登録
