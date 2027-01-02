---
name: "CalibRaw"
genre: "other"
url: "https://github.com/Duecki1/CalibRaw"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub API取得値はGPL-3.0だが、READMEのバッジはGPL-3.0-or-laterと記載。添付資料だけでは適用ライセンスを確定できない。 ライセンス表記に差があります。GitHub APIの取得値はGPL-3.0ですが、READMEはGPL-3.0-or-laterと記載しています。適用条件はLICENSE本文を含めて確認してください。"
repo: "Duecki1/CalibRaw"
stars: 457
forks: 46
open_issues: 26
size_kb: 111832
language: "Rust"
created: "2026-07-13"
updated: "2027-01-02"
archived: false
license: "GPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/dextune/status/2126594446162858296"]
fetched_at: "2027-01-02T08:49:47.315130+00:00"
---

# CalibRaw

## 出来ること

- RAW写真を現像し、スライダー、カーブ、カラー調整、マスクなどで編集できます。READMEによると、AIで被写体・空・深度・クリック指定のマスクを作成し、オブジェクト除去やノイズ低減もできます。編集は元画像を変更せず、`.calibraw` JSONサイドカーに保存されます。AIモデルは初回利用時、利用者の同意後にダウンロードされ、SHA-256で検証してからオフラインで実行するとREADMEに記載されています。

## 目的・背景

- Linux、Android、Windows、macOS向けのRAW写真編集ソフトとして公開されています。Android版はデスクトップ版と同じエンジンおよびサイドカー形式を使い、タッチ操作向けのレイアウトを備えるとREADMEに記載されています。

## 依存関係

- READMEではRust、`egui`、`wgpu`、WGSL compute shadersを使用すると説明しています。画像処理にはGPUが必要で、LinuxはVulkan、AndroidはVulkan対応GPUとドライバー、WindowsはDirect3D 12またはVulkan、macOSはMetalが要件です。LinuxではlavapipeによるCPU実行も可能ですが低速と記載されています。

## 実行条件

- Linuxはx86_64またはARM64、AndroidはARM64、Windowsはx86_64またはARM64、macOSはApple SiliconまたはIntel向けの配布がREADMEに記載されています。Linuxの`.deb`はDebian 13以降またはUbuntu 24.04以降が対象です。OpenGLのみの環境は非対応です。配布形式はLinuxがFlathub・AppImage・`.deb`、AndroidがGoogle Play・F-Droid・`.apk`、Windowsがインストーラーまたはportable ZIP、macOSがZIPです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのDownload欄から利用OS向けの配布先を選んでインストールします。写真を開き、Develop画面で現像・マスク等を調整します。AI機能を初めて使う際は、モデルのダウンロードに同意するとREADMEに記載されています。

## 変更履歴

- 2027-01-02: 初回登録
